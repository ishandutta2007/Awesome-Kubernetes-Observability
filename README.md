# Awesome-Kubernetes-Observability

# Top Kubernetes Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cluster Monitoring, Cost Allocation & Self-Hosted Observability Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Kubernetes Observability**. These tools help platform teams understand what is happening inside their clusters—pod health, resource consumption, application performance, cost allocation, and incident root cause—without manually stitching together `kubectl`, Prometheus queries, and cloud billing exports.

**Examples** include Dynatrace, Datadog, Komodor, Groundcover, Sysdig, Grafana Cloud, New Relic, Kubecost, Cast AI, Lens, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the agent, cost, and IDE layers**. **Kubecost** (now IBM Kubecost) is the established open-source Kubernetes cost monitoring tool—free to install, unlimited clusters up to 250 cores, 15-day retention, and CSP bill reconciliation . **HolmesGPT** is a CNCF sandbox SRE agent—open-source AI for investigating production incidents with read-only access and RBAC respect . **Lens** was the most popular open-source Kubernetes IDE (5M+ downloads, 250K+ users) before Mirantis retired the open-source edition; **Freelens** continues independently . The gap versus SaaS is **managed scale and agentic operations**—Komodor's Agentic Operations Platform combines AI SRE, cost optimization, and governance with per-agent budgets and human approval gates , while Groundcover provides eBPF-based observability with data stored entirely in your environment .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace](https://www.dynatrace.com/)**  
  **Commitment-based platform pricing with Kubernetes Platform Monitoring**—**$0.002 per pod-hour** (independent of pod size, CPU, or container count) . **Pod-hours included with Full-Stack Monitoring** on host-based pricing—pods on Full-Stack hosts consume no additional Kubernetes Platform Monitoring charges . **Billing granularity**: 15-minute intervals—pods monitored for fewer than 15 minutes round up . **Events**: Kubernetes warning events included under fair use (~60 events per pod-hour) . **Best for**: Dynatrace customers wanting Kubernetes visibility within a unified platform commitment—accepting pod-hour billing for non-Full-Stack pods.

- **[Datadog](https://www.datadoghq.com/)**  
  **Cloud Cost Only mode for Kubernetes cost allocation without full monitoring**—Agents report only what Cloud Cost Management needs for container cost allocation, persistent volume allocation, and rightsizing recommendations . **Critical billing nuance**: Hosts and containers in this mode are **not billed for Infrastructure Monitoring or Container Monitoring**—but cloud/virtualization integrations (AWS, Azure, GCP, vSphere, Proxmox, Nutanix) can still bill discovered VMs as infrastructure hosts even if their Agent runs in Cloud Cost Only mode . **Requirements**: Cloud Cost Management Enterprise plan; AWS/Azure/GCP costs configured in CCM . **Best for**: organizations wanting Kubernetes cost allocation without paying for full infrastructure monitoring—accepting integration-discovery billing caveats.

- **[Komodor](https://www.komodor.com/)**  
  **Agentic Operations Platform**—priced by **platform fee plus actual AI token usage**; dynamic environments don't move price on their own—what drives cost is how much agents actually run . **Three solution modules**: **AI SRE** (incident management, alert intelligence, proactive reliability), **Cost Optimization** (Kubernetes, cloud, observability, tokenomics), and **AI Software Operations** (change intelligence, CI/CD health, production readiness) . **Governance**: per-agent RBAC, human approval for risky actions, per-agent spend budgets, full audit trail, guardrails against prompt injection and secret leakage . **Deployment**: runs wherever production runs—Komodor Cloud, your Kubernetes, cloud on-prem, or air-gapped clusters; control plane can run in your VPC . **Best for**: teams wanting governed AI agents for Kubernetes operations—accepting token-usage-based cost variability.

- **[Groundcover](https://www.groundcover.com/)**  
  **eBPF-based observability with data stored in your environment**—**Enterprise plan at $30 per node/host per month** . **Pricing decouples data volumes from cost**—based on node count plus backend hosting costs . **Data collected**: logs, application metrics, infrastructure metrics, traces, and Kubernetes events—all via kernel-level eBPF sensor . **Storage**: ClickHouse and VictoriaMetrics inside your environment; optional S3 offload for long-term retention . **Requirement**: Linux Kubernetes cluster (eBPF limitation) . **Best for**: teams wanting eBPF observability with data sovereignty—accepting node-based pricing and Linux-only clusters.

- **[Sysdig](https://sysdig.com/)**  
  **CNAPP and cloud-native monitoring with host-based or time-series licensing**—Kubernetes and container monitoring, managed Prometheus, cost optimization, and cloud service monitoring (EKS, GKE, AKS) . **CNAPP**: vulnerability management (agent-based and agentless), detection and response (containers, Kubernetes, Linux/Windows, serverless, cloud logs), posture and permissions management (CSPM, CIEM, compliance, IaC security) . **Licensing**: host-based for CNAPP and detection/response; host-based or time-series for cloud-native monitoring . **Best for**: security and platform teams wanting CNAPP and monitoring in one platform—accepting host-based licensing.

- **[Grafana Cloud](https://grafana.com/)**  
  **Kubernetes Monitoring with host-hours and container-hours pricing**—**$0.01 per active host hour** (max $7.20/month if active entire month) and **$0.000694 per active container hour** (max $0.50/month) . **Billing begins after one minute of activity**—15-minute initial charge plus active minutes . **What counts as a host**: Kubernetes node as reported by `kube-state-metrics`—pods are not hosts . **What is not Kubernetes Monitoring usage**: integrations like Nginx, applications monitored by Application Observability, Frontend Observability . **Credits**: 1 billable series per active host hour and 0.10 billable series per active container hour applied to monthly invoice . **Best for**: Grafana-centric teams wanting Kubernetes monitoring with granular host/container-hour billing—accepting that pods don't count as hosts.

- **[New Relic](https://newrelic.com/)**  
  **eBPF-based Kubernetes monitoring with OpenTelemetry-first approach**—**eAPM** (no-code eBPF) captures application performance without modifying code or per-service agents . **Free tier**: **100 GB/month ingest**, one full platform user, unlimited basic users . **Paid ingest**: **$0.40/GB** (original) or **$0.60/GB** (Data Plus); EU data residency adds $0.05/GB . **Pipeline Control**: rules-based telemetry filtering to drop noise before ingest—primary cost lever for high-volume container environments . **User pricing**: Full platform **$99/user on Standard** (first user $10), **$349/user annually on Pro**; Pro/Enterprise can opt for full consumption pricing with no user licenses . **Best for**: teams wanting eBPF Kubernetes monitoring with OpenTelemetry compatibility and a generous free tier.

- **[Cast AI (CAST RADAR)](https://cast.ai/)**  
  **Kubernetes cost and reliability metrics with MCP server for AI agents**—shows cost per cluster/namespace/workload next to throughput, error rate, and latency (P50/P95/P99) . **Modeled data ledger**: applies pricing, allocation groups (team/product/environment), compares periods, detects anomalies . **Savings simulation**: estimates bin packing, Spot, and workload autoscaling savings before changes . **MCP server**: agents answer cost and health questions using modeled data—not raw `kubectl` collection . **Pricing**: **Free below 250 average vCPUs**; **Team $499/month** (400–900 vCPUs); **Scale $699/month** (900–1,500 vCPUs)—unlimited clusters on every plan . **Best for**: teams wanting AI-agent-accessible Kubernetes cost and reliability data with flat monthly pricing—accepting vCPU-based tiers.

- **[Lens (Mirantis)](https://k8slens.dev/)**  
  **Desktop Kubernetes IDE**—was the most popular open-source Kubernetes IDE with **5M+ downloads, 250K+ users, 15.5K GitHub stars** . **Critical status**: **Mirantis retired the former open-source edition**; **Freelens continues independently from Open Lens** . **Premium features**: multi-window workspace, cloud cluster discovery (EKS/GKE/AKS), GitOps (Argo CD, Argo Rollouts, Flux CD), autoscaling inspection (HPA, KEDA, Karpenter), cost monitoring, security center (Trivy Operator), Lens MCP Server, and AI access to the Lens interface . **Best for**: developers wanting a desktop Kubernetes IDE—verify licensing and Freelens continuity before committing.

## Open-Source GitHub Projects

- **[Kubecost (IBM Kubecost)](https://github.com/opencost/opencost)**  
  **Open-source Kubernetes cost monitoring**—began as an open-source project to give engineering teams visibility into Kubernetes costs . **Foundations tier**: **always free**, unlimited clusters up to **250 cores**, **15-day metric retention**, unlimited users, EKS/AKS/GKE/on-prem support, CSP bill reconciliation, cost optimization insights and automation, community support . **Self-hosted paid tier**: unlimited clusters at any scale, unlimited retention, custom pricing, RBAC, Enterprise integrations, GPU optimization, Resource Quota automations, dedicated support . **SaaS tier**: Kubecost-managed updates, HA/DR, bring-your-own-identity-provider, automated scaling . **Best for**: teams wanting free Kubernetes cost visibility up to 250 cores—with paid tiers for scale and retention.

- **[HolmesGPT](https://github.com/robusta-dev/holmesgpt)**  
  **CNCF sandbox SRE agent**—open-source AI agent for investigating production incidents and finding root causes . **Read-only by design**: respects RBAC permissions—safe to run in production . **Deep integrations**: Prometheus, Grafana, Datadog, Kubernetes, Loki, Elasticsearch/OpenSearch, AWS, Azure, GCP, Kafka, MongoDB Atlas, New Relic, Sentry, Splunk, and any REST API . **Bidirectional alert integrations**: fetch alerts from AlertManager, PagerDuty, OpsGenie, or Jira—write findings back . **Any LLM provider**: OpenAI, Anthropic, Azure, Bedrock, Gemini . **Operator mode**: run investigations on a schedule as a Kubernetes operator . **Best for**: teams wanting an open-source AI SRE agent for Kubernetes incident investigation—accepting read-only scope.

### Additional Strong Open-Source Options

- **OpenCost** — The open-source cost monitoring engine underlying Kubecost—CNCF sandbox project for real-time Kubernetes cost allocation. **Best for**: teams wanting the raw cost allocation engine without Kubecost's UI and paid tiers.
- **Freelens** — Independent fork continuing the Lens open-source IDE after Mirantis retired the former open-source edition . **Best for**: developers wanting the Lens experience with open-source continuity—verify maintenance activity before adopting.

**Frameworks for building custom systems**: For **free Kubernetes cost monitoring up to 250 cores**, **Kubecost Foundations** provides CSP bill reconciliation and optimization insights . For **open-source AI incident investigation with read-only access**, **HolmesGPT** integrates with Prometheus, Grafana, Datadog, Kubernetes, and any REST API . For **a desktop Kubernetes IDE**, **Freelens** continues the Lens open-source lineage—verify maintenance activity . **No open-source project matches Komodor's governed agentic operations platform** with per-agent budgets, human approval gates, and token-usage-based pricing  or **Groundcover's eBPF observability with data stored entirely in your environment** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Kubecost Foundations is free up to 250 cores**: Unlimited clusters, 15-day retention, and CSP bill reconciliation are included at no cost—beyond 250 cores requires a paid self-hosted or SaaS tier .
- **Lens open-source edition was retired**: Mirantis retired the former open-source edition; **Freelens continues independently** . Verify licensing, maintenance, and feature parity before adopting Lens for production workflows.
- **Datadog Cloud Cost Only mode has integration billing caveats**: Agents in Cloud Cost Only mode are not billed for Infrastructure/Container Monitoring—but **cloud and virtualization integrations** can still bill discovered VMs as infrastructure hosts even if their Agent runs in Cloud Cost Only mode . Exclude those VMs from integration host collection to avoid unexpected charges.
- **Dynatrace pod-hour billing rounds up**: Billing granularity is **15-minute intervals**—pods monitored for fewer than 15 minutes round up . Pods on Full-Stack monitored hosts are included at no additional charge .
- **Grafana Cloud pods are not hosts**: Billing is per **active host hour** (Kubernetes node) and **active container hour**—pods do not count as hosts . Billing begins after **one minute of activity** with a 15-minute initial charge .
- **Komodor cost scales with agent execution, not infrastructure size**: Platform fee plus **actual AI token usage**—dynamic environments don't move price on their own; what drives cost is how much agents actually run .
- **Groundcover requires Linux**: eBPF sensor can only be deployed on Kubernetes clusters running on Linux .
- **Cast AI CAST RADAR free below 250 vCPUs**: Team at **$499/month** for 400–900 vCPUs; Scale at **$699/month** for 900–1,500 vCPUs—unlimited clusters on every plan .

---

**Made for platform engineers, SREs, and FinOps teams evaluating Kubernetes observability and cost monitoring infrastructure.**  
Let's make Kubernetes observability choices more open, pricing-aware, and honestly scoped.
