---
layout: default
title: Imidapril
parent: Model Prediction Only (L5)
nav_order: 333
drugbank_id: DB11783
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Imidapril"
predicted_indications: ["pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "malignant hypertensive renal disease", "Braddock syndrome"]
description: "Imidapril: predicted new indication Pulmonary hypertension with unclear multifactorial mechanism (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Imidapril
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

## Imidapril: Pulmonary hypertension with unclear multifactorial mechanism
{: .text-alpha }

## One-Sentence Summary

Imidapril is an ACE inhibitor originally used to treat hypertension.
The TxGNN model predicts it may be effective for **pulmonary hypertension with unclear multifactorial mechanism**,
but **no clinical trials or publications** were found in the data compiled for this report, so the prediction rests on the model alone.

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

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of imidapril as: Angiotensin-converting enzyme inhibitor ([ChEMBL CHEMBL317094 (imidapril): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL317094), CC BY-SA 3.0; accessed 2026-11-19.) Based on known pharmacology, imidapril is an ACE inhibitor prodrug, converted to its active form imidaprilat. It reduces angiotensin II formation and lowers vascular resistance. Its efficacy in systemic hypertension is established.

The renin-angiotensin system also influences pulmonary vascular tone and remodelling, which gives a plausible but unproven link to pulmonary hypertension. However, ACE inhibitors have not shown reliable benefit in pulmonary arterial hypertension, and systemic hypotension is a risk. The TxGNN score is a computational prediction only.

**Other predicted indications (all L5, all Hold, no trials or literature):**

| Predicted Indication | TxGNN Score | Comment |
|------|------|------|
| Pulmonary hypertension owing to lung disease and/or hypoxia | 0.9978 | Theoretical attenuation of hypoxia-driven vascular remodelling; ACE inhibition may impair hypoxic pulmonary vasoconstriction and ventilation-perfusion matching |
| Malignant hypertensive renal disease | 0.9976 | Close to the original indication, so more an extension than true repurposing; ACE inhibitors can worsen renal function in acute settings (e.g. renal artery stenosis, volume depletion) |
| Braddock syndrome | 0.9970 | No clear mechanistic link; the score likely reflects network proximity to hypertension-related nodes |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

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

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register. Current MHRA and NICE status for imidapril should also be confirmed.

<!-- review:begin uk-lic-20261124d-imidapril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The listed authorisation number is not in the standard UK PL format, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-imidapril-1 -->

<!-- review:begin uk-lf-20261225-imidapril-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Imidapril the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Imidapril hydrochloride | 3 |
| BNF product | Tanatril | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-imidapril-1 -->

## Safety Considerations

- **Drug Interactions**: The only interaction record is pharmacological. Imidapril acts on its target, angiotensin-converting enzyme (ACE), and no interacting drugs with severity levels were identified.
- **Mechanism-based cautions** (from the repurposing assessment, not label text): ACE inhibitors can worsen renal function in renal artery stenosis (especially bilateral or in a solitary kidney) and volume depletion, and can cause systemic hypotension.

Warnings and contraindications from the product label were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score (L5), with no clinical trials or publications. ACE inhibitors have not shown reliable benefit in pulmonary arterial hypertension, and there are renal and haemodynamic safety concerns. The two renal and renovascular hypertension predictions are close to the existing indication and would need careful safety review.

**To proceed, the following is needed:**
- Product label safety data (warnings and contraindications) from the SmPC and BNF
- Mechanism of action data (e.g. from DrugBank)
- A systematic literature search on ACE inhibitors in pulmonary hypertension
- Verification of the UK product details (dosage form, approved indication, MHRA register entry)
- A clear hypothesis for the target pulmonary hypertension subgroup, and a safety plan for renal function and blood pressure, before any trial is considered

<!-- review:begin uk-lic-20261124c-imidapril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK marketing authorisation details (dosage form, approved indication, MHRA register entry)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-imidapril-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL317094 (imidapril): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL317094) |
| 2026-11-24 | Corrected: "Verification of the UK marketing authorisation details (dosage form, approved indication, MHRA register entry)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The listed authorisation number is not in the standard UK PL format, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

