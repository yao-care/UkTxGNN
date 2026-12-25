---
layout: default
title: Hexetidine
parent: Model Prediction Only (L5)
nav_order: 323
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Hexetidine: predicted new indication Interventricular septum aneurysm (evidence level L5). Approved use: Not stated in the available UK BNF prescribing code data (the product is a 0.1%…"
monitor_inn: "Hexetidine"
predicted_indications: ["interventricular septum aneurysm", "pulmonary valve disease", "orofacial clefting syndrome", "Laubry-Pezzi syndrome", "genetic syndromic Pierre Robin syndrome", "disorder of fucoglycosan synthesis", "partial deletion of the long arm of chromosome 22", "Pierre Robin syndrome associated with a chromosomal anomaly", "partial deletion of the long arm of chromosome 7", "Jeune syndrome situs inversus"]
---

# Hexetidine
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

## Hexetidine: From Oral Antiseptic Use to Interventricular Septum Aneurysm
{: .text-alpha }

## One-Sentence Summary

Hexetidine is a topical antiseptic mouthwash agent with antimicrobial and antifungal activity.
The TxGNN model predicts it may be effective for **interventricular septum aneurysm**,
but there are **no clinical trials** and **no relevant publications** supporting this prediction. It is a purely computational signal and is not supported by any plausible mechanism.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the available UK BNF prescribing code data (the product is a 0.1% sugar-free mouthwash) |
| Predicted New Indication | Interventricular septum aneurysm |
| TxGNN Prediction Score | 0.9916 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (3 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 3 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-hexetidine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the available authorisation data (the product is a 0.1% sugar-free mouthwash)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-hexetidine-1 -->

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, hexetidine is a topical antiseptic used in the mouth, with antimicrobial and antifungal activity and negligible systemic exposure.

An interventricular septum aneurysm is a structural cardiac abnormality. No known pathway through which a topical oral antiseptic could modify this condition has been identified, so the prediction does not appear mechanistically reasonable. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top-ranked predictions are similarly unsupported. They include pulmonary valve disease, orofacial clefting syndrome, Laubry-Pezzi syndrome, Pierre Robin syndrome (syndromic and chromosomal forms), chromosomal deletion disorders and Jeune syndrome. All are structural, developmental or genetic conditions with no plausible link to a topical antiseptic. The only literature found for any of them is a general review of anti-plaque agents (PMID 12974527), which was linked to a glycosylation disorder (disorder of fucoglycan synthesis) and has no bearing on it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the predicted indication.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1203040G0AAAAAA | Hexetidine 0.1% mouthwash sugar free | Hexetidine |
| 1203040G0BBAAAA | Oraldene 0.1% mouthwash peppermint | Hexetidine |
| 1203040G0BBABAA | Oraldene Icemint 0.1% mouthwash | Hexetidine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above is as recorded in the data compiled for this report and is not in the standard PL number format. Please verify it against the MHRA register.

<!-- review:begin uk-lf-20261225-hexetidine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Hexetidine the data hold 3 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Ear, Nose and Oropharynx | 3 |
| Single ingredient or combination | Combination product | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Oraldene | 2 |
| BNF product | Hexetidine | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 3 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-hexetidine-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or relevant publications, and no plausible mechanism links a topical oral antiseptic to a structural cardiac defect. Systemic exposure is also negligible.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis that explains how a topical antiseptic could affect the condition
- Mechanism of action data for hexetidine
- Warnings and contraindications from the SmPC, which are currently missing
- The approved indication text and dosage form for the UK products
- Any preclinical or clinical evidence for the predicted indication, and an assessment of whether the route of administration could ever be compatible

<!-- review:begin uk-lic-20261124c-hexetidine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The approved indication text and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-hexetidine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "The approved indication text and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the available authorisation data (the product is a 0.1% sugar-free mouthwash) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the available authorisation data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 3 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

