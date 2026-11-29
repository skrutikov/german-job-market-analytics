# Deployment implementation

The deployment architecture extends the Docker-based German Job Market Analytics application available at the [`data-engineering-final` tag](https://github.com/skrutikov/german-job-market-analytics/tree/data-engineering-final). The application and its ETL pipeline run on Kubernetes, with automated infrastructure provisioning, GitOps-based delivery, monitoring and disaster recovery.

This document describes how the deployment architecture operates. For installation commands, prerequisites and troubleshooting, refer to the linked operational guides.

## 1. Infrastructure provisioning and Kubernetes deployment

![Proxmox deployment architecture](../docs/images/proxmox-deployment.png)

The application runs on a single-node k3s cluster hosted in an Ubuntu virtual machine on Proxmox VE. Terraform manages the virtual infrastructure, cloud-init performs the initial operating system configuration, and Ansible configures Kubernetes.

### Automated provisioning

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

### Kubernetes application architecture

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

Argo CD compares the live Kubernetes state with the desired configuration in the corresponding Git branch and synchronizes changes automatically. Automatic pruning and self-healing handle configuration drift; resource-specific annotations protect the PVCs against automatic pruning and deletion with the Argo CD Application.

**Operational guides:** [Proxmox provisioning](README.md) · [Kubernetes deployment](kubernetes/README.md) · [Argo CD](argocd/README.md)

## 2. CI/CD and GitOps

![CI/CD pipeline from feature development to approved production promotion](../docs/images/ci-cd-pipeline.png)

GitHub Actions performs continuous integration, builds and publishes container images, and updates the desired deployment configuration in Git. Argo CD performs continuous delivery by reconciling that configuration inside the private k3s cluster. GitHub Actions does not need direct SSH access to the VM or access to the Kubernetes API.

### Stage 1 — Push to a feature branch

The [CI workflow](../.github/workflows/ci.yml) checks Python formatting with Black, runs automated tests with pytest, builds the Docker Compose images and executes HTTP smoke tests against the application services. This stage validates code without publishing a release or triggering a deployment.

### Stage 2 — Pull request to main

In addition to the application CI checks, the [Kubernetes workflow](../.github/workflows/kubernetes.yml) renders both environment overlays with Kustomize and runs a [project-specific Python validator](kubernetes/validate.py).

The validator checks:

- Presence of the eleven expected Deployments and Services, six PVCs, Ingress and ETL CronJob.
- Correct namespace assignment for namespaced resources.
- Argo CD annotations protecting persistent storage against pruning and Application deletion.
- Consistency of the full Git SHA-based release tags across the relevant project containers.
- Environment-specific ConfigMap values, disabled Dash debugging, absence of rendered Secret manifests and the expected restricted Prometheus RBAC permissions.
- Suspension of the Kubernetes ETL CronJob, since Airflow manages ETL scheduling.

The custom checks enforce project-specific invariants in addition to manifest rendering.

The [Trivy workflow](../.github/workflows/trivy.yml) scans the repository for known dependency vulnerabilities, accidentally committed secrets and infrastructure misconfigurations. It also scans the installed packages in separately built application and Airflow images. HIGH and CRITICAL findings are collected in SARIF reports; the blocking policy rejects actionable CRITICAL findings, subject to narrowly scoped, verified exceptions. The security checks are repeated before publication on `main`.

One example of dependency remediation is the explicit upgrade of an affected OS package inherited from the Airflow base image in the [Airflow Dockerfile](../airflow/Dockerfile). Scanning reduces exposure to known vulnerabilities but does not establish that the system is secure.

No new release is deployed during pull-request validation.

### Stage 3 — Merge into main

After validation and security checks pass, the Kubernetes workflow builds and publishes two images to GitHub Container Registry (GHCR):

- `ghcr.io/skrutikov/german-job-market-analytics:sha-<commit>` — application runtime.
- `ghcr.io/skrutikov/german-job-market-analytics-airflow:sha-<commit>` — Airflow runtime, ETL DAGs and their dependencies.

Both images use the full SHA of the source commit as their release tag. The workflow updates the image tags in the development Kustomize overlay and commits the resulting configuration to `main`. Argo CD detects the Git change and automatically synchronizes the `dev` namespace.

The source commit used to build the images and the subsequent GitOps configuration commit are distinct revisions.

### Stage 4 — Production promotion

Production does not follow `main` directly. The [promotion workflow](../.github/workflows/promote-production.yml) is manually triggered with the tested development release SHA, verification evidence and explicit confirmation. It checks the selected release and uses the GitHub `production` environment for an approval gate when required reviewers are configured.

After approval, the workflow advances the separate `production` branch with the approved configuration and pins the corresponding image tags in the production overlay. The production Argo CD Application then synchronizes the `prod` namespace. The previously tested release images are promoted rather than rebuilt.

This separates release creation from the decision to deploy to production. An update to development does not automatically change the production release.

**Operational guides:** [Development-to-production promotion](../docs/dev-to-prod-promotion.md) · [Trivy security scans](security/README.md)

## 3. Kubernetes monitoring, performance and reliability

![Application and Kubernetes monitoring architecture](../docs/images/kubernetes-monitoring.png)

The monitoring architecture extends the application-level Prometheus, Grafana and Pushgateway setup from the Data Engineering phase with Kubernetes workload metrics, load testing and service-level objectives.

### Metrics collection and visualization

Prometheus scrapes its targets every 15 seconds:

| Source | Collection mechanism | Metrics |
| --- | --- | --- |
| FastAPI backend | Prometheus metrics endpoint | Job-search requests and failures, handler duration and active database connections |
| Airflow-orchestrated ETL | ETL pushes metrics to Pushgateway; Prometheus scrapes Pushgateway | ETL execution metrics and freshness |
| kube-state-metrics | Namespace-scoped exporter | Pod status and container restarts |
| kubelet / cAdvisor | HTTPS via the Kubernetes API server node proxy | Container CPU usage and memory working set |

Prometheus uses its service account and environment-specific RBAC permissions to access cAdvisor. The kube-state-metrics exporter is restricted to reading Pod state in its own application namespace.

Grafana queries Prometheus and presents the ETL, **Performance & Kubernetes**, and **SLOs & Alerts** dashboards. The performance dashboard correlates request throughput, search errors, latency percentiles and database connections with container resource consumption and restarts.

### Grafana — Performance & Kubernetes dashboard

![Grafana Performance & Kubernetes dashboard: search latency, database connections, container resource consumption and monitoring health](../docs/images/grafana-performance.png)

The [Performance & Kubernetes dashboard](kubernetes/base/config/performance-dashboard.json) brings application performance and infrastructure metrics together.

#### Search requests and errors

The **Job search requests** panel displays the rate of successful and failed search requests per second, making changes in traffic during load tests visible. The **Search error rate** panel shows the percentage of monitored searches that fail. These two panels are part of the full dashboard but are not included in the screenshot above.

#### Search latency and database connections

- **Job search latency (p50 / p95 / p99):** displays the median search latency and the 95th and 99th percentiles. Prometheus estimates these percentiles from histogram buckets over a rolling five-minute window, so they are approximations rather than exact measurements of individual requests. In the illustrated interval, the displayed latency estimates remain mostly below 250 ms.
- **Active database connections:** displays the number of active database connections observed by the application instrumentation.

#### Kubernetes resource consumption

- **Container CPU usage (cores):** displays CPU consumption per container, including temporary increases when workloads start or become active. A value of 1 represents the equivalent of one CPU core.
- **Container memory working set:** displays the working-set memory of each container, allowing resource-intensive workloads, including PostgreSQL and Elasticsearch, to be assessed individually. The screenshot illustrates how memory consumption differs between containers and changes over time.

#### Kubernetes health

- **Pod container restarts (current pods):** displays restart counts for containers in currently existing Pods, helping identify potentially unstable workloads. No restarts are visible in the illustrated interval. Counts may decrease when old Pods are replaced.
- **Monitoring targets up:** indicates whether Prometheus can successfully scrape FastAPI, kubelet/cAdvisor and kube-state-metrics. A value of 1 indicates a successful scrape; all three targets show this value during the displayed monitoring interval. This confirms metrics collection, not end-to-end application availability.

### Load testing with k6

[k6](performance/k6/job-search.js) runs on the operator workstation rather than on the application VM, so the load generator does not compete directly with the workloads for CPU and memory. It sends HTTP GET requests to `/api/jobs` through a private SSH tunnel. Nginx forwards those requests to FastAPI.

The smoke profile executes five requests with one virtual user. The ramp profile gradually increases concurrency through 1, 5, 10 and 20 virtual users before ramping down. Requests are read-only and responses are checked for HTTP success and the expected JSON structure.

Client-side throughput, errors and round-trip latency can be compared with the backend and container metrics in Grafana over the same time interval. These observations inform the initial reliability objectives.

### Service-level objectives and alerting

The service-level indicators are based on the instrumented FastAPI job-search handler. Both objectives use a rolling 24-hour window:

| Objective | Target |
| --- | --- |
| Search availability | At least 99% of monitored searches succeed |
| Search latency | At least 95% of timed handler calls complete within 250 ms |

Prometheus evaluates the [recording and alerting rules](kubernetes/base/config/alerts.yml) every minute. A critical SLO breach requires at least 100 searches during the preceding 24 hours and a sustained threshold violation for 10 minutes. Short-window warnings detect increased errors or degrading latency before the 24-hour objectives are breached. Separate alerts detect missing or unavailable monitoring targets; the ETL freshness alert is retained.

Firing alerts are forwarded to Alertmanager for grouping, deduplication and inspection. External notification receivers are not configured.

The objectives are provisional, not contractual SLAs. Handler-level availability excludes failures before the handler executes and failures elsewhere in the user-facing system. Handler latency excludes network, SSH forwarding and reverse-proxy overhead, whereas k6 measures the complete HTTP round trip. In the absence of requests, the search SLI does not represent confirmed availability.

### Grafana — SLOs & Alerts dashboard

![Grafana SLOs & Alerts dashboard: 24-hour objectives, recent failures and monitoring targets](../docs/images/grafana-slo.png)

The [SLOs & Alerts dashboard](kubernetes/base/config/slo-dashboard.json) visualizes the recorded service-level indicators (SLIs), their objectives and the health of the monitoring pipeline.

#### Overview

- **Search success (24h):** percentage of monitored search requests that succeed over the preceding 24 hours.
- **Searches ≤250 ms (24h):** percentage of timed search-handler calls that complete within the 250 ms latency target over the preceding 24 hours.
- **Search requests (24h):** total number of monitored search requests over the preceding 24 hours, providing context for the percentage-based indicators.
- **Firing alerts:** number of monitoring alerts currently in the firing state.

#### Service-level objectives

- **Availability SLI vs 99% objective:** compares the observed 24-hour search success ratio with the 99% availability objective.
- **Fast-search SLI vs 95% objective:** compares the observed 24-hour fraction of handler calls completing within 250 ms with the 95% latency objective. Unlike the percentile estimates in the performance dashboard, this indicator is calculated directly from the cumulative histogram bucket for 250 ms.

#### Failures and infrastructure

- **Recent search failures (15m):** displays the percentage of failed monitored searches over a rolling 15-minute window, making short-term deterioration visible.
- **Monitoring targets up:** displays scrape availability for the backend, cAdvisor and kube-state-metrics.

The screenshot captures a period with limited monitoring data: the request counter displays zero, the availability indicator has no displayed value, and no alerts are firing. Although the latency indicator displays 100%, this snapshot alone does not demonstrate that either SLO has been met under a representative workload. A sufficient volume of measured requests and a healthy monitoring pipeline are needed to interpret the indicators reliably.

**Operational guides:** [Performance testing and Kubernetes metrics](performance/README.md) · [SLOs and alerting](slo/README.md)

## 4. Disaster recovery

![Backup and recovery workflows](../docs/images/disaster-recovery.png)

Disaster recovery addresses the loss of the Ubuntu VM and its local Kubernetes storage. Infrastructure is recreated from Terraform and Ansible, while application data and deployment metadata are recovered from an encrypted off-VM backup.

### 4.1 Backup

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

### 4.2 Recovery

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

**Operational guide:** [Disaster recovery runbook](../docs/disaster-recovery.md)

## 5. Current limitations and potential improvements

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
