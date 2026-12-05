# Learning Path

This document lists what to study for each build phase in [project-plan.md](project-plan.md). The approach is to learn while building. Each phase lists the topics it covers and a short preparation list to read **before** starting that phase. Everything else can be looked up when it comes up.

Each phase has five parts:

- **Kubernetes topics:** cluster skills exercised in the phase.
- **Observability and SRE topics:** monitoring and reliability concepts.
- **AWS and tooling topics:** cloud services and tools used.
- **Prepare before starting:** the minimum reading. Budget roughly 2 to 4 hours per phase.
- **Self-check:** questions to answer in your own words once the phase is done. They are also good practice for interviews.

## Before you start anything

These basics come up in every phase, so learn them first.

| Topic | Why it matters | Resource |
|---|---|---|
| Containers: images, layers, registries, what a container process is | Every build and debugging step assumes this | [Docker: Get started](https://docs.docker.com/get-started/) |
| Kubernetes core idea: desired state, controllers, Pods, Deployments, Services | The vocabulary of everything else | [Kubernetes Basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) |
| `kubectl` fluency: `get`, `describe`, `logs`, `exec`, `apply`, output formats, contexts | The main tool for every phase | [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) |
| AWS IAM: users vs roles, policies, trust policies, assuming a role | Identity questions come up in Phases 0, 2, 4 and 5 | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) |
| AWS VPC: subnets, route tables, NAT gateways, security groups | Needed to understand how nodes and load balancers connect | [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) |
| Terraform: providers, resources, variables, outputs, state, plan/apply | All AWS infrastructure is written in Terraform | [Terraform AWS tutorials](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) |
| Observability vocabulary: metrics, logs, traces; what a span is | Needed to follow the design | [OpenTelemetry: Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) |

Optional but useful throughout:
- The [CKA curriculum](https://github.com/cncf/curriculum) works as a checklist of cluster skills. This project covers most of it.
- [Killercoda](https://killercoda.com/) offers free browser-based Kubernetes scenarios for quick practice.

---

## Phase 0: Foundation

**Builds:** the Terraform state bucket, persistent resources (S3, ECR, IAM, Route 53, ACM, SSM, budget) and the CI image pipeline.

**Kubernetes topics:** none yet.

**Observability and SRE topics:** none yet.

**AWS and tooling topics:**
- Terraform remote state and locking; separating state by lifecycle
- S3 bucket security: Block Public Access, Object Ownership (ACLs disabled), default encryption, bucket policies
- Route 53 hosted zones and subdomain delegation with NS records
- ACM certificates and DNS validation
- IAM roles for GitHub Actions through OIDC federation
- ECR repositories and image tagging
- AWS Budgets and how credits affect what they report

**Prepare before starting:**
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3), including the section on state locking
- [Route 53: routing traffic for a subdomain](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/CreatingNewSubdomain.html)
- [GitHub Actions: configuring OpenID Connect in AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

**Further reading:**
- [Terraform module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [ACM DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

**Self-check:**
1. Why does the state bucket have its own Terraform root, and what happens if its state file is lost?
2. What exactly does the GitHub OIDC trust policy check before letting a workflow assume the role?
3. Why are the hosted zone and the certificate in `persistent` and not in `cluster`?

---

## Phase 1: Cluster and first deployment

**Builds:** VPC, EKS, the system node group, Karpenter (installed by hand) and Online Boutique (applied by hand).

**Kubernetes topics:**
- Cluster architecture: control plane components, kubelet, kube-proxy, CoreDNS
- Namespaces
- Pods, ReplicaSets, Deployments; rolling updates and rollbacks
- Services: ClusterIP, headless; how DNS names resolve
- ConfigMaps and environment variables
- Liveness, readiness and startup probes
- Resource requests and limits; QoS classes; what an OOMKill looks like
- Taints and tolerations; node selectors and node affinity
- Debugging: `kubectl describe`, events, `logs --previous`, `kubectl debug` with ephemeral containers, `port-forward`
- Karpenter: NodePools, EC2NodeClasses, how it reacts to pending pods

**Observability and SRE topics:** none yet. Watch how much you can and cannot see with `kubectl` alone. That gap is the reason for the later phases.

**AWS and tooling topics:**
- EKS architecture: managed control plane, managed node groups, add-ons
- EKS access entries (how IAM principals map to Kubernetes permissions)
- VPC CNI basics: pods receive VPC IP addresses
- Kustomize basics

**Prepare before starting:**
- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Resource management for pods](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Karpenter concepts](https://karpenter.sh/docs/concepts/)

**Further reading:**
- [Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Pod QoS classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Assigning pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Debugging running pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [EKS user guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [EKS Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html)
- [Karpenter getting started](https://karpenter.sh/docs/getting-started/)
- [Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [EKS Workshop](https://www.eksworkshop.com/): hands-on labs for most topics in this project

**Self-check:**
1. Walk through what happens between `kubectl apply` of a Deployment and a running container.
2. A pod is `Pending`. List the causes you would check, in order.
3. What is the difference between a readiness probe failing and a liveness probe failing?
4. Why can Karpenter not manage the nodes that run the Karpenter controller?
5. How does the frontend find `cartservice` by name?

---

## Phase 2: GitOps and platform services

**Builds:** Argo CD and the app-of-apps structure, the AWS Load Balancer Controller, ExternalDNS, External Secrets, KEDA, and namespace policies.

**Kubernetes topics:**
- ServiceAccounts
- RBAC: Roles, ClusterRoles, bindings, and `kubectl auth can-i`
- Pod Security Standards and Pod Security Admission labels on namespaces
- ResourceQuotas and LimitRanges
- Ingress resources and Ingress controllers
- Custom Resource Definitions and the operator pattern
- Helm: charts, values, releases

**Observability and SRE topics:**
- Change management: Git as the audit trail for every change in the cluster

**AWS and tooling topics:**
- Argo CD: Applications, sync, self-heal, pruning, sync waves, app-of-apps
- EKS Pod Identity; comparison with IRSA
- AWS Load Balancer Controller: IngressGroups, annotations, target types
- ExternalDNS ownership records
- External Secrets Operator with SSM Parameter Store

**Prepare before starting:**
- [Argo CD core concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/) and [getting started](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Argo CD cluster bootstrapping (app of apps)](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

**Further reading:**
- [Helm quickstart](https://helm.sh/docs/intro/quickstart/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) and [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [ResourceQuotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) and [LimitRanges](https://kubernetes.io/docs/concepts/policy/limit-range/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) and [the operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/)
- [ExternalDNS](https://kubernetes-sigs.github.io/external-dns/latest/)
- [External Secrets Operator: AWS Parameter Store](https://external-secrets.io/latest/provider/aws-parameter-store/)
- [IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html), for the comparison

**Self-check:**
1. Someone runs `kubectl edit` on a Deployment that Argo CD manages. What happens, and why?
2. How does a pod in this cluster receive AWS credentials without any keys being stored? Trace the full path.
3. Compare Pod Identity and IRSA. When would you still choose IRSA?
4. What does the `restricted` Pod Security level forbid, and why does it matter?
5. How does one ALB serve three hostnames?

---

## Phase 3: Metrics

**Builds:** kube-prometheus-stack with an HA Prometheus pair, Alertmanager and Grafana; `redis-cart` as a StatefulSet.

**Kubernetes topics:**
- StatefulSets: stable identity, ordered rollout, `volumeClaimTemplates`
- PersistentVolumes, PersistentVolumeClaims, StorageClasses, `WaitForFirstConsumer`, the EBS CSI driver
- PodDisruptionBudgets and voluntary disruptions; `kubectl drain`
- Pod anti-affinity and topology spread constraints across zones
- PriorityClasses and preemption
- DaemonSets (node-exporter)

**Observability and SRE topics:**
- Prometheus data model: metric types (counter, gauge, histogram), labels, cardinality
- PromQL basics: `rate`, `sum by`, `histogram_quantile`
- Pull-based scraping; ServiceMonitors and PodMonitors
- Recording rules and alerting rules
- USE method for resources; RED method and the four golden signals for services

**AWS and tooling topics:**
- EBS gp3 volumes; how a volume is tied to one AZ
- The Prometheus Operator and its custom resources

**Prepare before starting:**
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Prometheus overview](https://prometheus.io/docs/introduction/overview/) and [querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Google SRE book: Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/), for the four golden signals

**Further reading:**
- [Storage classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Disruptions and PodDisruptionBudgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Pod priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
- [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [kube-prometheus-stack chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [Prometheus histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [The RED method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- [The USE method](https://www.brendangregg.com/usemethod.html)

**Self-check:**
1. Why is Prometheus a StatefulSet and not a Deployment?
2. A StatefulSet pod is stuck `Pending` after its node was replaced. The volume is in `us-east-1a`. What is happening and how is it resolved?
3. You drain a node running one Prometheus replica. What stops the other replica from being evicted at the same time?
4. What is cardinality, and how can one label cause a Prometheus outage?
5. Why does `rate()` need a counter and not a gauge?

---

## Phase 4: Long-term storage

**Builds:** the Thanos sidecar, Querier, Store Gateway, Compactor and Ruler; Grafana connected to the Querier; the teardown and recreate durability test.

**Kubernetes topics:**
- Writing Deployments and StatefulSets from scratch (no Helm chart)
- Headless Services and DNS SRV records for discovering peers
- Sidecar containers
- Pod Identity in practice for an S3 client

**Observability and SRE topics:**
- The Prometheus TSDB: head block, WAL, 2-hour blocks, compaction
- Thanos architecture: Store API, external labels, deduplication, downsampling
- Where rules are evaluated, and why paging should not depend on object storage

**AWS and tooling topics:**
- S3 as a storage layer for time series
- S3 gateway endpoints

**Prepare before starting:**
- [Thanos getting started](https://thanos.io/tip/thanos/getting-started.md/)
- [Thanos design](https://thanos.io/tip/thanos/design.md/)
- [Thanos on EKS with S3 (AWS Open Source Blog)](https://aws.amazon.com/blogs/opensource/improving-ha-and-long-term-storage-for-prometheus-using-thanos-on-eks-with-s3)

**Further reading:**
- [Thanos Sidecar](https://thanos.io/tip/components/sidecar.md/)
- [Thanos Query](https://thanos.io/tip/components/query.md/)
- [Thanos Store](https://thanos.io/tip/components/store.md/)
- [Thanos Compact](https://thanos.io/tip/components/compact.md/)
- [Thanos Rule](https://thanos.io/tip/components/rule.md/)
- [kube-thanos](https://github.com/thanos-io/kube-thanos), reference manifests to compare against your own
- [Prometheus storage](https://prometheus.io/docs/prometheus/latest/storage/)

**Self-check:**
1. Explain the path of one sample from being scraped to being read from S3 two weeks later.
2. How does the Querier know which series from the two replicas are duplicates?
3. Why must only one Compactor run per bucket?
4. What data is lost when the cluster is destroyed, and why that amount?
5. What does downsampling make faster, and what does it not save?

---

## Phase 5: Tracing, logs and instrumentation

**Builds:** cert-manager, the OTel Operator, the agent and gateway collectors, Tempo, Loki, service-by-service instrumentation and NetworkPolicies.

**Kubernetes topics:**
- Admission webhooks (mutating and validating) and how the Operator rewrites pods
- Init containers and shared volumes
- cert-manager: Issuers, Certificates, webhook TLS
- DaemonSets in depth: one pod per node, `hostPath` access to log files, tolerations
- securityContext: capabilities, privileged containers, `shareProcessNamespace`
- Pod Security exceptions: scoping a privileged workload safely
- NetworkPolicies: default-deny, allowing namespace and pod traffic, DNS egress

**Observability and SRE topics:**
- Traces, spans, span kinds and attributes
- Context propagation: W3C Trace Context, baggage, B3
- Manual SDK instrumentation vs auto-instrumentation (agent, runtime hook, eBPF)
- OpenTelemetry Collector pipelines: receivers, processors, exporters, connectors
- Agent and gateway deployment patterns
- Semantic conventions, and why attribute names differ between libraries
- Structured logs and correlating logs with traces

**AWS and tooling topics:**
- Tempo and Loki on S3
- Testing Pod Identity support per component

**Prepare before starting:**
- [OpenTelemetry: traces](https://opentelemetry.io/docs/concepts/signals/traces/) and [context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/), including the [agent](https://opentelemetry.io/docs/collector/deployment/agent/) and [gateway](https://opentelemetry.io/docs/collector/deployment/gateway/) deployment patterns
- [OTel Operator: auto-instrumentation injection](https://opentelemetry.io/docs/platforms/kubernetes/operator/automatic/)
- [Dynamic admission control](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)

**Further reading:**
- [Init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [cert-manager docs](https://cert-manager.io/docs/)
- [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- Zero-code instrumentation per language:
  - [Java agent](https://opentelemetry.io/docs/zero-code/java/agent/)
  - [.NET](https://opentelemetry.io/docs/zero-code/dotnet/)
  - [Node.js](https://opentelemetry.io/docs/zero-code/js/)
  - [Go (eBPF)](https://opentelemetry.io/docs/zero-code/go/)
- Manual instrumentation per language:
  - [Go](https://opentelemetry.io/docs/languages/go/)
  - [Python](https://opentelemetry.io/docs/languages/python/)
  - [.NET](https://opentelemetry.io/docs/languages/dotnet/)
- [k8sattributes processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/k8sattributesprocessor)
- [filelog receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/filelogreceiver)
- [Tempo documentation](https://grafana.com/docs/tempo/latest/)
- [Loki documentation](https://grafana.com/docs/loki/latest/) and [sending OTLP to Loki](https://grafana.com/docs/loki/latest/send-data/otel/)
- [Online Boutique source](https://github.com/GoogleCloudPlatform/microservices-demo), the `src/` folder of this repository

**Self-check:**
1. What does the Operator's webhook change in a pod spec when it injects the Java agent? Show the diff.
2. Why can the Node.js and Java approaches not work for a compiled Go binary, and what does eBPF do differently?
3. Why did cartservice need a rebuild before it could be auto-instrumented?
4. How does the trace ID cross from a Go service to a .NET service over gRPC?
5. Why does the eBPF sidecar break the `restricted` Pod Security level, and how was the exception kept narrow?
6. After applying default-deny, the shop broke. How would you find which flow is missing?

---

## Phase 6: SLOs and alerting

**Builds:** span metrics, tail sampling, SLIs, Sloth specifications and the CI workflow, the split rule sets, Alertmanager routing to Slack, runbooks and the fault setting in paymentservice.

**Kubernetes topics:**
- PrometheusRule and AlertmanagerConfig custom resources
- Rolling out a configuration change through Git and Argo CD

**Observability and SRE topics:**
- SLIs, SLOs, SLAs, and the difference between them
- Error budgets and error budget policies
- Burn rate and multi-window, multi-burn-rate alerts
- Page vs ticket: what deserves to wake someone up
- Choosing good and bad events for gRPC and HTTP
- Why latency SLOs use ratios rather than percentiles
- Tail sampling vs head sampling
- Writing a runbook

**AWS and tooling topics:**
- Sloth specification format and CLI
- `promtool` for testing rules
- Alertmanager routing, grouping, inhibition and Slack receivers

**Prepare before starting** (the SRE chapters matter most for this project, so read them in full):
- [Google SRE book: Service level objectives](https://sre.google/sre-book/service-level-objectives/)
- [SRE Workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/). Work through the six iterations in order. The final one is the design used here.

**Further reading:**
- [Sloth documentation](https://sloth.dev/)
- [spanmetrics connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/connector/spanmetricsconnector)
- [tail sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)
- [OpenTelemetry: sampling](https://opentelemetry.io/docs/concepts/sampling/)
- [Prometheus recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Unit testing rules with promtool](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
- [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) and [its configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [gRPC status codes](https://grpc.io/docs/guides/status-codes/)
- Book: *Implementing Service Level Objectives*, Alex Hidalgo (O'Reilly)

**Self-check:**
1. Derive the 14.4 burn-rate threshold from first principles.
2. A 10-second outage returns 100% errors. Why does it not page?
3. In Scenario B, why does the page arrive in about 7 minutes and not after an hour?
4. After the fault is removed, why can the page stay active for up to 30 minutes?
5. Why are page alerts evaluated in Prometheus and ticket alerts in Thanos Ruler?
6. Why must span metrics be computed before tail sampling?
7. Should `INVALID_ARGUMENT` count against paymentservice's availability? Defend your answer.

---

## Phase 7: Dashboards and drill-down

**Builds:** the Platform Overview dashboard, per-team RED dashboards, error-budget panels, and links from metrics to traces to logs.

**Kubernetes topics:**
- ConfigMaps as a delivery mechanism (Grafana dashboard sidecar)

**Observability and SRE topics:**
- Dashboard design: who it is for, what question each panel answers
- Exemplars
- Correlation between signals; reducing mean time to resolution
- Grafana variables and templating

**AWS and tooling topics:**
- Grafana provisioning
- Tempo and Loki data source links

**Prepare before starting:**
- [Grafana dashboard best practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Exemplars](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/)

**Further reading:**
- [Grafana provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
- [Tempo data source: trace to logs](https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/)
- [Loki data source: derived fields](https://grafana.com/docs/grafana/latest/datasources/loki/configure-loki-data-source/)
- Book: *Observability Engineering*, Charity Majors, Liz Fong-Jones and George Miranda (O'Reilly)

**Self-check:**
1. Who is the Platform Overview board for, and what should they be able to decide from it in ten seconds?
2. Walk from a latency spike to the log line that explains it. Which link performs each step?
3. Why are dashboards kept in Git and not edited in the UI?

---

## Phase 8: Autoscaling

**Builds:** HPA on CPU, KEDA on request rate, Karpenter scale-out and consolidation, and the Scenario C tests.

**Kubernetes topics:**
- HorizontalPodAutoscaler: the metrics API, target utilisation, stabilisation windows, scaling policies
- metrics-server and the resource metrics pipeline
- External and custom metrics
- KEDA ScaledObjects and how KEDA manages its own HPA
- Karpenter in depth: bin packing, consolidation, disruption budgets, Spot interruption handling
- How requests drive both HPA calculations and scheduling
- PodDisruptionBudgets under real churn
- Kubernetes Jobs, if Locust runs in distributed mode

**Observability and SRE topics:**
- Capacity planning and headroom
- Watching autoscaling: replica counts, pending pods, node count, latency during scale events
- Load testing practice: ramp, hold, recover

**AWS and tooling topics:**
- EC2 Spot: capacity pools, interruption notices, allocation strategies
- AWS Fault Injection Service (stretch)
- Locust load shapes and distributed mode

**Prepare before starting:**
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) and the [HPA walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [KEDA concepts](https://keda.sh/docs/latest/concepts/) and the [Prometheus scaler](https://keda.sh/docs/latest/scalers/prometheus/)
- [Karpenter disruption](https://karpenter.sh/docs/concepts/disruption/)

**Further reading:**
- [Karpenter NodePools](https://karpenter.sh/docs/concepts/nodepools/)
- [EKS Best Practices: Karpenter](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)
- [EC2 Spot interruptions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html)
- [AWS FIS: Spot interruption action](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html)
- [Locust: running distributed](https://docs.locust.io/en/stable/running-distributed.html) and [custom load shapes](https://docs.locust.io/en/stable/custom-load-shape.html)

**Self-check:**
1. Show the HPA formula and calculate the desired replica count for one moment from your test.
2. Why did KEDA on request rate react earlier than HPA on CPU?
3. Why can a plain HPA and a KEDA ScaledObject not target the same Deployment?
4. Explain the sequence from "500 users" to "new node ready" with approximate timings.
5. During consolidation, what stopped Karpenter from removing a node too early?
6. What happens between a Spot interruption notice and the instance being reclaimed?

---

## Phase 9: Operations and stretch goals

**Builds:** the account move rehearsal, the HA test, and optionally an EKS upgrade, single sign-on and Spot interruption tests.

**Kubernetes topics:**
- Cluster upgrades: version skew policy, deprecated APIs, the order (control plane, add-ons, nodes)
- Node rotation with Karpenter drift
- OIDC single sign-on for Grafana, and for Argo CD through Dex

**Observability and SRE topics:**
- Disaster recovery and restore testing
- Running a game day; writing a post-incident review

**AWS and tooling topics:**
- Cross-account S3 access and bucket policies
- EKS version lifecycle and upgrade insights

**Prepare before starting:**
- [EKS version lifecycle](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [Updating an EKS cluster](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [EKS Best Practices: cluster upgrades](https://docs.aws.amazon.com/eks/latest/best-practices/cluster-upgrades.html)

**Further reading:**
- [Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/)
- [Deprecated API migration guide](https://kubernetes.io/docs/reference/using-api/deprecation-guide/)
- [Karpenter drift](https://karpenter.sh/docs/concepts/disruption/#drift)
- [Argo CD SSO with Dex](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)
- [Grafana GitHub OAuth](https://grafana.com/docs/grafana/latest/setup-grafana/configure-security/configure-authentication/github/)
- [Google SRE book: Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

**Self-check:**
1. Describe the steps and risks of upgrading this cluster by one minor version.
2. What would break if the Thanos external labels changed during the account move?
3. Write a short post-incident review for the Scenario B fault as if it were real.

---

## Reference shelf

Books worth having throughout the project:

| Book | Use |
|---|---|
| *Kubernetes Up & Running*, Burns, Beda, Hightower and Evenson (O'Reilly) | Core Kubernetes concepts, readable end to end |
| *Production Kubernetes*, Rosso, Lander, Brand and Harris (O'Reilly) | Platform design decisions, similar to the ones in this project |
| *Site Reliability Engineering* and *The Site Reliability Workbook* (Google, free at [sre.google/books](https://sre.google/books/)) | SLOs, alerting, incident response |
| *Implementing Service Level Objectives*, Alex Hidalgo (O'Reilly) | SLO practice in depth |
| *Observability Engineering*, Majors, Fong-Jones and Miranda (O'Reilly) | Observability concepts and culture |
