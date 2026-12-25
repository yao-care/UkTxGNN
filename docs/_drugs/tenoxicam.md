---
layout: default
title: Tenoxicam
parent: Model Prediction Only (L5)
nav_order: 605
evidence_level: L5
indication_count: 8
monitor_inn: "Tenoxicam"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "headache disorder", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "trigeminal autonomic cephalalgia", "alopecia"]
last_modified_at: 2026-11-24
description: "Tenoxicam: predicted new indication Brachydactyly-syndactyly syndrome (evidence level L5). Approved use: Arthritic joint disease and arthropathy"
---

# Tenoxicam
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Tenoxicam: From Arthritic Joint Disease to Brachydactyly-Syndactyly Syndrome
{: .text-alpha }

## One-Sentence Summary

Tenoxicam is a non-steroidal anti-inflammatory drug (NSAID).
The TxGNN model predicts it may be effective for **brachydactyly-syndactyly syndrome**, a rare congenital limb malformation.
There are currently **no clinical trials** and **no publications** supporting this prediction, so it rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Arthritic joint disease and arthropathy (relations recorded in the knowledge graph; no approved indication text is available in the UK BNF presentation code records) |
| Predicted New Indication | Brachydactyly-syndactyly syndrome |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-tenoxicam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Arthritic joint disease and arthropathy (relations recorded in the knowledge graph; no approved indication text is available in the licence record)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-tenoxicam-1 -->

---

## Why is This Prediction Reasonable?

On the data available, it is not clearly reasonable. Detailed mechanism of action data for tenoxicam is not available in the data compiled for this report. Tenoxicam belongs to the NSAID class, which acts by inhibiting cyclooxygenase (COX) and reducing prostaglandin synthesis. This explains its use in painful, inflammatory joint conditions.

Brachydactyly-syndactyly syndrome is a congenital developmental disorder in which the digits are malformed. The cause is genetic and structural, not inflammatory. COX inhibition has no plausible role in correcting a developmental defect of this kind. No mechanistic link between the original indication and this condition has been identified.

The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It is not supported by any trial, publication or biological rationale, and it should be treated as a hypothesis-generating signal only.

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
| 100101040AAADAD | Tenoxicam 20mg inj vials | Tenoxicam |
| 100101040AAAAAA | Tenoxicam 20mg tablets | Tenoxicam |
| 100101040BBADAD | Mobiflex 20mg inj vials | Tenoxicam |
| 100101040BBAAAA | Mobiflex 20mg tablets | Tenoxicam |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current SmPC and the BNF.

<!-- review:begin uk-lic-20261106-tenoxicam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The licence record contains no approved indication text, dosage form or manufacturer, so the authorised indications cannot be confirmed from the data compiled for this report. Please check the current SmPC and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tenoxicam-1 -->

---

<!-- review:begin uk-lf-20261225-tenoxicam-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tenoxicam the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Tenoxicam | 2 |
| BNF product | Mobiflex | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tenoxicam-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications, so the evidence level is L5. It also has no plausible mechanistic basis: an anti-inflammatory COX inhibitor would not be expected to alter a congenital limb malformation.

**To proceed, the following is needed:**
- A plausible biological rationale linking the drug's mechanism to the condition, along with confirmed mechanism of action data
- Any preclinical or clinical study that directly addresses this disease
- Confirmed approved indications, dosage form and safety information from the SmPC and BNF

**Note on other predictions for this drug:** Among the other TxGNN predictions, **headache disorder** (score 0.9968) has the most support. It has one Phase 4 trial comparing intravenous tenoxicam with intravenous ibuprofen in acute migraine ([NCT06786650](https://clinicaltrials.gov/study/NCT06786650); 100 participants, active but not recruiting, no results yet). If the team wants to pursue a repurposing question for tenoxicam, that is the more promising direction. The alopecia-related predictions should not be pursued, because the only related publication reports alopecia as a possible adverse effect of tenoxicam ([PMID 9303679](https://pubmed.ncbi.nlm.nih.gov/9303679/)).

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The licence record contains no approved indication text, dosage form or manufacturer, so the authorised indications cannot be confirmed from" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Arthritic joint disease and arthropathy (relations recorded in the knowledge graph; no approved indication text is available in the licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

