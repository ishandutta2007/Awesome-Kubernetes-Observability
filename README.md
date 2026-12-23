# Awesome-Kubernetes-Observability

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Kubernetes-Observability/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Kubernetes-Observability?style=social" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Kubernetes-Observability/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Kubernetes-Observability?style=social" alt="Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Kubernetes-Observability/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Kubernetes-Observability?style=flat-square" alt="Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Kubernetes-Observability/pulls"><img src="https://img.shields.io/github/issues-pr/ishandutta2007/Awesome-Kubernetes-Observability?style=flat-square" alt="Pull Requests" /></a>
  <img src="https://img.shields.io/badge/Last%20Updated-March%202026-blue?style=flat-square" alt="Last Updated" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🎯 Top Kubernetes Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cluster Monitoring, Cost Allocation & Self-Hosted Observability Stacks*  

**Last updated: March 2026**

---

## 📊 Sector Overview & Market Dynamics

The **Kubernetes Observability market** is estimated at **$3.2B–$4.5B ARR (2025)**, growing ~25% YoY as platform teams consolidate tooling. The sector is **moderately concentrated**: the top 4 vendors (Datadog, Dynatrace, New Relic, Grafana Labs) capture ~55% of enterprise spend, but a long tail of specialized players (cost, eBPF, AI agents) prevents a winner-take-all dynamic—buyers typically assemble 2–3 tools for coverage.

---

## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support)
- [Star History](#star-history)

---

## ☁️ SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|-------------------|----------------------------------|-------------|
| **[Datadog](https://www.datadoghq.com/)** | **$23/host/mo** (Infrastructure Pro) + **$31/host/mo** (APM) + **$0.10/GB/mo** (Logs) | **14-day free trial**; Free tier: 5 hosts, 1M custom metrics, 10 custom dashboards | **$2.1B ARR (2024)** • **$38B market cap** | Cloud Cost Only mode for Kubernetes cost allocation without full monitoring—Agents report only what CCM needs for container cost allocation, PV allocation, and rightsizing. Critical nuance: hosts/containers in this mode not billed for Infra/Container Monitoring, but cloud integrations (AWS/Azure/GCP/vSphere) can still bill discovered VMs as infra hosts. Requires CCM Enterprise plan. Best for: orgs wanting K8s cost allocation without full monitoring—accepting integration-discovery billing caveats. |
| **[Dynatrace](https://www.dynatrace.com/)** | **$0.002/pod-hour** (K8s Platform Monitoring) ≈ **$1.44/pod/mo** (24/7) | **15-day free trial**; No permanent free tier | **$1.4B ARR (2024)** • **$12B market cap** | Commitment-based platform pricing with Kubernetes Platform Monitoring—$0.002 per pod-hour (independent of pod size/CPU/containers). Pod-hours included with Full-Stack Monitoring on host-based pricing. Billing granularity: 15-min intervals (pods <15 min round up). Events: K8s warning events included under fair use (~60 events/pod-hour). Best for: Dynatrace customers wanting K8s visibility within unified platform—accepting pod-hour billing for non-Full-Stack pods. |
| **[New Relic](https://newrelic.com/)** | **$0.40/GB** (Original ingest) or **$0.60/GB** (Data Plus); **$99/user/mo** Standard (1st user $10) | **Forever free**: **100 GB/mo ingest**, 1 full platform user, unlimited basic users | **$1.0B ARR (2024)** • **$5.5B market cap** | eBPF-based K8s monitoring with OpenTelemetry-first approach—eAPM (no-code eBPF) captures app performance without code changes. Pipeline Control: rules-based telemetry filtering to drop noise before ingest. User pricing: $349/user/yr Pro; Pro/Enterprise can opt for full consumption pricing. Best for: teams wanting eBPF K8s monitoring with OTel compatibility and generous free tier. |
| **[Grafana Cloud](https://grafana.com/)** | **$0.01/active host-hour** (max $7.20/mo/host) + **$0.000694/active container-hour** (max $0.50/mo/container) | **Forever free**: **50 GB logs/mo**, **10k series Prometheus**, **50 GB traces/mo**, 3 users, 14-day retention | **$180M ARR (2024)** • **$6B valuation (2024)** | K8s Monitoring with host-hour/container-hour pricing. Billing begins after 1 min activity (15-min initial charge). Host = K8s node per `kube-state-metrics` (pods ≠ hosts). Credits: 1 billable series/host-hour, 0.10/container-hour applied to invoice. Best for: Grafana-centric teams wanting granular host/container-hour billing—accepting pods don't count as hosts. |
| **[Sysdig](https://sysdig.com/)** | **~$2,500–$3,000/host/yr** (CNAPP) • **~$1,500–$2,000/host/yr** (Monitoring) | **30-day free trial**; No permanent free tier | **$200M+ ARR (est. 2024)** • **$2.5B valuation (2022)** | CNAPP + cloud-native monitoring with host-based or time-series licensing. K8s/container monitoring, managed Prometheus, cost optimization, cloud service monitoring (EKS/GKE/AKS). CNAPP: vuln mgmt (agent/agentless), detection/response, CSPM/CIEM/compliance/IaC security. Best for: security + platform teams wanting CNAPP + monitoring in one platform—accepting host-based licensing. |
| **[Groundcover](https://www.groundcover.com/)** | **$30/node/mo** (Enterprise) | **14-day free trial**; No permanent free tier | **$50M+ ARR (est. 2024)** • **$300M+ valuation (2023)** | eBPF-based observability with data stored in your environment. Pricing decouples data volumes from cost—based on node count + backend hosting. Data: logs, app metrics, infra metrics, traces, K8s events via kernel eBPF sensor. Storage: ClickHouse + VictoriaMetrics in your env; optional S3 offload. Requires Linux K8s (eBPF limitation). Best for: teams wanting eBPF observability with data sovereignty—accepting node-based pricing + Linux-only. |
| **[Komodor](https://www.komodor.com/)** | **Platform fee (~$2,000–$5,000/mo)** + **AI token usage** (per-model pricing) | **14-day free trial**; No permanent free tier | **$30M+ ARR (est. 2024)** • **$200M+ valuation (2023)** | Agentic Operations Platform—priced by platform fee + actual AI token usage. Three modules: AI SRE (incident mgmt, alert intelligence), Cost Optimization (K8s, cloud, observability, tokenomics), AI Software Ops (change intelligence, CI/CD health). Governance: per-agent RBAC, human approval, per-agent spend budgets, audit trail. Runs anywhere: Komodor Cloud, your K8s, on-prem, air-gapped. Best for: teams wanting governed AI agents for K8s ops—accepting token-usage cost variability. |
| **[Cast AI (CAST RADAR)](https://cast.ai/)** | **Free <250 avg vCPUs** • **Team $499/mo** (400–900 vCPUs) • **Scale $699/mo** (900–1,500 vCPUs) | **Forever free**: **<250 average vCPUs**, unlimited clusters | **$40M+ ARR (est. 2024)** • **$300M+ valuation (2023)** | K8s cost + reliability metrics with MCP server for AI agents. Shows cost per cluster/namespace/workload next to throughput, error rate, latency (P50/P95/P99). Modeled data ledger: applies pricing, allocation groups, compares periods, detects anomalies. Savings simulation: bin packing, Spot, workload autoscaling. Best for: teams wanting AI-agent-accessible K8s cost/reliability data with flat monthly pricing—accepting vCPU-based tiers. |
| **[Lens (Mirantis)](https://k8slens.dev/)** | **Free (Freelens)** • **Lens Pro: $199/yr/user** (teams) • **Enterprise: custom** | **Forever free**: **Freelens** (open-source fork, full IDE) | **Mirantis: $100M+ ARR** • **$500M+ valuation (2022)** | Desktop K8s IDE—was most popular OSS K8s IDE (5M+ downloads, 250K+ users, 15.5K ⭐). Mirantis retired OSS edition; Freelens continues independently. Premium: multi-window workspace, cloud cluster discovery (EKS/GKE/AKS), GitOps (Argo CD/Flux), autoscaling inspection (HPA/KEDA/Karpenter), cost monitoring, security center (Trivy), Lens MCP Server, AI access. Best for: developers wanting desktop K8s IDE—verify licensing + Freelens continuity. |

> **Sorting**: Table sorted by **Company Size (Revenue/Valuation) descending** — largest vendors first.

---

## 🔓 Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[opencost/opencost](https://github.com/opencost/opencost)** | <a href="https://github.com/opencost/opencost/stargazers"><img src="https://img.shields.io/github/stars/opencost/opencost?style=social&color=white" alt="Stars" /></a> | **Open-source Kubernetes cost monitoring** (CNCF Sandbox)—real-time cost allocation, Kubecost's engine. Foundations tier: always free, unlimited clusters up to 250 cores, 15-day retention, unlimited users, CSP bill reconciliation, optimization insights. Best for: teams wanting raw cost allocation engine without Kubecost's UI/paid tiers. |
| **[robusta-dev/holmesgpt](https://github.com/robusta-dev/holmesgpt)** | <a href="https://github.com/robusta-dev/holmesgpt/stargazers"><img src="https://img.shields.io/github/stars/robusta-dev/holmesgpt?style=social&color=white" alt="Stars" /></a> | **CNCF Sandbox SRE agent**—open-source AI for investigating production incidents, read-only by design (respects RBAC). Integrations: Prometheus, Grafana, Datadog, K8s, Loki, Elasticsearch, AWS/Azure/GCP, Kafka, MongoDB Atlas, New Relic, Sentry, Splunk, any REST API. Bidirectional alerts: fetch from AlertManager/PagerDuty/OpsGenie/Jira, write findings back. Any LLM: OpenAI, Anthropic, Azure, Bedrock, Gemini. Operator mode: scheduled investigations as K8s operator. Best for: teams wanting open-source AI SRE agent for K8s incident investigation. |
| **[freelensapp/freelens](https://github.com/freelensapp/freelens)** | <a href="https://github.com/freelensapp/freelens/stargazers"><img src="https://img.shields.io/github/stars/freelensapp/freelens?style=social&color=white" alt="Stars" /></a> | **Independent fork of Lens**—continuing the open-source K8s IDE after Mirantis retired the OSS edition. Full desktop IDE: multi-cluster, resource browser, Helm charts, logs, terminal, metrics, extensions. Best for: developers wanting Lens experience with OSS continuity—verify maintenance activity. |
| **[grafana/k6](https://github.com/grafana/k6)** | <a href="https://github.com/grafana/k6/stargazers"><img src="https://img.shields.io/github/stars/grafana/k6?style=social&color=white" alt="Stars" /></a> | **Modern load testing for K8s**—scriptable in JS/TS, integrates with Grafana Cloud, CI/CD pipelines. Run as K8s job/operator for distributed testing. Best for: teams needing K8s-native performance/load testing with observability integration. |
| **[prometheus-operator/prometheus-operator](https://github.com/prometheus-operator/prometheus-operator)** | <a href="https://github.com/prometheus-operator/prometheus-operator/stargazers"><img src="https://img.shields.io/github/stars/prometheus-operator/prometheus-operator?style=social&color=white" alt="Stars" /></a> | **Kubernetes-native Prometheus management**—CRDs for Prometheus, Alertmanager, ServiceMonitor, PodMonitor, Rule. Enables GitOps for monitoring stack. Best for: teams running Prometheus on K8s wanting declarative, operator-driven management. |
| **[jaegertracing/jaeger](https://github.com/jaegertracing/jaeger)** | <a href="https://github.com/jaegertracing/jaeger/stargazers"><img src="https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white" alt="Stars" /></a> | **CNCF Graduated distributed tracing**—collect, store, query traces. K8s operator, OpenTelemetry collector integration, supports Cassandra/Elasticsearch/Kafka backends. Best for: teams needing end-to-end request tracing across microservices on K8s. |
| **[fluent/fluent-bit](https://github.com/fluent/fluent-bit)** | <a href="https://github.com/fluent/fluent-bit/stargazers"><img src="https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white" alt="Stars" /></a> | **CNCF Graduated log processor/forwarder**—lightweight, high-performance, K8s DaemonSet deployment. 50+ outputs (Loki, Elasticsearch, CloudWatch, Splunk, etc.). Best for: teams needing unified log collection/routing from K8s to any backend. |
| **[kubernetes-sigs/kubecost](https://github.com/kubernetes-sigs/kubecost)** | <a href="https://github.com/kubernetes-sigs/kubecost/stargazers"><img src="https://img.shields.io/github/stars/kubernetes-sigs/kubecost?style=social&color=white" alt="Stars" /></a> | **Kubecost CLI/tools**—cost allocation, optimization recommendations, budget alerts. Integrates with OpenCost. Best for: teams wanting programmatic cost analysis + CLI workflows. |
| **[thanos-io/thanos](https://github.com/thanos-io/thanos)** | <a href="https://github.com/thanos-io/thanos/stargazers"><img src="https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white" alt="Stars" /></a> | **CNCF Graduated Prometheus HA/long-term storage**—global query, downsampling, object storage (S3/GCS/Azure). Best for: teams needing multi-cluster Prometheus federation + infinite retention. |
| **[cortexproject/cortex](https://github.com/cortexproject/cortex)** | <a href="https://github.com/cortexproject/cortex/stargazers"><img src="https://img.shields.io/github/stars/cortexproject/cortex?style=social&color=white" alt="Stars" /></a> | **Horizontally scalable Prometheus**—multi-tenant, long-term storage, ruler/alertmanager. Best for: teams needing SaaS-grade Prometheus at scale (used by Grafana Cloud). |
| **[victoriametrics/victoriametrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** | <a href="https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers"><img src="https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white" alt="Stars" /></a> | **Fast, cost-effective Prometheus-compatible TSDB**—single-node + cluster, 10x compression, PromQL + MetricsQL. Best for: teams wanting high-performance, low-cost metrics storage for K8s. |
| **[grafana/loki](https://github.com/grafana/loki)** | <a href="https://github.com/grafana/loki/stargazers"><img src="https://img.shields.io/github/stars/grafana/loki?style=social&color=white" alt="Stars" /></a> | **CNCF Graduated log aggregation**—Prometheus-inspired labels, object storage, Grafana-native. Best for: teams wanting lightweight, cost-effective log storage alongside Prometheus metrics. |
| **[open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector)** | <a href="https://github.com/open-telemetry/opentelemetry-collector/stargazers"><img src="https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white" alt="Stars" /></a> | **CNCF Graduated telemetry pipeline**—vendor-neutral receive/process/export for traces, metrics, logs. K8s DaemonSet/Deployment/Operator. Best for: teams standardizing on OTel for observability data collection. |

> **Sorting**: Table sorted by **GitHub_Stars (descending)** — most popular first.  
> **Badge**: Each Stars_Badge links to the project's stargazers page. Style: `social`, Color: `white`.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Kubecost Foundations is free up to 250 cores**: Unlimited clusters, 15-day retention, and CSP bill reconciliation included at no cost—beyond 250 cores requires paid self-hosted or SaaS tier.
- **Lens open-source edition was retired**: Mirantis retired the former open-source edition; **Freelens continues independently**. Verify licensing, maintenance, and feature parity before adopting Lens for production workflows.
- **Datadog Cloud Cost Only mode has integration billing caveats**: Agents in Cloud Cost Only mode are not billed for Infrastructure/Container Monitoring—but **cloud and virtualization integrations** can still bill discovered VMs as infrastructure hosts even if their Agent runs in Cloud Cost Only mode. Exclude those VMs from integration host collection to avoid unexpected charges.
- **Dynatrace pod-hour billing rounds up**: Billing granularity is **15-minute intervals**—pods monitored for fewer than 15 minutes round up. Pods on Full-Stack monitored hosts are included at no additional charge.
- **Grafana Cloud pods are not hosts**: Billing is per **active host hour** (Kubernetes node) and **active container hour**—pods do not count as hosts. Billing begins after **one minute of activity** with a 15-minute initial charge.
- **Komodor cost scales with agent execution, not infrastructure size**: Platform fee plus **actual AI token usage**—dynamic environments don't move price on their own; what drives cost is how much agents actually run.
- **Groundcover requires Linux**: eBPF sensor can only be deployed on Kubernetes clusters running on Linux.
- **Cast AI CAST RADAR free below 250 vCPUs**: Team at **$499/month** for 400–900 vCPUs; Scale at **$699/month** for 900–1,500 vCPUs—unlimited clusters on every plan.

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your team or on social media
- 🤝 **Contributing** by adding missing tools or updating entries
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community. Thank you! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Kubernetes-Observability&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Kubernetes-Observability&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Kubernetes-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Kubernetes-Observability&type=date&legend=top-left)

---

---

**Made for platform engineers, SREs, and FinOps teams evaluating Kubernetes observability and cost monitoring infrastructure.**  

Let's make Kubernetes observability choices more open, pricing-aware, and honestly scoped. 🚀
