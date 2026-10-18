# Security maintenance

## Repository protections

Argo CD automatically reconciles `main`, including cluster infrastructure.
Treat repository write access and permission to merge as administrative access.
Require two-factor authentication or a passkey for GitHub access, remove unused
collaborators and tokens, and protect `main` against force pushes and deletion.
Require pull requests and independent review where another trusted reviewer is
available. These GitHub account and repository settings cannot be enforced by
the Kubernetes manifests.

Review GitHub secret-scanning alerts and enable repository push protection.
Never commit kubeconfigs, tokens, private keys, or exported Kubernetes Secrets.
The `.gitignore` exclusions only prevent accidental additions; they do not scan
content, remove tracked files, or remove secrets from Git history. Revoke and
rotate any credential that has been published, even if its file is later deleted.

## Kubeconfig permissions

The K3s role creates the lab user's `.kube` directory with mode `0700` and its
admin kubeconfig with mode `0600`. On an existing lab host, fix permissions
without rerunning bootstrap:

```bash
sudo chmod 700 /home/devops/.kube
sudo chmod 600 /home/devops/.kube/config
```

Use the configured `lab_user` path if it differs from `devops`. A readable K3s
admin kubeconfig grants unrestricted access to the cluster.

## Workload restrictions

The `apps` namespace enforces the Kubernetes Restricted Pod Security Standard
as implemented by the running API server. New workloads must satisfy that
standard. The demo NGINX runs as UID/GID 101, drops all Linux capabilities,
disables privilege escalation and service-account-token mounting, and uses the
runtime's default seccomp profile. Its root filesystem is read-only; an
`emptyDir` at `/tmp` provides the writable PID and temporary-file paths required
by the upstream unprivileged image. The Service continues to expose port 80 and
targets the container's named port at 8080.

Keep the image digest pinned when updating NGINX. Look up a current image from
the upstream registry, check its non-root UID/GID and required writable paths,
and test startup and HTTP responses with these restrictions before changing the
manifest. A pinned digest still needs regular security updates.

## Component updates still required

cert-manager is currently pinned to `v1.14.5`, an unsupported release. Do not
promote a single GitOps change that jumps directly to the newest release on an
existing cluster without checking the intervening upgrade instructions:

1. Read the server version with `kubectl get nodes -o wide`, and inspect the
   installed controller versions and Argo CD application health.
2. Back up certificate resources and relevant Secrets, especially the private
   root CA key, to an encrypted location outside this repository. Restrict file
   permissions before writing exports and verify the recovery procedure.
3. Choose a supported cert-manager release compatible with the Kubernetes
   version. Plan any required Kubernetes upgrades first.
4. Follow each applicable minor-version upgrade guide, including CRD and Helm
   value changes. Change `k8s/infra/cert-manager/cert-manager.yaml` in reviewed
   steps; inspect Argo CD's diff before allowing each sync.
5. After each step, verify controller and webhook readiness, issuer and
   certificate readiness, and Argo CD's HTTPS endpoint before continuing.

The K3s installer also still needs an explicit version pin after the running
server version and upgrade path are known. The existing `creates` guard means
bootstrap does not upgrade an installed K3s binary. Host package maintenance
does not replace a K3s upgrade plan.

The Argo CD bootstrap manifest is pinned with `argocd_install_revision` in
`ansible/group_vars/all.yml`. Before changing that commit, check the release's
security notes and Kubernetes compatibility. Rerunning bootstrap can update
Argo CD, so do not use it solely to fix file permissions.

## Runner and network boundaries

ARC remains excluded from the infrastructure Kustomization. Use GitHub-hosted
runners for public pull requests. Before enabling self-hosted runners, isolate
untrusted jobs from the host, Docker socket, cluster credentials, and home LAN;
ephemeral pods alone do not establish that isolation.

On the router, verify there are no unwanted port-forwarding or UPnP mappings
for SSH, the Kubernetes API, or Argo CD. Check IPv6 firewall rules as well.
The repository cannot verify or enforce router configuration. Keep Argo CD
behind the intended LAN or VPN boundary. Its HTTP backend is intentional
because TLS terminates at Traefik.

## References

- [K3s cluster access](https://docs.k3s.io/cluster-access)
- [Kubernetes Restricted Pod Security Standard](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [NGINX unprivileged image](https://github.com/nginx/docker-nginx-unprivileged)
- [cert-manager supported releases](https://cert-manager.io/docs/releases/)
- [cert-manager upgrade instructions](https://cert-manager.io/docs/installation/upgrade/)
- [GitHub self-hosted runner security](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners)
