---
layout: default
title: Imidapril Hcl
parent: Model Prediction Only (L5)
nav_order: 361
evidence_level: L5
indication_count: 4
drugbank_id: DB11783
monitor_inn: "Imidapril"
predicted_indications: ["pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "malignant hypertensive renal disease", "Braddock syndrome"]
last_modified_at: 2026-12-22
description: "Imidapril Hcl: predicted new indication Pulmonary hypertension with unclear multifactorial mechanism (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Imidapril Hcl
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

## Imidapril Hcl: Pulmonary hypertension with unclear multifactorial mechanism
{: .text-alpha }

## One-Sentence Summary

Imidapril is an angiotensin-converting enzyme (ACE) inhibitor prodrug that is marketed in the UK.
The TxGNN model predicts it may be relevant to **pulmonary hypertension with unclear multifactorial mechanism**.
At present there are **no registered clinical trials** and **no publications** directly supporting this prediction, so it remains a computational hypothesis.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension with unclear multifactorial mechanism |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

The reasoning below therefore rests on class-level knowledge. ChEMBL (EMBL-EBI) records the mechanism of action of imidapril hcl as: Angiotensin-converting enzyme inhibitor ([ChEMBL CHEMBL317094 (imidapril): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL317094), CC BY-SA 3.0; accessed 2026-12-21.)

Imidapril is converted in the body to its active metabolite, imidaprilat. Like other ACE inhibitors, it reduces the formation of angiotensin II. This may lower vascular tone and vascular remodelling. A link to pulmonary vascular disease is biologically plausible through modulation of the renin-angiotensin system.

There are important caveats:

- The TxGNN score is a computational output only. It is not evidence of clinical benefit.
- ACE inhibitors have not shown established benefit in pulmonary arterial hypertension.
- No imidapril-specific studies were found for this condition.

Three other predictions were generated for this drug. All sit at the same evidence level (L5, prediction only) and are not developed further in this report:

- pulmonary hypertension owing to lung disease and/or hypoxia
- malignant hypertensive renal disease
- Braddock syndrome

The first of these has an identical score to the main prediction, which suggests closely related disease nodes rather than an independent signal.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205051W0AAAAAA | Imidapril 10mg tablets | Imidapril hydrochloride |
| 0205051W0AAACAC | Imidapril 20mg tablets | Imidapril hydrochloride |
| 0205051W0AAABAB | Imidapril 5mg tablets | Imidapril hydrochloride |
| 0205051W0BBAAAA | Tanatril 10mg tablets | Imidapril hydrochloride |
| 0205051W0BBACAC | Tanatril 20mg tablets | Imidapril hydrochloride |
| 0205051W0BBABAB | Tanatril 5mg tablets | Imidapril hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

For approved uses, please refer to the SmPC and the BNF.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Class-level cautions for ACE inhibitors, which are not drawn from imidapril label data, are relevant to any new use:

- Renal artery stenosis and acute kidney injury risk.
- Systemic vasodilators can worsen ventilation-perfusion matching in hypoxic lung disease.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score (0.9978) and class-level mechanistic reasoning. No trials or publications address this disease directly, so the evidence level is L5. Established ACE inhibitor data in pulmonary arterial hypertension are not supportive.

**To proceed, the following is needed:**
- Imidapril-specific mechanism of action data
- Preclinical or clinical studies directly addressing pulmonary hypertension
- A review of imidapril's SmPC warnings and contraindications, which are not available in the data compiled for this report, followed by safety screening
- Clarification of which pulmonary hypertension subtype, if any, is biologically plausible, given the identical scores across related predictions

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data is not available in the data compiled for this report. The reasoning below therefore rests on class-level knowledge" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL317094 (imidapril): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL317094) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

