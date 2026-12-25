---
layout: default
title: Acenocoumarol
parent: Model Prediction Only (L5)
nav_order: 15
evidence_level: L5
indication_count: 3
monitor_inn: "Acenocoumarol"
predicted_indications: ["heparin cofactor 2 deficiency", "factor 5 excess with spontaneous thrombosis", "antithrombin deficiency type 2"]
last_modified_at: 2026-11-24
description: "Acenocoumarol: predicted new indication Heparin cofactor 2 deficiency (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Acenocoumarol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Acenocoumarol: Vitamin K antagonist anticoagulant → Heparin cofactor 2 deficiency (heparin cofactor 2 deficiency)
{: .text-alpha }

## One-Sentence Summary

Acenocoumarol is an oral vitamin K antagonist anticoagulant. The TxGNN model predicts it may be useful for **heparin cofactor 2 deficiency**, but the data compiled for this report contain **no clinical trials** and **no publications** for this condition, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Heparin cofactor 2 deficiency |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of acenocoumarol as: Vitamin k epoxide reductase complex subunit 1 isoform 1 inhibitor ([ChEMBL CHEMBL397420 (acenocoumarol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL397420), CC BY-SA 3.0; accessed 2026-11-19.) Acenocoumarol belongs to the vitamin K antagonist class. These drugs inhibit VKORC1, which reduces the synthesis of functional vitamin K-dependent clotting factors II, VII, IX and X.

Heparin cofactor II deficiency is an inherited thrombophilia in which thrombin inhibition is impaired, giving a prothrombotic state. Long-term oral anticoagulation is a plausible approach to preventing thrombosis in thrombophilic states, so the mechanism is conceptually compatible. However, this link is inferred from general anticoagulation rationale and the model prediction. No study specific to this condition was found, and the prediction should be regarded as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-acenocoumarol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Acenocoumarol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00070655](https://clinicaltrials.gov/study/NCT00070655) | Evaluating the Use of SR34006 Compared to Warfarin or Acenocoumarol in Patients With Atrial Fibrillation (AMADEUS) | Phase 3 | Completed | 4673 | University Hospital of Wales · Exeter, Dundee, Glasgow, Merseyside, Wirral · University of Glasgow and 2 more site(s) | 2003-09 – 2006-03 |
| [NCT03153150](https://clinicaltrials.gov/study/NCT03153150) | Start or STop Anticoagulants Randomised Trial (SoSTART) | Phase 3 | Completed | 203 | Edinburgh Royal Infirmary · Aberdeen Royal Infirmary · Nevill Hall Hospital and 64 more site(s) | 2018-03-28 – 2021-03-26 |
| [NCT00062803](https://clinicaltrials.gov/study/NCT00062803) | SR34006 Compared to Vitamin K Antagonist (VKA) in the Treatment of Pulmonary Embolism | Phase 3 | Completed | – | London | 2003-06 – 2005-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-acenocoumarol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0208020H0AAAAAA | Acenocoumarol 1mg tablets | Acenocoumarol |
| 0208020H0BBAAAA | Sinthrome 1mg tablets | Acenocoumarol |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-acenocoumarol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Acenocoumarol the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Acenocoumarol | 1 |
| BNF product | Sinthrome | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-acenocoumarol-1 -->

## Safety Considerations

**Drug Interactions**: The interaction screen returned 100 potential interacting drugs, none with a graded severity level. Examples include:
- Acetylsalicylic acid
- Metronidazole
- Simvastatin and rosuvastatin
- Prednisolone, prednisone, hydrocortisone and dexamethasone
- Omeprazole, pantoprazole and lansoprazole

Because acenocoumarol is an anticoagulant, interacting drugs may change INR control and bleeding risk. Please refer to the SmPC and BNF for safety information, including warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9984), but there are no trials or publications for heparin cofactor 2 deficiency, so the evidence level is L5. The mechanistic rationale is plausible but has not been tested in the data reviewed.

**To proceed, the following is needed:**
- Literature and trial searches specific to heparin cofactor 2 deficiency, including case series and registries
- Detailed mechanism of action data
- Warnings and contraindications from the UK SmPC and BNF
- Review of the potential interactions for INR and bleeding risk
- Clinical expert input on whether anticoagulation is warranted in this rare condition

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL397420 (acenocoumarol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL397420) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

