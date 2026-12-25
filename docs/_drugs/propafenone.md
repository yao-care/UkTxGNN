---
layout: default
title: Propafenone
parent: Model Prediction Only (L5)
nav_order: 524
drugbank_id: DB01182
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Propafenone"
predicted_indications: ["manic bipolar affective disorder", "periodic paralysis with transient compartment-like syndrome", "Prinzmetal angina", "arrhythmogenic right ventricular cardiomyopathy", "nephrogenic syndrome of inappropriate antidiuresis", "trichotillomania"]
description: "Propafenone: predicted new indication Manic bipolar affective disorder (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Propafenone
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

## Propafenone: Manic bipolar affective disorder
{: .text-alpha }

## One-Sentence Summary

Propafenone is a class IC antiarrhythmic, originally used for atrial fibrillation and ventricular tachycardia.
The TxGNN model's most clinically plausible prediction is **manic bipolar affective disorder**, supported by **no registered clinical trials** and **10 publications** (mostly case-level and preclinical mechanistic studies).
The model's top-ranked prediction, manic bipolar affective disorder, is not supported; the literature points to harm rather than benefit.

> This report focuses on the CPVT prediction, which has the strongest evidence. The other predictions are summarised in the final section for completeness.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 (CPVT) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Proceed with Guardrails (research question only; not for clinical use outside specialist care) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for propafenone: "Propafenone is a Class 1C antiarrhythmic drug with local anesthetic effects, and a direct stabilizing action on myocardial membranes. The electrophysiological effect of propafenone manifests itself in a reduction of upstroke velocity (Phase 0) of the monophasic action potential." ([DailyMed: propafenone hydrochloride prescribing information, Northstar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ecd6452-ccc3-493f-9a4a-69f0fbf67a42), label version 2026-06-04; accessed 2026-11-19.) Based on known information, propafenone is a class IC antiarrhythmic that blocks sodium channels. Its efficacy in ventricular tachycardia is established, and mechanistically it may be applicable to CPVT.

CPVT is an inherited arrhythmia syndrome, usually caused by mutations in the cardiac ryanodine receptor (RyR2) or calsequestrin (CASQ2). These cause abnormal calcium release and arrhythmogenic calcium waves during adrenergic stress. Preclinical studies show that class I antiarrhythmics, including flecainide and R-propafenone, block open-state RyR2 channels and suppress these calcium waves. This is the core pathophysiology of CPVT.

Flecainide is the established agent in this class for CPVT. Propafenone data are limited to mechanistic studies and a case report describing 35 years of effective treatment. Propafenone is therefore best viewed as a plausible alternative or comparator, not a proven therapy.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30820400](https://pubmed.ncbi.nlm.nih.gov/30820400/) | 2019 | Case report | HeartRhythm Case Reports | A 35-year effective treatment of CPVT with propafenone |
| [21270101](https://pubmed.ncbi.nlm.nih.gov/21270101/) | 2011 | Basic research | Circ Arrhythm Electrophysiol | RyR2 inhibition determines the efficacy of class I antiarrhythmics in CPVT |
| [26121139](https://pubmed.ncbi.nlm.nih.gov/26121139/) | 2015 | Basic research | PLoS One | RyR2 channel activity determines the potency of flecainide and R-propafenone against arrhythmogenic calcium waves |
| [21798265](https://pubmed.ncbi.nlm.nih.gov/21798265/) | 2011 | Basic research | J Mol Cell Cardiol | Class I antiarrhythmics screened for suppression of Ca2+ waves in CASQ2-deficient myocytes |
| [39564160](https://pubmed.ncbi.nlm.nih.gov/39564160/) | 2024 | Cohort | Ann Pediatr Cardiol | Long-term (>10-year) clinical course of CPVT patients |
| [35892906](https://pubmed.ncbi.nlm.nih.gov/35892906/) | 2022 | Systematic review | Life (Basel) | Clinical, genetic and arrhythmic outcomes of CPVT patients from China |
| [23965883](https://pubmed.ncbi.nlm.nih.gov/23965883/) | 2013 | Cohort | Zhongguo Dang Dai Er Ke Za Zhi | Long-term outcomes, predictors of ventricular arrhythmia and drug effects in CPVT |
| [29668588](https://pubmed.ncbi.nlm.nih.gov/29668588/) | 2018 | Case report | Medicine | Delayed diagnosis of CPVT in a child with an RYR2 mutation |
| [36082968](https://pubmed.ncbi.nlm.nih.gov/36082968/) | 2023 | Basic research | Clin Exp Pharmacol Physiol | Gain-of-function RyR2 mutation (R1760W) in CPVT |
| [42558477](https://pubmed.ncbi.nlm.nih.gov/42558477/) | 2026 | Case report | Front Pediatr | Overlap of long QT syndrome and CPVT in two children with CALM2-related calmodulinopathy |

Only the first four entries bear directly on propafenone or class I drugs in CPVT. The remainder provide disease background.

---

<!-- review:begin uk-lt-20261225-propafenone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Propafenone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT05939076](https://clinicaltrials.gov/study/NCT05939076) | First-line Cryoablation for Early Treatment of Persistent Atrial Fibrillation | Phase 3 | Not Yet Recruiting | 220 | Department of Cardiac Electrophysiology, Liverpool Centre for Cardiovascular Science, University of Liverpool and Liverpool Heart & Chest Hospital | 2023-08-21 – 2028-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-propafenone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0203020R0AAAAAA | Propafenone 150mg tablets | Propafenone hydrochloride |
| 0203020R0AAAFAF | Propafenone 150mg/5ml oral liquid | Propafenone hydrochloride |
| 0203020R0AAABAB | Propafenone 300mg tablets | Propafenone hydrochloride |
| 0203020R0AAAEAE | Propafenone 50mg/5ml oral liquid | Propafenone hydrochloride |
| 0203020R0BCAAAA | Arythmol 150mg tablets | Propafenone hydrochloride |
| 0203020R0BCABAB | Arythmol 300mg tablets | Propafenone hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The number shown is a classification-style code rather than a standard MHRA PL number, so it should be checked against the MHRA register. Please refer to the BNF (cardiovascular system, antiarrhythmic drugs) and the SmPC for the authorised indications.

<!-- review:begin uk-lic-20261106-propafenone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single valid single-ingredient authorisation. The number shown is a classification-style code rather than a standard MHRA PL number, so it should be checked against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-propafenone-1 -->

---

<!-- review:begin uk-lf-20261225-propafenone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Propafenone the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 6 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Propafenone hydrochloride | 4 |
| BNF product | Arythmol | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-propafenone-1 -->

## Safety Considerations

**Contraindications suggested by the knowledge graph** (these are graph-derived associations, not label text):
- Cardiac: long QT syndrome (including familial), torsades de pointes, myocardial infarction, coronary artery disease and atherosclerosis, hypotensive disorders
- Haematological: agranulocytosis, neutropenia (including congenital forms), haemoglobinopathy
- Other: kidney disease, liver disease, gallbladder disease, potassium deficiency, myasthenia gravis and neuromuscular junction disease

**Drug interactions** (100 interactions identified; examples shown):
- **Major:** dolasetron, eliglustat
- **Moderate:** cimetidine, clarithromycin, levofloxacin, ondansetron, palonosetron, bupropion, aprepitant, famotidine, alosetron, loperamide, lorcaserin
- **Minor:** metronidazole

Many interactions relate to QT prolongation or CYP2D6/CYP3A4 inhibition, which raise propafenone exposure or proarrhythmic risk. Check the full list against the SmPC and BNF.

**Indication-specific cautions:**
- Class IC agents carry proarrhythmia risk, especially in structural heart disease.
- Case reports describe propafenone causing QRS widening and incessant VT in arrhythmogenic right ventricular cardiomyopathy (ARVC).
- Case reports describe propafenone-associated mania and a psychosis linked to a venlafaxine interaction.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Other Predicted Indications (Summary)

| Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|
| Manic bipolar affective disorder | 0.9980 | L5 | Hold. No plausible therapeutic mechanism; literature suggests propafenone may cause mania |
| Arrhythmogenic right ventricular cardiomyopathy | 0.9942 | L4 | Hold. Safety signals (QRS widening, provoked incessant VT); risk-benefit appears unfavourable |
| Periodic paralysis with transient compartment-like syndrome | 0.9967 | L5 | Hold. Prediction only; no trials or literature |
| Prinzmetal angina | 0.9945 | L5 | Hold. No anti-vasospastic mechanism; class IC agents are generally avoided in ischaemic heart disease |
| Nephrogenic syndrome of inappropriate antidiuresis | 0.9923 | L5 | Hold. No mechanistic link; no trials or literature |
| Trichotillomania | 0.9917 | L5 | Hold. No plausible rationale; no trials or literature |

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (for CPVT, as a research question only)

**Rationale:**
Preclinical studies show that propafenone suppresses RyR2-mediated calcium waves, and a long-term case report supports clinical plausibility. However, there are no registered trials, flecainide is the established agent in this class, and the evidence is at case and mechanistic level (L3). Most other predictions should be held.

**To proceed, the following is needed:**
- Detailed mechanism of action data for propafenone
- Verification of the indication text and MHRA authorisation details of the UK products
- Systematic review of propafenone versus flecainide and beta-blockers in CPVT
- A structured safety assessment of proarrhythmia risk, including patient selection (exclusion of structural heart disease), ECG monitoring and interaction screening
- Expert cardiology (inherited arrhythmia) input before any prospective study design

<!-- review:begin uk-lic-20261124c-propafenone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK licence indication text and MHRA authorisation details" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-propafenone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: propafenone hydrochloride prescribing information, Northstar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ecd6452-ccc3-493f-9a4a-69f0fbf67a42) |
| 2026-11-24 | Corrected: "Verification of the UK licence indication text and MHRA authorisation details" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

