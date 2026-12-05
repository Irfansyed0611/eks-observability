# Observability Platform on Amazon EKS: Project Plan

## 1. Purpose

This project builds a production-style Kubernetes platform on Amazon EKS and runs a complete observability and reliability stack on it. The workload is Google's Online Boutique (`microservices-demo`), a set of eleven services written in Go, Node.js, Python, Java and C# that talk to each other over gRPC.

The project has two goals of equal weight:

1. **Operate a Kubernetes cluster with confidence.** Workloads, scheduling, storage, identity, networking, autoscaling, GitOps and cluster lifecycle.
2. **Run observability and SRE practices the way production teams do.** Metrics, traces and logs; service level objectives (SLOs); burn-rate alerting; long-term storage; and drill-down from an alert to the root cause.

Rationale for each design choice is recorded in [decisions.md](decisions.md). What to study before and during each phase is in [learning-path.md](learning-path.md).

## 2. Constraints

| Constraint | Effect on the design |
|---|---|
| The project runs on AWS credits | The cluster is created at the start of a working session and destroyed at the end. Nothing with an hourly charge survives a session. |
| Data must survive teardown | Metrics, traces and logs are stored in S3 buckets that live outside the cluster's lifecycle. |
| The platform may move to another AWS account | Nothing is tied to an account ID. Stored data can be copied to the new account and remains queryable. |
| It should be built and judged as a production system, not a toy | HTTPS on real hostnames, HA where it matters, GitOps, least-privilege identity, documented runbooks. Cost-saving shortcuts are allowed only where they are written down as trade-offs. |

## 3. Architecture

### 3.1 Overview

```
                                   Internet
                                       |
                 Application Load Balancer  (*.lab.syed-irfan.com, ACM certificate)
                 shop.            |          grafana.          |          argocd.
                   |              |             |              |             |
                   v                            v                            v
       +------------------------+         +-----------+                +-----------+
       | Online Boutique        |         |  Grafana  |                |  Argo CD  |
       | frontend + 10 services |         +-----------+                +-----------+
       +------------------------+               | queries
                   | OTLP (traces)              |
                   v                            |
       +------------------------+               |
       | OTel agent (DaemonSet) |  <- container log files (filelog)
       | k8sattributes          |               |
       +------------------------+               |
                   | OTLP                       |
                   v                            |
       +------------------------------+         |
       | OTel gateway (Deployment)    |         |
       | spanmetrics -> tail sampling |         |
       +------------------------------+         |
          |              |            |         |
   /metrics endpoint   traces       logs        |
   (scraped)             |            |         |
          v              v            v         |
   +--------------+  +-------+   +-------+      |
   | Prometheus x2|  | Tempo |   | Loki  | <----+
   | + Thanos     |  +-------+   +-------+      |
   |   sidecar    |      |           |          |
   +--------------+      |           |          |
          | 2h blocks    |           |          |
          v              v           v          |
   +-----------------------------------------+  |
   |  S3 buckets (persistent, outside the    |  |
   |  cluster lifecycle): thanos/tempo/loki  |  |
   +-----------------------------------------+  |
          ^                                     |
   +-----------------------+                    |
   | Thanos Store Gateway  |                    |
   | Thanos Compactor      |                    |
   +-----------------------+                    |
          |                                     |
   +-----------------------+                    |
   | Thanos Querier        | <------------------+
   +-----------------------+
          ^
   +-----------------------+
   | Thanos Ruler          |  long-window SLO rules, ticket alerts
   +-----------------------+

   Prometheus (page alerts) and Thanos Ruler (ticket alerts) --> Alertmanager --> Slack
```

### 3.2 AWS layout

Infrastructure is split into three Terraform root modules with separate state. They are split by **lifecycle**, not by service.

| Root | Lifetime | Contents |
|---|---|---|
| `terraform/bootstrap` | Once per account | S3 bucket for Terraform state (local state for this root only) |
| `terraform/persistent` | Lives for the life of the account | S3 buckets for Thanos, Tempo and Loki (SSE-S3, public access blocked, ACLs disabled); ECR repositories; IAM roles for workloads (EKS Pod Identity trust) and for GitHub Actions (OIDC trust); Route 53 hosted zone for `lab.syed-irfan.com`; ACM wildcard certificate; SSM parameters for secrets; AWS Budget |
| `terraform/cluster` | Created and destroyed each session | VPC (private subnets in 3 AZs, one NAT gateway, S3 gateway endpoint); EKS cluster; system managed node group; EKS add-ons; Karpenter infrastructure (IAM, SQS interruption queue, EventBridge rules); Pod Identity associations |

All names and ARNs are derived from the current account and region. Bucket names carry an account and region suffix so they are globally unique.

- **Region:** `us-east-1`
- **Kubernetes version:** pinned to a release in EKS standard support. A cluster on extended support costs six times as much per hour.

### 3.3 Cluster layout

| Layer | Components |
|---|---|
| Nodes | A managed node group of 2 on-demand nodes, tainted for system workloads (Karpenter controller, CoreDNS, Argo CD and the cluster controllers). All other capacity comes from Karpenter. |
| Karpenter NodePools | `general`: Spot first with on-demand fallback, used by Online Boutique and the collectors. `stateful`: on-demand only, used by Prometheus, the Thanos Store Gateway, Tempo, Loki and other pods with volumes. Consolidation is enabled on both. |
| Networking | VPC CNI with prefix delegation enabled (more pod IPs per node) and network policy enforcement enabled. |
| EKS add-ons | VPC CNI, CoreDNS, kube-proxy, EBS CSI driver, EKS Pod Identity Agent, metrics-server |
| Cluster controllers | AWS Load Balancer Controller, ExternalDNS, External Secrets Operator, cert-manager, KEDA |
| Delivery | Argo CD, app-of-apps pattern. Everything inside the cluster comes from this Git repository. |

### 3.4 Ingress and access

One Application Load Balancer is shared by every Ingress through an IngressGroup. TLS terminates at the ALB using an ACM wildcard certificate for `*.lab.syed-irfan.com`. ExternalDNS creates the DNS records.

| Hostname | Backend | Access |
|---|---|---|
| `shop.lab.syed-irfan.com` | Online Boutique frontend | Public |
| `grafana.lab.syed-irfan.com` | Grafana | Restricted to an allow-listed source IP, plus Grafana login |
| `argocd.lab.syed-irfan.com` | Argo CD | Restricted to an allow-listed source IP, plus Argo CD login |

Prometheus, Alertmanager and the Thanos Querier are not exposed. They are reached through Grafana or `kubectl port-forward`. Single sign-on with GitHub for Grafana and Argo CD is a stretch goal.

### 3.5 Instrumentation

Each service is instrumented in the way that suits its language and build. Between them, the services cover every common technique.

| Service | Language | Method | Image |
|---|---|---|---|
| frontend | Go | Existing manual SDK; sampler and exporter settings changed to read standard `OTEL_*` variables | Rebuilt |
| checkoutservice | Go | Same as frontend | Rebuilt |
| productcatalogservice | Go | Same as frontend | Rebuilt |
| shippingservice | Go | eBPF auto-instrumentation through the OTel Operator; binary built without stripping symbols | Rebuilt |
| currencyservice | Node.js | Manual SDK start-up code removed; Operator injects the Node.js auto-instrumentation | Rebuilt |
| paymentservice | Node.js | Same as currencyservice, plus a `FAULT_RATE` setting for fault injection | Rebuilt |
| emailservice | Python | Existing manual SDK | Upstream |
| recommendationservice | Python | Existing manual SDK | Upstream |
| adservice | Java | Operator injects the Java agent | Upstream |
| cartservice | C# | Rebuilt as a framework-dependent, untrimmed application; Operator injects the .NET auto-instrumentation. Fallback: manual .NET SDK | Rebuilt |
| loadgenerator | Python (Locust) | Not instrumented | Upstream |

Exporter endpoint, propagators (`tracecontext`, `baggage`, `b3`) and resource attributes come from one `Instrumentation` resource in the application namespace. Manually instrumented services receive the same settings through the `inject-sdk` annotation, so configuration has one source in every case.

### 3.6 Telemetry pipeline

- **Agent (DaemonSet).** Receives OTLP from pods on the same node, reads container log files with the `filelog` receiver, adds Kubernetes metadata with `k8sattributes`, and forwards everything to the gateway.
- **Gateway (Deployment, one replica).** For traces, the order is:
  1. The `spanmetrics` connector derives request, error and duration metrics from **every** span. Histogram bucket boundaries are set explicitly and include the SLO latency threshold. `rpc.grpc.status_code` and the HTTP status code are kept as metric dimensions.
  2. The `tail_sampling` processor keeps all traces with an error, all traces slower than the latency threshold, and 10% of the rest.
  3. Sampled traces go to Tempo, logs go to Loki, and span metrics are exposed on a Prometheus endpoint.

  Tail sampling needs every span of a trace to reach the same gateway replica. If the gateway is ever scaled out, add a `loadbalancing` exporter tier that routes by trace ID.
- **Sampling at the source is 100%.** Rates and error ratios are calculated before any sampling, so SLOs are measured on complete data. Sampling only reduces trace storage.
- **Infrastructure metrics** (nodes, kubelet, cAdvisor, kube-state-metrics) come from kube-prometheus-stack, not from the OTel Collector, so no metric is collected twice.

### 3.7 Metrics, long-term storage and rule evaluation

- **Prometheus.** kube-prometheus-stack runs Prometheus with 2 replicas, spread across nodes and zones. Both replicas scrape every target independently, and all collection is pull-based through ServiceMonitors and PodMonitors.
  - Local retention is **1 day** on a small gp3 volume.
  - External labels are `cluster`, `env` and a per-replica label used for deduplication.
- **Thanos.** A Thanos sidecar in each Prometheus pod uploads completed 2-hour blocks to S3. The other Thanos components are written as plain Kustomize manifests:

  | Component | Kind | Role |
  |---|---|---|
  | Querier | Deployment | Single PromQL endpoint across the sidecars, Store Gateway and Ruler; removes duplicate series from the HA pair |
  | Store Gateway | StatefulSet | Serves historical blocks from S3 |
  | Compactor | StatefulSet, 1 replica | Compacts blocks, applies retention, creates 5-minute and 1-hour downsampled data |
  | Ruler | `ThanosRuler` resource (Prometheus Operator) | Evaluates long-window SLO rules through the Querier |

- **Retention in S3:**

  | Data | Retention |
  |---|---|
  | Raw metrics | 30 days |
  | 5-minute downsampled | 180 days |
  | 1-hour downsampled | Kept indefinitely |
  | Logs (Loki) | 90 days |
  | Traces (Tempo) | 30 days |

- **Rule evaluation split:**

  | Evaluated by | Rules | Reason |
  |---|---|---|
  | Prometheus | SLI recording rules for windows up to 6 hours; **page** alerts (1h/5m and 6h/30m) | The paging path does not depend on S3 or the Querier |
  | Thanos Ruler | Recording rules for 1-day, 3-day and 30-day windows; **ticket** alerts (1d/2h and 3d/6h); error-budget-remaining rules | Needs more history than Prometheus keeps locally |

- **Grafana** uses the Thanos Querier as its only Prometheus-type data source, along with Tempo and Loki. Grafana keeps no state: data sources and dashboards are provisioned from Git, and the admin password comes from External Secrets.

### 3.8 Service level objectives

SLOs are set at two levels: the user journey, and the services behind it.

| SLO | Signal | Good event | Target | Window |
|---|---|---|---|---|
| Checkout journey availability | frontend HTTP server spans for `POST /cart/checkout` | Response is not 5xx | 99.9% | 30 days |
| Checkout journey latency | Same | Completed in under 250 ms | 95% | 30 days |
| checkoutservice availability | gRPC server spans | Status is not `UNAVAILABLE`, `INTERNAL`, `UNKNOWN`, `DEADLINE_EXCEEDED` or `RESOURCE_EXHAUSTED` | 99.9% | 30 days |
| paymentservice availability | gRPC server spans | Same as above | 99.9% | 30 days |

Client-side failures such as `INVALID_ARGUMENT` (for example, a declined card number) do not count against the service.

**Burn-rate alert policy** (30-day period, error budget 0.1%):

| Severity | Long window | Short window | Burn rate | Budget consumed when it fires | Evaluated by |
|---|---|---|---|---|---|
| Page | 1 hour | 5 minutes | 14.4 | 2% | Prometheus |
| Page | 6 hours | 30 minutes | 6 | 5% | Prometheus |
| Ticket | 1 day | 2 hours | 3 | 10% | Thanos Ruler |
| Ticket | 3 days | 6 hours | 1 | 10% | Thanos Ruler |

Burn rate B for consuming fraction f of the budget within window W, over period P: `B = f × P / W`. For example, 0.02 × 720 h / 1 h = 14.4, and 0.10 × 720 h / 72 h = 1.

**Rule generation:**
1. SLOs are written as Sloth specification files under `slo/specs/`.
2. A GitHub Actions workflow runs the Sloth CLI.
3. The workflow splits the output into two `PrometheusRule` objects, one labelled for Prometheus and one for Thanos Ruler.
4. It validates both with `promtool`.
5. The rendered files are committed under `slo/rendered/`, and Argo CD applies them.

**Alerting.**
- Alertmanager routes `severity=page` and `severity=ticket` alerts to separate Slack channels.
- Every alert carries a `runbook_url` annotation that points to a runbook in `runbooks/` in this repository.
- The Slack webhook URL comes from SSM Parameter Store through External Secrets.

**Low traffic.** Checkout traffic is a small share of the load generator's requests, roughly one task in twenty. At 50 users that gives about 150 checkout requests in a 5-minute window. That is enough for the alerting maths, but the short-window ratio will be noisy. Keep this in mind when reading graphs.

### 3.9 Autoscaling

| Level | Mechanism | Signal |
|---|---|---|
| Pods, resource-based | HorizontalPodAutoscaler | CPU utilisation from metrics-server |
| Pods, traffic-based | KEDA `ScaledObject` | Requests per second for frontend, read from Prometheus (span metrics) |
| Nodes | Karpenter | Pending pods; consolidation when nodes are under-used |

KEDA creates and owns an HPA for each workload it scales. A workload is scaled either by a plain HPA or by a KEDA `ScaledObject`, never both. PodDisruptionBudgets protect frontend, Prometheus and the Thanos Store Gateway during scale-down and node consolidation.

### 3.10 Secrets

| Secret | Stored in | Delivered by |
|---|---|---|
| Slack webhook URLs | SSM Parameter Store (SecureString) | External Secrets Operator |
| Grafana admin password | SSM Parameter Store (SecureString) | External Secrets Operator |
| Argo CD repository access | Not needed; the repository is public | n/a |

No AWS credentials are stored anywhere:
- Pods use EKS Pod Identity.
- GitHub Actions uses OIDC federation.

## 4. Repository layout

```
docs/observability/          Plan, decisions, learning path
terraform/bootstrap/         State bucket
terraform/persistent/        Buckets, ECR, IAM, DNS, certificate, SSM, budget
terraform/cluster/           VPC, EKS, node group, add-ons, Karpenter infrastructure
gitops/bootstrap/            Root Argo CD Application (app-of-apps)
gitops/apps/                 One Argo CD Application per component
platform/                    Karpenter NodePools, controllers, namespaces, RBAC, quotas, policies
observability/               kube-prometheus-stack values, Thanos manifests, collectors, Tempo, Loki, Grafana dashboards
apps/online-boutique/        Kustomize overlay: image overrides, annotations, Ingress, HPA/KEDA
slo/specs/                   Sloth SLO specifications (written by hand)
slo/rendered/                Generated PrometheusRule files (written by CI)
runbooks/                    One runbook per alert
scripts/                     up.sh, down.sh, verify-teardown.sh, migrate-account.sh
.github/workflows/           Image builds, SLO rendering, Terraform checks
```

The existing upstream folders (`src/`, `kubernetes-manifests/`, `kustomize/`, `helm-chart/`) are left in place. The Online Boutique overlay builds on `kustomize/`.

## 5. Build phases

Each phase ends with a result you can see and check. Topics to study for each phase are listed in [learning-path.md](learning-path.md).

### Phase 0: Foundation

- Apply `bootstrap` and `persistent`.
- Delegate `lab.syed-irfan.com` to the new Route 53 hosted zone by adding NS records at the parent domain's DNS provider. Validate the ACM certificate.
- Create the AWS Budget with a daily alert. Configure it so credits are not netted off, so it shows real usage.
- Create the GitHub Actions workflow that builds the modified images and pushes them to ECR through OIDC.

**Done when:** the buckets, repositories and certificate exist; a CI run has pushed an image; the budget alert is active.

### Phase 1: Cluster and first deployment

- Apply `cluster`.
- Install Karpenter with Helm by hand and create the two NodePools.
- Deploy Online Boutique by hand with `kubectl apply -k` into its own namespace.
- Explore it with `kubectl`: describe pods, read events, follow logs, use port-forward and `kubectl debug`.

**Done when:** every Online Boutique pod is ready on Karpenter-provisioned nodes and the storefront loads through port-forward.

### Phase 2: GitOps and platform services

- Install Argo CD with Helm by hand, then apply the root Application.
- Move Karpenter and Online Boutique under Argo CD.
- Add the AWS Load Balancer Controller, ExternalDNS, External Secrets Operator and KEDA.
- Expose `shop.` and `argocd.` through the shared ALB.
- Create namespaces with Pod Security Admission labels, ResourceQuotas and LimitRanges, and a read-only "developer" role next to the admin role.

**Done when:** deleting a Deployment by hand is reverted by Argo CD; the storefront is reachable over HTTPS at `shop.lab.syed-irfan.com`.

### Phase 3: Metrics

- Deploy kube-prometheus-stack through Argo CD: 2 Prometheus replicas, Alertmanager, Grafana, node-exporter and kube-state-metrics.
- Configure gp3 storage classes with `WaitForFirstConsumer`, pod anti-affinity, topology spread, PodDisruptionBudgets and PriorityClasses.
- Convert `redis-cart` into a StatefulSet with a persistent volume.
- Expose `grafana.` with an IP allow-list.

**Done when:** both Prometheus replicas are healthy on different nodes; the built-in cluster dashboards show data; draining a node does not take both replicas down.

### Phase 4: Long-term storage

- Enable the Thanos sidecar.
- Deploy the Querier, Store Gateway, Compactor and Ruler.
- Point Grafana at the Querier.
- Run the durability test (Scenario D).

**Done when:** after a full teardown and recreate, Grafana shows metrics from the previous session.

### Phase 5: Tracing, logs and instrumentation

- Deploy cert-manager, the OTel Operator, the agent and gateway collectors, Tempo and Loki.
- Instrument the services one at a time, in the order of the table in section 3.5. Check each one in Tempo before moving on.
- Once the trace service graph is visible, write NetworkPolicies for the Online Boutique namespace, starting from default-deny and allowing only the flows the graph shows.
- Scope the privileged eBPF sidecar for shippingservice as a documented Pod Security exception.

**Done when:** Scenario A passes, and the NetworkPolicies are in force without breaking the shop.

### Phase 6: SLOs and alerting

- Enable `spanmetrics` and tail sampling in the gateway.
- Write the SLI queries.
- Write the Sloth specifications and the CI rendering workflow.
- Deploy both rule sets.
- Configure Alertmanager to send to Slack, and write the runbooks.
- Add the `FAULT_RATE` setting to paymentservice.

**Done when:** Scenario B passes.

### Phase 7: Dashboards and drill-down

- Build the Platform Overview dashboard: services grouped by business domain, SLO status, burn rates and active alerts.
- Build per-team dashboards with RED metrics and error-budget gauges.
- Enable exemplars, so metric points link to traces, and links from traces to logs and from logs to traces.

**Done when:** from a latency spike on a dashboard, you can reach the matching trace and its logs in three clicks or fewer.

### Phase 8: Autoscaling

Run all of the tests in Scenario C. This phase is the main evidence of operating the cluster under changing load. Do not skip it or shorten it.

**Done when:** every test in Scenario C passes and the results (graphs and timings) are recorded.

### Phase 9: Operations and stretch goals

- Rehearse the move to another account (Scenario F), at least as a dry run.
- Run the HA test (Scenario E).
- Stretch:
  - An in-place EKS version upgrade (control plane, add-ons, nodes)
  - GitHub single sign-on for Grafana and Argo CD
  - Spot interruption testing with AWS Fault Injection Service

## 6. Validation scenarios

### Scenario A: Trace propagation and metric ingestion

1. Set the load generator to 50 users through the `USERS` environment variable in Git. The load generator runs without a web UI.
2. In Grafana (through the Thanos Querier), confirm that `traces_span_metrics_calls_total` is increasing for every service.
3. In Tempo, find a checkout trace. Confirm it contains connected parent and child spans from frontend (Go, manual), checkoutservice (Go, manual), cartservice (.NET, Operator), paymentservice (Node.js, Operator), shippingservice (Go, eBPF), currencyservice (Node.js, Operator) and emailservice (Python, manual).
4. From a span, jump to the matching logs in Loki.

### Scenario B: Fault injection and burn-rate alerts

**Test setup:** set `FAULT_RATE=0.15` on paymentservice in Git, so 15% of `Charge` calls fail with `UNAVAILABLE`. The burn rate is 0.15 / 0.001 = **150**.

**Expected timeline:**

| Time after fault starts | Expected behaviour |
|---|---|
| About 1 minute | The 5-minute error ratio passes 1.44% (the 14.4× threshold). |
| About 6 minutes | The 1-hour ratio passes 1.44%, so the 1h/5m page condition is met. After rule evaluation and Alertmanager grouping, the Slack page arrives at about 7 to 8 minutes. |
| About 15 minutes | The 6-hour ratio passes 0.6%, so the 6h/30m page condition is also met. |
| About 29 minutes | 10% of the monthly budget is used up and both ticket alerts fire (evaluated by Thanos Ruler). |

**Check the Slack message:** severity label, service, current burn rate and a working runbook link.

**Removal test.** Set `FAULT_RATE=0`, then check:
- If the fault ran less than about 15 minutes, the page clears about 5 minutes later, once the 5-minute window drops below its threshold.
- If it ran longer, the page stays until the 30-minute window also recovers, about 29 minutes after removal. This is expected behaviour, not a fault in the alert. Each condition has its own short window, and the page stays active until every condition that was met has recovered.
- Confirm Slack receives a "resolved" message.

**Record** the error budget consumed. A 30-minute fault at burn rate 150 uses about 10% of the monthly budget.

### Scenario C: Autoscaling (critical)

| Test | Steps | Pass criteria |
|---|---|---|
| C1 CPU-based HPA | Apply an HPA on CPU to frontend, currencyservice and productcatalogservice. Ramp the load generator from 50 to 500 users over 10 minutes, hold, then return to 50. | Replicas follow the load up and back down; latency SLO holds or recovers; scale-down respects the stabilisation window; no request errors from pod churn. |
| C2 Traffic-based scaling | Replace the frontend HPA with a KEDA `ScaledObject` that reads frontend requests per second from Prometheus. Repeat the ramp. | Scaling starts earlier than in C1 for the same load; the replica count tracks request rate; compare both runs on one dashboard. |
| C3 Node scale-out | During the ramp, watch for pending pods. | Karpenter creates suitable nodes within about a minute of pods going pending; pods schedule; no manual action is needed. |
| C4 Consolidation | Return to 50 users and wait. | Karpenter removes or replaces under-used nodes; PodDisruptionBudgets are respected; no SLO alert fires because of the disruption. |
| C5 Spot interruption (stretch) | Send a Spot interruption to a `general` node through AWS Fault Injection Service. | Karpenter picks up the warning from SQS, cordons and drains the node, and starts a replacement before the instance is reclaimed. |

**Load at 500 users.** The single in-cluster load generator may not be able to produce 500 users. If it saturates, run Locust in distributed mode (one master and several worker pods) for this scenario.

### Scenario D: Durability across teardown

1. Generate load for at least 3 hours, so that complete blocks have been uploaded.
2. Run `down.sh`, then `up.sh`.
3. Confirm that Grafana shows the previous session's metrics, traces and logs.
4. Record any gap at the end of the previous session. Up to about 2 hours of metrics is expected; see decisions.md.

### Scenario E: High availability of the metrics pair

1. Delete one Prometheus pod while load is running.
2. Confirm that queries through the Thanos Querier show no gap.
3. Confirm that the replica comes back and that deduplication removes the overlap.

### Scenario F: Moving to another account

Follow the procedure in decisions.md (D-29) in a second account. Confirm that dashboards in the new account show the old account's history.

## 7. Daily operation

**Starting a session (`scripts/up.sh`):**
1. `terraform apply` in `terraform/cluster`.
2. Install Argo CD and apply the root Application.
3. Wait until all Applications are synced and healthy.

**Ending a session (`scripts/down.sh`).** The order matters. Load balancers, EBS volumes and Karpenter nodes are created by controllers inside the cluster, so they are not in Terraform state and would keep billing.
1. Turn off Argo CD auto-sync for the root Application.
2. Delete all Ingresses. Wait until the ALB is gone and ExternalDNS has removed the records.
3. Delete StatefulSets and PersistentVolumeClaims. Wait until the EBS volumes are deleted.
4. Delete the Karpenter NodePools. Wait until the Karpenter instances have terminated.
5. `terraform destroy` in `terraform/cluster`.
6. Run `scripts/verify-teardown.sh`. It lists any EC2 instances, EBS volumes, load balancers, network interfaces, NAT gateways, Elastic IPs and log groups still tagged with the cluster name, and exits non-zero if any exist.

**Estimated cost (us-east-1, approximate):**

| Item | Per hour while running |
|---|---|
| EKS control plane | $0.10 |
| System node group (2 on-demand nodes) | about $0.19 |
| Karpenter nodes (mostly Spot, some on-demand) | about $0.25 to $0.40 |
| NAT gateway | about $0.05 plus data |
| Application Load Balancer | about $0.03 plus usage |
| EBS volumes | under $0.01 |
| **Total** | **about $0.65 to $0.80** |

When idle: S3 storage, ECR images and the Route 53 hosted zone, about $1 to $2 a month.

## 8. Known risks

| Risk | Mitigation |
|---|---|
| Loki's S3 client may not support EKS Pod Identity | Check during Phase 5; fall back to IRSA for Loki only |
| The Thanos S3 client may not refresh rotated Pod Identity tokens | Run the Store Gateway for more than 12 hours during Phase 4 and check for credential errors |
| Go eBPF instrumentation needs a privileged sidecar and an Operator feature flag | Limit it to shippingservice and document the security exception |
| The .NET auto-instrumentation may still fail after the rebuild | Fall back to the manual .NET SDK |
| A forgotten running cluster eats credits | Budget alert, `verify-teardown.sh`, and the habit of always running `down.sh` |
| Spot capacity is not available | `general` NodePool falls back to on-demand; several instance families are allowed |

## Appendix: Corrections to the original description

The first project description (`project-description.md`) has these errors. The plan above already includes the fixes.

1. The slow-burn threshold for 10% of the budget in 3 days is 1, not 1.12.
2. In Scenario B, the fast-burn page fires after about 6 to 8 minutes, not after an hour. It does not clear instantly: depending on how long the fault ran, it clears after about 5 to 29 minutes.
3. The `Instrumentation` resource is namespaced, not cluster-scoped.
4. A 25% sampler on the Instrumentation resource would have no effect. frontend starts every trace and its code always samples, and every downstream service follows the parent's decision.
5. Injecting agents into services that already have a manual SDK produces duplicate spans.
6. cartservice is built as a trimmed, self-contained, single-file executable, which .NET auto-instrumentation does not support. The original plan also left out .NET instrumentation entirely.
7. Online Boutique services use gRPC, so HTTP 5xx and 429 codes do not apply to paymentservice or checkoutservice.
8. "Percentage of requests under 200 ms" and "p95 under 200 ms" are different indicators. Only the first can carry an error budget.
9. No trace or log backend was deployed, although the scenarios depended on one.
10. Prometheus was never run with more than one replica, so there was nothing to deduplicate. Pushing to an HA pair through a single Service also splits the data between the replicas.
11. Scraping the collector and also remote-writing from it stores every series twice.
12. With 4 hours of local retention, Prometheus cannot evaluate 6-hour, 3-day or 30-day windows.
13. The OTel `hostmetrics`, `kubeletstats` and `k8s_cluster` receivers duplicate what kube-prometheus-stack already collects.
14. The load generator runs headless and has no web UI.
15. IRSA and S3 are not available on a local Kind or Minikube cluster.
