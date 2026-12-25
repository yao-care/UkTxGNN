---
layout: default
title: Felypressin
parent: Model Prediction Only (L5)
nav_order: 280
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-25
description: "Felypressin: predicted new indication Drug-induced osteoporosis (evidence level L5). Approved use: Not stated in the data compiled for this report (UK BNF-listed as a priloc…"
monitor_inn: "felypressin"
predicted_indications: ["drug-induced osteoporosis", "severe nonproliferative diabetic retinopathy", "esotropia", "diabetic retinopathy", "bronchial adenomas/carcinoids childhood", "ductal or ductular proliferation", "chondroid hamartoma", "non-seminomatous lesion", "tumor of testis and paratestis", "pre-malignant neoplasm"]
---

# Felypressin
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

## Felypressin: From Local Anaesthetic Adjunct to Drug-Induced Osteoporosis
{: .text-alpha }

## One-Sentence Summary

Felypressin is a vasopressin analogue (a V1 receptor agonist) used as a vasoconstrictor alongside local anaesthetics, and in the UK BNF prescribing codes it is listed in combination with prilocaine.
The TxGNN model predicts it may be effective for **drug-induced osteoporosis**, but there are **no clinical trials** and **no publications** supporting this prediction.
It is a model prediction only, and no mechanistic rationale has been identified.

<!-- review:begin uk-lic-20261125-felypressin-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Felypressin is a vasopressin analogue (a V1 receptor agonist) used as a vasoconstrictor alongside local anaesthetics, and in the UK it is marketed in combination with prilocaine." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-felypressin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (listed in the UK BNF prescribing codes as a prilocaine/felypressin local anaesthetic injection) |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261125-felypressin-2 -->

> **Review correction (2026-11-25)**: Originally stated: "Original Indication / Not stated in the data compiled for this report (marketed as a prilocaine/felypressin local anaesthetic injection)" Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-felypressin-2 -->

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available from the data compiled for this report. Based on known pharmacology, felypressin is a vasopressin analogue acting mainly as a V1 receptor agonist. Its vasoconstrictor effect is used to prolong local anaesthesia when combined with prilocaine.

No established mechanistic link has been identified between this action and drug-induced osteoporosis. The high TxGNN score reflects a model prediction only, with no supporting trial or literature evidence. At present the prediction cannot be considered mechanistically plausible.

The other top-ranked predictions are similarly unsupported:

- **Severe non-proliferative diabetic retinopathy and diabetic retinopathy:** only a speculative vasopressin–microvascular link exists. V1-mediated vasoconstriction could plausibly worsen retinal ischaemia rather than help it.
- **Esotropia:** no plausible rationale; the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.
- **Bronchial adenomas/carcinoids (childhood), ductal or ductular proliferation, chondroid hamartoma, non-seminomatous lesion, tumour of testis and paratestis, and pre-malignant neoplasm:** no mechanism or supporting data. Several share an identical score, suggesting non-specific predictions.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1502010S0BBAHAI | Citanest 3% with Octapressin Dental 0.054units/1.8ml inj | Prilocaine hydrochloride |
| 1502010S0BBAJAJ | Citanest 3% with Octapressin Dental 0.066units/2.2ml inj | Prilocaine hydrochloride |
| 1502010S0BBAKAK | Citanest 3% with Octapressin Dental 1.19microg/2.2ml inj | Prilocaine hydrochloride |
| 1502010S0AAAIAI | Prilocaine 54mg/Felypressin 0.054units/1.8ml inj | Prilocaine hydrochloride |
| 1502010S0AAAJAJ | Prilocaine 66mg/Felypressin 0.066units/2.2ml inj | Prilocaine hydrochloride |
| 1502010S0AAAKAK | Prilocaine 66mg/Felypressin 1.19microg/2.2ml inj cart | Prilocaine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed products are prilocaine/felypressin combination products, classified under the BNF local anaesthetics section (15.2).

<!-- review:begin uk-lic-20261124-felypressin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The product is a single-ingredient-type listing for the prilocaine/felypressin combination, classified under the BNF local anaesthetics section (15.2)." Corrected: the BNF presentation codes listed for this drug are prilocaine/felypressin combination products (dental local anaesthetic injections), not single-ingredient listings, according to the BNF presentation names in the NHSBSA BNF prescribing code list. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124-felypressin-1 -->

<!-- review:begin uk-lf-20261225-felypressin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Felypressin the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Anaesthesia | 6 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Citanest | 3 |
| BNF product | Prilocaine hydrochloride | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-felypressin-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

One point from the mechanism of action is worth noting: as a vasoconstrictor, felypressin may be undesirable where tissue perfusion is already compromised (for example, retinal ischaemia in diabetic retinopathy). No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All ten predicted indications rest on model scores alone (L5), with no clinical trials, no literature and no identified mechanistic link. For the diabetic retinopathy predictions, the drug's vasoconstrictor action raises a potential safety concern.

**To proceed, the following is needed:**
- Mechanism of action data (e.g. from DrugBank) and a plausible biological link to bone metabolism
- Preclinical or observational evidence for drug-induced osteoporosis
- SmPC warnings, contraindications and interaction data for the UK products
- Confirmation of the approved indication text and licence details (PL number, dosage form, manufacturer)
- Assessment of route compatibility, as the current product is a local anaesthetic injection

<!-- review:begin uk-lic-20261124c-felypressin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "SmPC warnings, contraindications and interaction data for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-felypressin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "The product is a single-ingredient-type listing for the prilocaine/felypressin combination" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "SmPC warnings, contraindications and interaction data for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Felypressin is a vasopressin analogue (a V1 receptor agonist) used as a vasoconstrictor alongside local anaesthetics, and in the UK it is marketed in combination with prilocaine." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "&#124; Original Indication &#124; Not stated in the data compiled for this report (marketed as a prilocaine/felypressin local anaesthetic injection) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "(marketed as a priloc…" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

