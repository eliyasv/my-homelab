# Lessons Learned

This lab was built to expose failure modes, not just to produce a working demo.
The entries below record the symptom, cause, fix, and reusable lesson from the
most useful failures.

## Host and automation

### Ubuntu Server was not the practical choice

**Symptom:** Wi-Fi was unreliable and the expected network-management tools were
not available by default.

**Resolution:** Use Ubuntu Desktop for its working NetworkManager support and run
it headlessly.

**Lesson:** The best server operating system is the one that reliably supports
the actual hardware. Minimalism is secondary to a stable foundation.

### SSH hardening temporarily removed access

**Symptom:** Disabling password authentication and root login caused a lockout.

**Cause:** Key-based access had not been verified from every required client.

**Resolution:** Recover locally and complete key configuration before restoring
the hardening changes.

**Lesson:** Keep an active recovery path while changing remote access. Verify a
second session before closing the first one.

### Ansible appeared to hang while gathering facts

**Symptom:** A playbook remained on `Gathering Facts` for several minutes.

**Cause:** Privilege escalation required a sudo password but the invocation and
inventory did not handle it correctly.

**Resolution:** Correct the `become` configuration and request the password
explicitly when running the playbook.

**Lesson:** An apparent automation hang may be an unseen interactive prompt.

### Sudoers errors threatened administrative access

**Symptom:** An incorrect sudoers change nearly removed working sudo access.

**Cause:** Include paths and sudoers behavior were misunderstood.

**Resolution:** Recover locally and validate changes carefully.

**Lesson:** Use syntax validation and preserve an authenticated recovery session
when changing access-control configuration.

## Kubernetes foundations

### Docker networking and Kubernetes networking are different layers

**Symptom:** Assumptions learned from Docker networks did not explain Kubernetes
service and pod reachability.

**Lesson:** Kubernetes networking involves pod addressing, Services, a CNI,
ingress, and network policy. Similar container concepts do not imply identical
traffic paths.

### kubeconfig permissions and selection matter

**Symptom:** `kubectl` attempted to read `/etc/rancher/k3s/k3s.yaml` and failed
with permission errors even though another kubeconfig existed.

**Resolution:** Copy the k3s kubeconfig into the user's `.kube/config` and ensure
the user owns it.

**Lesson:** Always verify which kubeconfig `kubectl` resolves, not only whether a
kubeconfig file exists somewhere on the host.

### An Ingress resource is only a routing declaration

**Symptom:** Creating an Ingress resource did not make an application reachable.

**Cause:** No ingress controller was present to implement the resource.

**Resolution:** Install Traefik and target its ingress class explicitly.

**Lesson:** Kubernetes APIs often describe desired behavior that requires a
controller to make it real.

### NodePort is not the same as exposing ports 80 and 443

**Symptom:** The ingress service was expected to answer directly on port 80, but
was exposed on a high NodePort.

**Resolution:** Use a `LoadBalancer` service backed by MetalLB.

**Lesson:** Service type determines how traffic enters the cluster. A NodePort
and a LAN load-balancer address solve different access problems.

### Removed controllers can leave cluster-scoped resources behind

**Symptom:** New Ingress objects failed after nginx-ingress was removed.

**Cause:** Its admission webhook configurations remained and referenced a
controller that no longer existed.

**Resolution:** Remove the orphaned webhook configurations.

**Lesson:** Uninstalling a controller requires checking its cluster-scoped
resources, especially admission webhooks and CRDs.

## Bare-metal networking and ingress

### Local DNS errors can resemble ingress failures

**Symptom:** A hostname did not reach the ingress controller and produced no
obvious Kubernetes error.

**Cause:** The hostname resolved to `127.0.1.1` rather than the node or
load-balancer address.

**Resolution:** Point local DNS or the client host file at the MetalLB address.

**Lesson:** Trace failures from name resolution through every network hop before
changing application configuration.

### Bare-metal `LoadBalancer` services need an implementation

**Symptom:** A service remained at `EXTERNAL-IP: <pending>`.

**Cause:** Unlike a managed cloud, the cluster had no controller capable of
allocating and advertising an external address.

**Resolution:** Install MetalLB and define an L2 address pool.

**Lesson:** `type: LoadBalancer` is a request to an integration, not a built-in
load balancer.

### MetalLB must have a consumer

**Symptom:** MetalLB was running and configured, but no useful endpoint was
reachable.

**Cause:** No service of type `LoadBalancer` requested an address.

**Resolution:** Configure the Traefik service as `LoadBalancer`.

**Lesson:** A healthy controller does not imply the complete traffic path has
been assembled.

### Wi-Fi changes the L2 assumptions

**Risk:** The MetalLB pool could conflict with DHCP, and some wireless networks
may restrict the ARP behavior used by L2 advertisement.

**Resolution:** Choose a small address range outside DHCP and verify reachability
from another LAN client.

**Lesson:** Bare-metal networking configuration must reflect the behavior of the
physical network, not only Kubernetes manifests.

### Traefik ignored an unclassified Ingress

**Symptom:** Requests reached Traefik but returned its default 404 response.

**Cause:** The Ingress was not selected by the expected ingress class.

**Resolution:** Set `spec.ingressClassName: traefik` explicitly.

**Lesson:** A controller 404 often means the network path works but no matching
route was accepted.

### Helm values must match the chart schema

**Symptom:** Port changes appeared to be ignored and Traefik continued to use
unexpected internal ports.

**Cause:** Values were guessed rather than matched to the installed chart's
schema and port model.

**Resolution:** Read the chart values and distinguish container ports from
service `exposedPort` values.

**Lesson:** Helm values are a chart-specific API. Validate them against the exact
chart version.

## TLS and reverse proxies

### Two TLS owners caused a redirect loop

**Symptom:** Opening Argo CD produced `ERR_TOO_MANY_REDIRECTS`.

**Cause:** Traefik terminated TLS while Argo CD also attempted to enforce HTTPS.

**Resolution:** Configure Argo CD with `server.insecure: "true"` and make Traefik
the external TLS owner.

**Lesson:** Decide where TLS terminates and make every proxy hop agree with that
decision.

### The wrong upstream protocol caused a 502

**Symptom:** After resolving the redirects, Traefik returned `502 Bad Gateway`.

**Cause:** Traefik attempted HTTPS when the Argo CD backend was serving HTTP.

**Resolution:** Explicitly configure the backend scheme as HTTP.

**Lesson:** A working route can still fail when the proxy and backend disagree
about their protocol.

## Principles carried forward

- Verify the full path: DNS, address advertisement, service, ingress rule, and
  backend protocol.
- Treat controller installation and custom resources as an ordered dependency.
- Pin versions when reproducibility matters.
- Keep a recovery path while hardening remote access.
- Give each resource one clear owner.
- Prefer declarative reconciliation after the initial bootstrap boundary.
- Record why a fix works, not only the command that made the symptom disappear.
