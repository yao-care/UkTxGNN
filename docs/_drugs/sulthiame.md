---
layout: default
title: Sulthiame
parent: Model Prediction Only (L5)
nav_order: 587
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-25
description: "Sulthiame: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Not stated in the available UK BNF prescribing code data"
monitor_inn: "sulthiame"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome", "neurocirculatory asthenia", "anaphylaxis", "food-dependent exercise-induced anaphylaxis", "familial mitral valve prolapse", "mitral valve prolapse (disease)", "MVP1", "autonomic nervous system disease"]
---

# Sulthiame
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

## Sulthiame: From an Unspecified Original Indication to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Sulthiame is a carbonic anhydrase inhibitor that is listed in the UK BNF prescribing codes, but the data compiled for this report do not state its original indication.
The TxGNN model predicts it may be effective for **cauda equina syndrome**,
but there are **no clinical trials** and **no publications** supporting this prediction, so it rests on a computational prediction alone.

<!-- review:begin uk-lic-20261125-sulthiame-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Sulthiame is a carbonic anhydrase inhibitor that is marketed in the UK, but the data compiled for this report do not state its original indication." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-sulthiame-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the available UK BNF prescribing code data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-sulthiame-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the available authorisation data" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-sulthiame-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sulthiame as: Carbonic anhydrase inhibitor ([ChEMBL CHEMBL328560 (sulthiame): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL328560), CC BY-SA 3.0; accessed 2026-11-19.) From general pharmacology, sulthiame is a carbonic anhydrase inhibitor. However, the relationship between its original use and the predicted indication cannot be assessed.

<!-- review:begin uk-lic-20261106-sulthiame-1 -->

> **Review correction (2026-11-24)**: Originally stated: "However, the authorisation records provided contain no approved indication text, so the relationship between its original use and the predicted indication cannot be assessed." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sulthiame-1 -->

Cauda equina syndrome is typically a structural, compressive condition of the lower spinal nerve roots, and management is generally surgical. No plausible mechanistic link between carbonic anhydrase inhibition and this condition can be established from the available data. The high score (0.9997, model rank 816) is a computational signal only and should not be read as evidence of efficacy.

Other top-ranked predictions show the same pattern: none has clinical or literature support. These include obsolete neurogenic bladder (0.9994), irritable bowel syndrome (0.9986), neurocirculatory asthenia (0.9979), anaphylaxis (0.9972), food-dependent exercise-induced anaphylaxis (0.9962), three mitral valve prolapse entries (familial 0.9949, general 0.9948 and MVP1 0.9943) and autonomic nervous system disease (0.9935). The mitral valve prolapse and anaphylaxis entries overlap heavily; their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The "obsolete neurogenic bladder" term is flagged as obsolete in the ontology and would need mapping to a current term before further evaluation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010Y0AAADAD | Sultiame 100mg tablets | Sultiame |
| 0408010Y0AAABAB | Sultiame 200mg tablets | Sultiame |
| 0408010Y0AAAEAE | Sultiame 20mg/ml oral suspension | Sultiame |
| 0408010Y0AAAAAA | Sultiame 50mg tablets | Sultiame |
| 0408010Y0BBABAB | Ospolot 200mg tablets | Sultiame |
| 0408010Y0BBACAE | Ospolot 20mg/ml oral suspension | Sultiame |
| 0408010Y0BBAAAA | Ospolot 50mg tablets | Sultiame |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers shown are the codes in the compiled data, not confirmed MHRA product licence (PL) numbers, and no dosage form or indication text was available. Please check the current BNF and MHRA records for the authorised indications.

<!-- review:begin uk-lic-20261106-sulthiame-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Both records are listed as valid single-ingredient products. The identifiers shown are the codes in the compiled data, not confirmed MHRA product licence (PL) numbers, and no dosage form or indication text was available." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sulthiame-2 -->

<!-- review:begin uk-lf-20261225-sulthiame-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sulthiame the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 7 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Sultiame | 4 |
| BNF product | Ospolot | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sulthiame-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

No drug interaction records were found in the data compiled for this report, and no contraindicated diseases were identified from the knowledge graph. This should not be taken as evidence of safety.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials, no publications and no data-supported mechanism. The original indication, warnings and contraindications are also missing, so a safety screen cannot yet be done.

**To proceed, the following is needed:**
- Authorised indications, dosage forms and SmPC safety information (warnings, contraindications) for the UK products
- Mechanism of action data, for example from DrugBank
- A systematic literature and trial registry search (including ISRCTN and EU CTR) for sulthiame in cauda equina syndrome and the other predicted conditions
- Mapping of the obsolete neurogenic bladder term to a current ontology term
- Consideration of whether a more clinically plausible candidate among the lower-ranked predictions is worth prioritising, given the weak rationale for the top prediction

<!-- review:begin uk-lic-20261124b-sulthiame-1 -->

> **Review correction (2026-11-24)**: Originally stated: "for both UK products" Removed the product count ("two" or "both"): the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more presentations of this drug than that, and these are BNF codes rather than authorisations. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-sulthiame-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "the authorisation records provided contain no approved indication text, so" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "Both records are listed as valid single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL328560 (sulthiame): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL328560) |
| 2026-11-24 | Corrected: "for both UK products" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the available authorisation data &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the available authorisation data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Sulthiame is a carbonic anhydrase inhibitor that is marketed in the UK, but the data compiled for this report do not state its original indication." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

