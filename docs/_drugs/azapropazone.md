---
layout: default
title: Azapropazone
parent: Model Prediction Only (L5)
nav_order: 83
evidence_level: L5
indication_count: 7
monitor_inn: "Azapropazone"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "pseudoachondroplasia", "brachyolmia", "hypermobility of coccyx", "Kummell disease"]
last_modified_at: 2026-11-25
description: "Azapropazone: predicted new indication acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Azapropazone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Azapropazone: NSAID (non-steroidal anti-inflammatory drug) → acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Azapropazone is a non-steroidal anti-inflammatory drug (NSAID) that is listed in the UK BNF prescribing codes.
The TxGNN model predicts it may be relevant for **acromesomelic dysplasia, Hunter-Thompson type**,
but **no clinical trials and no publications** currently support this prediction, so it rests on model output alone.

<!-- review:begin uk-lic-20261125-azapropazone-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Azapropazone is a non-steroidal anti-inflammatory drug (NSAID) that is currently marketed in the United Kingdom." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-azapropazone-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data for azapropazone are not available in the data compiled for this report. As an NSAID, it would be expected to act through its general anti-inflammatory and analgesic effects.

Acromesomelic dysplasia, Hunter-Thompson type is a genetic skeletal dysplasia caused by loss of function of the CDMP1/GDF5 gene. An NSAID does not address this underlying defect, and no credible mechanistic link can be drawn. The high TxGNN score appears to reflect shared musculoskeletal phenotype associations rather than a true pharmacological rationale. At most, any benefit would be symptomatic pain relief, and there is no clinical evidence for even that.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lic-20261106-azapropazone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The local data hold one valid single-ingredient licence for this drug." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-azapropazone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001010B0AAAAAA | Azapropazone 300mg capsules | Azapropazone |
| 1001010B0AAABAB | Azapropazone 600mg tablets | Azapropazone |
| 1001010B0BBAAAA | Rheumox 300mg capsules | Azapropazone |
| 1001010B0BBABAB | Rheumox 600mg tablets | Azapropazone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-azapropazone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Azapropazone the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Azapropazone | 2 |
| BNF product | Rheumox | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-azapropazone-1 -->

## Safety Considerations

No warnings, contraindications or interaction data are available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications, and the mechanistic review finds no credible link between an NSAID and a genetic skeletal dysplasia caused by GDF5 loss of function. The high score is best treated as a model artefact.

**To proceed, the following is needed:**
- Mechanistic or preclinical evidence linking azapropazone to GDF5-related skeletal pathology
- Mechanism of action data for azapropazone
- Safety data from the SmPC and BNF, including warnings, contraindications and interactions
- Any clinical or observational data in this disease, which currently do not exist

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The local data hold one valid single-ingredient licence for this drug" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Azapropazone is a non-steroidal anti-inflammatory drug (NSAID) that is currently marketed in the United Kingdom." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

