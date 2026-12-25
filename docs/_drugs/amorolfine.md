---
layout: default
title: Amorolfine
parent: Model Prediction Only (L5)
nav_order: 58
drugbank_id: DB09056
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Amorolfine: predicted new indication Drug-induced osteoporosis (evidence level L5). Approved use: Onychomycosis (fungal nail infection)"
monitor_inn: "Amorolfine"
predicted_indications: ["drug-induced osteoporosis", "disease of retroperitoneum", "disease of uterine broad ligament", "lumbar spinal stenosis", "abdominal cystic lymphangioma", "celiac trunk compression syndrome", "abdominal ectopic pregnancy", "lymph node palisaded myofibroblastoma", "sacrum chordoma", "urethral disease"]
---

# Amorolfine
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

## Amorolfine: From Fungal Nail Infection to Drug-Induced Osteoporosis
{: .text-alpha }

## One-Sentence Summary

Amorolfine is a topical morpholine antifungal, used as a nail lacquer for fungal nail infections (onychomycosis).
The TxGNN model predicts it may be effective for **drug-induced osteoporosis**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction, and no plausible mechanism has been identified.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Onychomycosis (fungal nail infection); the UK BNF presentation code records compiled for this report contain no indication text |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-amorolfine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Onychomycosis (fungal nail infection); the UK authorisation record compiled for this report contains no indication text" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-amorolfine-1 -->

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not formally available in the data compiled for this report. Based on known pharmacology, amorolfine inhibits two enzymes in fungal ergosterol biosynthesis (sterol delta-14 reductase and delta-7,delta-8 isomerase). This damages the fungal cell membrane, which explains its efficacy in nail infections.

This mechanism has no established link to bone metabolism. Systemic exposure after topical application is minimal, so there is no plausible route by which it could affect bone. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other nine predictions (for example disease of retroperitoneum, lumbar spinal stenosis, sacrum chordoma and urethral disease) show the same pattern. All are Evidence Level L5, none has any trial or publication, and none has a mechanistic rationale. The pharmacology records show one target annotation, Nav1.7 (SCN9A), but no bioactivity data are given, and it does not support any of these predictions.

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
| 1310020A0AAABAB | Amorolfine 0.25% cream | Amorolfine hydrochloride |
| 1310020A0AAAAAA | Amorolfine 5% medicated nail lacquer | Amorolfine hydrochloride |
| 1310020A0BEAAAA | Boots Fungal Nail Treatment 5% medicated nail lacquer | Amorolfine hydrochloride |
| 1310020A0BCAAAA | Curanail 5% medicated nail lacquer | Amorolfine hydrochloride |
| 1310020A0BBABAB | Loceryl 0.25% cream | Amorolfine hydrochloride |
| 1310020A0BBAAAA | Loceryl 5% medicated nail lacquer | Amorolfine hydrochloride |
| 1310020A0BDAAAA | Omicur 5% medicated nail lacquer | Amorolfine hydrochloride |
| 1310020A0BFAAAA | Schollmed Fungal Nail Treatment 5% medicated nail lacquer | Amorolfine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Note: the codes above are NHSBSA BNF presentation codes, not MHRA "PL XXXXX/XXXX" numbers; MHRA licence details should be checked in the MHRA register. Please also confirm the NICE and BNF classification (BNF section on antifungal nail preparations) directly from the BNF.

<!-- review:begin uk-lic-20261124d-amorolfine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Note: the authorisation number above is shown as it appears in the compiled data and is not in the standard MHRA "PL XXXXX/XXXX" format, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-amorolfine-1 -->

---

<!-- review:begin uk-lf-20261225-amorolfine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Amorolfine the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 8 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Amorolfine hydrochloride | 2 |
| BNF product | Loceryl | 2 |
| BNF product | Boots (Amorolfine) | 1 |
| BNF product | Curanail | 1 |
| BNF product | Omicur | 1 |
| BNF product | Schollmed | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-amorolfine-1 -->

## Safety Considerations

**Drug Interactions**
- The interaction query completed with one pharmacology record: amorolfine is annotated against the voltage-gated sodium channel Nav1.7 (SCN9A). No interaction severity level is given and no clinically relevant drug-drug interaction is reported.

No warnings or contraindications are available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (Evidence Level L5). There are no trials or publications, no plausible mechanism, and negligible systemic exposure from topical use. A high TxGNN score here should not be read as a pharmacological signal.

**To proceed, the following is needed:**
- Any mechanistic or preclinical evidence linking amorolfine to bone metabolism (currently none)
- Confirmation of the original indication, dosage form and authorisation details from the MHRA register and SmPC
- Warnings and contraindications from the SmPC and BNF
- Evidence that a systemically active formulation would be feasible and safe, as the current topical product is unsuitable for this indication
- Reprioritisation of the candidate list, since none of the ten predictions has supporting evidence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Onychomycosis (fungal nail infection); the UK authorisation record compiled for this report contains no indication text &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Note: the authorisation number above is shown as it appears in the compiled data and is not in the standard MHRA "PL XXXXX/XXXX" format, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

