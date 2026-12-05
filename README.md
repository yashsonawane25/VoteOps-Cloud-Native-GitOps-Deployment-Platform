# VoteOps — Kubernetes (Kind), GitOps & Observability Lab for Example Voting App

> **Status:** `Deployment Lab` — Kubernetes manifests, Kind setup scripts/command logs (`kind-cluster/`), and deployment/monitoring screenshots are present; independent live execution, Argo CD sync manifests, and HPA/service-mesh claims are **not** verified from committed code (inspected commit `ab10a320b5`, `2026-02-24`).

VoteOps is a hands-on Kubernetes and observability deployment lab built on top of Docker's upstream [`dockersamples/example-voting-app`](https://github.com/dockersamples/example-voting-app). It documents deploying the 5-service voting stack on a local/EC2 Kind cluster alongside Argo CD and the `kube-prometheus-stack` (Prometheus + Grafana).

---

## Problem Statement

Running a polyglot microservices application (Python, .NET, Node.js, Redis, PostgreSQL) on Kubernetes requires coordinating service discovery, container health, declarative deployment manifests, GitOps synchronization, and cluster observability. This lab documents an end-to-end local Kind cluster workflow on Ubuntu EC2 with Argo CD and Helm-based Prometheus/Grafana monitoring.

---

## Implemented Features vs. Planned / Unverified

| Area | Present in Repository | Planned / Documented Only / Unverified |
| :--- | :--- | :--- |
| **Upstream Voting Microservices** | `vote/` (Python), `worker/` (.NET), `result/` (Node.js), `k8s-specifications/*.yaml`, `docker-compose.yml`, `docker-stack.yml`, `healthchecks/` | Upstream application and Kubernetes manifests from `dockersamples/example-voting-app` |
| **Kind Cluster Lab Setup** | `kind-cluster/config.yml`, `kind-cluster/install_kind.sh`, `kind-cluster/install_kubectl.sh`, `kind-cluster/dashboard-adminuser.yml`, `kind-cluster/commands.md` | Commands are documented for manual execution; `install_kubectl.sh` / `commands.md` reference older `kubectl v1.19.6` |
| **GitOps (Argo CD)** | Setup commands in `kind-cluster/commands.md` (installs Argo CD, patches `NodePort`, port-forwards `:8443`) | **No** Argo CD `Application` manifest YAML is committed in the repo; `commands.md` clones upstream `dockersamples/example-voting-app` |
| **Observability (Prometheus & Grafana)** | Helm install commands and PromQL queries in `kind-cluster/commands.md` + captured dashboard screenshots | **No** custom Helm `values.yaml` or Grafana JSON dashboards are committed |
| **CI Workflows** | `.github/workflows/call-docker-build-{vote,worker,result}.yaml` | Upstream reusable workflows calling `dockersamples/.github` and pushing to `dockersamples/*` registries |
| **Autoscaling / Service Mesh** | Mentioned as conceptual DevOps goals | **No** HPA, Ingress, NetworkPolicy, or service-mesh manifests exist in the repo; zero-downtime is not verified |

---

## Architecture

The following conceptual diagram reflects the upstream voting microservices and the lab tooling documented in `kind-cluster/commands.md`. Dashed lines indicate manual or external-repo workflow paths not backed by committed GitOps/observability manifests.

```mermaid
flowchart LR
  User["Voter / Viewer"] --> Vote["Vote Service (Python /vote)"]
  User --> Result["Result Service (Node.js /result)"]
  Vote --> Redis["Redis Queue"]
  Redis --> Worker["Worker (.NET /worker)"]
  Worker --> PG["PostgreSQL"]
  PG --> Result
  Git["Git Repository"] -.->|"Manual Argo CD setup"| Argo["Argo CD (kind-cluster/commands.md)"]
  Argo -.-> K8s["k8s-specifications/ Manifests"]
  Prom["Prometheus (kube-prometheus-stack)"] --> Graf["Grafana Dashboards"]
  K8s -.-> Prom
```

---

## Technology Stack

- **Microservices (Upstream):** Python/Flask (`vote/`), .NET (`worker/`), Node.js/Express + Socket.IO (`result/`), Redis, PostgreSQL
- **Cluster & Orchestration:** Kind (Kubernetes in Docker), `kubectl`, Kubernetes Dashboard, Docker / Docker Compose
- **GitOps & Monitoring (Lab Commands):** Argo CD, Helm v3, `kube-prometheus-stack` (Prometheus, Grafana, Alertmanager, Node Exporter), AWS EC2 (Ubuntu host)

---

## Repository Structure

```text
VoteOps-Cloud-Native-GitOps-Deployment-Platform/
├── .github/workflows/          # Upstream reusable Docker build workflows (dockersamples/*)
├── healthchecks/               # Upstream Postgres & Redis healthcheck scripts
├── k8s-specifications/         # Deployments & Services for vote, worker, result, redis, db
├── kind-cluster/
│   ├── commands.md             # Lab command runbook (Kind, Argo CD, Helm, Prometheus, PromQL)
│   ├── config.yml              # Kind multi-node cluster configuration
│   ├── dashboard-adminuser.yml # Kubernetes Dashboard ServiceAccount/RBAC
│   ├── install_kind.sh
│   └── install_kubectl.sh
├── result/                     # Upstream Node.js results app + result/tests/
├── seed-data/                  # Upstream load/vote generator scripts
├── vote/                       # Upstream Python voting app
├── worker/                     # Upstream .NET worker
├── LICENSE                     # Apache License 2.0 (upstream)
├── MAINTAINERS                 # Upstream maintainers file
└── *.png                       # Architecture & observability screenshots (see Screenshots)
```

---

## Installation & Configuration

Use a disposable local Kind cluster (or isolated lab VM). Do not expose Kind NodePorts or Kubernetes Dashboard tokens to the public internet.

### Option 1: Quick Local Run with Docker Compose (Upstream)

```bash
git clone https://github.com/yashsonawane25/VoteOps-Cloud-Native-GitOps-Deployment-Platform.git
cd VoteOps-Cloud-Native-GitOps-Deployment-Platform
docker compose up
```

### Option 2: Local Kind Cluster + Kubernetes Manifests

1. **Create the Kind cluster:**
   ```bash
   kind create cluster --config=kind-cluster/config.yml
   kubectl cluster-info --context kind-kind
   ```
2. **Deploy the voting app manifests:**
   ```bash
   kubectl apply -f k8s-specifications/
   kubectl get pods -A
   ```
3. **Access `vote` and `result` safely via localhost port-forwarding:**
   ```bash
   kubectl port-forward service/vote 5000:5000
   kubectl port-forward service/result 5001:5001
   ```
4. **Optional GitOps & Observability (see `kind-cluster/commands.md`):**
   - Install Argo CD in namespace `argocd`, point it to your repository's `k8s-specifications/` path, and port-forward `svc/argocd-server 8443:443`.
   - Install `prometheus-community/kube-prometheus-stack` via Helm in namespace `monitoring` and port-forward Prometheus (`9090`) and Grafana (`31000:80`).

---

## Testing & Validation

No automated CI run for this fork's lab deployment is verified here. Recommended validation steps:

- **Manifest Validation:**
  ```bash
  kubectl apply --dry-run=client -f k8s-specifications/
  ```
- **Pod & Endpoint Verification:**
  ```bash
  kubectl get deployments,pods,svc
  ```
- **Upstream Result App Tests:**
  Inspect `result/docker-compose.test.yml` and `result/tests/tests.sh` before running in an isolated Docker environment.

---

## Screenshots & Demos

The repository contains the following visual artifacts from the deployment lab (presence of screenshots does not verify reproducible independent execution):

| Category | Verified File(s) |
| :--- | :--- |
| **Architecture Diagrams** | `k8s-kind-voting-app.png`, `draw.png`, `architecture.excalidraw.png` |
| **Voting App & DB** | `pole.png`, `db.png` |
| **Grafana & Prometheus** | `grafana.png`, `gradana2.png` *(note filename spelling in repo)*, `prometheus.png`, `prometheus2.png` |

> **Visual Artifacts:**
>
> ![Kind Voting App Architecture](k8s-kind-voting-app.png)
> ![System Architecture Diagram](draw.png)
> ![Excalidraw Architecture Diagram](architecture.excalidraw.png)
>
> ![Vote App UI](pole.png)
> ![Database View](db.png)
>
> ![Grafana Dashboard](grafana.png)
> ![Grafana Panel 2](gradana2.png)
> ![Prometheus Dashboard](prometheus.png)
> ![Prometheus Queries](prometheus2.png)

---

## Security Considerations

- **Localhost Port Binding:** Always bind `kubectl port-forward` to `127.0.0.1` in local labs and keep Kind `NodePort` services (`30000`–`32001`) behind firewall/security-group allowlists in cloud sandboxes.
- **Least-Privilege Dashboard RBAC:** Review `kind-cluster/dashboard-adminuser.yml` before using in shared environments and scope permissions to least privilege.
- **Credential Rotation:** Rotate default Argo CD (`argocd-initial-admin-secret`) and Grafana Helm chart credentials upon initial cluster setup.
- **Tooling Currency:** Update `kind-cluster/install_kubectl.sh` to a currently supported Kubernetes `kubectl` release rather than older `v1.19.6`.

---

## Troubleshooting

- **Missing Image `grafana2.png`:** The actual file committed in the repository root is named `gradana2.png`.
- **Argo CD Syncs Upstream Repo:** Ensure any Argo CD `Application` you create points to your own fork (`yashsonawane25/VoteOps-Cloud-Native-GitOps-Deployment-Platform`) rather than `dockersamples/example-voting-app`.
- **Pods Pending on Kind:** Check `kubectl describe pod <pod-name>` and `docker ps` to confirm all Kind worker nodes are ready and image pulls succeeded.

---

## Known Limitations

- `.github/workflows/call-docker-build-*.yaml` are inherited upstream reusable workflows targeting `dockersamples/*` container registries and will not push custom images for this fork without updating targets and secrets.
- Argo CD `Application` CRDs, Helm values files, HorizontalPodAutoscalers, and service-mesh configs are not committed in the repository; setup relies on manual steps in `kind-cluster/commands.md`.

---

## Future Improvements

1. Commit declarative Argo CD `Application` manifests (`argocd/application.yaml`) pointing to `k8s-specifications/`.
2. Add Helm `values.yaml` for `kube-prometheus-stack` and commit exported Grafana dashboard JSONs.
3. Update `kind-cluster/install_kubectl.sh` to a modern Kubernetes version and remove `--address=0.0.0.0` from lab docs.
4. Update or disable the upstream `dockersamples` GitHub Actions workflows and add a `kubeconform` / `kubectl --dry-run` CI check.

---

## Original Contributions & Upstream Attribution / License

- **Upstream Application:** Forked/derived from [`dockersamples/example-voting-app`](https://github.com/dockersamples/example-voting-app) (see [`MAINTAINERS`](./MAINTAINERS) for original Docker maintainers).
- **Lab Bootstrap Lineage:** Early repository history includes commits from `LondheShubham153` (`kind-cluster/` base tooling).
- **Original Lab Contributions (Yash Sonawane):** Kind + EC2 deployment workflow documentation (`kind-cluster/commands.md`), Argo CD & `kube-prometheus-stack` integration runbook, and observability/architecture screenshots (`*.png`).
- **License:** [Apache License 2.0](./LICENSE) (preserved from upstream).