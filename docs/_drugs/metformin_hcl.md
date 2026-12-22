---
layout: default
title: Metformin Hcl
parent: Model Prediction Only (L5)
nav_order: 436
evidence_level: L5
indication_count: 5
drugbank_id: DB00331
monitor_inn: "Metformin"
predicted_indications: ["classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy"]
last_modified_at: 2026-12-22
description: "Metformin Hcl: predicted new indication Classic stiff person syndrome (evidence level L5). In the UK: 101 NHSBSA BNF presentation codes"
---

# Metformin Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Metformin Hcl: Classic stiff person syndrome
{: .text-alpha }

## One-Sentence Summary

Metformin hydrochloride is a biguanide medicine marketed in the UK in many single-ingredient and combination products.
The TxGNN model predicts it may be relevant to **classic stiff person syndrome**, but **no clinical trials and no publications** were found in the data compiled for this report to support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Classic stiff person syndrome |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (101 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 101 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metformin hcl: "Metformin is an antihyperglycemic agent which improves glucose tolerance in patients with type 2 diabetes mellitus, lowering both basal and postprandial plasma glucose. Metformin decreases hepatic glucose production, decreases intestinal absorption of glucose, and improves insulin sensitivity by increasing peripheral glucose uptake and utilization." ([DailyMed: Metformin Hydrochloride Extended Release (metformin hydrochloride) prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=14f3091c-f243-4364-b433-727c7d4ef8d5), label version 2026-07-07; accessed 2026-12-21.) Metformin is generally known to activate AMPK and to have anti-inflammatory and immunomodulatory effects. This offers a plausible but unverified link to an autoimmune, anti-GAD65-associated disorder such as stiff person syndrome.

Stiff person syndrome often co-occurs with type 1 diabetes and other autoimmune conditions. This is a comorbidity association and not evidence that metformin treats the condition.

The identical score (0.9945) given to the closely related focal stiff limb syndrome suggests the prediction may be driven by shared network neighbours (a similar disease phenotype) rather than by independent disease-specific signal. The score is a model output only and has not been validated by any study.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

No indication text is recorded for any of them. The main single-ingredient products are listed below (up to 5).

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0601022B0AAAVAV | Metformin 1g modified-release tablets | Metformin hydrochloride |
| 0601022B0AAAXAX | Metformin 1g oral powder sachets sugar free | Metformin hydrochloride |
| 0601022B0AABABA | Metformin 1g tablets | Metformin hydrochloride |
| 0601022B0AAAMAM | Metformin 1g/5ml oral solution | Metformin hydrochloride |
| 0601022B0AAAYAY | Metformin 1g/5ml oral solution sugar free | Metformin hydrochloride |
| 0601022B0AAAKAK | Metformin 250mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAALAL | Metformin 425mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAASAS | Metformin 500mg modified-release tablets | Metformin hydrochloride |
| 0601022B0AAAWAW | Metformin 500mg oral powder sachets sugar free | Metformin hydrochloride |
| 0601022B0AAABAB | Metformin 500mg tablets | Metformin hydrochloride |
| 0601022B0AAAIAI | Metformin 500mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAARAR | Metformin 500mg/5ml oral solution sugar free | Metformin hydrochloride |
| 0601022B0AAANAN | Metformin 5mg/5ml oral solution | Metformin hydrochloride |
| 0601022B0AAATAT | Metformin 750mg modified-release tablets | Metformin hydrochloride |
| 0601022B0AAAQAQ | Metformin 850mg capsules | Metformin hydrochloride |
| 0601022B0AABBBB | Metformin 850mg modified-release tablets | Metformin hydrochloride |
| 0601022B0AAADAD | Metformin 850mg tablets | Metformin hydrochloride |
| 0601022B0AAAJAJ | Metformin 850mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAAZAZ | Metformin 850mg/5ml oral solution sugar free | Metformin hydrochloride |
| 0601023AJAAAAAA | Alogliptin 12.5mg / Metformin 1g tablets | Alogliptin/metformin |

Showing 20 of 101 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers shown are NHS BNF-style product codes, not MHRA PL numbers.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no trials or publications for classic stiff person syndrome, so the evidence level is L5. Mechanism and safety data are also missing.

**To proceed, the following is needed:**
- Mechanism of action data to test the proposed link with an autoimmune, anti-GAD65-associated disorder
- Any clinical or preclinical studies of metformin in stiff person syndrome
- Warnings, contraindications and interaction data from the SmPC and BNF, as a prerequisite for safety screening
- Expert neurological input on whether the prediction is clinically meaningful, given the identical score for focal stiff limb syndrome

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Metformin Hydrochloride Extended Release (metformin hydrochloride) prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=14f3091c-f243-4364-b433-727c7d4ef8d5) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

