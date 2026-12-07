# K8s Nexus | On-Premises · Azure AKS · Azure Arc

Hybrid Kubernetes platform connecting a self-managed [on-premises Kubernetes cluster](https://github.com/mohamedkaba4/Kubernetes-DockingStation) with [Azure Kubernetes Service (AKS)](https://github.com/mohamedkaba4/AKS-Platform).

The platform demonstrates centralized governance, GitOps, workload portability, security, observability, and automated cross-cluster high availability across cloud and on-premises environments.

## Live Endpoints

- [mavencrest.shop](https://mavencrest.shop/) — Global HA endpoint with automatic failover and failback
- [k8.mavencrest.shop](https://k8.mavencrest.shop/) — On-premises Kubernetes standby
- [aks.arc.mavencrest.site](https://aks.arc.mavencrest.site/) — Azure AKS primary

*These environments are primarily available during active development and testing.*

## Architecture

The clusters operate as independent Kubernetes environments under a unified hybrid management model.

```mermaid
flowchart TD
    U[Users] --> LB[Cloudflare Global Load Balancer]
    LB -->|Primary| AKS[Azure AKS]
    LB -->|Automatic Failover| CF[Cloudflare Tunnel]
    CF --> OP[On-Premises Kubernetes]
    AKS --> DB[(Supabase PostgreSQL)]
    OP --> DB
    ARC[Azure Arc] -. Governance .-> OP
    GIT[Shared GitOps Repository] -. Argo CD .-> AKS
    GIT -. Argo CD .-> OP
```

## Platform Goals

- Integrate self-managed Kubernetes and AKS
- Extend Azure governance through Azure Arc
- Maintain declarative configuration through GitOps
- Deploy consistent workloads across independent clusters
- Implement automated active-passive high availability
- Centralize observability and security controls
- Maintain environment-specific configuration

## Multi-Cluster Workload Model

AKS and on-premises Kubernetes remain independent clusters capable of hosting the same logical workloads.

Both environments deploy the Mavencrest application using shared container images, a common Helm chart, cluster-specific configuration, and a shared PostgreSQL database.

## Azure Arc

Azure Arc extends Azure management capabilities to the on-premises Kubernetes cluster, including:

- Centralized governance and cluster inventory
- Azure Policy and security integration
- GitOps and monitoring integration capabilities
- Consistent hybrid infrastructure management

## GitOps

Git acts as the source of truth for Kubernetes configuration.

Independent Argo CD installations reconcile workloads from a shared Helm chart using environment-specific values.

```mermaid
flowchart TD
    GIT[Shared GitOps Repository] --> HELM[Shared Helm Chart]
    HELM --> VA[values-aks.yaml]
    HELM --> VO[values-onprem.yaml]
    VA --> AA[AKS Argo CD]
    VO --> OA[On-Prem Argo CD]
    AA --> AKS[Azure AKS]
    OA --> OP[On-Prem Kubernetes]
```

Container images are published to GHCR using multi-architecture builds supporting AMD64 and ARM64, with commit-based image tags.

Both clusters maintain independent deployment configurations while consuming the same application artifacts.

## High Availability & Failover

The platform implements an active-passive architecture using Cloudflare Global Load Balancing.

| Component | Configuration |
|---|---|
| Global endpoint | mavencrest.shop |
| Primary | Azure AKS |
| Standby | On-Premises Kubernetes |
| Traffic steering | Ordered failover |
| Adaptive routing | Enabled |
| Health monitoring | HTTPS health probes |
| Private origin connectivity | Cloudflare Tunnel |
| Database | Shared Supabase PostgreSQL |
| Cluster identification | X-Served-By response header (partial validation) |

Cloudflare periodically monitors both application endpoints, automatically redirects traffic when the primary becomes unhealthy, and restores traffic to AKS upon recovery.

```mermaid
flowchart TD
    U[Users] --> LB[mavencrest.shop]
    LB --> HC{AKS Healthy?}
    HC -->|Yes| AKS[Azure AKS - Primary]
    HC -->|No| OP[On-Premises - Standby]
    AKS --> DB[(Shared PostgreSQL)]
    OP --> DB
```

### Failover Validation

A controlled AKS application outage was simulated by scaling the storefront deployment to zero replicas while continuously monitoring the global endpoint.

| Test | Result |
|---|---|
| AKS application outage simulation | Passed |
| Automatic on-premises failover | Passed |
| Observed recovery time | 28 seconds |
| Automatic failback to AKS | Passed |
| Manual traffic intervention | None |

The application recovered automatically through the global endpoint while the AKS storefront remained unavailable.

Automatic failback was subsequently confirmed using the `X-Served-By: aks` HTTP response header.

This implementation demonstrates application-level high availability across cloud and on-premises infrastructure. Database-level disaster recovery remains outside the validated scope.

## Observability

The platform uses Prometheus and Grafana for infrastructure and workload monitoring.

Ongoing observability enhancements include:

- Synthetic endpoint monitoring with Prometheus Blackbox Exporter
- Active-cluster identification and failover detection
- Availability and latency dashboards
- Automated incident alerting
- Service Level Indicators (SLIs) and Service Level Objectives (SLOs)
- AIOps-assisted incident investigation

## Security

The platform incorporates layered security controls, with ongoing enhancements across:

- Kubernetes NetworkPolicy
- Cilium microsegmentation
- Least-privilege access and Azure RBAC
- Azure Policy and workload identity
- Centralized secrets management
- Encrypted Cloudflare Tunnel connectivity
- Controlled service-to-service communication
- Default-deny network policies where appropriate

Microsegmentation limits lateral movement and reduces the potential blast radius of compromised workloads.

## Platform Stack

| Area | Technologies |
|---|---|
| Kubernetes | AKS, kubeadm |
| Hybrid Management | Azure Arc |
| Infrastructure | Terraform |
| GitOps | Argo CD, Helm |
| Container Runtime | containerd |
| Container Registry | GHCR, ACR |
| Networking | Azure CNI, Cilium, Flannel, Tailscale |
| Ingress | Traefik |
| Security | NetworkPolicy, Azure Policy, Azure RBAC |
| Observability | Prometheus, Grafana |
| CI/CD | GitHub Actions, Azure DevOps |
| Global Traffic | Cloudflare Load Balancing, Cloudflare Tunnel |
| Database | Supabase PostgreSQL |
| Resiliency | HPA, PDB, Rolling Updates, Automated Failover |

## Related Platforms

### [Mavencrest On-Prem Kubernetes](https://github.com/mohamedkaba4/Kubernetes-DockingStation)

Self-managed Kubernetes infrastructure focused on kubeadm, containerd, networking, persistent storage, GitOps, observability, Cloudflare Tunnel connectivity, and infrastructure troubleshooting.

### [AKS Mavencrest Platform](https://github.com/mohamedkaba4/AKS-Platform)

Azure-hosted Kubernetes infrastructure focused on enterprise networking, governance, workload identity, autoscaling, GitOps, observability, and microsegmentation.

## Project Objective

K8s Nexus demonstrates the progression from operating independent Kubernetes environments to engineering a resilient hybrid multi-cluster platform spanning on-premises infrastructure and Azure.

The architecture demonstrates how shared workloads can be consistently deployed, secured, governed, monitored, and automatically recovered across cloud and on-premises infrastructure.

The project combines Cloud Infrastructure Engineering, Platform Engineering, and Site Reliability Engineering principles within a production-inspired hybrid architecture.
