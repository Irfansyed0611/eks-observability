# Design Decisions

This document explains why the platform described in [project-plan.md](project-plan.md) is built the way it is. Each entry covers four things:

- **Context:** the problem.
- **Options considered:** the alternatives that were weighed.
- **Decision:** what was chosen.
- **Consequences:** what follows from the choice, including the costs that were accepted.

When a decision changes, edit its entry and record the reason. Do not delete it.

## Index

| ID | Topic |
|---|---|
| [D-01](#d-01-platform-and-region) | Platform and region |
| [D-02](#d-02-infrastructure-split-by-lifecycle) | Infrastructure split by lifecycle |
| [D-03](#d-03-account-portability) | Account portability |
| [D-04](#d-04-terraform-state) | Terraform state |
| [D-05](#d-05-aws-credentials-for-pods) | AWS credentials for pods |
| [D-06](#d-06-aws-credentials-for-ci) | AWS credentials for CI |
| [D-07](#d-07-network-layout) | Network layout |
| [D-08](#d-08-node-provisioning) | Node provisioning |
| [D-09](#d-09-pod-ip-capacity) | Pod IP capacity |
| [D-10](#d-10-kubernetes-version-policy) | Kubernetes version policy |
| [D-11](#d-11-gitops-with-argo-cd) | GitOps with Argo CD |
| [D-12](#d-12-ingress-dns-and-tls) | Ingress, DNS and TLS |
| [D-13](#d-13-access-to-administrative-interfaces) | Access to administrative interfaces |
| [D-14](#d-14-secrets) | Secrets |
| [D-15](#d-15-instrumentation-per-service) | Instrumentation per service |
| [D-16](#d-16-trace-sampling) | Trace sampling |
| [D-17](#d-17-source-of-service-metrics) | Source of service metrics |
| [D-18](#d-18-collector-topology) | Collector topology |
| [D-19](#d-19-ownership-of-infrastructure-metrics) | Ownership of infrastructure metrics |
| [D-20](#d-20-metrics-ingestion-and-high-availability) | Metrics ingestion and high availability |
| [D-21](#d-21-long-term-metrics-storage) | Long-term metrics storage |
| [D-22](#d-22-local-retention-and-rule-evaluation) | Local retention and rule evaluation |
| [D-23](#d-23-object-storage-retention-and-encryption) | Object storage retention and encryption |
| [D-24](#d-24-trace-and-log-backends) | Trace and log backends |
| [D-25](#d-25-grafana-state) | Grafana state |
| [D-26](#d-26-service-level-indicators) | Service level indicators |
| [D-27](#d-27-slo-targets-and-alert-policy) | SLO targets and alert policy |
| [D-28](#d-28-slo-rule-generation) | SLO rule generation |
| [D-29](#d-29-moving-to-another-aws-account) | Moving to another AWS account |
| [D-30](#d-30-alert-delivery-and-runbooks) | Alert delivery and runbooks |
| [D-31](#d-31-fault-injection) | Fault injection |
| [D-32](#d-32-container-image-builds) | Container image builds |
| [D-33](#d-33-autoscaling) | Autoscaling |
| [D-34](#d-34-cost-control-and-teardown) | Cost control and teardown |

---

## D-01: Platform and region

**Context.** The platform needs AWS-native identity, object storage and load balancing. Some of these are not available on a local cluster.

**Options considered.**
- Kind or Minikube only, with MinIO in place of S3.
- Amazon EKS only.
- EKS as the target, with a local cluster for quick experiments.

**Decision.**
- Build on **Amazon EKS** in **us-east-1**.
- A local Kind or Minikube cluster is optional, and only for trying out manifests that do not depend on AWS.

**Consequences.**
- Workload identity, ALB ingress, EBS volumes and Karpenter all work as they would in production.
- Every session costs money, so D-34 applies.
- us-east-1 has the widest choice of instance types and Spot capacity, and is the reference region for most AWS documentation.

---

## D-02: Infrastructure split by lifecycle

**Context.** The cluster is destroyed after every session, but stored telemetry, container images, DNS and identity must survive.

**Options considered.**
- One Terraform root for everything.
- One root per AWS service.
- Roots split by lifecycle.

**Decision.** Three roots with separate state:

| Root | Contents |
|---|---|
| `bootstrap` | The state bucket |
| `persistent` | S3 data buckets, ECR, IAM roles, Route 53 zone, ACM certificate, SSM parameters, budget |
| `cluster` | VPC, EKS, node group, add-ons, Karpenter infrastructure, Pod Identity associations |

**Consequences.**
- `terraform destroy` on `cluster` cannot touch stored data.
- Data passes from `persistent` to `cluster` through remote-state outputs or data sources. That dependency runs in one direction only.
- IAM roles live in `persistent`. This works because the chosen identity mechanism (D-05) does not need any information about a particular cluster in the role's trust policy.

---

## D-03: Account portability

**Context.** The platform may have to be rebuilt in a different AWS account.

**Decision.**
- **No hard-coded IDs.** No account ID, ARN or bucket name is written into code. Values come from `aws_caller_identity`, `aws_region` and variables.
- **Unique bucket names.** Bucket names end with the account ID and region.
- **Image references.** These are set through Kustomize image overrides, which take the registry address from configuration.

**Consequences.**
- Rebuilding in a new account is a fixed sequence: `bootstrap`, `persistent`, image build, `cluster`, Argo CD bootstrap.
- Carrying stored data across is a separate, explicit step (D-29).

---

## D-04: Terraform state

**Context.** State must be stored remotely and locked, and the storage for it must itself be created somehow.

**Options considered.**
- Local state.
- Terraform Cloud.
- An S3 backend with a DynamoDB lock table.
- An S3 backend with S3-native locking.

**Decision.**
- The `bootstrap` root keeps local state and only creates the state bucket.
- The other roots use the S3 backend with S3-native locking (`use_lockfile`).

**Consequences.**
- No DynamoDB table is needed.
- The `bootstrap` state file is small and rarely changes. Losing it is harmless, because the bucket can be imported again.

---

## D-05: AWS credentials for pods

**Context.** Thanos, Tempo, Loki, Karpenter, the AWS Load Balancer Controller, ExternalDNS and External Secrets all call AWS APIs. Each needs credentials, and each should get only the permissions it needs.

**Options considered.**

| Option | Assessment |
|---|---|
| Static access keys in a Kubernetes Secret | Rejected. Long-lived keys, manual rotation, high impact if leaked. |
| Node instance role | Rejected. Every pod on the node gets the same permissions, so least privilege is impossible. |
| IAM Roles for Service Accounts (IRSA) | Viable. Uses the cluster's OIDC issuer and works on any Kubernetes cluster that has one. Each cluster needs its own IAM OIDC provider, and every role's trust policy must name that provider. Rebuilding a cluster or adding a new one means editing trust policies. Trust policies have a size limit that becomes a problem with many clusters. Supported by almost every AWS SDK. |
| **EKS Pod Identity** | Viable. Roles trust one fixed service principal (`pods.eks.amazonaws.com`), so they need no per-cluster changes. A role is linked to a service account through an association managed by the EKS API. Session tags (cluster, namespace, service account) allow attribute-based access control. Supports cross-account access. Requires the Pod Identity Agent add-on and SDK versions recent enough to read the container credentials endpoint. Works only on EKS. |
| IAM Roles Anywhere | Not applicable. Intended for workloads outside AWS. |

**Decision.**
- **EKS Pod Identity** is the default for every workload.
- **IRSA** is the fallback for a workload whose S3 or AWS client cannot use Pod Identity.

This would also be the recommendation for a production EKS estate. Pod Identity separates IAM from cluster lifecycle and scales to many clusters without editing trust policies. IRSA stays the right choice for clusters that are not EKS, or for software with older SDKs.

**Consequences.**
- **Thanos.** Support comes through its S3 client library (minio-go 7.0.70 and later). Phase 4 includes a run of more than 12 hours to confirm that rotated credentials are picked up.
- **Tempo.** Pod Identity is documented as supported.
- **Loki.** Support could not be confirmed from documentation. It is tested in Phase 5, and IRSA is used for Loki alone if it fails.

---

## D-06: AWS credentials for CI

**Context.** GitHub Actions has to push images to ECR.

**Decision.**
- **Federation.** GitHub's OIDC provider is federated with an IAM role in `persistent`.
- **Trust conditions.** The role's trust policy allows only this repository, and only its main branch and tags.

**Consequences.**
- No AWS keys are stored in GitHub.
- The role can only push to the project's ECR repositories.

---

## D-07: Network layout

**Context.** Nodes should not be directly reachable from the internet. Network costs during a session should stay low.

**Options considered.**
- Public subnets for nodes.
- Private subnets with one NAT gateway per AZ.
- Private subnets with a single NAT gateway.

**Decision.**
- **Subnets.** Private subnets in three AZs for nodes; public subnets only for the ALB and the NAT gateway.
- **NAT.** **One NAT gateway**.
- **S3 gateway endpoint.** An **S3 gateway endpoint**, which is free, carries S3 and ECR image-layer traffic without NAT data-processing charges.

**Consequences.**
- A failure of the NAT gateway's AZ cuts outbound internet access for the whole cluster. This trade-off is accepted for cost.
- A production network would run one NAT gateway per AZ.
- The VPC is created and destroyed with the cluster.

---

## D-08: Node provisioning

**Context.** The cluster needs room for system components, stateless services and stateful services. It should also show how real teams provision and right-size nodes.

**Options considered.**
- Managed node groups only.
- Karpenter only.
- A small managed node group plus Karpenter.

**Decision.**
- **System node group.** A **managed node group** of 2 on-demand nodes, tainted for system workloads. It runs the Karpenter controller, CoreDNS, Argo CD and the cluster controllers. Karpenter should not run on nodes it manages itself.
- **Karpenter.** Provides all other capacity through two NodePools:

  | NodePool | Capacity | Used by |
  |---|---|---|
  | `general` | Spot preferred, on-demand fallback, several instance families of 4 vCPU and 16 GiB | Online Boutique and the collectors |
  | `stateful` | On-demand only | Pods with EBS volumes |

- **Interruption handling.** Karpenter receives Spot interruption warnings through an SQS queue fed by EventBridge rules.

**Consequences.**
- EBS volumes are tied to one AZ. Keeping stateful pods on on-demand capacity avoids repeated moves caused by Spot reclaims. Karpenter is aware of volume topology and creates nodes in the AZ of the volume.
- Karpenter launches instances that Terraform does not track. They must be removed before the cluster is destroyed (D-34).
- Spot interruptions in the `general` pool are welcome. They test PodDisruptionBudgets and HA in real conditions.

---

## D-09: Pod IP capacity

**Context.** With the default VPC CNI, the number of pods per node is limited by how many network interfaces and IP addresses the instance can hold. For mid-size instances, this limit is reached before CPU or memory runs out. The platform runs roughly 70 pods.

**Decision.** Enable **prefix delegation** on the VPC CNI.

**Consequences.**
- Each network interface slot holds a /28 prefix instead of a single address, which allows about 110 pods per node.
- Subnets need enough free contiguous space. The VPC is sized for this.

---

## D-10: Kubernetes version policy

**Context.** An EKS version that moves from standard support into extended support costs $0.60 per hour instead of $0.10.

**Decision.**
- **Version.** Pin a Kubernetes version that is in standard support.
- **Upgrade timing.** Upgrade before it leaves standard support.
- **Upgrade practice.** An in-place upgrade is a stretch exercise in Phase 9.

**Consequences.**
- Upgrades become a planned activity: check API deprecations, upgrade the control plane, then the add-ons, then the nodes.

---

## D-11: GitOps with Argo CD

**Context.** The cluster is rebuilt every session, so everything inside it must be reproducible from a single source, without manual steps.

**Options considered.**
- Helm and `kubectl` from scripts.
- Terraform Helm provider for everything.
- Flux.
- Argo CD.

**Decision.**
- **Argo CD with app-of-apps.** A root Application points at `gitops/apps/`, which contains one Application per component.
- **Scope.** Terraform stops at the cluster and its AWS dependencies. Everything inside the cluster is managed by Argo CD.
- **Bootstrap.** `up.sh` installs Argo CD itself with Helm.

**Consequences.**
- A session starts with `terraform apply` and one bootstrap command.
- Manual changes in the cluster are detected and reverted.
- In Phases 1 and 2, components are first installed by hand and then handed to Argo CD, so the work it automates is understood first.
- The repository is public, so Argo CD needs no repository credentials.

---

## D-12: Ingress, DNS and TLS

**Context.** The storefront and the administrative interfaces must be reachable over HTTPS on stable hostnames.

**Options considered.**
- Port-forwarding only.
- One load balancer per Service.
- A shared ALB driven by Ingress resources.

**Decision.**
- **Controller.** The **AWS Load Balancer Controller**, with all Ingresses in one IngressGroup, which shares **one ALB**.
- **DNS.** The hosted zone `lab.syed-irfan.com` is delegated from the parent domain to Route 53.
- **Certificate.** An **ACM wildcard certificate** for `*.lab.syed-irfan.com`. The zone and the certificate live in `persistent`, so they are not re-issued each session.
- **Records.** **ExternalDNS** creates and removes DNS records based on Ingress hostnames.

**Consequences.**
- Hostnames: `shop.`, `grafana.` and `argocd.`.
- The hosted zone costs $0.50 a month while idle.
- The ALB and DNS records are created by in-cluster controllers. Ingresses must be deleted while those controllers are still running (D-34).

---

## D-13: Access to administrative interfaces

**Context.** Grafana and Argo CD are exposed on the public ALB.

**Decision.**
- **Storefront.** `shop.` is public.
- **Admin hosts.** `grafana.` and `argocd.` accept traffic only from an allow-listed source IP, set through ALB Ingress annotations. Each application's own login is also required.
- **Internal tools.** Prometheus, Alertmanager and the Thanos Querier are not exposed.
- **SSO.** Single sign-on with GitHub is a stretch goal: Grafana's OAuth support, and Argo CD through its built-in Dex.

**Consequences.**
- Two layers of protection without an identity provider.
- If the home IP address changes, the allow-list must be updated.

---

## D-14: Secrets

**Context.** The Slack webhook URLs and the Grafana admin password must not be stored in Git, and must be available again after every rebuild.

**Options considered.**
- Sealed Secrets.
- SOPS.
- AWS Secrets Manager with External Secrets.
- SSM Parameter Store with External Secrets.

**Decision.**
- **Storage.** **SSM Parameter Store** SecureString parameters, created in `persistent`.
- **Delivery.** Synced into Kubernetes Secrets by the **External Secrets Operator**, which authenticates with Pod Identity.

**Consequences.**
- Standard parameters cost nothing. Secrets Manager costs $0.40 per secret per month, even while the cluster is down.
- Secret values are rotated in SSM and picked up at the next sync.
- Encryption uses the AWS-managed `aws/ssm` key.

---

## D-15: Instrumentation per service

**Context.** The original plan assumed no service was instrumented and applied Operator injection to all of them. In fact, seven of the eleven services already contain manual OpenTelemetry code. Injecting an agent on top of that duplicates spans. cartservice is built as a trimmed, self-contained, single-file executable, which .NET auto-instrumentation cannot hook into.

**Decision.** Choose a method per service. Together the services cover each technique once:

| Technique | Services |
|---|---|
| Manual SDK in Go | frontend, checkoutservice, productcatalogservice |
| eBPF auto-instrumentation in Go | shippingservice (no existing instrumentation) |
| Operator auto-instrumentation in Node.js | currencyservice, paymentservice (manual start-up code removed) |
| Manual SDK in Python | emailservice, recommendationservice |
| Operator Java agent | adservice |
| Operator .NET auto-instrumentation | cartservice, after rebuilding as framework-dependent and untrimmed |

All services read their exporter, propagator and resource settings from one `Instrumentation` resource. Manually instrumented services get those settings through the `inject-sdk` annotation.

**Consequences.**
- Seven images are rebuilt (D-32).
- **Python stays manual.** The Python services run Python 3.14 on Alpine (musl libc). That combination is a risk for the Operator's Python image, and keeping them manual avoids it.
- **shippingservice eBPF sidecar.**
  - It runs privileged and shares the process namespace.
  - It needs the Operator's Go feature flag.
  - It is a documented exception to the namespace's Pod Security level.
  - The Go binary is built without `-s -w`, so symbol information is available.
- **cartservice fallback.** If .NET auto-instrumentation still fails, the fallback is the manual .NET SDK.

---

## D-16: Trace sampling

**Context.** The original plan set a 25% `parentbased_traceidratio` sampler. Three problems make that unusable:
- frontend starts every trace and its code always samples, so downstream services, which follow the parent's decision, would sample everything anyway.
- If metrics are derived from spans (D-17), sampling before that step undercounts requests by a factor of four.
- Rare errors would be missed four times out of five.

**Options considered.**
- Head sampling at the SDK.
- Tail sampling in the collector.
- No sampling.

**Decision.**
- **At the source.** Sample **100%** in every service. The Go services are changed to read the sampler from the environment.
- **In the gateway.** Derive metrics from all spans first. Then apply **tail sampling**, which keeps:
  - every trace with an error,
  - every trace slower than the latency threshold,
  - 10% of the remaining traces.

**Consequences.**
- Metrics and SLOs are exact. Trace storage still falls by roughly 90%.
- Tail sampling needs all spans of a trace in one collector, so the gateway runs one replica. Scaling it out needs a `loadbalancing` exporter tier that routes by trace ID.
- The gateway holds traces in memory while waiting for them to complete, so its memory limit must be sized for that.

---

## D-17: Source of service metrics

**Context.** RED metrics and SLIs need request counts, error counts and duration histograms for every service. The existing manual instrumentation emits traces only, and the services do not expose request metrics of their own.

**Options considered.**
- Add metric instruments to every service.
- A service mesh (Istio) that measures traffic at the proxy.
- Derive metrics from spans in the collector.

**Decision.** Use the **`spanmetrics` connector** in the gateway collector. Configure it with:
- histogram boundaries that include the SLO threshold, and
- the gRPC and HTTP status codes as dimensions.

**Consequences.**
- Every instrumented service gets the same metric names and labels, whatever its language.
- **Lost spans mean lost requests.** A service whose spans are lost also loses its request metrics. This is one more reason why tracing coverage (Scenario A) must be complete.
- **Attribute names vary.** HTTP status attribute names differ between instrumentation libraries that follow different semantic convention versions. The connector configuration has to cover the names actually in use.
- **Why not a mesh.** A service mesh was rejected because of the complexity it adds and its sidecar overhead. It remains the better choice where traces cannot be complete.

---

## D-18: Collector topology

**Context.** Telemetry has to be received on every node, enriched, processed and exported.

**Decision.**
- **Agent (DaemonSet).** Receives OTLP, reads container logs with `filelog`, enriches with `k8sattributes`, and forwards to the gateway.
- **Gateway (Deployment).** Runs `spanmetrics`, tail sampling and the exporters.

**Consequences.**
- Collection is local to each node, which keeps traffic on the node and lets the agent attach accurate pod metadata.
- Heavy processing is centralised in one place.
- Applications only need to know the address of the agent on their own node.

---

## D-19: Ownership of infrastructure metrics

**Context.** The original plan collected node and cluster metrics through the OTel `hostmetrics`, `kubeletstats` and `k8s_cluster` receivers. kube-prometheus-stack already collects the same data through node-exporter, the kubelet, cAdvisor and kube-state-metrics. Running both would double the series count and split dashboards between two naming schemes.

**Decision.**
- **kube-prometheus-stack** owns all infrastructure metrics.
- The **OpenTelemetry pipeline** handles application traces, span-derived metrics and logs only.

**Consequences.**
- The standard community dashboards and alert rules that come with kube-prometheus-stack work without changes.
- Kubernetes events can still be gathered later with the `k8sobjects` receiver and sent to Loki.

---

## D-20: Metrics ingestion and high availability

**Context.** The original plan had Prometheus scrape the collector and also receive remote writes from it, which stores every series twice. Remote write to an HA pair through one Service also load-balances the samples, so each replica receives only part of the data and deduplication produces wrong results.

**Decision.**
- **Pull only.** The gateway exposes a Prometheus endpoint.
- **Discovery.** ServiceMonitors and PodMonitors find all targets.
- **HA pair.** Prometheus runs **2 replicas**. Each replica scrapes everything independently, and the two are kept apart with pod anti-affinity and topology spread.

**Consequences.**
- Both replicas hold complete data.
- The Thanos Querier removes the duplicates using the replica label.
- Losing one replica causes no gap in what Grafana shows.

---

## D-21: Long-term metrics storage

**Context.** Metrics must outlive the cluster and be queryable over months.

**Options considered.**
- Thanos.
- Grafana Mimir.
- Amazon Managed Service for Prometheus.

**Decision.**
- **Thanos**, with a sidecar in each Prometheus pod.
- **Querier, Store Gateway and Compactor** are written as plain **Kustomize manifests**.
- **Thanos Ruler** is deployed through the Prometheus Operator's `ThanosRuler` resource.

**Consequences.**
- The sidecar model keeps Prometheus as the scraping and alerting engine and adds history from object storage.
- **Why plain manifests.** The popular Bitnami chart and its free images were withdrawn from free use in 2025, and much of the online guidance still points to them. Writing the manifests directly takes more effort, but it builds practical knowledge of StatefulSets, headless Services and DNS-based discovery.
- The Compactor must run as exactly one instance per bucket.

---

## D-22: Local retention and rule evaluation

**Context.**
- **Constraint.** Very little data should stay on cluster disks, and everything must be recoverable from S3.
- **Problem.** Prometheus evaluates recording and alerting rules against its own local data only. The SLO rules need windows of up to 30 days, and the original plan's 4 hours of retention could not support any window longer than that.

**Options considered.**
- Long local retention, about 32 days.
- All rules in Thanos Ruler.
- Split evaluation by window length.

**Decision.**
- **Local retention:** **1 day** for Prometheus, on a small gp3 volume.
- **Prometheus evaluates:** the short-window recording rules and the **page** alerts (1h/5m and 6h/30m).
- **Thanos Ruler evaluates:** the 1-day, 3-day and 30-day rules and the **ticket** alerts, using history from S3 through the Querier.

**Consequences.**
- Pages never depend on S3, the Store Gateway or the Querier. Ticket alerts and budget reports do, which is acceptable for non-urgent signals.
- **Data loss at teardown.** Prometheus uploads in 2-hour blocks, so ending a session loses up to about 2 hours of metrics that were not yet uploaded. This is accepted. Avoiding it would need Thanos Receive, or keeping volumes between sessions.
- **Gaps in the SLO window.** Hours when the cluster was down appear as gaps in the 30-day window. Rate-based SLIs treat a gap as no traffic, not as errors.
- **Output labels.** Thanos Ruler needs its own external labels so its output can be told apart from Prometheus data.

---

## D-23: Object storage retention and encryption

**Context.** Stored data should be kept deliberately and remain cheap.

**Decision.**
- **Retention:**

  | Data | Kept for |
  |---|---|
  | Raw metrics | 30 days |
  | 5-minute downsampled metrics | 180 days |
  | 1-hour downsampled metrics | Indefinitely |
  | Logs | 90 days |
  | Traces | 30 days |

- **Buckets.** One bucket per data type, with SSE-S3 encryption, all public access blocked and ACLs disabled.
- **Bucket policy.** Requires TLS for every request.

**Consequences.**
- At this scale storage costs cents a month.
- **Why SSE-S3.** It avoids the $1 a month cost of a customer-managed KMS key, and the key policy work that cross-account copying (D-29) would otherwise need.
- **Who enforces retention.** The Thanos Compactor, Loki's compactor and Tempo's compactor. S3 lifecycle rules are not used, so the storage engines' own indexes stay consistent.

---

## D-24: Trace and log backends

**Context.** The original plan referred to Jaeger, Tempo and Loki in its scenarios but never deployed any of them.

**Options considered.**
- Jaeger.
- Grafana Tempo.
- Grafana Loki.
- OpenSearch.
- Amazon CloudWatch.

**Decision.**
- **Tempo** for traces and **Loki** for logs, each running as a single binary.
- Each stores its data in its own S3 bucket.

**Consequences.**
- Both keep their data in S3, so they survive teardown the same way metrics do.
- Grafana links them together: exemplars from metrics to traces, from traces to logs, and from logs back to traces.
- Single-binary mode is enough at this volume. The distributed modes are the path to a larger deployment.

---

## D-25: Grafana state

**Context.** Grafana normally keeps users, dashboards and settings in a local database, which would be lost every session.

**Decision.**
- **Provisioning.** Data sources and dashboards are provisioned from Git. Dashboards are stored as ConfigMaps, picked up by the Grafana sidecar.
- **Admin password.** Supplied by External Secrets.
- **Storage.** Grafana has no persistent volume.

**Consequences.**
- Dashboards are reviewed and versioned like code.
- Dashboard changes made in the UI are lost at teardown unless exported to Git.
- A production deployment would add an external database, such as RDS PostgreSQL, for users and annotations.

---

## D-26: Service level indicators

**Context.** The original plan defined availability in terms of HTTP status codes 5xx and 429. Online Boutique services talk gRPC, so those codes do not exist for checkoutservice or paymentservice. The plan also treated "share of requests under 200 ms" and "p95 under 200 ms" as the same thing.

**Decision.**
- **Two levels of SLO:**
  - **User journey.** frontend HTTP spans for `POST /cart/checkout`. A request is bad if it returns 5xx.
  - **Service.** checkoutservice and paymentservice gRPC server spans. A request is bad if its status is `UNAVAILABLE`, `INTERNAL`, `UNKNOWN`, `DEADLINE_EXCEEDED` or `RESOURCE_EXHAUSTED`.
- **Not counted against the service.** Client errors such as `INVALID_ARGUMENT`.
- **Latency.** Defined as a **ratio**: the share of requests that complete in under **250 ms**. A histogram bucket boundary is placed exactly at that value.

**Consequences.**
- **Why a ratio.** It can carry an error budget and burn-rate alerts. A percentile cannot, because percentiles cannot be added up across time windows or instances.
- The user-journey SLO measures what customers experience. The service SLOs show where a problem is.

---

## D-27: SLO targets and alert policy

**Context.** Alerts should fire on user impact, catch both sudden outages and slow degradation, and not page for brief spikes.

**Decision.**
- **Targets.** 99.9% availability and 95% latency, over 30 days.
- **Alert windows.** Multi-window, multi-burn-rate alerts:

| Severity | Long window | Short window | Burn rate | Budget used when it fires |
|---|---|---|---|---|
| Page | 1 h | 5 min | 14.4 | 2% |
| Page | 6 h | 30 min | 6 | 5% |
| Ticket | 1 d | 2 h | 3 | 10% |
| Ticket | 3 d | 6 h | 1 | 10% |

- **Burn rate formula.** For budget fraction f, period P and window W, `B = f × P / W`.

**Consequences.**
- **What each window does.**
  - The long window keeps short spikes from paging. A 10-second total outage moves the 1-hour error ratio by less than 0.3%.
  - The short window lets an alert clear soon after recovery.
- **Time to page.** At high burn rates, a page arrives within minutes, not after the full long window. In Scenario B, at burn rate 150, the page arrives after about 7 to 8 minutes.
- **Time to clear.** A page clears only when every condition that triggered it has recovered. After a longer incident this can take up to about 30 minutes.

---

## D-28: SLO rule generation

**Context.** Each SLO turns into about thirty recording and alerting rules. Writing them by hand is error-prone. The rules must also be split between Prometheus and Thanos Ruler (D-22).

**Options considered.**
- Handwritten rules.
- The Sloth Kubernetes controller.
- The Sloth CLI in CI.
- Pyrra.

**Decision.**
- **Input.** SLOs are written as Sloth specification files.
- **Pipeline.** A GitHub Actions workflow:
  1. runs the Sloth CLI,
  2. splits the output into two `PrometheusRule` objects, by window length and by alert severity,
  3. labels each object for the engine that evaluates it,
  4. validates both with `promtool`,
  5. commits the result under `slo/rendered/`.
- **Delivery.** Argo CD applies the rendered files.

**Consequences.**
- Every rule change shows up as a readable diff in a pull request.
- The split is automated, so it cannot drift from the specification.
- The controller option was rejected because its generated rules never appear in Git, and it cannot do the split.

---

## D-29: Moving to another AWS account

**Context.** If the platform moves to another account, dashboards there must still show the history collected in this one.

**Decision.** Copy the data buckets, keeping the identity labels unchanged:
1. Destroy the cluster in the old account. Two Thanos Compactors must never work on the same data at the same time.
2. In the new account, apply `bootstrap` and `persistent`.
3. Add a bucket policy on each old bucket that lets a role in the new account read it.
4. Copy each bucket with `aws s3 sync` into the matching new bucket.
5. Keep the Thanos external labels (`cluster`, `env`) and the Loki and Tempo tenant IDs **the same** in the new account.
6. Apply `cluster` in the new account and bootstrap Argo CD.

**Consequences.**
- Thanos blocks, Loki chunks and Tempo blocks are plain files in object storage. They work in the new bucket without conversion.
- **Why labels matter.** If the labels changed, the old data would still be there, but dashboard filters would not match it and panels would show nothing.
- Steps 3 and 4 are scripted in `scripts/migrate-account.sh`.

---

## D-30: Alert delivery and runbooks

**Context.** An alert should reach the right people, at the right urgency, with a clear next step.

**Decision.**
- **Routing.** Alertmanager sends `severity=page` and `severity=ticket` alerts to two separate Slack channels.
- **Runbook link.** Every alert has a `runbook_url` annotation that points to a Markdown runbook under `runbooks/` in this repository.
- **Message content.** Each message shows the service, the SLO, the severity and the current burn rate.
- **Senders.** Both Prometheus and Thanos Ruler send to the same Alertmanager, which removes duplicate alerts coming from the two Prometheus replicas.

**Consequences.**
- Runbooks are reviewed and versioned with the code that raises the alerts.
- A wiki can replace the repository later by changing the base URL.

---

## D-31: Fault injection

**Context.** Scenario B needs a controlled 15% error rate in paymentservice.

**Options considered.**
- **Chaos Mesh.** It has no fault injection at the gRPC level.
- **Istio fault injection.** It would require adopting a whole service mesh.
- **A setting in the service code.**

**Decision.**
- **Setting.** Add a `FAULT_RATE` environment variable to paymentservice. That fraction of `Charge` calls returns gRPC `UNAVAILABLE`.
- **Change control.** The value is changed through Git, which also gives an audit trail of when the fault was on.

**Consequences.**
- Faults are exact and repeatable.
- The setting defaults to zero.

---

## D-32: Container image builds

**Context.** Seven services need code or build changes (D-15, D-16, D-31).

**Decision.**
- **What is built.** Only the changed services. GitHub Actions builds them and pushes them to ECR.
- **What is not.** The other services use the upstream public images.
- **Tags.** Images are tagged with the Git commit SHA.

**Consequences.**
- Fewer images to build, store and keep up to date.
- Image references are kept in the Kustomize overlay, so the registry address changes with the account (D-03).

---

## D-33: Autoscaling

**Context.** The platform must show that it handles changing load at both the pod and the node level, using the methods production teams use.

**Decision.**
- **CPU-based pod scaling.** HorizontalPodAutoscaler on CPU, using metrics-server.
- **Traffic-based pod scaling.** KEDA, scaling on request rate read from Prometheus.
- **Node scaling.** Karpenter, with consolidation enabled.
- **Disruption protection.** PodDisruptionBudgets on frontend, Prometheus and the Store Gateway.
- **Verification.** Both pod-scaling methods are tested and compared (Scenario C).

**Consequences.**
- **Why both methods.** CPU is a lagging and indirect signal of load. Request rate is closer to what users experience, which is why it is tested next to CPU.
- **One scaler per Deployment.** KEDA manages its own HPA, so a Deployment uses either a plain HPA or a KEDA `ScaledObject`, never both.
- **Why KEDA reads Prometheus.** It reads Prometheus directly, not through Thanos, so scaling does not depend on S3.

---

## D-34: Cost control and teardown

**Context.** The project runs on credits. When nobody is working, the bill should be close to zero, and a forgotten resource should be noticed quickly.

**Decision.**
- **What survives a session.** Only S3, ECR, IAM, the Route 53 zone, the certificate, SSM parameters and the budget.
- **Teardown script.** `down.sh` removes resources that controllers created and Terraform cannot see, before running `terraform destroy`. The order:
  1. Ingresses (the ALB and DNS records).
  2. PersistentVolumeClaims (the EBS volumes).
  3. Karpenter NodePools (the EC2 instances).
- **Teardown check.** `verify-teardown.sh` fails if any tagged billable resource remains.
- **Budget alert.** An AWS Budget with a daily alert, set so credits are not netted off.

**Consequences.**
- About $1 to $2 a month while idle.
- About $0.65 to $0.80 an hour while running.
- The teardown order is the most important operational procedure in the project. Skipping it can leave instances, volumes or a load balancer running without a cluster.
