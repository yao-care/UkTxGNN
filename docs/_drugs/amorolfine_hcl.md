---
layout: default
title: Amorolfine Hcl
parent: Model Prediction Only (L5)
nav_order: 59
evidence_level: L5
indication_count: 10
drugbank_id: DB09056
monitor_inn: "Amorolfine"
predicted_indications: ["drug-induced osteoporosis", "disease of retroperitoneum", "disease of uterine broad ligament", "lumbar spinal stenosis", "abdominal cystic lymphangioma", "celiac trunk compression syndrome", "abdominal ectopic pregnancy", "lymph node palisaded myofibroblastoma", "sacrum chordoma", "urethral disease"]
last_modified_at: 2026-12-23
description: "Amorolfine Hcl: predicted new indication Drug-induced osteoporosis (evidence level L5). In the UK: 8 NHSBSA BNF presentation codes"
---

# Amorolfine Hcl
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

## Amorolfine Hcl: Drug-induced osteoporosis
{: .text-alpha }

## One-Sentence Summary

Amorolfine is a topical morpholine antifungal that acts on fungal sterol (ergosterol) biosynthesis.
The TxGNN model predicts it may be relevant to **drug-induced osteoporosis**, but this is a computational prediction only.
There are currently **no registered clinical trials** and **no publications** supporting it, so the evidence level is L5.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Number of Marketing Authorisations | 8 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data for amorolfine is not available in the data compiled for this report. From general pharmacology, amorolfine inhibits two fungal enzymes, sterol delta-14 reductase and delta-7/delta-8 isomerase. Both are involved in ergosterol biosynthesis.

**No mechanistic link to bone metabolism or glucocorticoid-induced bone loss has been identified.** Amorolfine is applied topically, as a nail lacquer or cream, with minimal systemic absorption. It is therefore unlikely to reach bone tissue at relevant concentrations. The very high TxGNN score reflects a model output only, and no clinical or literature evidence supports it. It should not be read as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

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

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Amorolfine is used topically with minimal systemic exposure. Its safety profile at the systemic exposure or dosing that a bone-related indication might require has not been characterised.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trials, no publications and no plausible mechanistic link to bone metabolism were found, and topical delivery makes relevant systemic exposure unlikely.

**To proceed, the following is needed:**
- Mechanism of action data for amorolfine, and any preclinical evidence linking it to bone metabolism or glucocorticoid-induced bone loss
- Evidence that adequate systemic or bone exposure can be achieved, or a justification for a different route or formulation
- Any clinical or observational data on bone outcomes in people using amorolfine
- Full safety information from the SmPC and BNF, to support a systemic-use risk assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "and UK marketing authorisation records — are absent from this Evidence Pack" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "**⚠️ Data Integrity Note:** Amorolfine 5% nail lacquer (brand name **Loceryl**, Galderma) holds an established MHRA marketing authorisation " | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "The Evidence Pack records zero active UK marketing authorisations. This is inconsistent with known MHRA regulatory history and should be tre" | No longer present after the report was regenerated (2026-12-22: Report regenerated on 2026-12-22; the original sentence is no longer on the page.; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "**Rectify UK regulatory data**: Query the MHRA register directly (not the Taiwan TFDA) and populate `taiwan_regulatory.licenses` with accura" | No longer present after the report was regenerated (2026-12-22: Report regenerated on 2026-12-22; the original sentence is no longer on the page.; was: Corrected) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

