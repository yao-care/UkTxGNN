---
layout: default
title: Pioglitazone
parent: Model Prediction Only (L5)
nav_order: 499
drugbank_id: DB01132
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Pioglitazone: predicted new indication Opsismodysplasia (evidence level L5). Approved use: Type 2 diabetes mellitus"
monitor_inn: "Pioglitazone"
predicted_indications: ["opsismodysplasia", "focal stiff limb syndrome", "classic stiff person syndrome", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
---

# Pioglitazone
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

## Pioglitazone: From Type 2 Diabetes Mellitus to Opsismodysplasia
{: .text-alpha }

## One-Sentence Summary

Pioglitazone is an insulin-sensitising agent (a PPAR-gamma agonist) originally used to treat type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **opsismodysplasia**, a rare skeletal dysplasia,
but there are currently **no clinical trials** and **no publications** supporting this prediction. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Type 2 diabetes mellitus |
| Predicted New Indication | Opsismodysplasia |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pioglitazone: "ACTOS is a thiazolidinedione that depends on the presence of insulin for its mechanism of action. ACTOS decreases insulin resistance in the periphery and in the liver resulting in increased insulin-dependent glucose disposal and decreased hepatic glucose output. […] Pioglitazone is not an insulin secretagogue." ([DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c), label version 2025-03-28; accessed 2026-11-19.) Based on known information, pioglitazone is a thiazolidinedione (PPAR-gamma agonist) whose efficacy in type 2 diabetes is well established. It improves insulin sensitivity and may support beta-cell function.

Opsismodysplasia is a rare skeletal dysplasia caused by INPPL1 mutations. INPPL1 encodes SHIP2, a negative regulator of PI3K/insulin signalling. The only conceivable link is a shared insulin-signalling pathway. No direct connection between PPAR-gamma agonism and the disease mechanism has been established, so the high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

For context, other top-ranked predictions are also unsupported by trial or literature data:

- **Stiff person syndrome (classic and focal variants):** a speculative immunomodulatory link via PPAR-gamma.
- **Thiamine-responsive dysfunction syndrome:** likely driven by the shared diabetes phenotype.
- **Localised lipodystrophies (drug-induced, centrifugal, pressure-induced, idiopathic):** theoretical plausibility through adipocyte differentiation, but the conditions are localised.
- **Pancreatic agenesis:** pioglitazone needs functioning beta-cells and endogenous insulin, so it would not address the underlying deficit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for opsismodysplasia.

<!-- review:begin uk-lt-20261225-pioglitazone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pioglitazone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00879970](https://clinicaltrials.gov/study/NCT00879970) | Thiazolidinedione Intervention With Vitamin D Evaluation | Phase 4 | Terminated | 1332 | GSK Investigational Site | 2009-05 – 2010-11 |
| [NCT02653209](https://clinicaltrials.gov/study/NCT02653209) | TriMaster: Study of a DPP4 Inhibitor, SGLT2 Inhibitor and Thiazolidinedione as Third Line Therapy in Patients With Type 2 Diabetes. | Phase 4 | Completed | 525 | Exeter Clinical Research Facility | 2016-11-01 – 2021-01 |
| [NCT02072096](https://clinicaltrials.gov/study/NCT02072096) | A Comparison of Two Treatment Strategies in Older Participants With Type 2 Diabetes Mellitus (T2DM) | Phase 4 | Terminated | 192 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2014-02 – 2015-10 |
| [NCT02292290](https://clinicaltrials.gov/study/NCT02292290) | Trial for People With Established Type 2 Diabetes During Ramadan | Phase 4 | Completed | 99 | University Hospitals of Leicester · University Hospital Birmingham | 2011-04 – 2012-12 |
| [NCT04657939](https://clinicaltrials.gov/study/NCT04657939) | Targeting Beta-cell Failure in Lean Patients With Type 2 Diabetes | Phase 4 | Completed | 57 | Leeds Teaching Hospitals Trust | 2020-12-01 – 2022-10-31 |
| [NCT00780715](https://clinicaltrials.gov/study/NCT00780715) | Response To Oral Agents in Diabetes (ROAD)- Pilot Study | Phase 4 | Completed | 29 | Ninewells Hospital & Medical School | 2008-12 – 2009-10 |
| [NCT02733679](https://clinicaltrials.gov/study/NCT02733679) | Response of Individuals With Ataxia-Telangiectasia to Metformin and Pioglitazone | Phase 4 | Completed | 27 | Ninewells Hospital | 2016-09-29 – 2017-08-30 |
| [NCT02694263](https://clinicaltrials.gov/study/NCT02694263) | Canagliflozin (Invokana™) vs. Standard Dual Therapy Regimen for T2DM During Ramadan | Phase 4 | Completed | 25 | University Hospitals of Leicester NHS Trust · University Hospitals Birmingham NHS Foundation Trust | 2016-07 – 2018-09-13 |
| [NCT00485056](https://clinicaltrials.gov/study/NCT00485056) | Pioglitazone on Cardiac Function and Large Arteries (PICCOLA Study) | Phase 4 | Completed | 24 | International Centre for Circulatory Health | 2008-04 – 2010-04 |
| [NCT00174993](https://clinicaltrials.gov/study/NCT00174993) | Efficacy of Pioglitazone on Macrovascular Outcome in Patients With Type 2 Diabetes | Phase 3 | Completed | 4373 | Multiple Cities | 2001-05 – 2005-01 |
| [NCT00091949](https://clinicaltrials.gov/study/NCT00091949) | Insulin Resistance Intervention After Stroke Trial | Phase 3 | Completed | 3876 | Royal Bournemouth · Queen Elizabeth The Queen Mother Hospital · Blackpool Victoria Hospital and 26 more site(s) | 2005-02 – 2015-11 |
| [NCT01931566](https://clinicaltrials.gov/study/NCT01931566) | Biomarker Qualification for Risk of Mild Cognitive Impairment (MCI) Due to Alzheimer's Disease (AD) and Safety and Efficacy Evaluation of Pioglitazone… | Phase 3 | Terminated | 3494 | Exeter · Plymouth · Hammersmith and 9 more site(s) | 2013-08-01 – 2018-09-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 26 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-pioglitazone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0601023B0AAAAAA | Pioglitazone 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0AAAEAE | Pioglitazone 15mg/5ml oral suspension | Pioglitazone hydrochloride |
| 0601023B0AAABAB | Pioglitazone 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0AAADAD | Pioglitazone 30mg/5ml oral suspension | Pioglitazone hydrochloride |
| 0601023B0AAACAC | Pioglitazone 45mg tablets | Pioglitazone hydrochloride |
| 0601023B0AAAFAF | Pioglitazone 45mg/5ml oral suspension | Pioglitazone hydrochloride |
| 0601023B0BBAAAA | Actos 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0BBABAB | Actos 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0BBACAC | Actos 45mg tablets | Pioglitazone hydrochloride |
| 0601023W0BBAAAA | Competact 15mg/850mg tablets | Metformin hydrochloride/pioglitazone |
| 0601023B0BEAAAA | Diabiom 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0BEABAB | Diabiom 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0BEACAC | Diabiom 45mg tablets | Pioglitazone hydrochloride |
| 0601023B0BDACAA | Glidipion 15mg tablets | Pioglitazone hydrochloride |
| 0601023B0BDAAAB | Glidipion 30mg tablets | Pioglitazone hydrochloride |
| 0601023B0BDABAC | Glidipion 45mg tablets | Pioglitazone hydrochloride |
| 0601023B0BCADAA | Glizofar 15mg tablets (Arrow) | Pioglitazone hydrochloride |
| 0601023B0BCAAAA | Glizofar 15mg tablets (Teva) | Pioglitazone hydrochloride |
| 0601023B0BCAEAB | Glizofar 30mg tablets (Arrow) | Pioglitazone hydrochloride |
| 0601023B0BCABAB | Glizofar 30mg tablets (Teva) | Pioglitazone hydrochloride |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier is not in standard MHRA "PL" format, and the approved indication text is not available. Please verify against the MHRA register and the BNF (Section 6.1.2, thiazolidinediones).

<!-- review:begin uk-lic-20261106-pioglitazone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is recorded. The identifier is not in standard MHRA "PL" format, and the approved indication text is not available." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-pioglitazone-1 -->

<!-- review:begin uk-lf-20261225-pioglitazone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Pioglitazone the data hold 23 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 23 |
| Single ingredient or combination | Combination product | 17 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Pioglitazone hydrochloride | 6 |
| BNF product | Glizofar | 6 |
| BNF product | Actos | 3 |
| BNF product | Diabiom | 3 |
| BNF product | Glidipion | 3 |
| BNF product | Competact | 1 |
| BNF product | 1 further value(s) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 23 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-pioglitazone-1 -->

## Safety Considerations

- **Contraindications (associations from the TxGNN model (deep learning), not label text; they may reflect similarities the model learned between related diseases, not biological evidence):** kidney disease, liver disease, gallbladder disease, congestive heart failure, adrenocortical insufficiency/Addison disease, infectious disease, thymus gland disease, and several pituitary and growth hormone deficiency or hypogonadotropic hypogonadism conditions (including hypopituitarism, Sheehan syndrome and Kallmann syndrome). Congestive heart failure is the most clinically familiar of these for pioglitazone. These associations should be confirmed against the SmPC.
- **Drug Interactions:** 100 interactions were recorded. Most examples shown are Moderate, for example:
  - Hydrochlorothiazide
  - Hydrocortisone
  - Salbutamol
  - Formoterol
  - Epinephrine
  - Pseudoephedrine
  - Phenylephrine
  - Acetazolamide
  - Abiraterone
  - Alpelisib
  - Ethanol

  Minor examples include nifedipine, ethinylestradiol and topical corticosteroids.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (Evidence Level L5), with no trials or publications for opsismodysplasia and no established mechanistic link to the underlying INPPL1/SHIP2 defect. Across the other top-ranked predictions, none has supporting clinical evidence.

**To proceed, the following is needed:**
- Mechanism of action data (DrugBank) and a plausible mechanistic rationale linking PPAR-gamma agonism to SHIP2/INPPL1 biology
- Preclinical evidence (for example, disease models or patient-derived cells)
- Verified MHRA marketing authorisation details, including the approved indication, and SmPC warnings and contraindications
- A safety assessment for a rare, likely paediatric population, given the heart failure, fracture and fluid retention concerns that apply to this drug class

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 23 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

