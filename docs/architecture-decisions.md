# Architecture Decisions

This document records the important design choices in the homelab and the
tradeoffs they introduce. It describes the current direction rather than
claiming the lab is production-ready.

## 1. Run an on-demand, single-node cluster

### Context

The lab runs on one repurposed laptop and is used for focused learning sessions.
Continuous availability is not required.

### Decision

Use a single k3s server and start or stop it as needed.

### Consequences

- Resource use and operational overhead stay low.
- The complete Kubernetes control plane remains visible and available to study.
- There is no high availability, node-failure tolerance, or realistic
  multi-node scheduling behavior.

## 2. Use Ubuntu Desktop as a headless host

### Context

Ubuntu Server did not provide reliable Wi-Fi behavior on the available laptop,
and configuring networking became a distraction from the platform work.

### Decision

Use Ubuntu Desktop for its working NetworkManager and Wi-Fi support, but operate
it headlessly like a server.

### Consequences

- Networking is reliable on the available hardware.
- The operating-system footprint is larger than a minimal server installation.
- A practical hardware constraint takes precedence over distribution purity.

## 3. Use Ansible for provisioning and Argo CD for reconciliation

### Context

The host and GitOps controller must exist before the cluster can reconcile
itself from Git.

### Decision

Use Ansible for host configuration, k3s installation, MetalLB installation,
Argo CD installation, and creation of the root applications. Use Argo CD for
ongoing Kubernetes infrastructure and application state.

### Consequences

- The bootstrap path is repeatable and the steady state is declarative.
- An unavoidable bootstrap boundary exists before GitOps can take control.
- Component ownership must remain clear to prevent Ansible and Argo CD from
  managing the same resource differently.
- The phrase "immutable host" is avoided because Ansible configures a mutable
  Ubuntu installation.

## 4. Split infrastructure and applications

### Context

Cluster services and user workloads have different responsibilities and rates
of change.

### Decision

Use separate Argo CD root applications for `k8s/infra` and `k8s/apps`.

### Consequences

- Platform and workload changes are easier to reason about independently.
- Argo CD can prune and self-heal both groups from Git.
- Cross-root dependencies require explicit ordering or readiness handling.

## 5. Disable the k3s ingress and service load balancer defaults

### Context

k3s includes Traefik and ServiceLB by default, but automatically accepting those
defaults would hide installation and networking decisions that the lab exists
to explore.

### Decision

Install k3s with bundled Traefik and ServiceLB disabled. Deploy Traefik through
Argo CD and use MetalLB for `LoadBalancer` services.

### Consequences

- Ingress and load-balancer behavior is explicit and independently configurable.
- The lab exposes bare-metal networking concepts normally handled by a cloud
  provider.
- More components must be installed, upgraded, and debugged manually.

## 6. Use MetalLB in L2 mode

### Context

The home network has no cloud load-balancer integration or BGP routing setup.

### Decision

Use MetalLB L2 advertisements with a small address pool on the home LAN.

### Consequences

- `LoadBalancer` services receive addresses reachable by other LAN clients.
- The configured addresses must not overlap with DHCP allocations.
- The manifests are tied to the current subnet.
- Reachability depends on L2 advertisement working across the Wi-Fi network.

## 7. Terminate ingress TLS at Traefik

### Context

Allowing both Traefik and Argo CD to enforce HTTPS caused redirect loops, while
forwarding HTTPS to an HTTP backend caused gateway errors.

### Decision

Terminate client TLS at Traefik. Run the Argo CD server in insecure mode inside
the cluster and explicitly use HTTP from Traefik to the Argo CD service.

### Consequences

- There is one clear owner for external TLS and redirects.
- Traffic between Traefik and Argo CD is unencrypted within the cluster.
- This choice is appropriate for the current trusted single-node environment
  but should be reassessed if the network boundary changes.

## 8. Operate a private homelab CA

### Context

The services are local and are not suitable for public ACME validation, but TLS
behavior and certificate automation are still important learning goals.

### Decision

Use cert-manager to create a self-signed root CA and a CA-backed ClusterIssuer
for local service certificates.

### Consequences

- Certificates can be issued and renewed declaratively.
- Every client must explicitly trust the root certificate.
- The CA private key exists in a Kubernetes Secret and becomes important state.
- Restoring the CA Secret is necessary to retain trust across a rebuild.

## 9. Default-deny application networking

### Context

An unrestricted namespace does not exercise network-policy design or make
application dependencies visible.

### Decision

Apply default-deny ingress and egress policies to the `apps` namespace, then
allow DNS and ingress from Traefik.

### Consequences

- Workloads begin from a least-privilege network posture.
- New application dependencies require explicit egress policies.
- Policy mistakes can look like DNS or application failures, so diagnostics are
  an important part of the workflow.

## 10. Separate maintenance from startup

### Context

Starting an on-demand lab should be fast and predictable. Automatically changing
host packages during every startup would make failures harder to reproduce.

### Decision

Keep operating-system upgrades in a dedicated Ansible maintenance playbook.

### Consequences

- Startup does not unexpectedly mutate the host.
- Maintenance is intentional and easier to troubleshoot.
- Updates must be run deliberately and can otherwise be neglected.

## 11. Retain ARC manifests without deploying ARC

### Context

Actions Runner Controller was explored before the core Kubernetes and GitOps
foundation was considered stable.

### Decision

Keep the ARC manifests for future work, but exclude the ARC directory from the
infrastructure Kustomization.

### Consequences

- Earlier work and configuration intent remain available.
- ARC does not consume resources or introduce credentials and controller
  complexity today.
- The manifests may need version and API review before being enabled again.
