# Context of the Organisation & Interested Parties Register (Clauses 4.1 & 4.2)

**Standard:** ISO/IEC 27001:2022 *(incorporating Amendment 1:2024)*  
**Version:** 1.0 | **Review Cycle:** Annual  

---

## 1. Internal & External Issues (Clause 4.1)

| Category | Issue Description | Impact on ISMS | Action / Response |
| :--- | :--- | :--- | :--- |
| **External — Legal** | UK GDPR & Data Protection Act 2018 compliance | Fines & reputational damage if customer PII is breached | Enforce encryption, access controls, and DPA clauses |
| **External — Threat Landscape** | Rising ransomware & phishing targeting UK SMEs | Operational downtime, data loss, financial extortion | MFA, EDR, immutable backups (`A.8.13`), staff training |
| **External — Climate Change *(Amd 1:2024)*** | Extreme weather (flooding/power outages in Yorkshire) affecting Sheffield office connectivity | Potential disruption to local office operations | Cloud-first architecture, remote-work continuity, UPS/backup connectivity |
| **Internal — Workforce** | Hybrid/remote working across 65 staff | Increased risk of lost/stolen devices or insecure Wi-Fi | Full-disk encryption, MDM remote wipe, VPN policy |
| **Internal — Resources** | Lean SME IT team (no dedicated 24/7 internal SOC) | Delayed detection or alert fatigue | Use automated alerting, central logging, and outsourced EDR monitoring |

## 2. Interested Parties & Requirements (Clause 4.2)

| Interested Party | Key Security Expectations / Requirements | Relevance to Climate Change *(Amd 1:2024)* |
| :--- | :--- | :--- |
| **Customers / Clients** | Confidentiality, integrity, and high availability of shipment & PII data | Require service continuity during adverse weather events |
| **Employees** | Secure remote working tools, clear acceptable use rules, privacy of HR records | Safe remote access during travel disruptions |
| **ICO (UK Regulator)** | Lawful processing, breach notification within 72 hours, demonstrable controls | Not directly applicable |
| **SaaS & Cloud Vendors** | Clear contractual security obligations, timely incident escalation | Cloud provider datacentre resilience & energy efficiency |
| **Shareholders / Directors** | Risk reduction, regulatory compliance, cyber insurance eligibility | Business resilience against physical/environmental disruption |
