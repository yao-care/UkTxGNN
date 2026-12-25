---
layout: default
title: Sorbitol
parent: Model Prediction Only (L5)
nav_order: 574
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Sorbitol: predicted new indication Exercise-induced malignant hyperthermia (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "sorbitol"
predicted_indications: ["exercise-induced malignant hyperthermia"]
---

# Sorbitol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Sorbitol: From an Unspecified Original Indication to Exercise-Induced Malignant Hyperthermia
{: .text-alpha }

## One-Sentence Summary

Sorbitol is a sugar alcohol used as an osmotic agent, laxative and excipient. No original indication is recorded in the data compiled for this report.
The TxGNN model predicts it may be effective for **exercise-induced malignant hyperthermia**, but there are **no clinical trials** and **no publications** supporting this direction. The prediction rests on a computational score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Exercise-induced malignant hyperthermia |
| TxGNN Prediction Score | 0.9940 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (1 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 1 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Sorbitol is generally known as an osmotic agent, laxative and pharmaceutical excipient. No efficacy in a defined original indication could be confirmed from the data compiled.

Malignant hyperthermia is a disorder of skeletal muscle calcium regulation, typically linked to RYR1 variants and triggered by volatile anaesthetics or succinylcholine. No plausible direct link between sorbitol and ryanodine receptor function or calcium handling is evident. The high score (0.9940) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, rather than a true therapeutic effect. The prediction needs mechanistic validation before it can be taken forward.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

<!-- review:begin uk-lt-20261225-sorbitol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sorbitol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03272295](https://clinicaltrials.gov/study/NCT03272295) | A Nicotine Pharmacokinetics and Smoking Behaviour Study Examining Cigarette Ingredients | N/A | Completed | 40 | Celerion | 2017-09-12 – 2017-12-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-sorbitol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 091101000AABTBT | Sorbitol 70% solution non-crystallising | Other amino acidandnutritional agent preparations |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed number does not follow the usual MHRA PL format and should be verified against the MHRA register.

<!-- review:begin uk-lic-20261106-sorbitol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The single authorisation is a combination lozenge product (mucin, xylitol and sorbitol). The listed number does not follow the usual MHRA PL format and should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sorbitol-1 -->

---

<!-- review:begin uk-lf-20261225-sorbitol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sorbitol the data hold 1 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 1 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Generic compound preparation BNF 0911010 | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 1 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sorbitol-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signal**: The TxGNN knowledge graph (not label text) links sorbitol to a contraindication in **active peptic ulcer disease**.
- **Drug Interactions** (2 found):
  - **Tolevamer**: Major
  - **Lamivudine**: Moderate

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials, no literature and no plausible mechanistic link to the muscle calcium dysregulation underlying malignant hyperthermia. Evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data and a documented mechanistic rationale linking sorbitol to ryanodine receptor or calcium handling
- Confirmation of the original indication, dosage form and approved indication for the UK product
- Label-based warnings and contraindications from the SmPC and BNF
- Preclinical or mechanistic studies to support any plausible biological link
- Review of the Major interaction with tolevamer and the knowledge-graph peptic ulcer contraindication signal

<!-- review:begin uk-lic-20261124d-sorbitol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the original indication, dosage form and approved indication for the UK authorisation" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-sorbitol-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The single authorisation is a combination lozenge product (mucin, xylitol and sorbitol)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the original indication, dosage form and approved indication for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 1 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

