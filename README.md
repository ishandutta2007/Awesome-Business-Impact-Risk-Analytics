# Awesome Business Impact & Risk Analytics

![Awesome Business Impact & Risk Analytics](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Business-Impact-Risk-Analytics?style=social)](https://github.com/ishandutta2007/Awesome-Business-Impact-Risk-Analytics/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Business-Impact-Risk-Analytics?style=social)](https://github.com/ishandutta2007/Awesome-Business-Impact-Risk-Analytics/network/members)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

---

# 🚀 Awesome Business Impact & Risk Analytics

> 🌟 A curated directory of leading enterprise Business Impact Analysis (BIA), Business Continuity Management (BCM), Integrated Risk & GRC platforms, Digital Experience / Business Observability suites, open-source GRC & risk registers, service dependency topology mappers, and incident response frameworks for **Operational Resilience**, **RTO/RPO Modeling**, and **Real-Time Revenue Impact Quantification**.

---

## 📌 Overview

As enterprise resilience mandates (**DORA**, **ISO 22301**, **NIS2**, **SEC Cyber Disclosure Rules**) require organizations to connect technical infrastructure outages directly to financial loss, SLA penalties, and critical business processes, **Business Impact & Risk Analytics** unifies **Business Continuity Management (BCM / GRC)** with **Real-Time Business Observability**.

This repository tracks the end-to-end business impact analysis, resilience, and risk analytics stack:

- ☁️ **SaaS / Hosted Platforms**: Business observability & real-time revenue impact platforms (**Dynatrace Business Analytics**, **Datadog**, **New Relic**, **Cisco AppDynamics**), enterprise GRC & operational resilience suites (**ServiceNow BCM**, **Archer**, **LogicGate Risk Cloud**, **Fusion Risk Management**), and crisis/continuity platforms (**Noggin / Motorola Solutions**, **Castellan / Riskonnect**).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted GRC, risk register & ISO 22301 compliance platforms (**CISO Assistant**, **Eramba**, **SimpleRisk**, **Monarc**, **OpenGRC**, **RegScale / OSCAL**), open-source incident management & crisis response (**PagerDuty/Dispatch**, **Incident.io alternatives**, **TheHive**, **Uptime Kuma**), and service dependency & business impact observability engines (**OpenTelemetry**, **SigNoz**, **Apache SkyWalking**, **Jaeger**, **Cartography**, **Kiali**).

- 📑 **Resilience & Risk Standards**: Global continuity and risk frameworks (`ISO 22301`, `ISO 31000`, `NIST OSCAL`, `DORA`, `RTO / RPO / MTPD`, `OpenTelemetry Semantic Conventions`) enabling automated dependency mapping and quantified risk scoring.

---

## 📑 Table of Contents

- [💡 What is Business Impact & Risk Analytics?](#-what-is-business-impact--risk-analytics)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Business Impact & Risk Analytics?

| Discipline / Layer | Core Metrics & Models | Primary Focus |
|:---|:---|:---|
| **Business Impact Analysis (BIA) & BCM** | `RTO`, `RPO`, `MTPD`, Dependency Trees | 🏢 Identifying critical business processes, quantifying financial/reputational loss per hour of downtime, and orchestrating disaster recovery playbooks (`ISO 22301`). |
| **Business Observability & Revenue Impact** | Conversion Funnel, Dollar-at-Risk & Topology | 📈 Correlating microservice latency, errors, and infrastructure failures directly to lost checkout revenue, affected VIP customers, and SLA breaches (`Dynatrace`, `AppDynamics`). |
| **Open-Source GRC & Dependency Graphs** | Risk Registers, `OSCAL` & Asset Topology | 🛠️ Self-hosting enterprise risk registers (`CISO Assistant`, `Eramba`, `SimpleRisk`) and auto-discovering cloud/service blast radius (`Cartography`, `SkyWalking`). |

---

## 📊 Sector Overview & Market Dynamics

> The global Governance, Risk & Compliance (GRC), Business Continuity Management (BCM), and Business Observability market exceeds **$25 billion** annually and is converging around **real-time operational resilience** (accelerated by EU **DORA** and **NIS2** regulations). The sector is **moderately fragmented**—rather than winner-take-all—split between specialized BCM/GRC platforms (**ServiceNow**, **Noggin**) and enterprise APM/business observability leaders (**Cisco AppDynamics**, **Datadog**, **Dynatrace**, **New Relic**), alongside a growing ecosystem of open-source risk and dependency analytics tools.

---

## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial SaaS platforms for Business Impact Analysis (BIA), Business Continuity Management (BCM), Enterprise Risk/GRC, and Business Observability. Companies are **sorted by size (market cap/valuation/revenue, descending)**:


| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Risk / Impact Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Cisco AppDynamics (Business iQ)](https://appdynamics.com)** | **~$230B+ Parent Market Cap** (NASDAQ: CSCO; $53B+ Cisco annual revenue) | 🔷 Enterprise APM and **Business iQ** platform correlating application performance, infrastructure health, and user journeys directly to real-time revenue and conversion metrics. | Real-time business transaction monitoring, revenue-at-risk & release impact analytics | Starts **~$6/CPU-core/month** (Infrastructure) to **$60/CPU-core/month** (APM/Business iQ) | **15-day free trial** with full access to APM and Business iQ dashboards |
| **[ServiceNow (BCM & IRM)](https://servicenow.com)** | **~$180B+ Market Cap** (NYSE: NOW; $10.5B+ annual revenue) | 🟢 Enterprise **Business Continuity Management (BCM)** and Integrated Risk Management (IRM) built on the Now Platform with CMDB-linked BIA, crisis recovery, and resilience testing. | Automated BIA dependency mapping, RTO/RPO modeling, crisis command & operational resilience | Starts **~$125/user/month** (IRM Standard; ~$60,000+/yr enterprise floor) | **Free Personal Developer Instance** (**ServiceNow PDI**, 10-day inactivity limit) for testing BCM/IRM workflows |
| **[Motorola Solutions (Noggin)](https://noggin.io)** | **~$75B+ Parent Market Cap** (NYSE: MSI; acquired Noggin in 2024) | 🚨 Integrated **Business Continuity, Crisis Management, and Operational Resilience** platform unifying BIA, incident response, emergency mass notifications, and physical/cyber risk. | ISO 22301 BIA templates, crisis command center, continuity plans & resilience exercises | Starts **~$48,000–$50,000+/year** (~$75,000 AUD/yr baseline enterprise setup) | **Guided enterprise trial/demo** (no permanent free tier; time-limited POC upon request) |
| **[Datadog (Digital Experience & Watchdog)](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG; $2.6B+ annual revenue) | 🐶 Cloud-scale observability platform connecting service maps, RUM user sessions, SLO error budgets, and Watchdog AI anomaly detection to business KPIs and outage impact. | Service dependency maps, user-impact quantification, SLO burn-rate & incident management | APM starts **$31/host/month**; RUM starts **$1.50/1K sessions** | **Permanent Free Tier** (Core infrastructure up to 5 hosts, 1-day metric retention) + **14-day full free trial** |
| **[Dynatrace (Business Analytics & Davis AI)](https://dynatrace.com)** | **~$16B+ Market Cap** (NYSE: DT; $1.6B+ annual revenue) | ⚡ AI-powered observability and **Business Impact Analysis** platform using **Smartscape** topology and **Davis AI** to automatically calculate exact user and revenue impact of outages. | Automatic Smartscape dependency graph, causal AI root-cause, real-time business impact & DORA | Starts **~$0.08/hour per 8 GiB host** (Full-Stack DPS) | **15-day free trial** with full Smartscape topology, Davis AI, and Business Analytics |
| **[New Relic (Pathpoint & APM)](https://newrelic.com)** | **~$6.5B+ Acquisition** (Acquired by Francisco Partners & TPG for $6.5B) | 🌐 All-in-one observability platform featuring **New Relic Pathpoint** to map technical telemetry (`APM`, `RUM`, `Synthetics`) onto end-to-end business stages and financial impact. | Business stage health modeling, service maps, SLO tracking, and incident intelligence | **$0/month** (100GB/mo + 1 Full user); **$49/month** Core user + **$0.30/GB** | **Permanent Free Tier** (100GB/month ingest and 1 Full Platform user forever) |

---

## 🛠️ Open-Source GitHub Projects

Below is a curated list of open-source Business Impact Analysis (BIA), GRC, service dependency mapping, and observability repositories, **sorted by GitHub_Stars (descending)**:

| Project | GitHub_Stars | Category & Core Capabilities | License |
|:---|:---|:---|:---|
| **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** | [![Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers) | 🟢 Self-hosted uptime monitoring, status pages, and multi-channel incident alerting for SLA tracking | MIT |
| **[SigNoz](https://github.com/SigNoz/signoz)** | [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) | 📊 OpenTelemetry-native APM, distributed tracing, and metrics for correlating latency/errors to business impact | Apache-2.0 / ELv2 |
| **[Apache SkyWalking](https://github.com/apache/skywalking)** | [![Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers) | 🌌 Distributed application performance monitoring and service dependency topology mapping | Apache-2.0 |
| **[Jaeger](https://github.com/jaegertracing/jaeger)** | [![Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) | 🔍 End-to-end distributed tracing for root-cause analysis and microservice blast-radius investigation | Apache-2.0 |
| **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | 📡 Vendor-neutral telemetry pipeline for collecting traces, metrics, and logs powering business observability | Apache-2.0 |
| **[CISO Assistant](https://github.com/intuitem/ciso-assistant-community)** | [![Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers) | 🛡️ Open-source GRC, risk register, BIA, and compliance management (`ISO 27001`, `DORA`, `NIS2`, `ISO 22301`) | MIT / AGPL-3.0 |
| **[Cartography](https://github.com/cartography-cncf/cartography)** | [![Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers) | 🗺️ CNCF infrastructure & cloud asset graph (Neo4j) for mapping technical dependencies and blast radius | Apache-2.0 |
| **[TheHive](https://github.com/TheHive-Project/TheHive)** | [![Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers) | 🐝 Scalable Security Incident Response Platform (SIRP) for coordinating crisis and cyber-resilience workflows | AGPL-3.0 |
| **[Kiali](https://github.com/kiali/kiali)** | [![Stars](https://img.shields.io/github/stars/kiali/kiali?style=social&color=white)](https://github.com/kiali/kiali/stargazers) | 🕸️ Service mesh observability console visualizing real-time service topology, traffic flow, and health | Apache-2.0 |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Business-Impact-Risk-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Business-Impact-Risk-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Business Impact & Risk Analytics**! 🙏

If you found this curated directory helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools, frameworks, or pricing updates via Pull Request
- 📢 **Share** it with your SRE, GRC, and operational resilience teams
- ☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Business-Impact-Risk-Analytics&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Business-Impact-Risk-Analytics_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Business-Impact-Risk-Analytics_growth.svg">
  </picture>
</a>
