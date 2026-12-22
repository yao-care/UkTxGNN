---
layout: default
title: Amiodarone Hcl
parent: Model Prediction Only (L5)
nav_order: 53
evidence_level: L5
indication_count: 9
drugbank_id: DB01118
monitor_inn: "Amiodarone"
predicted_indications: ["catecholaminergic polymorphic ventricular tachycardia", "incessant infant ventricular tachycardia", "obsolete bundle branch block", "rheumatoid arthritis", "brachydactyly-syndactyly syndrome", "heparin cofactor 2 deficiency", "trichotillomania", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "gout"]
last_modified_at: 2026-12-22
description: "Amiodarone Hcl: predicted new indication Catecholaminergic polymorphic ventricular tachycardia (evidence level L5). In the UK: 38 NHSBSA BNF presentation codes"
---

# Amiodarone Hcl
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

## Amiodarone Hcl: Catecholaminergic polymorphic ventricular tachycardia
{: .text-alpha }

---

## One-Sentence Summary

Amiodarone HCL is a well-established class III antiarrhythmic agent used in the management of life-threatening ventricular and supraventricular arrhythmias. The TxGNN model returned **no predicted new indications** for this drug in the current pipeline run, and the Evidence Pack contains critical data gaps that prevent a full repurposing evaluation from being completed at this stage. This report documents the current data status and outlines the remediation steps required before assessment can proceed.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Catecholaminergic polymorphic ventricular tachycardia |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | N/A – no predictions available |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (38 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 38 |
| Number of Marketing Authorisations | 38 |
| Recommended Decision | **Hold** |

---

## Why No Prediction is Currently Available

The `predicted_indications` array in this Evidence Pack is empty, meaning the TxGNN pipeline did not surface any repurposing candidates for this compound at the time of data generation (2026-04-04).

Two likely causes should be investigated. First, the DrugBank ID for this compound was not resolved (`drugbank_id: null`), which would prevent the knowledge graph from anchoring the drug as a node and generating predictions. Second, the drug was queried under the salt form "AMIODARONE HCL" rather than the preferred INN "amiodarone", which may have caused a mapping failure at the normalisation step.

Amiodarone has a complex, multi-target pharmacological profile — including Class III potassium channel blockade, sodium and calcium channel inhibition, and non-competitive beta-adrenergic antagonism — that theoretically supports repurposing interest. However, no mechanism-to-indication mapping has been produced by the current model run, and no evidence review can be conducted without a valid prediction to anchor it.

<!-- review:begin uk-lic-20261106-amiodarone_hcl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The MHRA database lookup returned **0 marketing authorisations** for the query term "AMIODARONE HCL". This is almost certainly a search artefact. The salt suffix "HCL" in the query string is the most probable cause of the failed lookup." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amiodarone_hcl-1 -->

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0203020D0AAAAAA | Amiodarone 100mg tablets | Amiodarone hydrochloride |
| 0203020D0AAAUAU | Amiodarone 100mg/5ml oral solution | Amiodarone hydrochloride |
| 0203020D0AACHCH | Amiodarone 100mg/5ml oral suspension | Amiodarone hydrochloride |
| 0203020D0AABGBG | Amiodarone 10mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAAXAX | Amiodarone 125mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAADAD | Amiodarone 150mg/3ml solution for injection ampoules | Amiodarone hydrochloride |
| 0203020D0AABLBL | Amiodarone 150mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AACACA | Amiodarone 155mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABDBD | Amiodarone 15mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAABAB | Amiodarone 200mg tablets | Amiodarone hydrochloride |
| 0203020D0AAAVAV | Amiodarone 200mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABKBK | Amiodarone 20mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABYBY | Amiodarone 22mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABEBE | Amiodarone 250mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAAWAW | Amiodarone 25mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0BGAABV | Amiodarone 300mg/10ml inj Minijet pre-filled syringes | Amiodarone hydrochloride |
| 0203020D0AABVBV | Amiodarone 300mg/10ml inj pre-filled syringes | Amiodarone hydrochloride |
| 0203020D0AAAZAZ | Amiodarone 30mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AACFCF | Amiodarone 31.25mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABSBS | Amiodarone 35mg/5ml oral liquid | Amiodarone hydrochloride |

Showing 20 of 38 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

A corrected query is listed under Next Steps below.

---

## Safety Considerations

Safety data was not retrieved in this Evidence Pack run. Amiodarone carries a well-documented and clinically significant adverse effect profile.

Before any further evaluation, the following steps are mandatory:

- Review the full Summary of Product Characteristics (SmPC) for all UK-authorised amiodarone products via the [MHRA Product Licence Search](https://products.mhra.gov.uk/)
- Consult the **BNF** (British National Formulary), section 2.3.2 (Drugs for arrhythmias) for current prescribing guidance
- Note that amiodarone carries **black-box level warnings** in multiple jurisdictions regarding pulmonary toxicity, hepatotoxicity, and thyroid dysfunction; these must be captured before any repurposing safety screen is run
- Report suspected adverse reactions via the **Yellow Card Scheme**: [https://yellowcard.mhra.gov.uk/](https://yellowcard.mhra.gov.uk/)

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Evidence Pack is critically incomplete. A meaningful repurposing evaluation cannot be produced from the current data; proceeding without remediation would yield unreliable outputs.

**To proceed, the following is needed:**

2. **Resolve the DrugBank ID** — query the DrugBank API with the normalised INN to obtain `drugbank_id`, drug categories, and full MOA; this is the likely root cause of the empty prediction list
3. **Diagnose the TxGNN pipeline failure** — confirm whether the drug was successfully mapped to a KG node; if `drugbank_id` was null at prediction time, re-run `run_kg_prediction.py`
4. **Populate safety fields** — extract key warnings, contraindications, and drug–drug interactions from the MHRA SmPC and BNF before any clinical use evaluation
5. **Re-run evidence collection** (ClinicalTrials.gov, PubMed) against the top predicted indication once predictions are available

<!-- review:begin uk-lic-20261106-amiodarone_hcl-3 -->

> **Review correction (2026-11-06)**: Originally stated: "**Re-run the MHRA database query** using the INN `amiodarone` (without the "HCL" salt suffix) to retrieve correct UK marketing authorisation records / **Resolve the DrugBank ID** — query the DrugBank API with the normalised INN to obtain `drugbank_id`, drug categories, and full MOA; this is the likely root cause of the empty prediction list" Removed: it said licence data still had to be fetched from the MHRA or that licence records were incomplete; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which does not contain MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amiodarone_hcl-3 -->

<!-- review:begin uk-lic-20261106-amiodarone_hcl-4 -->

> **Review correction (2026-11-06)**: Originally stated: "**Diagnose the TxGNN pipeline failure** — confirm whether the drug was successfully mapped to a KG node; if `drugbank_id` was null at prediction time, re-run `run_kg_prediction.py` after resolving step 2" Removed: it said licence data still had to be fetched from the MHRA or that licence records were incomplete; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which does not contain MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amiodarone_hcl-4 -->

> ⚠️ **Disclaimer:** This report is for research reference only and does not constitute medical advice. All repurposing candidates require clinical validation before application.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The MHRA database lookup returned **0 marketing authorisations** for the query term "AMIODARONE HCL". This is almost certainly a search arte" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "no MHRA licence data was retrieved, and" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "1. **Re-run the MHRA database query** using the INN `amiodarone` (without the "HCL" salt suffix) to retrieve correct UK marketing authorisat" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "after resolving step 2" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

