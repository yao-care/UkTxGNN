---
layout: default
title: Paraldehyde
parent: Model Prediction Only (L5)
nav_order: 477
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Paraldehyde: predicted new indication Irritable bowel syndrome (evidence level L5). Approved use: Not available"
monitor_inn: "Paraldehyde"
predicted_indications: ["irritable bowel syndrome", "cauda equina syndrome", "obsolete neurogenic bladder (disease)", "neurocirculatory asthenia", "rhinitis", "insomnia (disease)"]
---

# Paraldehyde
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Paraldehyde: From an Unspecified Original Indication to Irritable Bowel Syndrome
{: .text-alpha }

## One-Sentence Summary

Paraldehyde is a historical sedative-hypnotic. No approved indication text is available in the data compiled for this report.
The TxGNN model predicts it may be effective for **irritable bowel syndrome**, but there are **no clinical trials** and **no publications** supporting this prediction. Evidence is limited to model output.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (no approved indication text recorded in the UK BNF prescribing code data) |
| Predicted New Indication | Irritable bowel syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-paraldehyde-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not available (no approved indication text recorded in the marketing authorisation data)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-paraldehyde-1 -->

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Paraldehyde is a sedative-hypnotic, presumed to act as a CNS depressant, possibly through GABAergic activity. This presumption is not confirmed by the data compiled for this report.

There is no established link between this class of action and the pathophysiology of irritable bowel syndrome (visceral hypersensitivity, gut-brain axis disturbance, altered motility). The very high TxGNN score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should be treated as a hypothesis-generating signal, not as evidence of efficacy. Anxiolytic or sedative effects might theoretically relieve stress-related symptoms, but this is speculative.

Other predicted indications were also reviewed, all with model-only support:

| Predicted Indication | TxGNN Score | Evidence Level | Comment |
|------|------|------|------|
| Cauda equina syndrome | 0.9997 | L5 | A compressive, surgical emergency; a sedative would not address the cause |
| Obsolete neurogenic bladder (disease) | 0.9988 | L5 | Obsolete ontology term; the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence |
| Neurocirculatory asthenia | 0.9975 | L5 | Anxiety-related; indirect symptom relief is plausible but speculative |
| Rhinitis | 0.9960 | L5 | No mechanistic rationale |
| Insomnia | 0.9930 | L5 | Pharmacologically consistent with a sedative-hypnotic; indirect evidence only |

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for irritable bowel syndrome.

The only publication identified in the compiled data relates to the rank 6 prediction (insomnia), not irritable bowel syndrome:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1585214](https://pubmed.ncbi.nlm.nih.gov/1585214/) | 1992 | Review | South African Medical Journal | General review of sleep disorder treatment (narcolepsy, sleep apnoea and others). It is indirect and not a study of paraldehyde. |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408020Q0AAACAC | Paraldehyde 100% solution for injection 5ml ampoules | Paraldehyde |
| 0408020Q0AAAHAH | Paraldehyde 50% in Arachis oil rectal solution | Paraldehyde |
| 0408020Q0AAAJAJ | Paraldehyde 50% in Olive oil rectal solution | Paraldehyde |
| 0408020Q0AAAIAI | Paraldehyde 50% in Sunflower oil rectal solution | Paraldehyde |
| 0408020Q0AAAKAK | Paraldehyde 5g/5ml solution for injection vials | Paraldehyde |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

This is a single valid, single-ingredient product. No national MHRA or NICE-appraised indication text was available in the compiled data. The code shown follows a BNF-style format rather than a standard PL number.

---

<!-- review:begin uk-lf-20261225-paraldehyde-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Paraldehyde the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 5 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Paraldehyde | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-paraldehyde-1 -->

## Safety Considerations

- **Drug Interactions:** 40 interactions were recorded. The main ones by severity are:
  - **Major:** morphine, codeine, hydrocodone, disulfiram
  - **Moderate:** ethanol, other opioid-type agents (opium), promethazine, chlorpheniramine, cetirizine, brompheniramine, metoclopramide, bupropion, dronabinol, nabilone, dextromethorphan, diazoxide, phentolamine, sibutramine, amyl nitrite
  - **Minor:** warfarin

  Many of these involve additive CNS depression, so combined use needs particular caution.

Warning and contraindication text was not available in the compiled data. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for irritable bowel syndrome rests only on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or publications, no plausible mechanistic link, and the drug has known tolerability and interaction concerns. Better-characterised alternatives are available.

**To proceed, the following is needed:**
- Mechanism of action data for paraldehyde
- Approved indication and full safety text (warnings and contraindications) from the SmPC and BNF
- Any preclinical or clinical evidence linking paraldehyde to irritable bowel syndrome
- A review of whether the insomnia prediction (L4) is worth pursuing as a historical or mechanistic research question only, not as a development candidate

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not available (no approved indication text recorded in the marketing authorisation data) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

