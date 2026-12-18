# DevOps / SRE

Containers, Kubernetes, CI/CD, and observability — the operational backbone that makes an AI system
*actually run at scale*. If this is your background, **lean on it**: reliability, cost, and observability
are exactly the senior-AI-engineer differentiators. If it isn't, this is high-leverage to shore up.

> Senior framing: don't just list tools. Talk in **SLIs/SLOs/error budgets**, blast radius, rollout
> safety, and cost — the language of running things people depend on.

---

## Containers & Docker

- **Images & layers** — Dockerfiles, layer caching, **multi-stage builds** (small, secure runtime
  images), `.dockerignore`, pinning base images, non-root users, distroless/slim bases.
- **Runtime** — containers vs VMs, namespaces/cgroups (isolation + limits), volumes, networking, env/config.
- **Registry & supply chain** — tagging, image scanning, SBOMs, signing. Don't ship `:latest` to prod.
- **Know by heart:** `docker build/run/exec/logs/ps`, resource limits, and how to debug a container that
  won't start (entrypoint, missing env, port, permissions).

## Kubernetes (the one to go deep on)

```mermaid
flowchart LR
    U["Users"] --> IG["Ingress"] --> SVC["Service"] --> P1["Pod"] & P2["Pod"]
    D["Deployment"] --> RS["ReplicaSet"] --> P1 & P2
    HPA["HPA"] -. scales .-> D
    CM["ConfigMap / Secret"] -. mounts .-> P1 & P2
```

- **Core objects** — Pod, ReplicaSet, **Deployment**, Service (ClusterIP/NodePort/LoadBalancer), Ingress,
  ConfigMap, Secret, Namespace, Job/CronJob, StatefulSet, DaemonSet.
- **Scheduling & resources** — requests vs limits, QoS classes, node selectors/affinity, taints &
  tolerations, PodDisruptionBudgets. **OOMKills and CPU throttling come from here** — know them cold.
- **Scaling** — **HPA** (CPU/mem/custom metrics), VPA, Cluster Autoscaler; KEDA for event-driven.
- **Rollouts** — rolling updates, readiness/liveness/startup probes, `maxSurge`/`maxUnavailable`,
  rollback; blue-green & canary (Argo Rollouts / service mesh).
- **Config & secrets** — ConfigMaps/Secrets, external secret managers, why secrets ≠ config.
- **Networking & storage** — Services/Ingress, DNS, NetworkPolicies; PVs/PVCs/StorageClasses.
- **GitOps** — Helm/Kustomize for packaging; Argo CD/Flux for declarative, auditable deploys.

**Debug drills (do these until reflexive):** a **CrashLoopBackOff**, an **ImagePullBackOff**, a Pod
stuck `Pending` (unschedulable), an **OOMKilled** container, and a Service with no endpoints. Walk the
chain: `kubectl get/describe pod` → events → `kubectl logs` (+ `--previous`) → `kubectl exec` →
probes/resources → Service/Endpoints/NetworkPolicy. See
[troubleshooting/README.md](../troubleshooting/README.md) for the full method.

## k9s (fast cluster triage)

A terminal UI over `kubectl` — the fastest way to navigate and triage a live cluster. Know: switching
**contexts/namespaces**, viewing pods/logs/events, `describe`, exec into a pod, port-forward, and
watching rollouts. (Auth tip from the field: a k9s "unable to dial" is usually an **expired cluster
auth/exec-credential** or an unset current-context — re-auth and set the context, it's rarely the TUI.)

## CI/CD

- Pipeline stages: lint → test → build → scan → deploy; artifacts & environment promotion.
- **Deploy strategies:** rolling, blue-green, canary, feature flags; automated rollback on SLO breach.
- Progressive delivery, infra as code (Terraform), and keeping pipelines fast & reproducible.
- For **AI systems**, CI should also run **evals** (see
  [ai-engineering/llm-and-agents.md §5](../ai-engineering/llm-and-agents.md#5-evaluation-the-real-skill))
  and fail on quality regressions — not just unit tests.

## Observability & SRE practice

- **Three pillars:** metrics (Prometheus/Grafana), logs (structured, centralized), traces (OpenTelemetry/
  Jaeger). Add **exemplars** linking metrics → traces.
- **SLIs/SLOs/error budgets** — define what "healthy" means numerically; error budgets govern how fast
  you ship vs stabilize. This is the heart of SRE and a strong senior signal.
- **The four golden signals:** latency, traffic, errors, saturation. Alert on symptoms (SLO burn), not
  every cause; page only on user-impacting, actionable conditions.
- **Reliability patterns:** timeouts, retries + backoff/jitter, circuit breakers, bulkheads, graceful
  degradation, load shedding, capacity planning, and **toil reduction** via automation.
- **Resilience:** redundancy, multi-AZ/region, backups + tested restores, DR (RTO/RPO), chaos testing.

## How to practice
- Containerize a service, run it on local k8s (**kind/minikube**), add probes, an HPA, and a Grafana
  dashboard; then deliberately break it (bad image, low memory limit, failing probe) and fix it.
- Write an SLO for one endpoint and the alerts that defend it.

## Resources (start here)
- **Docs:** [Kubernetes — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
  · [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
  · [Docker build best practices](https://docs.docker.com/build/building/best-practices/)
  · [k9s docs](https://k9scli.io/) ([commands](https://k9scli.io/topics/commands/)).
- **Books (free):** [Google SRE Book](https://sre.google/sre-book/table-of-contents/) +
  [SRE Workbook](https://sre.google/workbook/table-of-contents/) ·
  [Observability Engineering](https://www.honeycomb.io/observability-engineering-oreilly-book).
- **Hands-on:** [Killercoda](https://killercoda.com/) · [iximiuz Labs](https://labs.iximiuz.com/) ·
  [kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way).
- **Teacher:** [TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana) —
  [4-hr Kubernetes course](https://www.youtube.com/watch?v=X48VuDVv0do).

The full, link-checked list (indexes, certs, more teachers) is in
[resources/README.md](../resources/README.md) and [youtube-and-teachers.md](../resources/youtube-and-teachers.md);
real-world ops write-ups in [company engineering blogs](../resources/company-engineering-blogs.md).
