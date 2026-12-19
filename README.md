![Awesome Edge Security Integrations Banner](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Security-Integrations/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Security-Integrations?style=flat-square&color=blue" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Security-Integrations/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Edge Security Integrations

> **Curated Directory of Edge Security Integrations, SIEM Log Pipelines, SOAR Automation, Infrastructure-as-Code (IaC) Providers & Zero-Trust Edge Connectors** — *Last updated: December 2026*

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Edge & Security Integrations**. These tools bridge edge firewalls, CDNs, WAFs, identity providers, and CI/CD pipelines with downstream SIEMs, incident-response workflows, Infrastructure-as-Code provisioning, real-time threat-intelligence feeds, and automated security remediation playbooks.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Edge Security, SIEM & SOAR Integration** market is estimated at **$25B–$35B+ annually** (spanning cloud WAF/CDN edge security, SIEM/log analytics, and security orchestration), driven by zero-trust adoption and real-time cloud-native telemetry. The sector is **moderately fragmented**: hyperscale edge and observability leaders (Cloudflare, Datadog, Cisco/Splunk) anchor core infrastructure, while specialized iPaaS, SOAR, and open-source pipeline projects compete vigorously on developer experience, self-hosting, and integration breadth.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company size (market cap / valuation / revenue).*

| Platform | Description | Company Size (Valuation / Revenue) | Starting Pricing | Free Tier / Trial Limits |
| --- | --- | --- | --- | --- |
| **[GitHub Actions](https://github.com)** | Event-driven CI/CD and security automation platform executing OIDC-authenticated edge deployments, secret scanning, and automated policy-as-code checks on every commit. | **~$3T+ market cap** (Microsoft subsidiary; GitHub **~$2B+ ARR**) | **Free** for public repos; private overages **$0.006/min** (2-core Linux), **$0.010/min** (Windows), **$0.062/min** (macOS) | Free forever: **2,000 Linux min/mo** ($12 compute credit) on private repos; **unlimited** on public repos |
| **[Datadog (Cloud SIEM & Edge Integrations)](https://datadoghq.com)** | Full-stack observability and Cloud SIEM platform featuring 800+ turnkey integrations for ingesting Cloudflare, Fastly, AWS WAF, and Okta logs into real-time security detection rules. | **~$45B–$50B market cap** (**~$2.6B+ revenue**) | Cloud SIEM **$5.00 per 1M analyzed events/mo** (annual) + **$0.10/GB** log ingestion; Pro Infra **$15/host/mo** | **14-day free trial** (30 days via PoC); reverts to free tier (**up to 5 hosts**, 1-day metric retention) |
| **[Cloudflare Integrations & Logpush](https://cloudflare.com)** | One-click edge integration hub connecting Cloudflare WAF, Zero Trust, and Workers directly with SIEMs, observability platforms, identity providers, and serverless edge hooks. | **~$35B–$40B market cap** (**~$1.6B+ revenue**) | Pro plan from **$20/mo** (annual); Logpush overages **$0.03/GB** internal / **$0.10/GB** external | Free forever: **25 GB/mo** internal exports, **25 GB/mo** external exports, **1 GB/mo** transformations |
| **[Splunk Enterprise Security & SOAR](https://splunk.com)** | Enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform ingesting edge firewall logs and automating threat containment playbooks. | **$28B acquisition** by Cisco (**~$4.2B revenue**) | Base Splunk Enterprise from **~$2,277 per GB/day annually** (ES & SOAR are custom add-ons) | **60-day free trial** (**500 MB–5 GB/day**); SOAR Community Edition free forever (**100 actions/day**, 1 tenant, max 5 open cases) |
| **[HashiCorp Terraform & HCP Terraform](https://terraform.io)** | Industry-standard Infrastructure-as-Code platform managing edge DNS, WAF rules, Zero Trust policies, and cloud security configurations declaratively across thousands of providers. | **$6.4B acquisition** by IBM (**~$600M+ revenue**) | Essentials plan from **$0.10/resource/mo** (3 concurrent runs) | Free forever: **up to 500 managed resources**, unlimited users, **1 concurrent run** |
| **[Workato](https://workato.com)** | Enterprise integration and iPaaS automation platform connecting security tools, HRIS, ticketing systems, and cloud infrastructure with SOC 2-compliant recipes and RBAC. | **~$5.7B valuation** | Pro plan starts at **$75–$100/mo** (2,500–3,500 credits/mo, up to 3 users) | Free plan: **one-time grant of 50,000 credits** |
| **[Zapier](https://zapier.com)** | No-code workflow automation platform uniting 7,000+ cloud applications via webhook triggers, security alert notifications, and automated incident ticketing. | **~$5.0B valuation** (**~$200M+ ARR**) | Professional plan from **$19.99/mo** billed annually (**$29.99/mo** monthly) for 750 tasks/mo | Free forever: **100 tasks/mo**, 2-step Zaps only, 15-min polling |
| **[Vercel (Log Drains, Firewall & Marketplace Integrations)](https://vercel.com)** | Frontend edge cloud offering real-time security/edge Log Drains, Vercel Firewall rules, and one-click integrations with Sentry, Datadog, Checkly, and identity providers. | **~$3.25B valuation** (**~$100M+ ARR**) | Pro plan from **$20/mo** per deploying seat (includes $20 usage credit & 1 TB bandwidth) | Hobby free forever (non-commercial): **100 GB/mo** bandwidth, **1M** CDN requests/mo, **100** deployments/day, 1 concurrent build |
| **[Sentry](https://sentry.io)** | Developer-first error tracking and performance observability platform integrating directly with GitHub, Vercel, Cloudflare Workers, and Slack for instant release-aware triage. | **~$3.0B valuation** | Team plan from **$26/mo** annual (**$29/mo** monthly) for 50k errors & 5M spans | Developer free forever: **1 user**, **5,000 errors/mo**, **5M spans/mo**, **50** replays/mo, **5 GB** logs, 30-day lookback |
| **[Sumo Logic (Cloud SIEM)](https://sumologic.com)** | Cloud-native log analytics and SIEM platform offering pre-built integrations for CDN/WAF telemetry, automated threat correlation, and compliance auditing. | **$1.7B acquisition** by Francisco Partners | Enterprise Suite / Cloud Flex Credits (custom quote; **unlimited users**) | **14-day sandbox trial** (preloaded data) or **30-day full-access trial** (live data ingestion, no credit card) |

---

## 🔓 Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation platform uniting 400+ integrations, webhook listeners, custom JavaScript/Python nodes, and AI agents for automated SecOps and edge webhook routing.

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native edge router and reverse proxy with automatic TLS, middleware plugins, CrowdSec/WAF integrations, and OpenTelemetry export.

- **[Sentry (Self-Hosted)](https://github.com/getsentry/sentry)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Industry-standard open-source error monitoring and performance platform deployable on your own infrastructure with full GitHub, GitLab, and source-map integrations.

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source vulnerability, misconfiguration, and secret scanner integrating natively into CI/CD pipelines, Kubernetes, and edge container registries.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise-grade open-source Identity and Access Management (IAM) solution supporting OIDC, SAML 2.0, and zero-trust edge proxy integrations.

- **[OpenTofu](https://github.com/opentofu/opentofu)** [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers)  
  Linux Foundation open-source fork of Terraform supporting the entire ecosystem of Cloudflare, AWS, Fastly, Okta, and Kubernetes providers with client-side state encryption.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source Identity Provider (IdP) supporting OIDC, SAML, LDAP, SCIM 2.0, and programmable Python webhook/policy integrations for edge access control.

- **[Activepieces](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  Open-source, TypeScript-first Zapier and Workato alternative featuring modular integration Pieces, webhook triggers, branching logic, and self-hosted Docker deployment.

- **[Vector (Datadog)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-throughput, memory-safe open-source observability and security log pipeline written in Rust for parsing, redacting PII, and routing edge WAF/proxy logs to any SIEM or S3 archive.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Comprehensive open-source XDR and SIEM platform unifying endpoint security, cloud/edge log analysis, intrusion detection, vulnerability scanning, and active response rules.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence engine integrating via bouncers with Cloudflare, NGINX, Caddy, Traefik, and Linux firewalls.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated general-purpose policy engine enabling unified, context-aware authorization and policy-as-code across edge proxies, Envoy, Kubernetes, and CI/CD.

- **[Webhook (`adnanh/webhook`)](https://github.com/adnanh/webhook)** [![GitHub_Stars](https://img.shields.io/github/stars/adnanh/webhook?style=social&color=white)](https://github.com/adnanh/webhook/stargazers)  
  Lightweight, configurable open-source incoming webhook server written in Go for securely verifying HMAC signatures and triggering shell or API remediation hooks at the edge.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, open-source signature format enabling SecOps teams to write detection rules once and convert them for any SIEM or log pipeline.

- **[BunkerWeb](https://github.com/bunkerity/bunkerweb)** [![GitHub_Stars](https://img.shields.io/github/stars/bunkerity/bunkerweb?style=social&color=white)](https://github.com/bunkerity/bunkerweb/stargazers)  
  Next-generation, open-source Web Application Firewall (WAF) built on NGINX with native integrations for CrowdSec, ModSecurity OWASP CRS, ClamAV, and Let's Encrypt.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated cloud-native runtime security engine using eBPF to detect anomalous container and host behavior in real time and emit alerts to Falcosidekick integrations.

- **[Woodpecker CI](https://github.com/woodpecker-ci/woodpecker)** [![GitHub_Stars](https://img.shields.io/github/stars/woodpecker-ci/woodpecker?style=social&color=white)](https://github.com/woodpecker-ci/woodpecker/stargazers)  
  Lightweight, container-native open-source CI/CD engine executing automated security scans, OpenTofu deployments, and edge worker builds on Git events.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  CNCF graduated, ultra-fast telemetry processor written in C widely deployed at edge nodes to filter, enrich, and forward security and access logs with minimal memory footprint.

- **[Graylog (Open Core)](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Scalable open-source log management and SIEM analytics engine supporting pipeline rules, threat-intelligence matching, and high-volume edge log ingestion.

- **[MISP (Malware Information Sharing Platform)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Open-source threat-intelligence platform for sharing and syncing Indicators of Compromise (IoCs) directly into edge firewalls and SIEMs.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Open-source identity-aware access proxy integrating Okta, Authentik, Keycloak, and Google Workspace with internal web apps and edge services for continuous zero-trust verification.

- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Vendor-neutral open-source telemetry pipeline uniting traces, metrics, and security audit logs across edge proxies, microservices, and cloud backends.

- **[Coraza WAF](https://github.com/corazawaf/coraza)** [![GitHub_Stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers)  
  Enterprise-grade open-source OWASP CRS-compatible WAF library written in Go for Caddy, Envoy, and Traefik edge proxies.

- **[Tracecat](https://github.com/TracecatHQ/tracecat)** [![GitHub_Stars](https://img.shields.io/github/stars/TracecatHQ/tracecat?style=social&color=white)](https://github.com/TracecatHQ/tracecat/stargazers)  
  Modern, developer-friendly open-source security alert automation and SOAR platform built with Python and React featuring YAML/visual playbooks and AI-assisted alert triage.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) and observable analysis engine for SOC investigations.

- **[Shuffle](https://github.com/shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/shuffle/Shuffle?style=social&color=white)](https://github.com/shuffle/Shuffle/stargazers)  
  Flagship open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEMs, firewalls, threat-intel feeds, and ticketing tools into automated incident-response workflows.

- **[Falcosidekick](https://github.com/falcosecurity/falcosidekick)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falcosidekick?style=social&color=white)](https://github.com/falcosecurity/falcosidekick/stargazers)  
  Open-source integration daemon connecting Falco runtime security events to 60+ destinations including Slack, PagerDuty, Kafka, NATS, Loki, Elasticsearch, and AWS Lambda.

- **[OpenSearch Security Analytics](https://github.com/opensearch-project/security-analytics)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/security-analytics?style=social&color=white)](https://github.com/opensearch-project/security-analytics/stargazers)  
  Open-source SIEM analytics engine for OpenSearch supporting Sigma detection rules, threat-intelligence matching, and high-volume edge log correlation.

---

## 🤝 How to Contribute

Contributions are welcome! Open a PR to add or update entries. Keep descriptions factual, include official links, and maintain the sorting order.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Security-Integrations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Security-Integrations&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Security Integrations**! If you found this curated list helpful:

- ⭐ **Star** this repository to bookmark it and help others discover it
- 🍴 **Fork** and contribute your favorite edge security tools or integrations
- 📢 **Share** it with your SecOps, SRE, and platform engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
