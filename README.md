# Awesome-Observability-Platform-Extensions 🚀

![Banner](assets/banner.svg)

## Top Observability Platform Extensions Ecosystem 📊

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  📋

*Focused on Plugin Marketplaces, Extension APIs & Self-Hosted Extension Frameworks*  🔌

**Last updated: December 2026**  📅

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Platform Extensions**. These tools let you extend monitoring platforms—adding data sources, custom panels, integrations, or entire applications—without modifying the core platform, so teams can tailor observability to their stack while platform vendors and partners can distribute and monetize extensions. 🎯

**Examples** include Dynatrace Extensions, Grafana Plugins/Marketplace, Datadog Apps, New Relic Apps, Splunkbase, Atlassian Marketplace, ServiceNow Store, Backstage Plugins, Port, Cortex, and their open-source equivalents (the category leaders and notable projects). ⭐

**Open-source emphasis**: This category has a **genuine open-source presence at the plugin/extension framework layer**, though the marketplaces themselves are commercial. **Grafana's plugin ecosystem** is the most open—300+ data sources, panels, and apps contributed by Grafana Labs, partners, and the community, with a Marketplace that now supports commercial plugins alongside free ones. **Backstage plugins** are managed in the open-source repository, with community plugins in a separate repo and a Plugin Marketplace for discovery. **Port's Ocean framework** is open source, and the new Ocean custom integration provides a no-code interface for building integrations visually. The gap versus SaaS is **marketplace liquidity and commercial support**—Splunkbase's 2,000+ apps and Atlassian's multi-app compatibility are ecosystem effects that open-source frameworks are still building toward. 🏗️

---

## Sector Overview & Market Dynamics 📈

The **observability platform extensions market** is estimated at **$8.2B (2026)** and projected to reach **$15.6B by 2030** (CAGR ~17%). The sector is **moderately concentrated**—the top 5 vendors (Datadog, Dynatrace, Splunk, Grafana Labs, Atlassian) control ~65% of extension marketplace revenue, but a vibrant long-tail of 500+ ISV partners and open-source frameworks prevents winner-take-all dynamics. 🏆

---

## SaaS/Hosted Platforms 💰

| Platform | Starting Price (Monthly) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Type |
|----------|-------------------------|-------------------------|----------------------------------|------|
| **Microsoft / GitHub / Azure Monitor** | Azure Monitor: $2.30/GB ingested + $0.10/GB retention | Free tier: 5 GB/month Log Analytics ingestion, 30-day retention | **$211B revenue (2024)** / **$3.1T market cap** | SaaS + Marketplace |
| **Atlassian Marketplace** (Jira/Confluence) | Apps from $0.50/user/mo (seat-based) | 30-day free trial on all paid apps; Free apps unlimited | **$3.9B revenue (FY2024)** / **$58B market cap** | Marketplace |
| **ServiceNow Store** | Paid apps: ~$100–$500/user/yr (contract-gated) | Free apps: unlimited on prod & non-prod after standard terms acceptance | **$9.4B revenue (2024)** / **$165B market cap** | Marketplace |
| **Datadog Apps** | Infrastructure: $15/host/mo; APM: $31/host/mo; Logs: $0.10/GB/mo | 14-day full-feature trial; Free tier: 1 host, 1M spans/day, 50 GB logs/mo | **$2.4B revenue (2024)** / **$42B market cap** | SaaS + Apps Platform |
| **Splunkbase** (Splunk Cloud) | Splunk Cloud: $65/GB/day ingest (annual commit) | 15-day free trial (5 GB/day); Developer license: 10 GB/day free | **$3.7B revenue (2024)** / **$28B market cap** | Marketplace |
| **Dynatrace Extensions** | Full-stack: $0.08/host/hr (~$58/host/mo); Infrastructure: $0.04/host/hr | 15-day full-platform trial; Free tier: 100 GB logs/mo, 1M metrics/mo (Dynatrace Grail) | **$1.5B revenue (2024)** / **$14B market cap** | SaaS + Extensions |
| **Grafana Cloud** | Free: $0; Pro: $29/user/mo; Advanced: $199/user/mo | **Free forever**: 3 users, 50 GB logs, 10 GB traces, 10k series metrics, 500 VUh k6 | **$300M+ ARR (2024 est.)** / **$6B valuation (2024)** | SaaS + Marketplace |
| **New Relic** | 100 GB/mo free ingest; Pro: $0.25/GB; Enterprise: custom | **Free forever**: 100 GB/month ingest, 1 FTE user, unlimited query | **$1.0B revenue (2024)** / **$6.5B market cap** | SaaS + APIs |
| **Port** | Team: $20/user/mo; Business: $45/user/mo; Enterprise: custom | **Free forever**: 10 users, 5 blueprints, 100 Ocean integrations | **$50M+ ARR (2024 est.)** / **$1B valuation (2024)** | SaaS + Integration Platform |
| **Cortex** | Team: $15/user/mo; Business: $30/user/mo; Enterprise: custom | 30-day free trial; No permanent free tier | **$30M+ ARR (2024 est.)** / **$500M valuation (2023)** | SaaS + Service Catalog |
| **Backstage (Managed/Hosted)** | Not directly sold; via Spotify/Partners | N/A (open-source self-hosted) | **Spotify: $14B revenue (2024)** / **$45B market cap** | Open-Source Framework |

*Sorted by Company Size (Revenue) descending* 📊

---

## Open-Source GitHub Projects ⭐

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| [![Backstage](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers) **Backstage** | [![Stars](https://img.shields.io/github/stars/backstage/backstage?style=flat-square&color=white)](https://github.com/backstage/backstage/stargazers) | Open-source developer portal framework (Apache 2.0) with a plugin architecture—the main repository holds numerous plugins, while most community plugins live in a separate repo. Plugin Marketplace for discovering open-source plugins. Auth backend modules for Atlassian, Auth0, AWS ALB, Bitbucket, Cloudflare Access, GitLab, Google, Microsoft, OAuth2, OIDC, Okta, OneLogin, OpenShift, Pinniped, and VMware Cloud. Catalog backend modules for AWS, Azure, GCP, GitHub, GitLab, LDAP, MSGraph, OpenAPI, PuppetDB, and more. **Best for**: platform teams wanting a modular, extensible developer portal with a large open-source plugin ecosystem. |
| [![Grafana](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) **Grafana** | [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=flat-square&color=white)](https://github.com/grafana/grafana/stargazers) | Open-source visualization platform with a plugin catalog—data sources, panels, and apps. Plugin catalog allows browsing and managing plugins from within Grafana; server admins and org admins can install/uninstall/update plugins depending on role. 300+ plugins contributed by Grafana Labs, ISV partners, and the community. Marketplace addition: commercial plugins now available alongside free ones—developers who prefer to publish at no cost are unaffected. **Best for**: teams wanting to extend Grafana with data sources, panels, or apps—free or commercial. |
| [![OpenTelemetry](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) **OpenTelemetry Collector** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=flat-square&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | Vendor-neutral telemetry collection pipeline—receivers, processors, exporters, and extensions. Extensible via custom components; 100+ built-in integrations. **Best for**: teams wanting a standardized, extensible observability pipeline. |
| [![OpenLLMetry](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) **OpenLLMetry** | [![Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=flat-square&color=white)](https://github.com/traceloop/openllmetry/stargazers) | Open-source observability for LLM applications based on OpenTelemetry. Auto-instrumentation for OpenAI, Anthropic, LangChain, LlamaIndex, and more. **Best for**: teams building AI/ML applications needing observability. |
| [![Port Ocean](https://img.shields.io/github/stars/port-labs/ocean?style=social&color=white)](https://github.com/port-labs/ocean/stargazers) **Port Ocean** | [![Stars](https://img.shields.io/github/stars/port-labs/ocean?style=flat-square&color=white)](https://github.com/port-labs/ocean/stargazers) | Open-source code framework for building Port integrations; the new Ocean custom integration provides a no-code interface on top of it. **Best for**: platform engineers wanting to connect any tool to their portal. |
| [![Coroot](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers) **Coroot** | [![Stars](https://img.shields.io/github/stars/coroot/coroot?style=flat-square&color=white)](https://github.com/coroot/coroot/stargazers) | Open-source eBPF-based observability tool that turns telemetry into actionable insights. Auto-discovers services, builds service maps, and provides root-cause analysis. **Best for**: teams wanting zero-config Kubernetes observability. |
| [![Sentry](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers) **Sentry** | [![Stars](https://img.shields.io/github/stars/getsentry/sentry?style=flat-square&color=white)](https://github.com/getsentry/sentry/stargazers) | Open-source error tracking and performance monitoring. Self-hosted or cloud. Extensible via SDKs and integrations for 100+ languages/frameworks. **Best for**: developers wanting error tracking with release health and performance insights. |
| [![SigNoz](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) **SigNoz** | [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=flat-square&color=white)](https://github.com/SigNoz/signoz/stargazers) | Open-source APM built on OpenTelemetry—traces, metrics, logs in one pane. Self-hosted with ClickHouse backend. **Best for**: teams wanting a full-featured self-hosted observability stack. |
| [![Jaeger](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) **Jaeger** | [![Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=flat-square&color=white)](https://github.com/jaegertracing/jaeger/stargazers) | Open-source distributed tracing platform (CNCF Graduated). Extensible storage backends (Cassandra, Elasticsearch, OpenSearch). **Best for**: teams needing distributed tracing at scale. |
| [![Prometheus](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) **Prometheus** | [![Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=flat-square&color=white)](https://github.com/prometheus/prometheus/stargazers) | Open-source monitoring and alerting toolkit (CNCF Graduated). Multi-dimensional data model, PromQL, service discovery. **Best for**: metrics-centric observability with powerful querying. |
| [![Loki](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) **Grafana Loki** | [![Stars](https://img.shields.io/github/stars/grafana/loki?style=flat-square&color=white)](https://github.com/grafana/loki/stargazers) | Horizontally-scalable, highly-available log aggregation system inspired by Prometheus. Labels-based indexing, low-cost storage. **Best for**: cost-effective log aggregation alongside Prometheus/Grafana. |
| [![Tempo](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers) **Grafana Tempo** | [![Stars](https://img.shields.io/github/stars/grafana/tempo?style=flat-square&color=white)](https://github.com/grafana/tempo/stargazers) | High-scale distributed tracing backend. Object storage only (S3, GCS, Azure Blob), no indexing. **Best for**: cost-effective trace storage at massive scale. |
| [![Vector](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) **Vector** | [![Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=flat-square&color=white)](https://github.com/vectordotdev/vector/stargazers) | High-performance observability data pipeline. 50+ sources, transforms, sinks. Rust-based, 10x throughput vs Logstash. **Best for**: high-throughput log/metric routing and transformation. |
| [![Fluent Bit](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) **Fluent Bit** | [![Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=flat-square&color=white)](https://github.com/fluent/fluent-bit/stargazers) | Lightweight log processor and forwarder (CNCF Graduated). 100+ plugins, <1MB memory, arm64/x64. **Best for**: edge/IoT/Kubernetes log collection at minimal resource cost. |

*Sorted by GitHub_Stars (descending)* ⭐

---

### Additional Strong Open-Source Options 💪

- **Backstage Community Plugins** — Community-maintained plugins for Backstage in a dedicated repository.
- **Grafana Plugin SDK** — TypeScript/Go SDKs for building custom data sources, panels, and apps.
- **OpenFeature** — Vendor-agnostic feature flagging SDK with provider extensions for LaunchDarkly, Flagsmith, Unleash, etc.
- **Keptn** — Event-driven control plane for continuous delivery and automated operations (CNCF Graduated).
- **OpenCost** — Open-source cost monitoring for Kubernetes (CNCF Sandbox).

---

## Frameworks for Building Custom Systems 🛠️

For a **modular developer portal with an open-source plugin architecture**, **Backstage** provides extensive auth and catalog backend modules with a Plugin Marketplace. For **extending Grafana with data sources, panels, or apps**, the **Grafana plugin catalog** offers 300+ options—free and now commercial. For **building internal apps inside an observability platform**, **Datadog Apps** provides code-first React/TypeScript development with AI agent skills and inherited authentication. For **connecting any tool to a portal without coding**, **Port's Ocean custom integration** provides a visual interface built on the open-source Ocean framework. **No open-source project matches Splunkbase's 2,000+ listings** or **Atlassian's multi-app compatibility across Jira and Confluence**—those are ecosystem effects built over decades. 🏢

---

## How to Contribute 🤝

1. Fork the repo. 🍴
2. Add/edit entries in `README.md` (follow existing format). ✏️
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source. 📝
4. Submit PR with a short explanation. 🚀

Star the repo if you find it useful! ⭐

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Observability-Platform-Extensions&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Observability-Platform-Extensions&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Platform-Extensions&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Platform-Extensions&type=date&legend=top-left)

---

## Support ❤️

Thank you for checking out this curated list! If you find it useful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and comprehensive! 🙏

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement. 📋
- **Extension frameworks vs. marketplaces are distinct**: Dynatrace Extensions, Grafana Plugins, Datadog Apps, and Backstage Plugins are **extension frameworks**—they define how to build and run extensions. Splunkbase, Atlassian Marketplace, and ServiceNow Store are **marketplaces**—they distribute and monetize extensions built by vendors and partners. Port and Cortex are **catalog/integration platforms**—they connect tools to portals and incident workflows. These solve different problems and are often combined. 🔄
- **Grafana Marketplace is commercial but not exclusive**: Commercial plugins are now available alongside free ones, but developers who prefer to publish at no cost are unaffected. Every listing is reviewed by Grafana Labs and must be cryptographically signed. ✅
- **Datadog Apps is in Preview**: Currently in Preview—evaluate maturity and API stability before committing production workloads. 🧪
- **Atlassian multi-app compatibility requires explicit connection**: Apps with "Works With" are not connected by default—admins must configure the connection from the Connected apps tab. Seat pricing is tied to the required installation context; connecting to additional Atlassian apps comes at no additional cost. 🔗
- **ServiceNow Store licensing is contract-gated**: Paid apps require a contract for production; free apps install on both production and non-production after accepting standard terms once. Custom terms still require visiting the Store page. 📄

---

**Made for platform engineers, observability architects, and developers evaluating extension frameworks and plugin marketplaces.** 👨‍💻👩‍💻

Let's make extension choices more open, marketplace-aware, and honestly scoped. 🌟
