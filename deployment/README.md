# Deployment

The deployment architecture extends the Docker-based German Job Market Analytics application available at the [`data-engineering-final` tag](https://github.com/skrutikov/german-job-market-analytics/tree/data-engineering-final). The application and its ETL pipeline run on Kubernetes, with automated infrastructure provisioning, GitOps-based delivery, monitoring and disaster recovery.

This guide covers the architecture, operator-facing deployment and maintenance procedures, and the limitations of the current single-node implementation.

- [1. Architecture](#1-architecture)
- [2. Deployment and operations](#2-deployment-and-operations)
- [3. Limitations and future improvements](#3-limitations-and-future-improvements)

## 1. Architecture

### 1.1 Infrastructure provisioning and Kubernetes deployment

![Proxmox deployment architecture](../docs/images/proxmox-deployment.png)

The application runs on a single-node k3s cluster hosted in an Ubuntu virtual machine on Proxmox VE. Terraform manages the virtual infrastructure, cloud-init performs the initial operating system configuration, and Ansible configures Kubernetes.

#### Automated provisioning

The deployment is initiated from the operator's local workstation. The entry point is [`deployment/scripts/deploy.sh`](scripts/deploy.sh), which accepts a VM ID, the last octet of the private IPv4 address and the target environment.

For example, from the repository root:

```bash
./deployment/scripts/deploy.sh 103 25 prod
```

The example targets VM 103 at `10.10.10.25/24` under the default network configuration. The VM ID and address must be available, the necessary Proxmox permissions must be in place, and the production branch must contain an approved release.

The script coordinates the following stages:

1. **Terraform:** communicates with the Proxmox API over HTTPS (port 8006), authenticating with an API token and verifying the server certificate against a trusted CA. It provisions the virtual machine from a previously imported Ubuntu cloud image and attaches a cloud-init configuration drive. Each VM has a separate Terraform workspace (`vm-<ID>`), allowing deployments to be managed independently.
2. **Cloud-init:** configures the VM's private network address, creates the designated Ubuntu account and installs the workstation's SSH public key on first boot.
3. **Ansible:** connects to the private VM through the Proxmox host's restricted SSH jump account (port 22). Authentication uses SSH keys; the host keys of both the jump host and the target VM are verified. Ansible installs and configures k3s and creates the `dev` and `prod` namespaces.
4. **Application bootstrap:** the deployment script installs the application in the selected namespace and bootstraps Argo CD inside the cluster. Subsequent application releases are reconciled from Git. The `--infra-only` option stops after infrastructure and Kubernetes setup, leaving application deployment to a later step, for example during disaster recovery.

#### Kubernetes application architecture

Kustomize combines a [shared base](kubernetes/base/) with [development](kubernetes/overlays/dev/) or [production](kubernetes/overlays/prod/) overlays.

| Component | Role |
| --- | --- |
| Nginx and Traefik Ingress | Route incoming traffic to the application |
| Dash frontend and FastAPI backend | User interface and API for job searches and analytics |
| PostgreSQL | Persistent job-market data |
| Elasticsearch | Search index derived from PostgreSQL |
| Airflow | Orchestration and scheduling of the ETL pipeline |
| ETL CronJob | Suspended by default; available for controlled on-demand execution |
| Prometheus, Pushgateway, Grafana and Alertmanager | Metrics collection, visualization and alerting |
| kube-state-metrics | Kubernetes workload-state metrics |

The cluster configuration contains eleven Deployments and their Services, six Persistent Volume Claims (PVCs), an Ingress and an ETL CronJob. The k3s local-path StorageClass provides persistent storage on the VM. ConfigMaps supply non-sensitive configuration, and namespace-specific Kubernetes Secrets hold application credentials generated during bootstrap rather than committed to Git.

Development and production are logically separated:

| Configuration | Development | Production |
| --- | --- | --- |
| Namespace | `dev` | `prod` |
| Normal GitOps branch | `main` | `production` |
| `DEPLOYMENT_ENV` | `development` | `production` |
| Ingress hostname | `job-market-dev.test` | `job-market.test` |
| Release selection | Automatically published development release | Explicitly approved release |

Each environment has its own Services, PVCs and credentials. Dash debugging is disabled in both environments. The deployment script can provision independent VMs for the two environments; namespace separation does not itself provide physical infrastructure isolation. During feature testing, the dev Argo CD Application can temporarily track a feature branch instead of `main`.

Argo CD compares the live Kubernetes state with the desired configuration in the corresponding Git branch and synchronizes changes automatically. Automatic pruning and self-healing handle configuration drift. The six PVCs use `argocd.argoproj.io/sync-options: Prune=confirm,Delete=false`: pruning requires approval and deleting the Argo CD Application retains the claims. These annotations do not protect against privileged manual deletion or VM loss.

**Operations:** [Deploying and accessing the application](#2-deployment-and-operations).

### 1.2 CI/CD and GitOps

![CI/CD pipeline from feature development to approved production promotion](../docs/images/ci-cd-pipeline.png)

GitHub Actions performs continuous integration, builds and publishes container images, and updates the desired deployment configuration in Git. Argo CD performs continuous delivery by reconciling that configuration inside the private k3s cluster. GitHub Actions does not need direct SSH access to the VM or access to the Kubernetes API.

#### Stage 1 — Push to a feature branch

The [CI workflow](../.github/workflows/ci.yml) checks Python formatting with Black, runs automated tests with pytest, builds the Docker Compose images and executes HTTP smoke tests against the application services. This stage validates code without publishing a release or triggering a deployment.

#### Stage 2 — Pull request to main

In addition to the application CI checks, the [Kubernetes workflow](../.github/workflows/kubernetes.yml) renders both environment overlays with Kustomize and runs a [project-specific Python validator](kubernetes/validate.py).

The validator checks:

- Presence of the eleven expected Deployments and Services, six PVCs, Ingress and ETL CronJob.
- Correct namespace assignment for namespaced resources.
- Argo CD annotations protecting persistent storage against pruning and Application deletion.
- Consistency of the full Git SHA-based release tags across the relevant project containers.
- Environment-specific ConfigMap values, disabled Dash debugging, absence of rendered Secret manifests and the expected restricted Prometheus RBAC permissions.
- Suspension of the Kubernetes ETL CronJob, since Airflow manages ETL scheduling.

The custom checks enforce project-specific invariants in addition to manifest rendering.

The [Trivy workflow](../.github/workflows/trivy.yml) scans the repository for known dependency vulnerabilities, accidentally committed secrets and infrastructure misconfigurations. It also scans the installed packages in separately built application and Airflow images. HIGH and CRITICAL findings are collected in SARIF reports; the blocking policy rejects actionable CRITICAL findings, subject to narrowly scoped, verified exceptions. Unfixed vulnerabilities and HIGH findings remain visible in reports but do not block release under the current policy. SARIF reports are retained for 14 days. The security checks are repeated before publication on `main`.

One example of dependency remediation is the explicit upgrade of an affected OS package inherited from the Airflow base image in the [Airflow Dockerfile](../airflow/Dockerfile). Scanning reduces exposure to known vulnerabilities but does not establish that the system is secure.

No new release is deployed during pull-request validation.

#### Stage 3 — Merge into main

After validation and security checks pass, the Kubernetes workflow builds and publishes two images to GitHub Container Registry (GHCR):

- `ghcr.io/skrutikov/german-job-market-analytics:sha-<commit>` — application runtime.
- `ghcr.io/skrutikov/german-job-market-analytics-airflow:sha-<commit>` — Airflow runtime, ETL DAGs and their dependencies.

Both images use the full SHA of the source commit as their release tag. The workflow updates the image tags in the development Kustomize overlay and commits the resulting configuration to `main`. Argo CD detects the Git change and automatically synchronizes the `dev` namespace.

The source commit used to build the images and the subsequent GitOps configuration commit are distinct revisions.

#### Stage 4 — Production promotion

Production does not follow `main` directly. The [promotion workflow](../.github/workflows/promote-production.yml) is manually triggered with the tested development release SHA, verification evidence and explicit confirmation. It checks the selected release and uses the GitHub `production` environment for an approval gate when required reviewers are configured.

After approval, the workflow advances the separate `production` branch with the approved configuration and pins the corresponding image tags in the production overlay. The production Argo CD Application then synchronizes the `prod` namespace. The previously tested release images are promoted rather than rebuilt.

This separates release creation from the decision to deploy to production. An update to development does not automatically change the production release.

**Operations:** [Production promotion](#production-promotion) · [Security scanning](#security-scanning) · [Promotion runbook](../docs/dev-to-prod-promotion.md).

### 1.3 Kubernetes monitoring, performance and reliability

![Application and Kubernetes monitoring architecture](../docs/images/kubernetes-monitoring.png)

The monitoring architecture extends the application-level Prometheus, Grafana and Pushgateway setup from the Data Engineering phase with Kubernetes workload metrics, load testing and service-level objectives.

#### Metrics collection and visualization

Prometheus scrapes its targets every 15 seconds:

| Source | Collection mechanism | Metrics |
| --- | --- | --- |
| FastAPI backend | Prometheus metrics endpoint | Job-search requests and failures, handler duration and active database connections |
| Airflow-orchestrated ETL | ETL pushes metrics to Pushgateway; Prometheus scrapes Pushgateway | ETL execution metrics and freshness |
| kube-state-metrics | Namespace-scoped exporter | Pod status and container restarts |
| kubelet / cAdvisor | HTTPS via the Kubernetes API server node proxy | Container CPU usage and memory working set |

Prometheus uses its service account and environment-specific RBAC permissions to access cAdvisor. The kube-state-metrics exporter is restricted to reading Pod state in its own application namespace.

Grafana queries Prometheus and presents the ETL, **Performance & Kubernetes**, and **SLOs & Alerts** dashboards. The performance dashboard correlates request throughput, search errors, latency percentiles and database connections with container resource consumption and restarts.

#### Grafana — Performance & Kubernetes dashboard

![Grafana Performance & Kubernetes dashboard: search latency, database connections, container resource consumption and monitoring health](../docs/images/grafana-performance.png)

The [Performance & Kubernetes dashboard](kubernetes/base/config/performance-dashboard.json) brings application performance and infrastructure metrics together.

##### Search requests and errors

The **Job search requests** panel displays the rate of successful and failed search requests per second, making changes in traffic during load tests visible. The **Search error rate** panel shows the percentage of monitored searches that fail. These two panels are part of the full dashboard but are not included in the screenshot above.

##### Search latency and database connections

- **Job search latency (p50 / p95 / p99):** displays the median search latency and the 95th and 99th percentiles. Prometheus estimates these percentiles from histogram buckets over a rolling five-minute window, so they are approximations rather than exact measurements of individual requests. In the illustrated interval, the displayed latency estimates remain mostly below 250 ms.
- **Active database connections:** displays the number of active database connections observed by the application instrumentation.

##### Kubernetes resource consumption

- **Container CPU usage (cores):** displays CPU consumption per container, including temporary increases when workloads start or become active. A value of 1 represents the equivalent of one CPU core.
- **Container memory working set:** displays the working-set memory of each container, allowing resource-intensive workloads, including PostgreSQL and Elasticsearch, to be assessed individually. The screenshot illustrates how memory consumption differs between containers and changes over time.

##### Kubernetes health

- **Pod container restarts (current pods):** displays restart counts for containers in currently existing Pods, helping identify potentially unstable workloads. No restarts are visible in the illustrated interval. Counts may decrease when old Pods are replaced.
- **Monitoring targets up:** indicates whether Prometheus can successfully scrape FastAPI, kubelet/cAdvisor and kube-state-metrics. A value of 1 indicates a successful scrape; all three targets show this value during the displayed monitoring interval. This confirms metrics collection, not end-to-end application availability.

#### Load testing with k6

[k6](performance/k6/job-search.js) runs on the operator workstation rather than on the application VM, so the load generator does not compete directly with the workloads for CPU and memory. It sends HTTP GET requests to `/api/jobs` through a private SSH tunnel. Nginx forwards those requests to FastAPI.

The smoke profile executes five requests with one virtual user. The ramp profile gradually increases concurrency through 1, 5, 10 and 20 virtual users before ramping down. Requests are read-only and responses are checked for HTTP success and the expected JSON structure.

Client-side throughput, errors and round-trip latency can be compared with the backend and container metrics in Grafana over the same time interval. These observations inform the initial reliability objectives.

#### Service-level objectives and alerting

The service-level indicators are based on the instrumented FastAPI job-search handler. Both objectives use a rolling 24-hour window:

| Objective | Target |
| --- | --- |
| Search availability | At least 99% of monitored searches succeed |
| Search latency | At least 95% of timed handler calls complete within 250 ms |

Prometheus evaluates the [recording and alerting rules](kubernetes/base/config/alerts.yml) every minute. A critical SLO breach requires at least 100 searches during the preceding 24 hours and a sustained threshold violation for 10 minutes. Short-window warnings detect increased errors or degrading latency before the 24-hour objectives are breached. Separate alerts detect missing or unavailable monitoring targets; the ETL freshness alert is retained.

Firing alerts are forwarded to Alertmanager for grouping, deduplication and inspection. External notification receivers are not configured.

The objectives are provisional, not contractual SLAs. Handler-level availability excludes failures before the handler executes and failures elsewhere in the user-facing system. Handler latency excludes network, SSH forwarding and reverse-proxy overhead, whereas k6 measures the complete HTTP round trip. In the absence of requests, the search SLI does not represent confirmed availability.

#### Grafana — SLOs & Alerts dashboard

![Grafana SLOs & Alerts dashboard: 24-hour objectives, recent failures and monitoring targets](../docs/images/grafana-slo.png)

The [SLOs & Alerts dashboard](kubernetes/base/config/slo-dashboard.json) visualizes the recorded service-level indicators (SLIs), their objectives and the health of the monitoring pipeline.

##### Overview

- **Search success (24h):** percentage of monitored search requests that succeed over the preceding 24 hours.
- **Searches ≤250 ms (24h):** percentage of timed search-handler calls that complete within the 250 ms latency target over the preceding 24 hours.
- **Search requests (24h):** total number of monitored search requests over the preceding 24 hours, providing context for the percentage-based indicators.
- **Firing alerts:** number of monitoring alerts currently in the firing state.

##### Service-level objectives

- **Availability SLI vs 99% objective:** compares the observed 24-hour search success ratio with the 99% availability objective.
- **Fast-search SLI vs 95% objective:** compares the observed 24-hour fraction of handler calls completing within 250 ms with the 95% latency objective. Unlike the percentile estimates in the performance dashboard, this indicator is calculated directly from the cumulative histogram bucket for 250 ms.

##### Failures and infrastructure

- **Recent search failures (15m):** displays the percentage of failed monitored searches over a rolling 15-minute window, making short-term deterioration visible.
- **Monitoring targets up:** displays scrape availability for the backend, cAdvisor and kube-state-metrics.

The screenshot captures a period with limited monitoring data: the request counter displays zero, the availability indicator has no displayed value, and no alerts are firing. Although the latency indicator displays 100%, this snapshot alone does not demonstrate that either SLO has been met under a representative workload. A sufficient volume of measured requests and a healthy monitoring pipeline are needed to interpret the indicators reliably.

**Operations:** [Performance testing](#performance-testing) · [Monitoring and alert verification](#monitoring-and-alert-verification).

### 1.4 Disaster recovery

![Backup and recovery workflows](../docs/images/disaster-recovery.png)

Disaster recovery addresses the loss of the Ubuntu VM and its local Kubernetes storage. Infrastructure is recreated from Terraform and Ansible, while application data and deployment metadata are recovered from an encrypted off-VM backup.

#### Backup

The [backup script](scripts/create_backup.sh) runs on the local workstation and accepts the source VM ID and namespace:

```bash
bash deployment/scripts/create_backup.sh 103 prod
```

Both development and production can be backed up independently. The backup procedure consists of the following stages:

1. **Connect and verify.** Resolve the target from its Terraform workspace and connect via the Proxmox SSH jump host. Verify PostgreSQL readiness and read access to the expected persistent storage.
2. **Enter maintenance mode.** After operator confirmation, disable automatic Argo CD synchronization and scale Airflow and Grafana down to zero. This prevents changes to their SQLite database files during copying and prevents Argo CD self-healing from restarting the workloads. Verify that no independent ETL Kubernetes Jobs are active. PostgreSQL remains running because `pg_dump` produces a transactionally consistent database snapshot.
3. **Record deployment metadata.** Query Kubernetes and Argo CD to record the deployed application and Airflow image references, the GitOps branch and commit SHA, and synchronization information in `backup-metadata.txt`. This associates the captured state with its application release and deployment configuration.
4. **Back up application data.** Stream the PostgreSQL custom-format dump, the namespace's Kubernetes Secret and the compressed Airflow, ETL and Grafana volume archives over SSH to the workstation. The volume data is read from the validated k3s local-path backing directories. Each stream is encrypted with `age` before being written to disk.
5. **Exit maintenance mode.** Restore the previous replica counts of Airflow and Grafana and the original Argo CD synchronization settings. Restoration of these settings is also attempted on ordinary errors or interrupts; verify the workload state if maintenance is interrupted unexpectedly.
6. **Verify the backup.** Check SHA-256 checksums, decrypt the archives to verify readability, inspect the PostgreSQL dump structure (and its table of contents when `pg_restore` is available), and validate the tar/gzip archives. Save the verification results in a text report.

| State | Backup strategy |
| --- | --- |
| PostgreSQL database | Online logical dump with `pg_dump -Fc` |
| Application credentials | Encrypted Kubernetes Secret |
| Airflow state | Compressed PVC contents, including SQLite metadata |
| ETL data | Compressed PVC contents |
| Grafana data | Compressed PVC contents |
| Elasticsearch index | Not copied; rebuilt from PostgreSQL |
| Prometheus history | Not backed up; monitoring resumes with new metrics |
| Deployment configuration | Recorded Git revision and image tags |

The backup is stored outside the original VM. The age decryption identity, Terraform state and infrastructure access credentials must be protected and retained independently of the backup archives. Backup verification checks artifact integrity and readability; a successful restore is needed to validate recoverability.

#### Recovery

The [recovery script](scripts/restore_backup.sh) is initiated from the workstation with a new VM ID, private IP address suffix and the production environment:

```bash
bash deployment/scripts/restore_backup.sh 104 29 prod
```

Unlike the backup procedure, automated recovery is deliberately restricted to restoring a production backup onto a different, empty recovery VM. The latest completed production backup is selected by default; an older backup directory can be specified explicitly.

1. **Provision a fresh VM.** Use the Terraform, cloud-init and Ansible deployment sequence in infrastructure-only mode. k3s and the namespaces are created, but the application is not deployed.
2. **Verify the recovery target.** Compare VM identity, hostname and network configuration recorded in Terraform state with the host reached over SSH. Verify that the production namespace is empty and refuse to overwrite the original production VM. Explicit operator confirmations protect the provisioning and restoration steps.
3. **Select and validate the backup.** Verify checksums and read the recorded GitOps commit SHA and release image tags.
4. **Restore application data.** Create fresh PVCs, decrypt and restore the application Secret, and extract the Airflow, ETL and Grafana archives into their corresponding volumes. Start PostgreSQL separately, restore the database with `pg_restore` and verify that the recovered jobs table can be queried.
5. **Recreate the application.** Render Kubernetes manifests from the exact recorded Git commit rather than the latest branch revision, and use the recorded release image tags. Keep Airflow and Alertmanager disabled and the ETL CronJob suspended to prevent scheduled jobs and alert activity during recovery validation.
6. **Rebuild Elasticsearch.** Reconstruct the search index from restored PostgreSQL data; the Elasticsearch PVC is not required in the backup.
7. **Verify the recovered environment.** Check the database records, Kubernetes resources and PVCs, Elasticsearch and readiness of the backend, frontend, Nginx, Grafana and other required workloads. Verify that Airflow and Alertmanager remain disabled and scheduled ETL tasks remain suspended.

The recovered environment remains in a controlled state until an operator validates it and explicitly resumes normal operation. Restoring the recorded application version reduces the risk of incompatibility with restored database and volume contents.

**Operations:** [Backup and recovery](#backup-and-recovery) · [Disaster recovery runbook](../docs/disaster-recovery.md).

## 2. Deployment and operations

The commands below are the operator-facing entry points. Section 1 describes the work performed inside the scripts; there is no need to run Terraform, cloud-init, Ansible or Kubernetes bootstrap commands separately during a normal deployment.

Unless otherwise indicated, run commands from the repository root on the **local workstation** (Linux or WSL2), not on the Proxmox host or the Ubuntu VM. Example VM IDs and IP addresses must be replaced with authorized, available values.

### Prerequisites and one-time Proxmox preparation

The deployment assumes an existing Proxmox VE host. The following prerequisites are **not** created by the deployment scripts.

- Workstation: Git, Bash, Terraform, Ansible, OpenSSH, curl and Python 3; k6 for load testing and age, gzip and coreutils for disaster recovery.
- Proxmox: authorized administrator access for initial setup, HTTPS API access on TCP 8006, SSH on TCP 22, internet access, and a datastore supporting both VM disks and imported images.
- VM: enough available CPU, RAM and disk. Defaults are Ubuntu 24.04, 4 vCPUs, 16 GiB RAM and 30 GiB disk; see [Terraform variables](terraform/variables.tf). Avoid running both complete environments and concurrent ETL workloads on a small VM without verifying capacity.

#### Prepare the cloud image and private network

In the Proxmox web UI, enable **Import** content on the datastore and download the [Ubuntu Noble cloud image](https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img) under the node's storage → Import. The default identifier is `local:import/job-market-noble-server-cloudimg-amd64.qcow2`. Verify the downloaded image against its published checksum.

In **Datacenter → SDN**, create a Simple zone, add a VNet and a non-overlapping IPv4 /24 subnet with a gateway, enable SNAT and apply the configuration. The project defaults use VNet `nat0`, subnet `10.10.10.0/24` and gateway `10.10.10.1`. Reuse existing resources if already configured. The VNet, not the zone ID, is passed to Terraform.

Override defaults for another host using Terraform environment variables, for example:

```bash
export PROXMOX_HOST=YOUR_PROXMOX_HOST
export TF_VAR_node_name=YOUR_NODE
export TF_VAR_network_bridge=YOUR_VNET
export TF_VAR_vm_ipv4_cidr=10.50.0.20/24
export TF_VAR_vm_gateway=10.50.0.1
export TF_VAR_cloud_image_file_id=local:import/YOUR_IMAGE.qcow2
```

No manually created `terraform.tfvars` or per-VM inventory is required.

#### Configure API authentication and permissions

Create a privilege-separated token in **Datacenter → Permissions → API Tokens** and store its secret securely. The deployment script prompts for the full token (`owner@realm!token=secret`) unless `PROXMOX_VE_API_TOKEN` is set. The API token is separate from SSH authentication.

Both the token and its owner need effective permissions. The following example is for the project's existing storage/VNet; substitute authorized paths and account names. Run these commands on the **Proxmox host as an administrator**, creating the custom role only if absent:

```bash
TOKEN_OWNER='root1@pve'
TOKEN_ID='root1@pve!terraform'
pveum role add TerraformVMStorage --privs "Datastore.AllocateSpace Datastore.Audit"
pveum acl modify /storage/local --roles TerraformVMStorage --users "$TOKEN_OWNER" --tokens "$TOKEN_ID"
pveum acl modify /sdn/zones/studnat/nat0 --roles PVESDNUser --users "$TOKEN_OWNER" --tokens "$TOKEN_ID"
```

Before **each VM creation or recreation**, check the VM-specific ACL. Deleting a VM may remove this permission even though storage and VNet permissions remain.

```bash
# Proxmox host, with an approved example VM ID
VM_ID=103
pveum user token permissions root1@pve terraform --path "/vms/$VM_ID"
# Only if the required VM.Allocate and VM.Config.* privileges are missing:
pveum acl modify "/vms/$VM_ID" --roles PVEVMAdmin --users root1@pve --tokens 'root1@pve!terraform'
pveum user token permissions root1@pve terraform --path "/vms/$VM_ID"
```

Do not grant cluster-wide VM administration merely to provision a single VM. HTTP 401 indicates an authentication problem; HTTP 403 usually indicates insufficient effective privileges.

#### Prepare SSH access and TLS trust

Generate a workstation key if none exists:

```bash
test -f ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
```

On the **Proxmox host**, create the restricted jump account once and prepare its SSH directory:

```bash
adduser --disabled-password --gecos "" jumpuser
install -d -m 700 -o jumpuser -g jumpuser /home/jumpuser/.ssh
```

Ensure public-key authentication and TCP forwarding are enabled in sshd. Add a single line to `/home/jumpuser/.ssh/authorized_keys`, replacing the placeholder with the complete workstation public key and the intended private IP:

```text
restrict,port-forwarding,permitopen="10.10.10.25:22",command="/bin/false" ssh-ed25519 AAAA... comment
```

For multiple approved VMs, add one `permitopen="IP:22"` restriction per VM on the same line; remove obsolete permissions when a VM is retired. Set ownership to `jumpuser:jumpuser` and permissions to `600`. The jump account must not have root privileges or unrestricted shell access.

To inspect the current forwarding permissions before deploying or recreating a VM, run on the **Proxmox host as an administrator**:

```bash
cat /home/jumpuser/.ssh/authorized_keys
```

Check that the intended guest IP and port 22 appear in a `permitopen` restriction for the workstation's public key. An ACL permitting VM creation does not automatically grant SSH forwarding to that VM.

From the trusted Proxmox console, obtain the host fingerprint with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` and copy the full `/etc/pve/pve-root-ca.pem` certificate to `~/.config/proxmox/pve-root-ca.pem` on the workstation. Compare the fingerprint with the first SSH connection before accepting it. Verify the guest's SSH host key as well; never disable host-key or TLS verification.

### Deploying development and production

```bash
# Development
./deployment/scripts/deploy.sh 103 25 dev

# Production (requires an approved production branch)
./deployment/scripts/deploy.sh 104 26 prod

# Infrastructure and k3s only
./deployment/scripts/deploy.sh 105 27 --infra-only
```

| Argument | Meaning |
| --- | --- |
| VM ID | Available, authorized Proxmox VM identifier |
| IP suffix | Last IPv4 octet within the configured /24 subnet |
| Environment | `dev` (default) or `prod` |
| `--infra-only` | Skip application and Argo CD bootstrap |

Review the Terraform plan and type the requested confirmation (`apply 103` for VM 103). Each VM has its own local Terraform workspace; keep its state and do not reuse an existing VM ID in another workspace. The script deploys the current Git branch for development; run from `main` for ordinary dev delivery. Production uses the separately approved `production` branch regardless of the workstation checkout.

If provisioning succeeds but a later stage fails, correct the problem and rerun the same command with the same workspace, VM ID and IP.

For an infrastructure-only VM, the separate application bootstrap is available **on the Ubuntu VM**. From a checked-out copy of the repository, as the regular Ubuntu user:

```bash
bash deployment/scripts/setup_vm.sh dev
```

Use the approved production deployment path for prod; do not apply the production overlay directly from `main`. See [production promotion](#production-promotion).

### Accessing the application

Configure an SSH alias on the **workstation** in `~/.ssh/config` for the target VM:

```sshconfig
Host proxmox-jump
    HostName PROXMOX_HOST
    User jumpuser
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host k3s-vm
    HostName VM_PRIVATE_IP
    User VM_USER
    ProxyJump proxmox-jump
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Replace placeholders with the actual host, IP and cloud-init username; restrict the config file to mode `600`. Cloud-init already installs the guest login key. Verify the guest host fingerprint on first connection. The alias is optional for provisioning but used by the access script by default.

```bash
./deployment/scripts/open_access_to_vm.sh dev start
./deployment/scripts/open_access_to_vm.sh dev status
./deployment/scripts/open_access_to_vm.sh dev stop
```

Use `prod` for production. The script starts a private background SSH tunnel, discovers the service IPs and prints URLs and available credentials. It does not deploy or restart workloads. To select a different VM, set `JOB_MARKET_VM_SSH_HOST` to its SSH alias; stop the old tunnel before switching targets.

#### Access without an SSH alias

For temporary VMs or multiple deployments, the target SSH user, private IP, jump host and identity file can also be supplied directly. Run on the **workstation**, substituting the actual target values:

```bash
JOB_MARKET_VM_SSH_HOST=group3@10.10.10.26 \
JOB_MARKET_SSH_JUMP=jumpuser@195.154.103.231 \
JOB_MARKET_SSH_KEY="$HOME/.ssh/id_ed25519" \
./deployment/scripts/open_access_to_vm.sh prod
```

The action defaults to `start`. The same overrides can be used with `status` and `stop`. Choose `dev` or `prod` according to the namespace actually deployed on the selected VM; specifying `prod` does not install or switch the application to production. Stop the previous tunnel before reusing the environment's local ports for another VM.

All URLs are bound to the workstation's loopback interface:

| Service | Dev | Prod |
| --- | --- | --- |
| Dash | http://127.0.0.1:8088/ | http://127.0.0.1:28088/ |
| FastAPI Swagger | http://127.0.0.1:8088/api/docs | http://127.0.0.1:28088/api/docs |
| Airflow | http://127.0.0.1:18080/ | http://127.0.0.1:28080/ |
| Grafana | http://127.0.0.1:13000/ | http://127.0.0.1:23000/ |
| Prometheus | http://127.0.0.1:19090/ | http://127.0.0.1:29090/ |
| Alertmanager | http://127.0.0.1:19093/ | http://127.0.0.1:29093/ |
| Elasticsearch | http://127.0.0.1:19200/ | http://127.0.0.1:29200/ |
| Pushgateway | http://127.0.0.1:19091/ | http://127.0.0.1:29091/ |
| Argo CD (HTTPS) | https://127.0.0.1:18443/ | https://127.0.0.1:28443/ |

Keep terminal output private because it may contain generated passwords. Change the initial Argo CD admin password and remove its initial-password Secret after rotation. Keep the Argo CD UI behind the tunnel; its bundled TLS certificate is self-signed.

### Initializing Airflow and ETL

After application bootstrap, on the **Ubuntu VM**, from the repository checkout:

```bash
bash deployment/scripts/init_airflow.sh dev
bash deployment/scripts/check_airflow_state.sh dev
```

Use `prod` for the production namespace. Initialization enables the Airflow DAG and triggers a run if appropriate; the status command is read-only. Do not repeatedly invoke initialization just to check progress. Airflow schedules the daily ETL at 06:00. Avoid overlapping independent manual ETL Jobs with Airflow, since they modify the same data and index.

### Production promotion

Before the first release, configure the GitHub `production` environment with required reviewers, appropriate branch protection and the workflow's necessary write permissions. A workflow environment declaration alone does not enforce independent review. Ensure the two GHCR packages are pullable by k3s (public or authenticated using a namespace imagePullSecret).

1. Merge the reviewed feature PR to `main`; wait for validation, publication and the dev GitOps update.
2. Verify dev is Synced/Healthy in Argo CD, the expected release is deployed, and application/ETL smoke checks succeed.
3. In **GitHub → Actions → Promote tested dev release to production → Run workflow**, select `main`. Supply the full 40-character release SHA (without `sha-`), verification evidence and confirmation `PROMOTE`.
4. The authorized reviewer approves the production environment deployment. The workflow updates the production branch; Argo CD reconciles it.

For the first production release, provision a prod VM with the deployment script. If bootstrapping prod on an existing suitable dev VM instead, use `bash deployment/argocd/bootstrap-prod.sh` **on the Ubuntu VM** after the approved branch exists. Do not deploy prod directly from main.

See the [production promotion runbook](../docs/dev-to-prod-promotion.md) for repository settings, release verification, rollback and failure handling.

### Performance testing

Install [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) on the workstation and open the dev tunnel. Verify the health endpoint before testing:

```bash
curl -fsS http://127.0.0.1:8088/api/health
k6 run -e BASE_URL=http://127.0.0.1:8088 -e PROFILE=smoke deployment/performance/k6/job-search.js
k6 run -e BASE_URL=http://127.0.0.1:8088 -e PROFILE=ramp deployment/performance/k6/job-search.js
```

Start with smoke, then run ramp while observing the Grafana performance dashboard. Avoid concurrent ETL or load tests on a small VM. The k6 test guardrails allow at most 5% failed HTTP requests and checks; they are not production SLOs.

### Monitoring and alert verification

Open Grafana, Prometheus and Alertmanager through the tunnel. In Prometheus **Status → Targets**, verify the backend, ETL Pushgateway, cAdvisor and kube-state-metrics targets. Use the SLO dashboard and recording rules to compare observed reliability with the objectives. Five smoke requests are insufficient for the percentage-based SLO alert thresholds.

#### Safe live alert test

To verify the Prometheus → Alertmanager path without causing an outage, run on the **Ubuntu VM**, with the dev monitoring stack running:

```bash
PUSHGATEWAY_IP="$(sudo k3s kubectl -n dev get svc pushgateway -o jsonpath='{.spec.clusterIP}')"
printf 'job_market_alert_test 1\n' |
  curl -fsS --data-binary @- "http://$PUSHGATEWAY_IP:9091/metrics/job/slo-alert-test"
```

After the next evaluations and the one-minute hold, `AlertingPipelineTest` should appear as firing in Prometheus and Alertmanager. **Always remove the test metric**, even if no alert appears:

```bash
curl -fsS -X DELETE "http://$PUSHGATEWAY_IP:9091/metrics/job/slo-alert-test"
```

This tests internal routing only; no external receiver is configured. The [synthetic SLO tests](kubernetes/tests/slo-alerts.test.yml) cover the alert conditions independently of a live cluster.

### Security scanning

The Trivy workflow runs on pull requests, before publication on main, weekly and on manual request. Use **GitHub → Actions → Trivy security scanning** to run it or inspect the source and container scan results. Review the SARIF artifacts and any exceptions in [trivy-airflow-exceptions.yaml](security/trivy-airflow-exceptions.yaml). Exceptions are specific to the blocking Airflow image scan, expire on 2026-12-19, and require verification of the installed package version; reassess them before expiration. HIGH and unfixed findings still require review. Do not commit credentials or disable the blocking gate to bypass a finding.

### Backup and recovery

Install age, OpenSSH, gzip, coreutils and Python 3 on the workstation. Create the encryption identity once, if not already present:

```bash
umask 077
mkdir -p "$HOME/.config/job-market-dr"
age-keygen -o "$HOME/.config/job-market-dr/identity.txt"
```

Keep a separately protected copy of the identity and Terraform state; losing the age private key makes the backup unreadable. The default backup destination is `$HOME/job-market-off-vm-backups`. Use `DR_IDENTITY` and `DR_BACKUP_ROOT` to override these paths.

```bash
# Back up the production namespace on VM 103
bash deployment/scripts/create_backup.sh 103 prod

# Restore the latest verified production backup to a different VM
bash deployment/scripts/restore_backup.sh 104 29 prod
```

The backup can also target `dev`. Approve the maintenance interruption when prompted, confirm that no ETL is active, and review the verification report after completion. For recovery, ensure the new VM ID and IP are available, its ACL and SSH jump permissions are prepared, and follow the explicit provisioning/restore confirmations. The recovery script must never overwrite the source production VM. Use a different example recovery ID if VM 104 already exists.

After recovery, validate the restored data and application before explicitly resuming Airflow or Alertmanager; follow the [disaster recovery runbook](../docs/disaster-recovery.md) for alternate backup selection, manual recovery, resuming services, rollback and verification failures. Copy verified encrypted backups to a separate protected failure domain. Local PVCs are not backups.

### Destroying a VM

**Destructive operation:** verify the VM identity, retain a usable backup if needed, and confirm the Terraform plan.

```bash
./deployment/scripts/destroy.sh 103
```

Type the requested confirmation (`destroy 103`). VM 100 additionally requires `ALLOW_DESTROY_VM100=true`. The VM and its local data are removed; the imported cloud image and shared VNet remain. Recheck the per-VM ACL before reusing its ID. Do not use `create_vm=false` as a shortcut to skip application deployment.

### Troubleshooting

| Symptom | Check |
| --- | --- |
| Terraform returns 401 / 403 | Token authentication; effective owner/token permissions on datastore, VNet and specific VM ID |
| Guest SSH fails | VM boot, private IP, NAT VNet, jump account's exact `permitopen` and trusted host keys |
| Deployment interrupted after VM creation | Fix the failing prerequisite and rerun the original deployment with the same workspace |
| Tunnel cannot connect | Correct SSH alias, existing local port conflicts, Service IP reachability; stop/restart the tunnel |
| Argo CD OutOfSync / unhealthy | Check tracked branch, approved image tags, rollout status and PVC pruning confirmations; do not manually apply managed resources |
| Monitoring target missing | Prometheus Status → Targets; inspect exporter/backend readiness and scrape configuration |
| Searches fail or slow down | Inspect backend logs, PostgreSQL and Elasticsearch; correlate latency with container CPU/memory |
| SLO ratio absent | Generate valid searches and check raw counter/histogram samples; low request volume suppresses percentage-based alerts |
| Alertmanager empty | Check firing rules and use the [safe alert test](#safe-live-alert-test); external notifications are not configured |

#### Inspect Terraform workspaces

From the repository root on the **workstation**:

```bash
# Initialize only if the Terraform directory is not already initialized
terraform -chdir=deployment/terraform init

# List the locally available workspaces
terraform -chdir=deployment/terraform workspace list
```

Initialization is already handled by the deployment script; it is not an extra deployment step. A workspace such as `vm-106` identifies the Terraform state associated with VM 106. The asterisk in the workspace list marks the currently selected workspace; the list is not a live inventory of VMs on Proxmox.

#### Inspect Kubernetes and Argo CD

Useful read-only checks on the **Ubuntu VM** (replace `dev` with `prod` if appropriate):

```bash
sudo k3s kubectl get nodes
sudo k3s kubectl -n argocd get applications
sudo k3s kubectl -n dev get pods,svc,pvc,ingress
sudo k3s kubectl -n dev logs deployment/backend --tail=200
df -h /
```

The same checks can be run directly from the **workstation** through the Proxmox jump host, without opening an interactive guest session. Set the destination to the intended development VM (for example, VM 106 at `10.10.10.26` after deploying it with `./deployment/scripts/deploy.sh 106 26 dev`):

```bash
VM_SSH=group3@10.10.10.26
JUMP_SSH=jumpuser@195.154.103.231

# Inspect running Pods and their readiness
ssh -J "$JUMP_SSH" "$VM_SSH" \
  "sudo k3s kubectl -n dev get pods"

# Inspect Argo CD synchronization and health
ssh -J "$JUMP_SSH" "$VM_SSH" \
  "sudo k3s kubectl -n argocd get application job-market-dev"

# Inspect the image references configured in the backend and Airflow Deployments
ssh -J "$JUMP_SSH" "$VM_SSH" \
  "sudo k3s kubectl -n dev get deployment backend airflow -o jsonpath='{range .items[*]}{.metadata.name}={.spec.template.spec.containers[0].image}{\"\\n\"}{end}'"

# Verify that both Deployments have completed their rollouts
ssh -J "$JUMP_SSH" "$VM_SSH" \
  "sudo k3s kubectl -n dev rollout status deployment/backend && sudo k3s kubectl -n dev rollout status deployment/airflow"
```

Change `VM_SSH` to the actual target (for example, `group3@10.10.10.27` for another development VM). For production, select its VM, namespace `prod` and Application `job-market-prod`. The image references identify the desired release in the Deployment specifications; successful rollouts and ready Pods provide additional evidence that the release is running. This is especially useful before approving production promotion. See also the [promotion runbook](../docs/dev-to-prod-promotion.md).

#### Verify a new or recreated VM's SSH host key

If SSH reports a changed host key, stop and verify the new fingerprint through the trusted guest console using `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. Only after independently establishing its identity, remove the old workstation entry with `ssh-keygen -R VM_PRIVATE_IP` and reconnect. Cloud-init uses key login and does not set a console password.

For example, after recreating a VM at the same private IP, run the following on the **workstation**, but only after independently verifying the new guest fingerprint:

```bash
ssh-keygen -R 10.10.10.26
ssh -o StrictHostKeyChecking=ask \
  -J jumpuser@195.154.103.231 group3@10.10.10.26 true
```

Compare the fingerprint displayed by SSH with the verified one before confirming. The command `true` is a minimal connectivity test that exits immediately without changing the VM. The alternative `StrictHostKeyChecking=accept-new` automatically accepts an unknown key and rejects changed known keys; after removing a known-host entry it would treat the replacement as unknown, so it must not substitute for independent identity verification. Once connectivity is restored, rerun the original deployment if it stopped at the SSH stage.

When the guest console is unavailable, an administrator on the trusted Proxmox host can cross-check the configured VM network MAC with the neighbor entry and obtain the fingerprint:

```bash
qm config "$VM_ID" | grep '^net0:'
ip neigh show "$VM_IP"
ssh-keyscan -T 5 -t ed25519 "$VM_IP" 2>/dev/null | ssh-keygen -lf -
```

Set `VM_ID` and `VM_IP` to the intended guest first. This is a practical lab cross-check, not cryptographic proof of identity; `ssh-keyscan` does not authenticate a host. Never accept a mismatched fingerprint or disable verification. Use an independently authenticated channel when available.

## 3. Limitations and future improvements

| Area | Current implementation and potential improvement |
| --- | --- |
| High availability | A single-node k3s cluster with local storage cannot tolerate node loss. Multiple nodes and distributed storage would provide a basis for high availability. |
| Backup automation | Backups are initiated manually and stored off the VM on the workstation. Scheduled backups, retention management and a separate storage destination, such as Amazon S3, would improve resilience. |
| Database recovery | Logical PostgreSQL dumps provide recovery to the captured snapshot, not point-in-time recovery. Physical base backups and continuous WAL archiving could support recovery to a selected point in time. |
| Monitoring history | Historical Prometheus metrics are not restored. Persistent metrics backups or external time-series storage could preserve them. |
| Release reproducibility | Git SHA-based image tags identify source revisions but can be overwritten, and rebuilding a commit may resolve different dependencies. Pinning image digests would identify the exact image bytes. Verifying Argo CD synchronization before backup would further strengthen version consistency. |
| Reliability measurement | SLOs measure the FastAPI handler rather than end-to-end availability. Synthetic monitoring and broader, sustained k6 scenarios would provide a more representative user-facing measurement. |
| Alert notifications | Alertmanager receives alerts internally but does not send external notifications. Email or Slack receivers with securely managed credentials could support unattended operations. |
| Production hardening | The example Ingress uses HTTP, Elasticsearch security is disabled for its private Service, and Airflow uses standalone mode with SQLite. The environment is not intended for public exposure without authentication, TLS, network restrictions and additional service hardening. |
