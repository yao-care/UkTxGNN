---
layout: default
title: Sulfinpyrazone
parent: Model Prediction Only (L5)
nav_order: 584
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Sulfinpyrazone"
predicted_indications: ["hypouricemia, renal", "hypoxanthine guanine phosphoribosyltransferase partial deficiency", "Lesch-Nyhan syndrome", "neonatal epileptic encephalopathy due to glutaminase deficiency", "genetic otorhinolaryngological malformation", "disorder of phenylalanine metabolism", "semicircular canal dehiscence syndrome", "idiopathic bilateral vestibulopathy", "familial nasal acilia", "juvenile nasopharyngeal angiofibroma (disease)"]
description: "Sulfinpyrazone: predicted new indication Hypouricemia, renal (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Sulfinpyrazone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Sulfinpyrazone: Hypouricemia, renal
{: .text-alpha }

## One-Sentence Summary

Sulfinpyrazone is a uricosuric agent, originally used to treat hyperuricaemia.
The TxGNN model predicts it may be effective for **renal hypouricaemia**, but **no clinical trials and no publications** support this prediction, and the mechanistic direction appears to be contraindicated.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypouricemia, renal |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sulfinpyrazone as: Solute carrier family 22 member 12 inhibitor ([ChEMBL CHEMBL832 (sulfinpyrazone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL832), CC BY-SA 3.0; accessed 2026-11-19.) Based on known pharmacology, sulfinpyrazone is a uricosuric agent that inhibits URAT1-mediated renal urate reabsorption and lowers serum urate. It also has a weak antiplatelet effect.

On closer inspection, the prediction is **not mechanistically reasonable**. Renal hypouricaemia is caused by loss-of-function of URAT1 (SLC22A12) or GLUT9, which already produces excessive urate excretion and low serum urate. A uricosuric drug would be expected to **worsen** this phenotype rather than treat it.

The other highly ranked predictions show the same pattern:
- **HPRT partial deficiency and Lesch-Nyhan syndrome:** the link is only symptomatic (lowering urate). Increased renal urate load raises the risk of urate nephropathy and stones, and xanthine oxidase inhibitors such as allopurinol are standard of care. Sulfinpyrazone would not address the neurological features of Lesch-Nyhan syndrome.
- **Glutaminase deficiency encephalopathy, ENT malformation, phenylalanine metabolism disorders, vestibular conditions, nasal acilia and juvenile nasopharyngeal angiofibroma:** no plausible mechanism was identified, and these predictions appear to reflect network proximity only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001040P0AAAAAA | Sulfinpyrazone 100mg tablets | Sulfinpyrazone |
| 1001040P0AAACAC | Sulfinpyrazone 200mg tablets | Sulfinpyrazone |
| 1001040P0BBAAAA | Anturan 100mg tablets | Sulfinpyrazone |
| 1001040P0BBABAC | Anturan 200mg tablets | Sulfinpyrazone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is not in standard MHRA PL format, so the number and indication should be verified against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-sulfinpyrazone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is recorded as valid. The identifier shown is not in standard MHRA PL format, so the number and indication should be verified against the MHRA register and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sulfinpyrazone-1 -->

<!-- review:begin uk-lf-20261225-sulfinpyrazone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sulfinpyrazone the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Sulfinpyrazone | 2 |
| BNF product | Anturan | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sulfinpyrazone-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not taken from label text; to be confirmed against the SmPC): kidney disease, pyoureter, haematological disease, inflammatory bowel disease and urolithiasis.
- **Drug Interactions:** 100 interactions were identified. Examples include:
  - **Major:** deferasirox.
  - **Moderate:** aspirin (acetylsalicylic acid); sulfonylureas and related antidiabetic agents (chlorpropamide, glimepiride, glipizide, glyburide, tolazamide, tolbutamide, repaglinide); saxagliptin and linagliptin; aprepitant and rolapitant; cobicistat; eliglustat; naloxegol; nitisinone; fenfluramine; sibutramine.
  - **Minor:** nateglinide.
- The urolithiasis and kidney disease signals are particularly relevant, because increased urinary urate excretion is the expected effect of the drug.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model score alone (L5), with no trials or publications. None of the other top-ranked predictions has a plausible mechanism or supporting evidence.

**To proceed, the following is needed:**
- A mechanistic rationale showing a plausible benefit rather than harm. Without one, this indication should not be pursued.
- Mechanism of action data and label-based warnings and contraindications from the SmPC and BNF.
- Verification of the UK product details (authorisation number, dosage form and approved indication).
- A review of lower-ranked predictions, or of other candidate drugs, for indications with a credible mechanism.

<!-- review:begin uk-lic-20261124c-sulfinpyrazone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK licence details (authorisation number, dosage form and approved indication)." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sulfinpyrazone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is recorded as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL832 (sulfinpyrazone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL832) |
| 2026-11-24 | Corrected: "Verification of the UK licence details (authorisation number, dosage form and approved indication)." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

