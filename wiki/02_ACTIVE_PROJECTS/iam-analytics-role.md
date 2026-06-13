---
type: project
title: "IAM Analytics Role — Target Job"
updated: 2026-06-13
tags:
  - career
  - iam
  - cybersecurity
  - active-project
status: active
related:
  - "[[data-analytics-roadmap]]"
---

# IAM Analytics Role — Target Job

Specific job target: Identity and Access Management (IAM) Data Analyst, aligned with defence security standards.

---

## What the Role Actually Does

- Analyse identity and account data to detect trends, anomalies, policy violations, access risks
- Design/implement RBAC (Role-Based Access Control) and ABAC (Attribute-Based Access Control) models
- Build secure, auditable dashboards monitoring access provisioning, deprovisioning, entitlements
- Conduct access reviews, support audit and compliance
- Automate reporting, translate complex data into actionable insights

---

## Required Technical Stack

| Tool / Platform | Priority |
|---|---|
| SQL (large, complex datasets from multiple systems) | Core |
| Power BI / Tableau / Looker | Core |
| Microsoft Entra ID (Azure AD) | High |
| SailPoint (IdentityIQ or IdentityNow) | High |
| Okta, ForgeRock, Microfocus NetIQ | Medium |
| Python or JavaScript (scripting/automation) | Medium |
| Splunk (event-driven data, SIEM) | Useful |

---

## Certifications — Prioritised

| Priority | Certification | Why |
|---|---|---|
| High | **Microsoft SC-300** (Identity and Access Administrator) | Covers Entra ID, identity lifecycle, authentication, conditional access |
| High | **Microsoft PL-300** (Power BI Data Analyst) | Directly maps to auditable dashboard requirement |
| Medium | **SailPoint Certified Identity Administrator** | Industry leader for access reviews and certifications |
| Medium | **Python for Data Analysis** (Pandas/NumPy focus) | Automation of reporting processes |

---

## Frameworks to Know (Defence Standards)

- **NIST SP 800-63** — Digital Identity Guidelines
- **NIST SP 800-53** — Security and Privacy Controls

These are what compliance auditors use. Being able to cite them and translate data into compliance-relevant insights separates a tool user from a defence-grade analyst.

---

## Key Concepts to Learn

- **IAM lifecycle:** joiner/mover/leaver workflows
- **PAM (Privileged Access Management):** elevated accounts, just-in-time access
- **Access certification / recertification:** periodic reviews, role mining
- **Anomaly detection:** behavioural analytics, event-driven data, detecting outliers in access patterns
- **RBAC vs ABAC:** role-based (job title → access) vs attribute-based (time, location, device → access)

---

## Connection to Analytics Roadmap

The IAM role is the *application layer* on top of the data analytics skills in [[data-analytics-roadmap]]. SQL is used to query identity data across multiple systems (HR, AD, SailPoint). Power BI is used to build the dashboards. Python is used to automate reporting.

SC-300 and PL-300 together cover the specific job requirements. Get those two, then add SailPoint.
