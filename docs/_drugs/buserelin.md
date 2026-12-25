---
layout: default
title: Buserelin
parent: Model Prediction Only (L5)
nav_order: 118
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Buserelin: predicted new indication hypertrichosis (evidence level L5). Approved use: Prostate cancer"
monitor_inn: "Buserelin"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality"]
---

# Buserelin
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

## Buserelin: From Prostate Cancer to hypertrichosis
{: .text-alpha }

## One-Sentence Summary

Buserelin is a GnRH (gonadotropin-releasing hormone) agonist used to treat prostate cancer.
The TxGNN model predicts it may be effective for **hypertrichosis**,
but there are currently **no clinical trials** and only **1 publication** (a case report on a different topic), so the evidence is very weak.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Prostate cancer (based on pharmacology data; the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Hypertrichosis |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-buserelin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Prostate cancer (based on pharmacology data; the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-buserelin-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of buserelin as: Gonadotropin-releasing hormone receptor agonist ([ChEMBL CHEMBL2110824 (buserelin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2110824), CC BY-SA 3.0; accessed 2026-11-19.) Based on known pharmacology, buserelin is a GnRH receptor agonist. It desensitises the pituitary GnRH receptor, which lowers sex steroid levels. This is why it is used in hormone-sensitive prostate cancer.

In theory, suppressing androgens could reduce androgen-driven hair growth. However, hypertrichosis is by definition excess hair growth that is *not* androgen-dependent, so this rationale is weak. The only publication found describes Cantu syndrome (a condition featuring hypertrichosis) with hypopituitarism and concerns endocrine monitoring, not treatment with buserelin.

The link is therefore indirect. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence of a therapeutic effect.

**Other predicted indications (all with no trial or literature support, evidence level L5, Hold):**

| Rank | Predicted Indication | TxGNN Score | Comment |
|---|---|---|---|
| 2 | Ambras type hypertrichosis universalis congenita | 0.9969 | Genetic follicular defect (e.g. TRPS1 regulatory rearrangements); no mechanistic connection to GnRH agonism |
| 3 | Malformation syndrome with odontal and/or periodontal component | 0.9966 | Developmental structural anomalies; no plausible mechanism |
| 4 | Syndrome with a Dandy-Walker malformation as major feature | 0.9964 | Congenital brain anomaly that a drug cannot reverse; purely computational prediction |
| 5 | Isolated genetic hair shaft abnormality | 0.9962 | Structural keratin/hair shaft defects not addressed by sex steroid suppression |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31743099](https://pubmed.ncbi.nlm.nih.gov/31743099/) | 2019 | Case report / Review | Endocrinology, Diabetes & Metabolism Case Reports | Case of Cantu syndrome (hypertrichotic osteochondrodysplasia) with multiple pituitary hormone deficiencies, identified after slowed growth at 13 years. Supports endocrine monitoring in this condition. It does not evaluate buserelin. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0803042B0AAABAB | Buserelin 100micrograms/dose nasal spray | Buserelin |
| 0607020B0AAAAAA | Buserelin 150micrograms/dose nasal spray | Buserelin |
| 0803042B0AAAAAA | Buserelin 5.5mg/5.5ml solution for injection vials(Prostate) | Buserelin |
| 0607020B0BBAAAA | Suprecur 150micrograms/dose nasal spray | Buserelin |
| 0607020B0BBABAB | Suprecur 5.5mg/5.5ml solution for injection vials | Buserelin |
| 0803042B0BBABAB | Suprefact 100micrograms/dose nasal spray | Buserelin |
| 0803042B0BBAAAA | Suprefact 5.5mg/5.5ml solution for injection vials | Buserelin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-buserelin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Buserelin the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 4 |
| BNF chapter | Endocrine System | 3 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Buserelin (Prostate) | 2 |
| BNF product | Suprecur | 2 |
| BNF product | Suprefact | 2 |
| BNF product | Buserelin (Endometriosis) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-buserelin-1 -->

## Cytotoxicity

Buserelin is a hormonal (GnRH agonist) therapy rather than a conventional cytotoxic agent, so no cytotoxicity-specific handling profile is presented here.

## Safety Considerations

- **Drug Interactions**: The only interaction record is a pharmacology entry showing that buserelin acts on the human GnRH₁ receptor (GNRHR). No drug-drug interactions were identified.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no clinical trials and the single publication does not test buserelin. The proposed mechanism is weak because hypertrichosis is not androgen-driven, and the high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The other four predictions are also unsupported.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to allow a proper mechanistic analysis
- Warnings and contraindications from the SmPC/BNF, together with the approved indication text for the UK products
- Evidence of any biological connection between GnRH receptor signalling and non-androgen-dependent hair growth, such as preclinical or case-level data
- Assessment of route compatibility (the nasal spray versus any route a hypertrichosis treatment would need)

<!-- review:begin uk-lic-20261124c-buserelin-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Warnings and contraindications from the SmPC/BNF, together with the approved indication text for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-buserelin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL2110824 (buserelin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2110824) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Prostate cancer (based on pharmacology data; the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Warnings and contraindications from the SmPC/BNF, together with the approved indication text for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

