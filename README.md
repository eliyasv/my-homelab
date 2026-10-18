# My DevOps Homelab

An on-demand, single-node Kubernetes lab running on a repurposed laptop.

This repository is where I learn platform engineering by building the parts that
managed cloud services usually hide. Ansible provisions the host and bootstraps
the cluster. After bootstrap, Argo CD reconciles the declared Kubernetes state
from Git.

The lab favors **rebuildability over uptime**, **reconciliation over manual
changes**, and **understanding over abstraction**. It is expected to be stopped,
broken, repaired, and rebuilt.

> This is a learning environment, not a production-ready Kubernetes platform.

## Design goals

- Rebuild the host and cluster through repeatable automation.
- Keep Kubernetes infrastructure and workloads declared in Git.
- Make bare-metal networking, ingress, TLS, and load balancing visible.
- Keep routine startup and shutdown simple because the lab is not always on.
- Practice secure defaults, including private TLS and default-deny networking.
- Record failures and the reasoning behind architectural choices.

### Non-goals

- High availability or uninterrupted service
- Multi-node scheduling and failure tolerance
- Public internet exposure
- Production-scale observability, storage, or disaster recovery
- Hiding infrastructure complexity behind cloud-managed services

## Architecture

```mermaid
flowchart TD
    Operator[Operator] --> Scripts[Lifecycle scripts]
    Scripts --> Ansible[Ansible]
    Ansible --> Host[Ubuntu host]
    Ansible --> K3s[single-node k3s]
    Ansible --> Argo[Argo CD bootstrap]

    Git[GitHub repository] --> Argo
    Argo --> Infra[Infrastructure root]
    Argo --> Apps[Applications root]

    Infra --> MetalLB[MetalLB configuration]
    Infra --> Traefik[Traefik ingress]
    Infra --> CertManager[cert-manager and private CA]
    Infra --> Policies[Network policies]

    LAN[Home LAN] -->|ports 80 and 443| Traefik
    MetalLB -->|LAN address| Traefik
    CertManager -->|TLS certificates| Traefik
    Traefik --> Apps
```

There are two main ownership boundaries:

1. **Bootstrap state:** Ansible configures the Ubuntu host, installs k3s and
   MetalLB, installs Argo CD, and creates the root Argo CD applications.
2. **Reconciled state:** Argo CD continuously manages Kubernetes infrastructure
   and applications from the `k8s/` directory.

MetalLB crosses this boundary: Ansible installs its controller, while Argo CD
owns its address-pool and L2-advertisement configuration.

## Hardware and network

- Repurposed laptop
- AMD Ryzen 3 3050U
- 12 GB RAM
- Ubuntu Desktop, operated headlessly
- Wi-Fi connection with a dynamic host address
- MetalLB address pool: `192.168.1.240-192.168.1.241`

Ubuntu Desktop is a pragmatic choice rather than a minimal-server choice. On
this laptop it provided more reliable Wi-Fi and NetworkManager support.

The MetalLB addresses must be reserved or excluded from the router's DHCP pool.
They also make the current configuration specific to the `192.168.1.0/24` LAN.

## Technology stack

| Area | Technology | Responsibility |
| --- | --- | --- |
| Host | Ubuntu Desktop | Operating system and Wi-Fi management |
| Provisioning | Ansible | Host configuration and cluster bootstrap |
| Kubernetes | k3s | Lightweight, single-node cluster using containerd |
| GitOps | Argo CD | Continuous reconciliation from Git |
| Packaging | Kustomize and Helm | Local manifests and third-party applications |
| Ingress | Traefik | HTTP routing and TLS termination |
| Load balancing | MetalLB, L2 mode | LAN-reachable `LoadBalancer` addresses |
| Certificates | cert-manager | Private CA and workload certificates |
| Network security | Kubernetes NetworkPolicy | Default-deny policy for application workloads |
| Containers outside k3s | Docker | Standalone container experiments |
| Optional CI | Actions Runner Controller | Retained for later use; not currently deployed |

k3s is installed with its bundled Traefik and ServiceLB disabled. This keeps the
ingress and bare-metal load-balancer implementations explicit and independently
managed.

## Repository layout

```text
.
├── ansible/
│   ├── inventory/              # Local lab inventory
│   ├── roles/                  # Host, Docker, k3s, MetalLB, and Argo CD
│   ├── maintenance.yml         # Explicit operating-system maintenance
│   └── site.yml                # Main bootstrap playbook
├── docs/
│   ├── architecture-decisions.md
│   └── lessons-learned.md
├── k8s/
│   ├── apps/                   # Application root and workloads
│   └── infra/                  # Cluster services and security policy
└── scripts/                    # Bootstrap, start, status, and stop commands
```

The `infra` and `apps` roots allow platform services and application workloads
to evolve separately. ARC manifests are deliberately excluded from the
infrastructure Kustomization, so retaining them in Git does not deploy them.

## Lifecycle

Run commands from the repository root.

### Bootstrap or rebuild

```bash
./scripts/bootstrap-homelab
```

This runs the Ansible playbook that configures the host, installs k3s and the
initial cluster services, and creates the Argo CD root applications. It is not
required for an ordinary start.

### Start

```bash
./scripts/start-homelab
```

This starts k3s and waits for the node to become ready. Argo CD then reconciles
the cluster with Git.

### Inspect status

```bash
./scripts/status-homelab
```

This reports the k3s service, node readiness, unhealthy pods, Argo CD
applications, and `LoadBalancer` services.

### Stop

```bash
./scripts/stop-homelab
```

This stops k3s without deleting its workloads or cluster state.

### Perform host maintenance

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini maintenance.yml --ask-become-pass
```

Operating-system upgrades are intentionally separate from bootstrap and normal
startup, making maintenance an explicit action.

## Access and TLS

Traefik receives a LAN address from MetalLB and terminates TLS for ingress
traffic. Argo CD serves HTTP inside the cluster because TLS terminates at
Traefik; this avoids double termination and redirect loops.

cert-manager creates a private root CA inside the cluster. After the first
successful sync, export its public certificate:

```bash
kubectl get secret homelab-root-ca -n cert-manager \
  -o jsonpath='{.data.tls\.crt}' | base64 --decode > homelab-root-ca.crt
```

Import `homelab-root-ca.crt` into the client operating system or browser trust
store. The corresponding private key remains in the Kubernetes Secret and must
be included in any backup plan. Without restoring that Secret, a rebuild will
create a new CA that clients do not trust.

Current local hostnames include:

- `argocd.homelab.local` for Argo CD
- `nginx.local` for the demo workload

Local DNS or client host-file entries must point these names to Traefik's
MetalLB address.

## Security model

The `apps` namespace starts with default-deny ingress and egress policies.
Additional policies allow:

- DNS queries to kube-dns
- Ingress from Traefik

New applications must declare any further network access they require. This is
intentionally stricter than an unrestricted learning cluster, although it is
not a complete production security model.

Secrets are not committed to Git. Git-managed secret encryption has not yet
been implemented.

See [Security maintenance](docs/security-maintenance.md) for workload
restrictions, credential permissions, GitHub protections, and component updates.

## Architectural decisions

Important decisions and their consequences are recorded in
[Architecture decisions](docs/architecture-decisions.md). They include the
single-node design, bootstrap/GitOps boundary, private CA, MetalLB networking,
TLS termination, and the decision to keep ARC disabled for now.

## Current capabilities

- Repeatable host and single-node cluster bootstrap
- Automated GitOps reconciliation with pruning and self-healing
- LAN-reachable ingress through MetalLB and Traefik
- Locally trusted TLS certificates from a private CA
- Separate infrastructure and application reconciliation roots
- Default-deny networking for application workloads
- On-demand start, status, stop, and maintenance workflows

## Known limitations

- A single node is a single point of failure.
- cert-manager remains on an unsupported release pending a compatibility-checked
  upgrade. K3s installation is not yet pinned to a specific version.
- The MetalLB installation version is managed by Ansible while its configuration
  is managed by Argo CD.
- The private CA requires backup and restore procedures to preserve client trust.
- LAN addresses and hostnames are environment-specific.
- There is no persistent-storage strategy, monitoring stack, or automated backup.
- Docker adds host-level complexity separate from k3s and containerd.

## Roadmap

- Plan Kubernetes and cert-manager upgrades, and pin the K3s installer version.
- Encrypt Git-managed secrets with SOPS and age.
- Document and test backup and restore procedures, including the private CA.
- Add application-specific egress policies as workloads require them.
- Add lightweight monitoring and alerts suitable for an on-demand lab.
- Standardize local hostnames under `homelab.local`.
- Reintroduce ARC after the Kubernetes and GitOps foundations are stable.
- Continue breaking components deliberately and documenting recovery.

## Lessons learned

The lab's failures have been as useful as its working state. Networking,
privilege escalation, kubeconfig permissions, ingress controllers, bare-metal
load balancing, DNS, and TLS termination all produced practical lessons.

See [Lessons learned](docs/lessons-learned.md) for the symptoms, causes, fixes,
and principles collected while building the lab.
