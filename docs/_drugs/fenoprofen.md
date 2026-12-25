---
layout: default
title: Fenoprofen
parent: Model Prediction Only (L5)
nav_order: 283
evidence_level: L5
indication_count: 9
monitor_inn: "Fenoprofen"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "pseudoachondroplasia", "WHIM syndrome", "ankylosing spondylitis"]
last_modified_at: 2026-11-20
description: "Fenoprofen: predicted new indication acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Fenoprofen
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Fenoprofen: Non-steroidal anti-inflammatory drug (COX inhibitor) → acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Fenoprofen is a non-selective cyclooxygenase (COX) inhibitor of the NSAID class, used for pain and inflammation in rheumatic conditions.
The TxGNN model predicts it may be relevant to **acromesomelic dysplasia, Hunter-Thompson type**, but there are currently **no clinical trials and no publications** studying this disease, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fenoprofen: "Fenoprofen has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of FENOPRON TM, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Fenopron Tm (fenoprofen calcium) prescribing information, Galt Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ed1a69a-2375-4cc8-ac2f-1201d7e0b9d0), label version 2026-02-16; accessed 2026-11-19.) As a member of the NSAID class, fenoprofen is generally understood to inhibit COX-1 and COX-2, reducing prostaglandin-mediated inflammation and pain.

Acromesomelic dysplasia, Hunter-Thompson type, is a rare genetic skeletal dysplasia caused by loss-of-function variants in the *CDMP1/GDF5* gene, which impair cartilage and bone development. Anti-inflammatory COX inhibition would not be expected to correct this underlying defect.

The very high score is therefore best read as a computational signal, probably driven by shared skeletal and joint features with the arthritic conditions the drug is used for, rather than as evidence of a true mechanistic link. No mechanistic link has been established, and the prediction should be treated as hypothesis-generating only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for this disease.

## UK Market Information

No indication text, dosage form or manufacturer is recorded for it.

<!-- review:begin uk-lic-20261106-fenoprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The local data record one single-ingredient authorisation for fenoprofen, and it is currently valid. No indication text, dosage form or manufacturer is recorded for it." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-fenoprofen-1 -->

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001010G0AAABAB | Fenoprofen 300mg tablets | Fenoprofen |
| 1001010G0AAADAD | Fenoprofen 600mg tablets | Fenoprofen |
| 1001010G0BBAAAB | Fenopron 300 tablets | Fenoprofen |
| 1001010G0BBABAD | Fenopron 600 tablets | Fenoprofen |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-fenoprofen-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Fenoprofen the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Fenoprofen | 2 |
| BNF product | Fenopron | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-fenoprofen-1 -->

## Safety Considerations

Label-derived warnings and contraindications are not available in the data compiled for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

**Drug Interactions** (100 interactions recorded in total; selected examples below):
- **Moderate**: acetylsalicylic acid, hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone, metformin, glimepiride, chlorpropamide, mesalazine, balsalazide, potassium citrate, potassium bicarbonate, picosulfuric acid, sodium sulfate, polyethylene glycol (3350 with electrolytes)
- **Minor**: famotidine, ranitidine, cimetidine, linaclotide

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting clinical trials or publications, and there is no plausible biological rationale for a COX inhibitor to alter the course of a genetic skeletal dysplasia. The evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data for fenoprofen
- Preclinical evidence that COX inhibition affects the GDF5-related pathway or relevant symptoms in this disease
- Label-derived safety information from the SmPC and BNF
- Any case-level or registry data on NSAID use in this rare condition

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The local data record one single-ingredient authorisation for fenoprofen, and it is currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data for fenoprofen are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fenopron Tm (fenoprofen calcium) prescribing information, Galt Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ed1a69a-2375-4cc8-ac2f-1201d7e0b9d0) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

