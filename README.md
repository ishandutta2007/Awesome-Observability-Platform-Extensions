# Awesome-Observability-Platform-Extensions

# Top Observability Platform Extensions Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Plugin Marketplaces, Extension APIs & Self-Hosted Extension Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Platform Extensions**. These tools let you extend monitoring platforms—adding data sources, custom panels, integrations, or entire applications—without modifying the core platform, so teams can tailor observability to their stack while platform vendors and partners can distribute and monetize extensions.

**Examples** include Dynatrace Extensions, Grafana Plugins/Marketplace, Datadog Apps, New Relic Apps, Splunkbase, Atlassian Marketplace, ServiceNow Store, Backstage Plugins, Port, Cortex, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the plugin/extension framework layer**, though the marketplaces themselves are commercial. **Grafana's plugin ecosystem** is the most open—300+ data sources, panels, and apps contributed by Grafana Labs, partners, and the community, with a Marketplace that now supports commercial plugins alongside free ones . **Backstage plugins** are managed in the open-source repository, with community plugins in a separate repo and a Plugin Marketplace for discovery . **Port's Ocean framework** is open source, and the new Ocean custom integration provides a no-code interface for building integrations visually . The gap versus SaaS is **marketplace liquidity and commercial support**—Splunkbase's 2,000+ apps and Atlassian's multi-app compatibility are ecosystem effects that open-source frameworks are still building toward.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Extensions](https://docs.dynatrace.com/docs/ingest-from/extensions)**  
  **Extensions 2.0** define how Dynatrace collects metrics, events, and logs from external technologies—network devices, databases, Prometheus endpoints . **How they work**: extensions collect data only after you add a **monitoring configuration** (where to run, which endpoints to query, which feature sets to collect). Dynatrace distributes extensions to OneAgent and ActiveGate automatically with built-in failover . **Extensions can model topology**—custom entities and their relationships . **Extensions API** provides endpoints for listing, uploading, installing, and managing extension versions; discovering Java processes for JMX/PMI metrics; creating and updating monitoring configurations . **Feature sets** group metric keys for activation/deactivation; **performance profiles** (Default, High limits, Dedicated limits) control resource limits . **Best for**: Dynatrace customers wanting to extend monitoring coverage to custom or niche technologies.

- **[Grafana Marketplace](https://grafana.com/plugins)**  
  **300+ data sources, panels, and apps** contributed by Grafana Labs, third-party ISV partners, and the open-source community . **Marketplace GA (October 2026)**: commercial plugins built, sold, and maintained by verified partners—one-click trials and monthly subscriptions for Grafana Cloud users . **Every listing is reviewed** by Grafana Labs; plugins must be **cryptographically signed**, must not collect user information, and must encrypt sensitive data . **Support comes directly from the partner** who built the plugin; Grafana Labs handles billing and payment support . **Developers who prefer to publish at no cost are unaffected**—the Marketplace is an additional route for commercialization . **Best for**: teams wanting to extend Grafana with data sources, panels, or apps—free or commercial.

- **[Datadog Apps](https://docs.datadoghq.com/apps/)**  
  **Code-first internal applications** built with React and TypeScript (or JavaScript) using standard development workflows . **Choose Apps when you need**: team collaboration with code review and version history; source control and CI/CD (store in GitHub, deploy on merge); AI-assisted development with Cursor, GitHub Copilot, or Claude; custom cloud providers and APIs beyond the Action Catalog; complex UI and logic with full React/TypeScript control . **Scaffolding**: `npm create @datadog/apps@latest`; dev server with OAuth by default . **Secrets**: stored in connections via `@datadog/apps-cli secrets` commands; backend functions read secrets as environment variables . **Embed**: apps embed in dashboards, notebooks, and the Internal Developer Portal . **AI agent skills**: included skills teach agents how to work with the Datadog platform—generate apps using Datadog UI components, call backend functions, navigate the platform, and fit within Datadog's security model . **Actions platform**: connects to cloud providers, SaaS tools, and Datadog accounts; app code references connections by ID while Datadog resolves credentials server-side . **Best for**: teams wanting to build internal operational apps that run inside Datadog with inherited authentication and access controls.

- **[Splunkbase](https://splunkbase.splunk.com/)**  
  **20 years of apps, add-ons, and tools**—2,000+ listings from Splunk, partners, and the community . **Curated collections** of top apps tied to key business outcomes; foundational add-ons for cloud, operating systems, database connectivity, security content, and SOAR connectors . **Splunk Add-on for AWS** has crossed **one million downloads** . **AI-era evolution**: newer listings include **Splunk MCP Server** and **Splunk AI Toolkit**—making Splunk data, searches, and knowledge objects more accessible to AI assistants and agents, with security and access controls in the loop . **Developer resources**: 10GB license to help developers create apps . **Best for**: Splunk customers wanting pre-built integrations, dashboards, and AI-ready tools.

- **[Atlassian Marketplace](https://marketplace.atlassian.com/)**  
  **Multi-app compatibility GA (April 2026)**: a single app can now be used across **both Jira and Confluence**—install once, use everywhere . **Listing attributes**: **Requires** (primary app the plugin installs into) and **Works With** (additional apps for cross-app functionality) . **Connection**: admins configure a connection to the Works With app from the Connected apps tab in Atlassian Administration—not connected by default . **Pricing**: seat pricing tied to the required installation context; connecting to other Atlassian apps comes at **no additional cost** . **20+ multi-compatible apps live** with more added daily; 30-day free trials . **Best for**: teams wanting extensions that bridge Jira and Confluence without separate installations.

- **[ServiceNow Store](https://store.servicenow.com/)**  
  **Certified apps** to enhance the ServiceNow platform . **App types**: **Standalone apps** (purchased and installed independently—third-party and many ServiceNow apps) and **In-product apps** (included as part of a product bundle) . **Tags**: **Free** (green, usable in production and non-production), **Paid** (blue, requires contract for production; trials sometimes available on non-production), **Product** (yellow, product suite page), **In Product** (black, single app page) . **Terms and conditions**: as of December 2025, accept standard terms once—then instantly install all free apps and in-contract paid apps; custom terms still require visiting the Store page . **Production vs. non-production**: all free apps installable; paid apps only if included in contract (red **Not Licensed** tag otherwise) . **Best for**: ServiceNow customers wanting certified extensions with clear licensing and installation governance.

- **[New Relic Apps](https://newrelic.com/)**  
  New Relic provides programmatic APIs and an ecosystem for extending its platform—the **newrelic-client-go** library includes an `apm` package for reading, updating, and deleting APM applications, creating deployment markers, and managing labels . **Best for**: developers wanting programmatic access to extend New Relic observability workflows.

- **[Backstage Plugins](https://backstage.io/docs/plugins/)**  
  **Open-source plugin ecosystem**—Backstage is a single-page application composed of a set of plugins . **Repository structure**: numerous plugins managed in the main repository; most plugins are in the **community plugins repo** for contributions . **Plugin Marketplace** for discovering open-source plugins to add to a Backstage instance . **Auth modules**: extensive list of auth-backend-module providers (Atlassian, Auth0, AWS ALB, Bitbucket, Cloudflare Access, GitLab, Google, Microsoft, OAuth2, OIDC, Okta, OneLogin, OpenShift, Pinniped, VMware Cloud) . **Catalog modules**: catalog-backend-module for AI model, AWS, Azure, Backstage OpenAPI, Bitbucket Cloud/Server, GCP, Gerrit, Gitea, GitHub/GitHub Org, GitLab/GitLab Org, LDAP, Logs, MSGraph/MSGraph Incremental, OpenAPI, PuppetDB, Scaffolder Entity Model, Unprocessed . **Best for**: platform teams wanting a modular, open-source developer portal with an extensible plugin architecture.

- **[Port](https://www.port.io/)**  
  **Ocean custom integration**—no-code interface to connect **any tool** to Port, even if not officially supported . **Built on the open-source Ocean framework**, but provides a visual interface for building new integrations in one day with zero coding . **How to build**: via Port docs wizard (set connection details, choose data to sync, map to blueprints, install Helm/Docker command) or via Port platform (add custom data source, fill configuration, map data) . **Solutions unlocked**: self-healing incident workflows with any monitoring tool (Incident.IO, Rootly, Zenduty); AI usage dashboards pulling from Cursor, Claude, and Codex . **Best for**: platform engineers wanting to connect any tool to their portal without waiting for official integrations.

- **[Cortex](https://www.cortex.io/)**  
  **Service catalog** that now flows into **Rootly**—responders work from the same live picture the engineering org already trusts . **What's new**: self-serve setup from Rootly's integrations page using a single Cortex access token; choose which Cortex entity types to sync (services, teams, domains, APIs); map into existing Rootly catalogs by name; Cortex-owned properties stay read-only in Rootly to prevent drift; automatic sync every 24 hours with on-demand sync . **From Cortex**: see active Rootly incidents and 30-day history on any entity; trigger incidents from an entity page; build Scorecards and CQL queries on incident data . **Best for**: teams wanting catalog data to flow into incident response workflows without manual sync.

## Open-Source GitHub Projects

- **[Backstage (open source)](https://github.com/backstage/backstage)**  
  **Open-source developer portal framework** (Apache 2.0) with a plugin architecture—the main repository holds numerous plugins, while most community plugins live in a separate repo . **Plugin Marketplace** for discovering open-source plugins . **Auth backend modules** for Atlassian, Auth0, AWS ALB, Bitbucket, Cloudflare Access, GitLab, Google, Microsoft, OAuth2, OIDC, Okta, OneLogin, OpenShift, Pinniped, and VMware Cloud . **Catalog backend modules** for AWS, Azure, GCP, GitHub, GitLab, LDAP, MSGraph, OpenAPI, PuppetDB, and more . **Best for**: platform teams wanting a modular, extensible developer portal with a large open-source plugin ecosystem.

- **[Grafana (open source plugins)](https://github.com/grafana/grafana)**  
  **Open-source visualization platform** with a plugin catalog—data sources, panels, and apps . **Plugin catalog** allows browsing and managing plugins from within Grafana; server admins and org admins can install/uninstall/update plugins depending on role . **300+ plugins** contributed by Grafana Labs, ISV partners, and the community . **Marketplace addition**: commercial plugins now available alongside free ones—developers who prefer to publish at no cost are unaffected . **Best for**: teams wanting to extend Grafana with data sources, panels, or apps—free or commercial.

### Additional Strong Open-Source Options

- **Port Ocean framework** — Open-source code framework for building Port integrations; the new Ocean custom integration provides a no-code interface on top of it .
- **OpenLLMetry** — Open-source observability for LLM applications based on OpenTelemetry .
- **Coroot** — Open-source eBPF-based observability tool that turns telemetry into actionable insights .
- **Sentry** — Open-source error tracking and performance monitoring .

**Frameworks for building custom systems**: For a **modular developer portal with an open-source plugin architecture**, **Backstage** provides extensive auth and catalog backend modules with a Plugin Marketplace . For **extending Grafana with data sources, panels, or apps**, the **Grafana plugin catalog** offers 300+ options—free and now commercial . For **building internal apps inside an observability platform**, **Datadog Apps** provides code-first React/TypeScript development with AI agent skills and inherited authentication . For **connecting any tool to a portal without coding**, **Port's Ocean custom integration** provides a visual interface built on the open-source Ocean framework . **No open-source project matches Splunkbase's 2,000+ listings** or **Atlassian's multi-app compatibility across Jira and Confluence**—those are ecosystem effects built over decades.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Extension frameworks vs. marketplaces are distinct**: Dynatrace Extensions, Grafana Plugins, Datadog Apps, and Backstage Plugins are **extension frameworks**—they define how to build and run extensions. Splunkbase, Atlassian Marketplace, and ServiceNow Store are **marketplaces**—they distribute and monetize extensions built by vendors and partners. Port and Cortex are **catalog/integration platforms**—they connect tools to portals and incident workflows. These solve different problems and are often combined.
- **Grafana Marketplace is commercial but not exclusive**: Commercial plugins are now available alongside free ones, but developers who prefer to publish at no cost are unaffected . Every listing is reviewed by Grafana Labs and must be cryptographically signed .
- **Datadog Apps is in Preview**: Currently in Preview—evaluate maturity and API stability before committing production workloads .
- **Atlassian multi-app compatibility requires explicit connection**: Apps with "Works With" are not connected by default—admins must configure the connection from the Connected apps tab . Seat pricing is tied to the required installation context; connecting to additional Atlassian apps comes at no additional cost .
- **ServiceNow Store licensing is contract-gated**: Paid apps require a contract for production; free apps install on both production and non-production after accepting standard terms once . Custom terms still require visiting the Store page .

---

**Made for platform engineers, observability architects, and developers evaluating extension frameworks and plugin marketplaces.**  
Let's make extension choices more open, marketplace-aware, and honestly scoped.
