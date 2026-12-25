---
layout: default
title: Mizolastine
parent: Model Prediction Only (L5)
nav_order: 421
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Mizolastine"
predicted_indications: ["acute intermittent porphyria", "psychogenic movement disorders", "lingual-facial-buccal dyskinesia", "chronic tic disorder", "benign shuddering attacks", "extrapyramidal and movement disease", "primary orthostatic tremor", "tremor-nystagmus-duodenal ulcer syndrome", "benign paroxysmal tonic upgaze of childhood with ataxia", "carbamoyl phosphate synthetase I deficiency disease"]
description: "Mizolastine: predicted new indication Acute intermittent porphyria (evidence level L5). In the UK: 3 NHSBSA BNF presentation codes"
---

# Mizolastine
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

## Mizolastine: Acute intermittent porphyria
{: .text-alpha }

## One-Sentence Summary

Mizolastine is a second-generation H1 antihistamine, originally used to treat allergic rhinitis and vasomotor rhinitis.
The TxGNN model predicts it may be effective for **acute intermittent porphyria**,
but there are currently **no clinical trials** and **no publications** supporting this direction. The prediction is model-derived only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acute intermittent porphyria |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (3 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 3 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of mizolastine as: Histamine H1 receptor antagonist ([ChEMBL CHEMBL94454 (mizolastine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL94454), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, mizolastine is a second-generation H1 antihistamine that acts on the histamine H1 receptor (HRH1). Its efficacy in allergic and vasomotor rhinitis is the basis of its original use.

No mechanistic link to acute intermittent porphyria has been established. This condition is a haem biosynthesis disorder caused by porphobilinogen deaminase deficiency, and no known antihistamine pathway connects to it. The high TxGNN score is a computational prediction and should not be read as evidence of efficacy.

Safety is also a concern: some drugs are porphyrinogenic, so the safety of mizolastine in porphyria would need explicit review before any further consideration.

### Other Predicted Indications

The model also ranked the following conditions highly. All are L5 (model prediction only, no trials or publications) with a recommendation of Hold.

| Rank | Predicted Indication | TxGNN Score | Comment |
|------|------|------|------|
| 2 | Psychogenic movement disorders | 0.9971 | Mizolastine has limited CNS penetration, so a role is implausible without further evidence |
| 3 | Lingual-facial-buccal dyskinesia | 0.9971 | Typically dopaminergic; no dopaminergic activity documented for mizolastine |
| 4 | Chronic tic disorder | 0.9971 | Speculative link via histaminergic modulation of basal ganglia (H3 pathways); weak |
| 5 | Extrapyramidal and movement disease | 0.9970 | Broad category; no specific pathway identified |
| 6 | Benign shuddering attacks | 0.9970 | Self-limited paediatric condition that generally needs no drug treatment |
| 7 | Primary orthostatic tremor | 0.9969 | Thought to involve central oscillators; no documented effect from H1 antagonism |
| 8 | Tremor-nystagmus-duodenal ulcer syndrome | 0.9969 | Extremely rare; likely reflects network proximity rather than pharmacology |
| 9 | Benign paroxysmal tonic upgaze of childhood with ataxia | 0.9968 | Rare channelopathy-associated condition with no known link to H1 antagonism |
| 10 | Carbamoyl phosphate synthetase I deficiency | 0.9947 | Urea cycle disorder; an antihistamine would not correct the enzyme deficiency |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0304010AAAAAAAA | Mizolastine 10mg modified-release tablets | Mizolastine |
| 0304010AABCAAAA | Mistamine 10mg modified-release tablets | Mizolastine |
| 0304010AABBAAAA | Mizollen 10mg modified-release tablets | Mizolastine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is a BNF-style code (BNF chapter 3, respiratory system, antihistamines) rather than a standard PL number. Please confirm the marketing authorisation details with the MHRA.

<!-- review:begin uk-lf-20261225-mizolastine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Mizolastine the data hold 3 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 3 |
| Single ingredient or combination | Combination product | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Mizolastine | 1 |
| BNF product | Mistamine | 1 |
| BNF product | Mizollen | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 3 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-mizolastine-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query completed with one pharmacological entry, which is the drug's own target (the histamine H1 receptor, HRH1). It does not describe an interaction with another medicine.
- **Porphyria-specific caution**: The suitability of mizolastine in acute porphyria has not been assessed. Porphyrinogenic potential would need explicit review before any consideration.

For warnings and contraindications, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a computational score. There are no clinical trials or publications, no plausible mechanistic link to acute intermittent porphyria, and a potential porphyrinogenic safety concern. The same applies to the other nine predicted indications.

**To proceed, the following is needed:**
- Mechanism of action data for mizolastine, to support any mechanistic-link analysis
- Warnings and contraindications from the SmPC and BNF, which are currently unavailable and block safety screening
- Approved indication text and dosage form for the UK products
- A porphyria-specific safety review (porphyrinogenicity)
- Preclinical or mechanistic studies demonstrating a biological rationale for the predicted indication

<!-- review:begin uk-lic-20261124c-mizolastine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-mizolastine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL94454 (mizolastine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL94454) |
| 2026-11-24 | Corrected: "Approved indication text and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 3 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

