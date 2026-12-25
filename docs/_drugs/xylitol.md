---
layout: default
title: Xylitol
parent: Model Prediction Only (L5)
nav_order: 656
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Xylitol: predicted new indication Meningococcal infection (evidence level L5). Approved use: Not available in the compiled data"
monitor_inn: "xylitol"
predicted_indications: ["meningococcal infection"]
---

# Xylitol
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

## Xylitol: From an Unspecified Original Indication to Meningococcal Infection
{: .text-alpha }

## One-Sentence Summary

Xylitol is a sugar alcohol; no approved indication is recorded in the data compiled for this report.
The TxGNN model predicts it may be effective for **meningococcal infection**,
but there are currently **no clinical trials** and **no publications** supporting this direction.

<!-- review:begin uk-lic-20261124b-xylitol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Xylitol is a sugar alcohol sold in the UK as part of a mucin/xylitol/sorbitol lozenge, but no approved indication" Removed: the UK product description came from the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) does not list this drug. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-xylitol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data |
| Predicted New Indication | Meningococcal infection |
| TxGNN Prediction Score | 0.9966 |
| Evidence Level | L5 (model prediction only) |
| UK Market Status | Not listed in the NHSBSA BNF prescribing code list – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available, and no original indication is recorded. Based on the information compiled, no direct mechanistic link between xylitol and meningococcal infection has been established. The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

One speculative, unverified rationale is that xylitol has been reported to reduce the adherence of some respiratory bacteria (for example *Streptococcus pneumoniae* and *Haemophilus influenzae*) to nasopharyngeal epithelium and to reduce biofilm formation. Whether this extends to *Neisseria meningitidis* colonisation is not supported by the data compiled for this report.

Invasive meningococcal disease is life-threatening. Xylitol would not be expected to replace antibiotic treatment or vaccination.

<!-- review:begin uk-lic-20261106-xylitol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient authorisation record that is currently valid. The identifier shown is as supplied in the compiled data and is not in the standard MHRA "PL" format, so it should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-xylitol-1 -->

<!-- review:begin uk-lt-20261225-xylitol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Xylitol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01038479](https://clinicaltrials.gov/study/NCT01038479) | Maternal Consumption of Xylitol to Reduce Early Childhood Decay (MaXED Study) | N/A | Unknown | 1064 | Brett Duane, NHS Fife | 2009-12 – 2016-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-xylitol-1 -->

## UK Market Information

<!-- licenses:begin -->

Not listed in the NHSBSA BNF prescribing code list used for this report.

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signal**: The TxGNN knowledge graph (PrimeKG) links xylitol to a contraindication edge for **dental fluorosis**. This comes from the knowledge graph and not from product label text, so it should be interpreted cautiously.

No drug interaction records were found in the data compiled for this report.

Please refer to the SmPC and BNF for full warnings, contraindications and interaction information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a computational model. There are no registered trials or publications, no mechanism of action data, no recorded original indication, and no label-based safety data. Meningococcal infection is a serious condition where unproven treatments carry significant risk.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- The approved indication, dosage form and SmPC for the authorised lozenge product
- Label-based warnings and contraindications from the SmPC and BNF
- Preclinical or observational evidence on xylitol and *Neisseria meningitidis* adherence or nasopharyngeal carriage
- Review of the dental fluorosis contraindication signal
- Clarification of the intended route and formulation, as route compatibility has not been assessed

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient authorisation record that is currently valid. The identifier shown is as supplied in the compiled data and is no" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Xylitol is a sugar alcohol sold in the UK as part of a mucin/xylitol/sorbitol lozenge, but no approved indication" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

