---
layout: default
title: Inositol Nicotinate
parent: Model Prediction Only (L5)
nav_order: 340
evidence_level: L5
indication_count: 10
monitor_inn: "Inositol nicotinate"
predicted_indications: ["vitamin deficiency disorder", "biotin metabolic disease", "non-syndromic esophageal malformation", "iron deficiency anemia", "acute urate nephropathy", "esophageal disease", "hepatopulmonary syndrome", "primitive portal vein thrombosis", "idiopathic copper-associated cirrhosis", "early-onset familial noncirrhotic portal hypertension"]
last_modified_at: 2026-11-24
description: "Inositol Nicotinate: predicted new indication Vitamin deficiency disorder (evidence level L5). Approved use: Pellagra and beriberi"
---

# Inositol Nicotinate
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

## Inositol nicotinate: From Pellagra and Beriberi to Vitamin Deficiency Disorder
{: .text-alpha }

## One-Sentence Summary

Inositol nicotinate is a hexanicotinate ester of inositol that releases nicotinic acid (niacin, vitamin B3). In the knowledge graph its recorded uses are pellagra and beriberi. The TxGNN model predicts it may be relevant to **vitamin deficiency disorder**, but **no clinical trials and no publications** were found to support this, so the prediction rests on mechanistic plausibility alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pellagra and beriberi (relations recorded in the knowledge graph; no licensed indication text is available in the UK data compiled for this report) |
| Predicted New Indication | Vitamin deficiency disorder |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available in the data compiled for this report. Based on known pharmacology, inositol nicotinate is hydrolysed in the body to release nicotinic acid (niacin, vitamin B3). Pellagra is the classic disease of niacin deficiency, so a broader "vitamin deficiency disorder" category is biologically plausible.

This is close to an extension of the drug's recorded uses rather than true repurposing. The category is broad, and niacin would only be expected to correct deficiency of niacin itself, not other vitamins. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No study of this drug in vitamin deficiency was found, and no direct study addresses the predicted disease, so the evidence level is L5.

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
| 0206040AFAAAHAH | Inositol nicotinate 1g/5ml oral suspension | Nicotinic acid derivatives |
| 0206040AFAAACAC | Inositol nicotinate 1g/5ml oral suspension sugar free | Nicotinic acid derivatives |
| 0206040AFAAAAAA | Inositol nicotinate 500mg tablets | Nicotinic acid derivatives |
| 0206040AFAAABAB | Inositol nicotinate 750mg tablets | Nicotinic acid derivatives |
| 0206040AFBCACAC | Hexopal 1g/5ml oral suspension | Nicotinic acid derivatives |
| 0206040AFBCAAAA | Hexopal 500mg tablets | Nicotinic acid derivatives |
| 0206040AFBCABAB | Hexopal Forte 750mg tablets | Nicotinic acid derivatives |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The data do not include approved indication text, so no licensed use can be confirmed here.

<!-- review:begin uk-lic-20261124-inositol_nicotinate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only record, and it is a single-ingredient product. The data do not include approved indication text, so no licensed use can be confirmed here." Removed: it described the table above as a single record or a single product, but the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more than one BNF presentation code for this drug, and the table above is generated from that list. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124-inositol_nicotinate-1 -->

---

<!-- review:begin uk-lf-20261225-inositol_nicotinate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Inositol Nicotinate the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 7 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Nicotinic acid derivatives | 4 |
| BNF product | Hexopal | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-inositol_nicotinate-1 -->

## Safety Considerations

No label-based warnings, contraindications or interaction data were available. The drug-interaction query returned no results.

**Relations recorded in the knowledge graph (not label text):** the knowledge graph links the drug to contraindication relations with the following conditions. These should be verified against the SmPC.
- Liver and gallbladder disease
- Peptic ulcer disease
- Gout
- Diabetes mellitus, hyperglycaemia and diabetic ketoacidosis
- Hypotensive disorder
- Thrombocytopenia and blood coagulation disease
- Cardiovascular and cerebrovascular conditions, including acute coronary syndrome, coronary artery disease, myocardial infarction, coronary thrombosis, stroke, cerebral infarction and cerebral artery occlusion
- Haemoglobinopathy
- Hypophosphataemia
- Substance abuse or dependence

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The prediction is mechanistically plausible because the drug releases niacin, but it is essentially an extension of its recorded niacin-deficiency uses. There are no trials or publications for the predicted disease, and the safety data needed for screening are missing.
- The other nine predictions (for example biotin metabolic disease, iron deficiency anaemia, acute urate nephropathy and several hepatic or portal conditions) have no plausible supporting mechanism. Some conflict with niacin pharmacology, since niacin can raise uric acid and carries hepatotoxicity concerns. These are likely TxGNN model (deep learning) artefacts and are not recommended for further work.

**To proceed, the following is needed:**
- The SmPC and BNF warnings and contraindications for the UK products, confirming its licensed indication
- Mechanism of action data (for example from DrugBank)
- A literature search for inositol nicotinate or niacin in nutritional deficiency states
- Clarification of whether a vitamin-deficiency use adds anything beyond existing niacin or multivitamin supplementation

<!-- review:begin uk-lic-20261124c-inositol_nicotinate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The SmPC and BNF warnings and contraindications for the UK product, confirming its licensed indication" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-inositol_nicotinate-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is the only record, and it is a single-ingredient product." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The SmPC and BNF warnings and contraindications for the UK product, confirming its licensed indication" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

