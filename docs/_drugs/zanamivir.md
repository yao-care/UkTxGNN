---
layout: default
title: Zanamivir
parent: Model Prediction Only (L5)
nav_order: 659
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Zanamivir: predicted new indication Pyelonephritis (evidence level L5). Approved use: Influenza"
monitor_inn: "Zanamivir"
predicted_indications: ["pyelonephritis", "disorder of tyrosine metabolism"]
---

# Zanamivir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Zanamivir: From Influenza to Pyelonephritis
{: .text-alpha }

## One-Sentence Summary

Zanamivir is a neuraminidase inhibitor, originally used to treat influenza.
The TxGNN model predicts it may be effective for **pyelonephritis**, but this is a model prediction only, with **no clinical trials** and **no publications** supporting it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Influenza (approved indication text is not available in the UK BNF presentation code records) |
| Predicted New Indication | Pyelonephritis |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-zanamivir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Influenza (approved indication text is not available in the UK licence record)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-zanamivir-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for zanamivir: "Zanamivir is an antiviral drug with activity against influenza virus. […] Zanamivir is an inhibitor of influenza virus neuraminidase (NA), an enzyme that releases viral particles from the plasma membrane of infected cells and promotes virus spread in the respiratory tract. In neuraminidase inhibition assays, zanamivir is active against all NA enzyme subtypes N1 to N9." ([DailyMed: Relenza (zanamivir) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b4e68930-4e6d-4d27-b1f0-abf60d12e28d), label version 2026-07-23; accessed 2026-11-19.) Zanamivir is known to be a viral neuraminidase inhibitor, and its efficacy in influenza is established.

Pyelonephritis is typically a bacterial infection of the kidney. No plausible mechanistic link to viral neuraminidase inhibition has been identified, and the high score comes from the TxGNN model (deep learning). It may reflect similarities the model learned between related diseases, not biological evidence, and there is no supporting clinical or literature evidence. On current information, the prediction is not mechanistically credible.

Other top-ranked predictions (for example disorders of tyrosine and phenylalanine metabolism, dengue susceptibility, aspergillosis susceptibility, Legionnaires' disease susceptibility, HIV susceptibility and schistosomiasis susceptibility) show the same pattern. None has a supporting clinical trial, and the few publications retrieved concern influenza antiviral resistance and are unrelated to those conditions.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for pyelonephritis.

<!-- review:begin uk-lt-20261225-zanamivir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Zanamivir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01231620](https://clinicaltrials.gov/study/NCT01231620) | A Study of Intravenous Zanamivir Versus Oral Oseltamivir in Adults and Adolescents Hospitalized With Influenza | Phase 3 | Completed | 626 | GSK Investigational Site | 2011-01-15 – 2015-03-18 |
| [NCT01014988](https://clinicaltrials.gov/study/NCT01014988) | Safety Study to Assess IV Zanamivir for Treatment of Influenza Infection in Patients Who Are in Hospital | Phase 2 | Completed | 202 | GSK Investigational Site | 2009-11 – 2015-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-zanamivir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503040A0BBAAAA | Relenza 5mg inhalation powder blisters with Diskhaler | Zanamivir |
| 0503040A0AAAAAA | Zanamivir 5mg inhalation powder blisters with device | Zanamivir |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification for this product is within the antiviral chapter (influenza, section 5.3.4).

<!-- review:begin uk-lf-20261225-zanamivir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Zanamivir the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Relenza | 1 |
| BNF product | Zanamivir | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-zanamivir-1 -->

## Safety Considerations

- **Contraindication-related disease associations (knowledge graph, not label text):** epilepsy, chronic obstructive pulmonary disease, severe early-onset COPD, bronchial disease and delirium. These come from graph associations and should be verified against the SmPC. Inhaled zanamivir carries a recognised risk of bronchospasm in people with airways disease.
- **Drug Interactions (8 recorded):**
  - Insulin human (inhalation, rapid acting): Moderate
  - Clarithromycin, loratadine, montelukast, ketotifen, fexofenadine, ibuprofen and diclofenac: severity level not classified

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5), with no registered trials or relevant publications. Pyelonephritis is a bacterial infection, and there is no plausible mechanistic link to a viral neuraminidase inhibitor.

**To proceed, the following is needed:**
- Mechanism of action data and a credible mechanistic rationale for the new indication
- Preclinical or clinical evidence for activity in the predicted condition
- Approved indication text and dosage form details from the UK BNF presentation code records
- SmPC warnings and contraindications for a formal safety review
- Assessment of route compatibility (inhaled powder versus the route likely needed for a kidney infection)

<!-- review:begin uk-lic-20261124c-zanamivir-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage form details from the UK licence record" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-zanamivir-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Relenza (zanamivir) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b4e68930-4e6d-4d27-b1f0-abf60d12e28d) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Influenza (approved indication text is not available in the UK licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved indication text and dosage form details from the UK licence record" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

