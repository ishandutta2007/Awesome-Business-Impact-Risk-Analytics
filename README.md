# Awesome-Business-Impact-Risk-Analytics

# Top Business Impact & Risk Analytics Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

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

> The global Governance, Risk & Compliance (GRC), Business Continuity Management (BCM), and Business Observability market exceeds **$25 billion** annually and is converging around **real-time operational resilience** (accelerated by EU **DORA** and **NIS2** regulations). While **ServiceNow**, **Archer**, **Fusion Risk Management**, and **LogicGate** anchor formal BIA registers and third-party risk workflows, APM and observability leaders (**Dynatrace**, **Cisco AppDynamics**, **Datadog**, **New Relic**) quantify live dollar-per-minute outage impact—and open-source projects like **CISO Assistant**, **Eramba**, **Cartography**, and **SigNoz** empower teams to self-host risk and dependency analytics.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS platforms for Business Impact Analysis (BIA), Business Continuity Management (BCM), Enterprise Risk/GRC, and Business Observability. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Risk / Impact Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Cisco AppDynamics (Business iQ)](https://appdynamics.com)** | **~$230B+ Parent Market Cap** (NASDAQ: CSCO; $53B+ Cisco annual revenue) | 🔷 Enterprise APM and **Business iQ** platform correlating application performance, infrastructure health, and user journeys directly to real-time revenue and conversion metrics. | Real-time business transaction monitoring, revenue-at-risk & release impact analytics | **Custom enterprise pricing** (Starts **~$6–$60/CPU-core/month**; Business iQ bundled in Enterprise) | **15-day free trial** with full access to APM and Business iQ dashboards |
| **[ServiceNow (BCM & IRM)](https://servicenow.com)** | **~$180B+ Market Cap** (NYSE: NOW; $10.5B+ annual revenue) | 🟢 Enterprise **Business Continuity Management (BCM)** and Integrated Risk Management (IRM) built on the Now Platform with CMDB-linked BIA, crisis recovery, and resilience testing. | Automated BIA dependency mapping, RTO/RPO modeling, crisis command & operational resilience | **Custom enterprise pricing** (Modular enterprise licensing based on fulfiller users & asset nodes) | **Free Personal Developer Instance** (**ServiceNow PDI**) for testing BCM/IRM workflows |
| **[Datadog (Digital Experience & Watchdog)](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG; $2.6B+ annual revenue) | 🐶 Cloud-scale observability platform connecting service maps, RUM user sessions, SLO error budgets, and Watchdog AI anomaly detection to business KPIs and outage impact. | Service dependency maps, user-impact quantification, SLO burn-rate & incident management | **Pay-as-you-go per host/session** (APM starts **$31/host/mo**; RUM starts **$1.50/1K sessions**) | **Permanent Free Tier** (Core infrastructure up to 5 hosts) + **14-day full free trial** |
| **[Motorola Solutions (Noggin)](https://noggin.io)** | **~$75B+ Parent Market Cap** (NYSE: MSI; acquired Noggin in 2024) | 🚨 Integrated **Business Continuity, Crisis Management, and Operational Resilience** platform unifying BIA, incident response, emergency mass notifications, and physical/cyber risk. | ISO 22301 BIA templates, crisis command center, continuity plans & resilience exercises | **Custom enterprise pricing** (Annual SaaS subscription scaled by users, sites, and modules) | **No permanent free tier**; tailored enterprise resilience demo & consultation |
| **[Dynatrace (Business Analytics & Davis AI)](https://dynatrace.com)** | **~$16B+ Market Cap** (NYSE: DT; $1.6B+ annual revenue) | ⚡ AI-powered observability and **Business Impact Analysis** platform using **Smartscape** topology and **Davis AI** to automatically calculate exact user and revenue impact of outages. | Automatic Smartscape dependency graph, causal AI root-cause, real-time business impact & DORA | **Consumption-based DPS** (Starts **~$0.08/hour** per 8 GiB host for Full-Stack; custom Business Analytics) | **15-day free trial** with full Smartscape topology, Davis AI, and Business Analytics |
| **[New Relic (Pathpoint & APM)](https://newrelic.com)** | **~$6.5B+ Acquisition** (Acquired by Francisco Partners & TPG for $6.5B) | 🌐 All-in-one observability platform featuring **New Relic Pathpoint** to map technical telemetry (`APM`, `RUM`, `Synthetics`) onto end-to-end business stages and financial impact. | Business stage health modeling, service maps, SLO tracking, and incident intelligence | **$0/month** (100GB/mo data ingest + 1 Full Platform user free); **$49/month** Core user + **$0.30/GB** | **Permanent Free Tier** (100GB/month ingest and 1 Full Platform user forever) |
