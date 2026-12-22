---
layout: default
title: Pioglitazone Hcl
parent: Model Prediction Only (L5)
nav_order: 556
evidence_level: L5
indication_count: 9
drugbank_id: DB01132
monitor_inn: "Pioglitazone"
predicted_indications: ["opsismodysplasia", "focal stiff limb syndrome", "classic stiff person syndrome", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
last_modified_at: 2026-12-22
description: "Pioglitazone Hcl: predicted new indication Opsismodysplasia (evidence level L5). In the UK: 23 NHSBSA BNF presentation codes"
---

# Pioglitazone Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
{: .fs-6 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Pharmacist Assessment Report

</div>

## Pioglitazone Hcl: Opsismodysplasia
{: .text-alpha }

## One-Sentence Summary

Pioglitazone is an insulin-sensitising thiazolidinedione (PPAR-gamma agonist) marketed in the UK.
The TxGNN model predicts it may be relevant to **opsismodysplasia**, with a score of **0.9959**.
However, there are **no clinical trials and no publications** supporting this prediction, so it remains a model-only hypothesis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Opsismodysplasia |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pioglitazone hcl: "ACTOS is a thiazolidinedione that depends on the presence of insulin for its mechanism of action. ACTOS decreases insulin resistance in the periphery and in the liver resulting in increased insulin-dependent glucose disposal and decreased hepatic glucose output. […] Pioglitazone is not an insulin secretagogue." ([DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c), label version 2025-03-28; accessed 2026-12-21.) Based on general pharmacology, pioglitazone activates PPAR-gamma and improves insulin sensitivity.

Opsismodysplasia is a rare skeletal dysplasia caused by INPPL1 mutations (loss of SHIP2 function), which affects PI3K/insulin signalling and growth plate development. A theoretical connection through insulin/PI3K signalling exists, but it is speculative. No mechanistic link has been established, and the high model score is not backed by any trial or publication.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for opsismodysplasia. Publications retrieved for other predicted conditions (general reviews on type 2 diabetes and thiazolidinediones) do not address this disease and are not used as evidence here.

## UK Market Information

Indication text, dosage form and authorisation numbers in the standard PL format are not recorded in the local data, so the table below shows the single-ingredient records using the identifiers available.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0601023B0AAAAAA | Pioglitazone 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0AAAEAE | Pioglitazone 15mg/5ml oral suspension | Pioglitazone hydrochloride |
| 0601023B0AAABAB | Pioglitazone 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0AAADAD | Pioglitazone 30mg/5ml oral suspension | Pioglitazone hydrochloride |
| 0601023B0AAACAC | Pioglitazone 45mg tablets | Pioglitazone hydrochloride |
| 0601023B0AAAFAF | Pioglitazone 45mg/5ml oral suspension | Pioglitazone hydrochloride |
| 0601023B0BBAAAA | Actos 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0BBABAB | Actos 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0BBACAC | Actos 45mg tablets | Pioglitazone hydrochloride |
| 0601023W0BBAAAA | Competact 15mg/850mg tablets | Metformin hydrochloride/pioglitazone |
| 0601023B0BEAAAA | Diabiom 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0BEABAB | Diabiom 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0BEACAC | Diabiom 45mg tablets | Pioglitazone hydrochloride |
| 0601023B0BDACAA | Glidipion 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0BDAAAB | Glidipion 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0BDABAC | Glidipion 45mg tablets | Pioglitazone hydrochloride |
| 0601023B0BCADAA | Glizofar 15mg tablets (Arrow) | Pioglitazone hydrochloride |
| 0601023B0BCAAAA | Glizofar 15mg tablets (Teva) | Pioglitazone hydrochloride |
| 0601023B0BCAEAB | Glizofar 30mg tablets (Arrow) | Pioglitazone hydrochloride |
| 0601023B0BCABAB | Glizofar 30mg tablets (Teva) | Pioglitazone hydrochloride |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Combination products (for example pioglitazone/metformin) are not used here to describe the single-ingredient drug.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. No trial or publication addresses opsismodysplasia, no mechanistic link is established, and the evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a mechanistic case linking PPAR-gamma agonism to SHIP2/INPPL1 loss of function
- Preclinical evidence in relevant models of opsismodysplasia
- Safety information from the SmPC and BNF, which was not available in the data compiled for this report
- Assessment of the clinical need and feasibility of a trial in this very rare paediatric skeletal condition

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

