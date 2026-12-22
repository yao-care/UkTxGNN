---
layout: default
title: Quinapril Hcl
parent: Model Prediction Only (L5)
nav_order: 594
evidence_level: L5
indication_count: 4
drugbank_id: DB00881
monitor_inn: "Quinapril"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome"]
last_modified_at: 2026-12-22
description: "Quinapril Hcl: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 14 NHSBSA BNF presentation codes"
---

# Quinapril Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Quinapril Hcl: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Quinapril hydrochloride is an angiotensin-converting enzyme (ACE) inhibitor marketed in the UK.
The TxGNN model predicts it may be relevant to **malignant hypertensive renal disease**,
but **no clinical trials or publications** were found for this indication, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for quinapril hcl: "Quinapril is deesterified to the principal metabolite, quinaprilat, which is an inhibitor of ACE activity in human subjects and animals. ACE is apeptidyl dipeptidase that catalyzes the conversion of angiotensin I to the vasoconstrictor, angiotensin II." ([DailyMed: quinapril prescribing information, Proficient Rx LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f33dbbb1-1a4a-42b0-a5c5-3ac905823206), label version 2021-01-01; accessed 2026-12-21.) Based on its known drug class, quinapril is an ACE inhibitor. It lowers blood pressure and reduces angiotensin II-mediated constriction of the efferent arteriole in the kidney, so a mechanistic link to hypertensive renal disease is plausible.

There are important caveats. Malignant hypertension is an acute emergency, usually managed with parenteral agents rather than oral ACE inhibitors. ACE inhibitors can also worsen renal function in patients with renovascular disease. The new indication is also close to the drug's established use in blood pressure control, so this may be an extension of existing use rather than a true repurposing. The score is a computational prediction only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

No approved indication text is recorded in these records.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205051Q0AAABAB | Quinapril 10mg tablets | Quinapril hydrochloride |
| 0205051Q0AAACAC | Quinapril 20mg tablets | Quinapril hydrochloride |
| 0205051Q0AAADAD | Quinapril 40mg tablets | Quinapril hydrochloride |
| 0205051Q0AAAAAA | Quinapril 5mg tablets | Quinapril hydrochloride |
| 0205051Q0BBABAB | Accupro 10mg tablets | Quinapril hydrochloride |
| 0205051Q0BBACAC | Accupro 20mg tablets | Quinapril hydrochloride |
| 0205051Q0BBADAD | Accupro 40mg tablets | Quinapril hydrochloride |
| 0205051Q0BBAAAA | Accupro 5mg tablets | Quinapril hydrochloride |
| 0205051P0BBAAAA | Accuretic 10mg/12.5mg tablets | Quinapril hydrochloride with diuretic |
| 0205051P0AAAAAA | Quinapril 10mg / Hydrochlorothiazide 12.5mg tablets | Quinapril hydrochloride with diuretic |
| 0205051Q0BCABAB | Quinil 10mg tablets | Quinapril hydrochloride |
| 0205051Q0BCACAC | Quinil 20mg tablets | Quinapril hydrochloride |
| 0205051Q0BCADAD | Quinil 40mg tablets | Quinapril hydrochloride |
| 0205051Q0BCAAAA | Quinil 5mg tablets | Quinapril hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Points relevant to this prediction, from general ACE inhibitor knowledge rather than the compiled data: monitor renal function and potassium, and take care with renovascular disease, where ACE inhibition can reduce kidney function.

## Other Predictions Listed (for context only)

These lower-ranked predictions are not the main focus of this report.

| Predicted Indication | TxGNN Score | Evidence Level | Note |
|------|------|------|------|
| Pulmonary hypertension with unclear multifactorial mechanism | 0.9985 | L5 | No trials or literature |
| Pulmonary hypertension owing to lung disease and/or hypoxia | 0.9985 | L5 | One 1996 preclinical study ([8873672](https://pubmed.ncbi.nlm.nih.gov/8873672/), *Circulation*) reported that quinapril reduced hypoxic pulmonary hypertension and vascular remodelling in an animal model |
| Braddock syndrome | 0.9979 | L5 | No trials or literature; no mechanistic rationale established |

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for malignant hypertensive renal disease has no supporting trials or publications (L5). Malignant hypertension is an acute emergency usually treated with parenteral agents, and ACE inhibitors carry renal risks in some patients.

**To proceed, the following is needed:**
- Mechanism of action data to support the mechanistic-link analysis
- Safety information (warnings and contraindications) from the SmPC and BNF
- Clinical or observational studies directly addressing malignant hypertensive renal disease
- Clarification of whether this is a genuinely new use or falls within existing hypertension use

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: quinapril prescribing information, Proficient Rx LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f33dbbb1-1a4a-42b0-a5c5-3ac905823206) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

