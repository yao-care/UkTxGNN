---
layout: default
title: Levamisole
parent: Model Prediction Only (L5)
nav_order: 368
drugbank_id: DB00848
evidence_level: L5
indication_count: 10
monitor_inn: "Levamisole"
predicted_indications: ["drug-induced osteoporosis", "benign neoplasm of tongue", "cervical neuroblastoma", "epiglottis neoplasm", "benign neoplasm of buccal mucosa", "cystic neoplasm", "benign neoplasm of floor of mouth", "schwannoma of jugular foramen", "benign neoplasm of hypopharynx", "abducens nerve neoplasm"]
last_modified_at: 2026-11-24
description: "Levamisole: predicted new indication Drug-induced osteoporosis (evidence level L5). Approved use: Ascaridiasis and ancylostomiasis"
---

# Levamisole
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

## Levamisole: From Ascaridiasis and Ancylostomiasis to Drug-Induced Osteoporosis
{: .text-alpha }

## One-Sentence Summary

Levamisole is an anthelmintic and immunomodulator. Its original uses are ascaridiasis and ancylostomiasis.
The TxGNN model predicts it may be effective for **drug-induced osteoporosis**, but this is a model prediction only: **0 clinical trials** and **0 publications** were found for this disease.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Ascaridiasis and ancylostomiasis (relations recorded in the knowledge graph; no approved indication text is available in the UK BNF presentation code records) |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-levamisole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Ascaridiasis and ancylostomiasis (relations recorded in the knowledge graph; no approved indication text is available in the UK licence record)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-levamisole-1 -->

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of levamisole as: Nicotinic acetylcholine receptor alpha subunit agonist ([ChEMBL CHEMBL1770 (levamisole hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1770), CC BY-SA 3.0; accessed 2026-12-01.) Levamisole is generally described as an immunomodulator and cholinergic agonist, but that description is not supported by the data compiled here.

Levamisole is used against parasitic worm infections. Nothing in the data compiled for this report connects those infections, or levamisole's immune effects, to bone metabolism. The very high TxGNN score (1.0000) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological or clinical evidence. At present the prediction should be treated as a hypothesis only.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for drug-induced osteoporosis.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0505020L0AAAFAF | Levamisole 25mg tablets | Levamisole hydrochloride |
| 0505020L0AAABAB | Levamisole 50mg tablets | Levamisole hydrochloride |
| 0505020L0AAAGAG | Levamisole 50mg/5ml oral suspension | Levamisole hydrochloride |
| 0505020L0BCAAAB | Ergamisol 50mg tablets | Levamisole hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers, so the authorisation details should be checked in the MHRA register.

<!-- review:begin uk-lic-20261124-levamisole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product record. The list is complete (1 of 1). The authorisation number is shown as it appears in the data and is not in standard MHRA "PL" format, so the authorisation details should be verified against the MHRA register." Removed: it described the table above as a single record or a single product, but the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more than one BNF presentation code for this drug, and the table above is generated from that list. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124-levamisole-1 -->

---

<!-- review:begin uk-lf-20261225-levamisole-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Levamisole the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 4 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Levamisole hydrochloride | 3 |
| BNF product | Ergamisol | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-levamisole-1 -->

## Safety Considerations

**Drug Interactions:** The interaction screen identified 73 potential interactions. Examples include:
- **Major:** deferiprone, samarium (153Sm) lexidronam, adalimumab, baricitinib, certolizumab pegol, cladribine
- **Moderate:** ethanol, warfarin, zidovudine, azathioprine, chloramphenicol, alemtuzumab, anakinra, canakinumab, palifermin, strontium chloride Sr-89, and several vaccines

Many of the major interactions involve immunosuppressive or myelosuppressive agents, so blood count monitoring would be a key consideration.

Please refer to the SmPC and BNF for warnings and contraindications, which were not available in the data compiled for this report. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. No trials or publications address drug-induced osteoporosis, and no mechanistic link to bone metabolism is supported. Evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data for levamisole
- A plausible biological rationale linking levamisole to bone loss or bone turnover, with preclinical studies
- Warnings and contraindications from the SmPC and BNF, with particular attention to haematological safety
- Confirmation of the MHRA authorisation details, dosage form and approved indications
- Among the other ranked predictions, head and neck tumours (for example benign neoplasm of hypopharynx) have the most indirect supporting literature and could be a more productive research question

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient product record. The list is complete (1 of 1)." | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Ascaridiasis and ancylostomiasis (relations recorded in the knowledge graph; no approved indication text is available in the UK licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data are not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1770 (levamisole hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1770) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

