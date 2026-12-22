---
layout: default
title: Amiloride Hcl
parent: Model Prediction Only (L5)
nav_order: 50
evidence_level: L5
indication_count: 5
drugbank_id: DB00594
monitor_inn: "Amiloride"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "chronic pulmonary heart disease"]
last_modified_at: 2026-12-23
description: "Amiloride Hcl: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 48 NHSBSA BNF presentation codes"
---

# Amiloride Hcl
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

## Amiloride Hcl: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Amiloride is a potassium-sparing diuretic that blocks the epithelial sodium channel (ENaC) in the distal nephron.
The TxGNN model predicts it may be relevant to **malignant hypertensive renal disease**,
but **no clinical trials and no publications** were found for this disease, so the prediction rests on the model alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (48 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 48 |
| Number of Marketing Authorisations | 48 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for amiloride hcl: "Amiloride HCl is a potassium-conserving (antikaliuretic) drug that possesses weak (compared with thiazide diuretics) natriuretic, diuretic, and antihypertensive activity. These effects have been partially additive to the effects of thiazide diuretics in some clinical studies." ([DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68), label version 2026-11-11; accessed 2026-12-22.) Amiloride is known to block ENaC in the distal nephron, promoting sodium excretion and potassium retention, which could theoretically lower blood pressure.

Malignant hypertensive renal disease is kidney injury driven by severely raised blood pressure. A drug that reduces sodium and fluid load could plausibly help in principle. However, this is a theoretical link only. The very high TxGNN score is a computational prediction and is not backed by any trial or publication in the data compiled for this report. Management of malignant hypertension typically depends on rapid, controlled blood pressure reduction, and a potassium-sparing diuretic would be a supportive rather than a primary option. This needs independent clinical review.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## UK Market Information

The drug is marketed in the UK. The records compiled for this report list 48 entries, of which 17 are single-ingredient products and 31 are combination products. No approved indication text is recorded in them. The main single-ingredient presentations are listed below.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0202030C0AAA8A8 | Amiloride 1.5mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABBBB | Amiloride 1.7mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAAZAZ | Amiloride 10mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABABA | Amiloride 12.5mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA1A1 | Amiloride 1mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABEBE | Amiloride 2.3mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA4A4 | Amiloride 2.5mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA6A6 | Amiloride 2mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA5A5 | Amiloride 300micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA2A2 | Amiloride 3mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAAYAY | Amiloride 400micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA3A3 | Amiloride 4mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABDBD | Amiloride 500micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAACAC | Amiloride 5mg tablets | Amiloride hydrochloride |
| 0202030C0AAASAS | Amiloride 5mg/5ml oral solution sugar free | Amiloride hydrochloride |
| 0202030C0AAAXAX | Amiloride 5mg/5ml oral suspension | Amiloride hydrochloride |
| 0202030C0AABCBC | Amiloride 800micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202040C0BBAAAA | Amil-Co 5mg/50mg tablets | Co-amilozide (Amiloride hydrochloride/hydrochlorothiazide) |
| 0202030C0BFAAAS | Amilamont 5mg/5ml oral solution sugar free | Amiloride hydrochloride |
| 0202040C0BGAAAA | Amilmaxco 5mg/50mg tablets | Co-amilozide (Amiloride hydrochloride/hydrochlorothiazide) |

Showing 20 of 48 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no supporting trials or publications, so the evidence level is L5. The mechanism is plausible only in general terms.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- Warnings and contraindications from the SmPC and BNF, as the safety screen cannot be completed without them (hyperkalaemia risk with a potassium-sparing diuretic is a key concern, particularly in renal impairment)
- Any clinical or mechanistic studies that directly address malignant hypertensive renal disease
- Expert nephrology and hypertension review of whether a clinical rationale exists

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "UK marketing authorisation records" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "that is expected to hold UK marketing authorisations. A result of zero licences strongly suggests a data ingestion or mapping failure at sou" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "The evidence pack records **zero UK marketing authorisations** for Amiloride HCL. This is inconsistent with the drug's known regulatory hist" | No longer present after the report was regenerated (2026-12-22: Report regenerated on 2026-12-22; the original sentence is no longer on the page.; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "**Re-ingest UK licensing data** — Re-run the MHRA licence lookup with a corrected DrugBank ID or direct INN search to populate UK marketing " | No longer present after the report was regenerated (2026-12-22: Report regenerated on 2026-12-22; the original sentence is no longer on the page.; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "the UK marketing authorisation data appears erroneous" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-21 | "Currently, detailed mechanism of action data is not available within the evidence pack" replaced with a sourced mechanism-of-action statement | No longer present after the report was regenerated (2026-12-22: Report regenerated on 2026-12-22; the original sentence is no longer on the page.; was: Statement that mechanism-of-action data were not available replaced with a sourced excerpt) | [DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

