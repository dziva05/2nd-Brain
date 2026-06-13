---
type: project
title: "Data Analytics Career Roadmap"
updated: 2026-06-13
tags:
  - career
  - data-analytics
  - sql
  - power-bi
  - active-project
status: active
related:
  - "[[the-fog-machine]]"
  - "[[nootropics-stack]]"
  - "[[iam-analytics-role]]"
---

# Data Analytics Career Roadmap

Active career transition. Path is decided — do not path-find. Execute.

---

## The Stack (Decided)

**Phase 1 — SQL Bedrock** → **Phase 2 — Power BI / Visualisation** → **Phase 3 — Python/AI Multiplier** → **Phase 4 — Portfolio / Proof**

Searching for a "better path" is The Fog trying to keep movement stationary. This is the path.

---

## Phase 1: SQL Bedrock

**Objective:** Querying, Joins, CTEs, Window Functions.
**Success metric:** 90%+ accuracy on first attempt across top 50 LeetCode/HackerRank SQL problems.

**Why SQL first:** It is the language of data. Every other tool (Power BI, Python) is built on or alongside it. Without SQL fluency, the subsequent phases are slower.

The Evidence Log for this phase: *lines written per day*, *problems solved per session*. Not how you felt. Not how many hours you sat there.

---

## Phase 2: Power BI — PL-300 Certification

**Target cert:** Microsoft PL-300 (Power BI Data Analyst)
**Exam strategy:** Book the seat with a non-refundable fee. Manufacture the synthetic crisis.

**Key areas:**
- Power Query (data prep) — 25% of exam
- Data Modelling (star schemas, relationships, one-to-many/many-to-many)
- DAX — especially the `CALCULATE` function. This is the most important function in Power BI.
- Visualising data: AI Visuals, Forecasting, Trend Lines
- Row-Level Security (RLS)

**DAX-to-math connection:** Conditional Probability (Stats 2 Ch. 2) maps directly to DAX filter context. "The probability of X *given* Y" is exactly how `CALCULATE` works.

---

## Phase 3: Python as Multiplier

**Objective:** Automate a manual task from Phase 1/2 using Pandas/NumPy. Use LLM prompting to accelerate.
**Libraries to focus on:** `pandas`, `numpy`, `requests` (for IAM tool APIs).

---

## Phase 4: Portfolio / Proof

One end-to-end project published on GitHub. This is the Evidence-Based Theory in final form.

---

## A-Level Math Foundation

The Edexcel books being worked through as support:

| Book | ISBN | Priority chapters |
|---|---|---|
| Pure Year 1 | 978-1-292-18339-8 | Ch 1 (Algebra), Ch 3 (Equations), Ch 5 (Straight Line Graphs), Ch 14 (Exponentials & Logs) |
| Pure Year 2 | 978-1-292-18340-4 | Ch 12-13 (Calculus — rate of change concept), Ch 11 (Vectors — AI/embedding foundation) |
| Stats & Mechanics Y2 | 978-1-4469-4407-3 | Ch 1 (Regression), Ch 2 (Conditional Probability), Ch 3 (Normal Distribution). **Ignore Mechanics sections.** |

**Top 5 chapters by DA ROI:**
1. Stats Y2 Ch 1 — Regression & Correlation (proves Variable A affects Variable B)
2. Stats Y2 Ch 3 — Normal Distribution (interpreting outliers, Power BI spikes)
3. Pure Y1 Ch 14 — Exponentials & Logs (data scaling for exponential datasets)
4. Stats Y2 Ch 2 — Conditional Probability (mirrors DAX CALCULATE filter context)
5. Pure Y1 Ch 5 — Straight Line Graphs (linear regression, trend lines)

**Study protocol:** Start with Stats Y2 Ch 1 (Regression). It is the closest to real-world Data Science in the entire stack.

---

## IAM Analytics Target Role

A specific job target also mapped in [[iam-analytics-role]]. Key requirements:
- RBAC/ABAC model design and analysis
- Identity lifecycle management, access reviews, anomaly detection
- **Platforms:** Microsoft Entra ID (Azure AD), SailPoint, Okta, NetIQ, ForgeRock
- **Certifications:** SC-300 (Entra ID) high priority, PL-300 (Power BI) high priority, SailPoint Administrator medium

**NIST frameworks to know:** SP 800-63 (Digital Identity Guidelines), SP 800-53 (Security and Privacy Controls) — essential for defense-standard compliance work.

---

## The Evidence Log — Target Metrics

| Area | Daily Floor | Weekly Ceiling |
|---|---|---|
| SQL | 1 LeetCode problem | 10 problems completed |
| Power BI | 30 min practice | One dashboard built |
| Math | 1 chapter exercise set | Full chapter |
| Python | 1 script touched | 1 automation task |
