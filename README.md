# Awesome-Edge-Security-Integrations

## Top Edge & Security Integrations Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Edge Security Telemetry Pipelines, SOAR & Webhook Automation, Infrastructure-as-Code Providers, SIEM Log Forwarders & Zero-Trust Edge Connectors*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge & Security Integrations**. These tools and connectors bridge edge firewalls, CDNs, identity providers, and CI/CD pipelines with downstream SIEMs, incident-response workflows, Infrastructure-as-Code provisioning, real-time threat-intelligence feeds, and automated security remediation playbooks.



**Examples** include Cloudflare Integrations, Workato, Zapier, Datadog, Splunk, Sumo Logic, Terraform, GitHub Actions, Vercel, and Sentry (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, SOAR security automation platforms (Shuffle, Tracecat), high-throughput telemetry/SIEM pipelines (Vector, Fluent Bit, OpenTelemetry Collector), Infrastructure-as-Code engines (OpenTofu), edge WAF/IDS bouncers (CrowdSec, BunkerWeb, Falco), and webhook/workflow orchestrators (n8n, Activepieces) — ideal for SecOps engineers, edge architects, SREs, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits |
| --- | --- | --- | --- |
| **[Cloudflare Integrations & Logpush](https://cloudflare.com)** | One-click edge integration hub connecting Cloudflare WAF, Zero Trust, and Workers directly with SIEMs, observability platforms, identity providers, and serverless edge hooks. | Pro plan from **$20/mo** (annual); Logpush overages **$0.03/GB** internal / **$0.10/GB** external | Free forever: **25 GB/mo** internal exports, **25 GB/mo** external exports, **1 GB/mo** transformations |
| **[Workato](https://workato.com)** | Enterprise integration and iPaaS automation platform connecting security tools, HRIS, ticketing systems, and cloud infrastructure with SOC 2-compliant recipes and RBAC. | Pro plan starts at **$75–$100/mo** (2,500–3,500 credits/mo, up to 3 users) | Free plan: **one-time grant of 50,000 credits** |
| **[Zapier](https://zapier.com)** | No-code workflow automation platform uniting 7,000+ cloud applications via webhook triggers, security alert notifications, and automated incident ticketing. | Professional plan from **$19.99/mo** billed annually (**$29.99/mo** monthly) for 750 tasks/mo | Free forever: **100 tasks/mo**, 2-step Zaps only, 15-min polling |
| **[Datadog (Cloud SIEM & Edge Integrations)](https://datadoghq.com)** | Full-stack observability and Cloud SIEM platform featuring 800+ turnkey integrations for ingesting Cloudflare, Fastly, AWS WAF, and Okta logs into real-time security detection rules. | Cloud SIEM **$5.00 per 1M analyzed events/mo** (annual) + **$0.10/GB** log ingestion; Pro Infra **$15/host/mo** | **14-day free trial** (30 days via PoC); reverts to free tier (**up to 5 hosts**, 1-day metric retention) |
| **[Splunk Enterprise Security & SOAR](https://splunk.com)** | Enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform ingesting edge firewall logs and automating threat containment playbooks. | Base Splunk Enterprise from **~$2,277 per GB/day annually** (ES & SOAR are custom add-ons) | **60-day free trial** (**500 MB–5 GB/day**); SOAR Community Edition free forever (**100 actions/day**, 1 tenant, max 5 open cases) |
| **[Sumo Logic (Cloud SIEM)](https://sumologic.com)** | Cloud-native log analytics and SIEM platform offering pre-built integrations for CDN/WAF telemetry, automated threat correlation, and compliance auditing. | Enterprise Suite / Cloud Flex Credits (custom quote; **unlimited users**) | **14-day sandbox trial** (preloaded data) or **30-day full-access trial** (live data ingestion, no credit card) |
| **[HashiCorp Terraform & HCP Terraform](https://terraform.io)** | Industry-standard Infrastructure-as-Code platform managing edge DNS, WAF rules, Zero Trust policies, and cloud security configurations declaratively across thousands of providers. | Essentials plan from **$0.10/resource/mo** (3 concurrent runs) | Free forever: **up to 500 managed resources**, unlimited users, **1 concurrent run** |
| **[GitHub Actions](https://github.com)** | Event-driven CI/CD and security automation platform executing OIDC-authenticated edge deployments, secret scanning, and automated policy-as-code checks on every commit. | **Free** for public repos; private overages **$0.006/min** (2-core Linux), **$0.010/min** (Windows), **$0.062/min** (macOS) | Free forever: **2,000 Linux min/mo** ($12 compute credit) on private repos; **unlimited** on public repos |
| **[Vercel (Log Drains, Firewall & Marketplace Integrations)](https://vercel.com)** | Frontend edge cloud offering real-time security/edge Log Drains, Vercel Firewall rules, and one-click integrations with Sentry, Datadog, Checkly, and identity providers. | Pro plan from **$20/mo** per deploying seat (includes $20 usage credit & 1 TB bandwidth) | Hobby free forever (non-commercial): **100 GB/mo** bandwidth, **1M** CDN requests/mo, **100** deployments/day, 1 concurrent build |
| **[Sentry](https://sentry.io)** | Developer-first error tracking and performance observability platform integrating directly with GitHub, Vercel, Cloudflare Workers, and Slack for instant release-aware triage. | Team plan from **$26/mo** annual (**$29/mo** monthly) for 50k errors & 5M spans | Developer free forever: **1 user**, **5,000 errors/mo**, **5M spans/mo**, **50** replays/mo, **5 GB** logs, 30-day lookback |



## Open-Source GitHub Projects



- **[Shuffle](https://github.com)**  

  Flagship open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEMs, firewalls, threat-intel feeds, and ticketing tools into automated incident-response workflows.



- **[Tracecat](https://github.com)**  

  Modern, developer-friendly open-source security alert automation and SOAR platform built with Python and React featuring YAML/visual playbooks and AI-assisted alert triage.



- **[n8n](https://github.com)**  

  Self-hostable workflow automation platform uniting 400+ integrations, webhook listeners, custom JavaScript/Python nodes, and AI agents for automated SecOps and edge webhook routing.



- **[Activepieces](https://github.com)**  

  Open-source, TypeScript-first Zapier and Workato alternative featuring modular integration Pieces, webhook triggers, branching logic, and self-hosted Docker deployment.



- **[OpenTofu](https://github.com)**  

  Linux Foundation open-source fork of Terraform supporting the entire ecosystem of Cloudflare, AWS, Fastly, Okta, and Kubernetes providers with client-side state encryption.



- **[Vector (Datadog)](https://github.com)**  

  High-throughput, memory-safe open-source observability and security log pipeline written in Rust for parsing, redacting PII, and routing edge WAF/proxy logs to any SIEM or S3 archive.



- **[Fluent Bit](https://github.com)**  

  CNCF graduated, ultra-fast telemetry processor written in C widely deployed at edge nodes to filter, enrich, and forward security and access logs with minimal memory footprint.



- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com)**  

  Vendor-neutral open-source telemetry pipeline uniting traces, metrics, and security audit logs across edge proxies, microservices, and cloud backends.



- **[CrowdSec](https://github.com)**  

  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence engine integrating via bouncers with Cloudflare, NGINX, Caddy, Traefik, and Linux firewalls.



- **[BunkerWeb](https://github.com)**  

  Next-generation, open-source Web Application Firewall (WAF) built on NGINX with native integrations for CrowdSec, ModSecurity OWASP CRS, ClamAV, and Let's Encrypt.



- **[Wazuh](https://github.com)**  

  Comprehensive open-source XDR and SIEM platform unifying endpoint security, cloud/edge log analysis, intrusion detection, vulnerability scanning, and active response rules.



- **[Graylog (Open Core) & OpenSearch Security Analytics](https://github.com)**  

  Scalable open-source log management and SIEM analytics engines supporting Sigma detection rules, threat-intelligence matching, and high-volume edge log ingestion.



- **[Sentry (Self-Hosted)](https://github.com)**  

  Industry-standard open-source error monitoring and performance platform deployable on your own infrastructure with full GitHub, GitLab, and source-map integrations.



- **[GlitchTip](https://github.com)**  

  Lightweight, open-source Sentry-API-compatible error and uptime tracking platform built on Django and PostgreSQL with minimal resource requirements.



- **[Falco](https://github.com)**  

  CNCF graduated cloud-native runtime security engine using eBPF to detect anomalous container and host behavior in real time and emit alerts to Falcosidekick integrations.



- **[Falcosidekick](https://github.com)**  

  Open-source integration daemon connecting Falco runtime security events to 60+ destinations including Slack, PagerDuty, Kafka, NATS, Loki, Elasticsearch, and AWS Lambda.



- **[Woodpecker CI](https://github.com)**  

  Lightweight, container-native open-source CI/CD engine executing automated security scans, OpenTofu deployments, and edge worker builds on Git events.



- **[Pomerium](https://github.com)**  

  Open-source identity-aware access proxy integrating Okta, Authentik, Keycloak, and Google Workspace with internal web apps and edge services for continuous zero-trust verification.



- **[Authentik](https://github.com)**  

  Flexible open-source Identity Provider (IdP) supporting OIDC, SAML, LDAP, SCIM 2.0, and programmable Python webhook/policy integrations for edge access control.



- **[Webhook (`adnanh/webhook`)](https://github.com)**  

  Lightweight, configurable open-source incoming webhook server written in Go for securely verifying HMAC signatures and triggering shell or API remediation hooks at the edge.



### Additional Strong Open-Source Options



- **[TheHive & Cortex](https://github.com)** — Scalable open-source Security Incident Response Platform (SIRP) and observable analysis engine for SOC investigations.

- **[MISP (Malware Information Sharing Platform)](https://github.com)** — Open-source threat-intelligence platform for sharing and syncing Indicators of Compromise (IoCs) directly into edge firewalls and SIEMs.

- **[Coraza WAF](https://github.com)** — Enterprise-grade open-source OWASP CRS-compatible WAF library written in Go for Caddy, Envoy, and Traefik edge proxies.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com)** — Generic, open-source signature format enabling SecOps teams to write detection rules once and convert them for any SIEM or log pipeline.
