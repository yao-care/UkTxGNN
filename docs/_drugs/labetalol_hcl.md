---
layout: default
title: Labetalol Hcl
parent: Model Prediction Only (L5)
nav_order: 387
evidence_level: L5
indication_count: 3
drugbank_id: DB00598
monitor_inn: "Labetalol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia"]
last_modified_at: 2026-12-22
description: "Labetalol Hcl: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 19 NHSBSA BNF presentation codes"
---

# Labetalol Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Labetalol Hcl: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Labetalol is a combined alpha-1 and non-selective beta-adrenergic blocker.
The TxGNN model predicts it may be relevant to **malignant hypertensive renal disease**,
but **no clinical trials and no publications** directly studying this condition were identified, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9908 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (19 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 19 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for labetalol hcl: "Labetalol hydrochloride combines both selective, competitive, alpha1‑adrenergic blocking and nonselective, competitive, beta‑adrenergic blocking activity. The ratios of alpha- to beta‑blockade have been estimated to be approximately 1:3 and 1:7 following oral and intravenous (IV) administration, respectively." ([DailyMed: labetalol hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e2e50571-d8c1-43e7-b90f-877ba1c35c9b), label version 2026-08-31; accessed 2026-12-21.) Labetalol is known to combine alpha-1 blockade with non-selective beta-blockade, and it is used in the UK as an antihypertensive in both oral and injectable forms.

Lowering blood pressure is mechanistically plausible for malignant hypertension with renal involvement, since controlling severe blood pressure elevation is central to limiting further kidney injury. However, the score is a model prediction only. Because labetalol is already used for severe hypertension and hypertensive emergencies, the signal may simply reflect existing clinical practice rather than a genuine repurposing opportunity. Confirming this would need independent guideline or label review, which is outside the data compiled here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for malignant hypertensive renal disease.

## UK Market Information

Approved indication text is not recorded in the local data. Main authorisations:

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0204000I0AAANAN | Labetalol 1.5mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAACAC | Labetalol 100mg tablets | Labetalol hydrochloride |
| 0204000I0AAAAAA | Labetalol 100mg/20ml solution for injection ampoules | Labetalol hydrochloride |
| 0204000I0AAALAL | Labetalol 100mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAAMAM | Labetalol 10mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAADAD | Labetalol 200mg tablets | Labetalol hydrochloride |
| 0204000I0AAAJAJ | Labetalol 200mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAAKAK | Labetalol 25mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAAEAE | Labetalol 400mg tablets | Labetalol hydrochloride |
| 0204000I0AAABAB | Labetalol 50mg tablets | Labetalol hydrochloride |
| 0204000I0AAAPAP | Labetalol 50mg/10ml inj pre-filled syringes | Labetalol hydrochloride |
| 0204000I0AAAIAI | Labetalol 50mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAARAR | Labetalol 5mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0AAAQAQ | Labetalol 75mg/5ml oral liquid | Labetalol hydrochloride |
| 0204000I0BCABAC | Trandate 100mg tablets | Labetalol hydrochloride |
| 0204000I0BCAEAA | Trandate 100mg/20ml solution for injection ampoules | Labetalol hydrochloride |
| 0204000I0BCACAD | Trandate 200mg tablets | Labetalol hydrochloride |
| 0204000I0BCADAE | Trandate 400mg tablets | Labetalol hydrochloride |
| 0204000I0BCAAAB | Trandate 50mg tablets | Labetalol hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high TxGNN score (0.9908) but no supporting trials or publications, so it stays at evidence level L5. Any apparent signal may only reflect labetalol's established use in severe hypertension.

**To proceed, the following is needed:**
- Review of current guidelines and the SmPC to establish whether this use is already covered by existing practice
- Mechanism of action data
- Safety information from the SmPC and BNF, which was not available in the data compiled for this report
- Any clinical studies of labetalol specifically in malignant hypertension with renal involvement

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: labetalol hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e2e50571-d8c1-43e7-b90f-877ba1c35c9b) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

