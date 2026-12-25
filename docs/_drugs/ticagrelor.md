---
layout: default
title: Ticagrelor
parent: Model Prediction Only (L5)
nav_order: 616
evidence_level: L5
indication_count: 9
monitor_inn: "Ticagrelor"
predicted_indications: ["intracranial arteriosclerosis", "Monckeberg arteriosclerosis", "priapism", "ischemic disease", "May-Thurner syndrome", "livedo reticularis", "vascular ectasia", "angiodysplasia", "fibrocartilaginous embolism"]
last_modified_at: 2026-11-24
description: "Ticagrelor: predicted new indication Intracranial arteriosclerosis (evidence level L5). Approved use: Acute coronary syndrome"
---

# Ticagrelor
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

## Ticagrelor: From Acute Coronary Syndrome to Intracranial Arteriosclerosis
{: .text-alpha }

## One-Sentence Summary

Ticagrelor is an oral antiplatelet medicine, recorded in the knowledge graph as being used for acute coronary syndrome and peripheral arterial disease.
The TxGNN model predicts it may be effective for **intracranial arteriosclerosis**, with **2 clinical trials** (one large Phase 3 trial that is still ongoing) and **2 publications** directly addressing this condition.
None of these studies has yet reported results showing that ticagrelor works in this condition.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acute coronary syndrome (relation recorded in the knowledge graph; no approved indication text is available in the UK BNF prescribing code data compiled for this report) |
| Predicted New Indication | Intracranial arteriosclerosis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-ticagrelor-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Acute coronary syndrome (relation recorded in the knowledge graph; no approved indication text is available in the UK licence data compiled for this report)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ticagrelor-1 -->

**Note on the evidence level.** The data compiled for this report scored this prediction as L1. That score does not hold up. The only Phase 3 trial directly studying intracranial atherosclerosis (CAPTIVA) is still ongoing and has no results. The other directly relevant trial is a small, non-phased pilot study. The directly relevant literature consists of a single-centre cohort study and a trial design paper. No completed Phase 3 RCT in this disease has been cited. A strict reading of the evidence rules therefore places this at **L5**, with the strongest signal being an ongoing Phase 3 trial. The larger body of RCT evidence for ticagrelor relates to coronary and other ischaemic disease, not to this prediction. I have also moved the recommendation from "Proceed with Guardrails" to "Hold" until results are available.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ticagrelor: "Ticagrelor and its major metabolite reversibly interact with the platelet P2Y 12 ADP-receptor to prevent signal transduction and platelet activation. Ticagrelor and its active metabolite are approximately equipotent." ([DailyMed: Brilinta (ticagrelor) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f7b3f443-e83d-4bf2-0e96-023448fed9a8), label version 2026-05-07; accessed 2026-11-19.) Based on known pharmacology, ticagrelor is a reversible P2Y12 receptor antagonist. It blocks ADP-mediated platelet activation and aggregation, which reduces the formation of clots in arteries.

Symptomatic intracranial atherosclerotic stenosis is driven largely by platelet-mediated thrombosis and by emboli breaking off from narrowed arteries. Blocking platelet activation is therefore mechanistically plausible. Ticagrelor's activity does not depend on CYP2C19 activation, unlike clopidogrel. This may matter in populations with a high frequency of CYP2C19 loss-of-function variants, including many East Asian patients. The main trade-off is bleeding, and intracranial haemorrhage is a particular concern in this setting.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05047172](https://clinicaltrials.gov/study/NCT05047172) (CAPTIVA) | Phase 3 | Active, not recruiting | 1683 | Tests whether rivaroxaban, ticagrelor or both are superior to clopidogrel for lowering 1-year ischaemic stroke, intracerebral haemorrhage or vascular death in intracranial atherosclerotic stenosis. No results yet. |
| [NCT06714526](https://clinicaltrials.gov/study/NCT06714526) | Not applicable | Recruiting | 100 | Pilot trial of genotype-guided P2Y12 inhibitor selection (including ticagrelor) versus clopidogrel in symptomatic intracranial atherosclerotic disease. No results yet. |

Many other ticagrelor trials exist in coronary artery disease and acute coronary syndrome. They do not address the predicted indication and are not listed here.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39658130](https://pubmed.ncbi.nlm.nih.gov/39658130/) | 2025 | Cohort | J Neurointerv Surg | Experience with ticagrelor 60 mg twice daily plus aspirin versus standard aspirin and clopidogrel for intracranial stenting. |
| [39862061](https://pubmed.ncbi.nlm.nih.gov/39862061/) | 2025 | Trial design paper | Int J Stroke | Describes the design and early progress of the CAPTIVA trial, which compares other dual antithrombotic regimens with clopidogrel plus aspirin. |

Related evidence in stroke more broadly (not specific to intracranial atherosclerosis) includes [34708996](https://pubmed.ncbi.nlm.nih.gov/34708996/) (NEJM 2021, RCT of ticagrelor versus clopidogrel in CYP2C19 loss-of-function carriers with stroke or TIA). It supports the general plausibility of the approach but does not study this disease directly.

---

<!-- review:begin uk-lt-20261225-ticagrelor-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ticagrelor as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01347580](https://clinicaltrials.gov/study/NCT01347580) | A 30 Day Study to Evaluate Efficacy and Safety of Pre-hospital vs. In-hospital Initiation of Ticagrelor Therapy in STEMI Patients Planned for Percutan… | Phase 4 | Completed | 1875 | Research Site | 2011-09 – 2013-11 |
| [NCT02327624](https://clinicaltrials.gov/study/NCT02327624) | STEEL Percutaneous Coronary Intervention | Phase 4 | Completed | 180 | Sheffield Teaching Hospitals NHS FT | 2015-06 – 2018-05-31 |
| [NCT03775746](https://clinicaltrials.gov/study/NCT03775746) | Can Very Low Dose Rivaroxaban in Addition to Dual Antiplatelet Therapy (DAPT) Improve Thrombotic Status in Acute Coronray Syndrome (ACS) ACS | Phase 4 | Unknown | 150 | East and North Hertfordshire NHS Trust | 2019-01-08 – 2021-12 |
| [NCT01587651](https://clinicaltrials.gov/study/NCT01587651) | Pharmacodynamic Evaluation of Switching From Ticagrelor to Prasugrel in Subjects With Stable Coronary Artery Disease | Phase 4 | Completed | 110 | University Hospital of Wales · Bristol Heart Institute · University Hospital Leicester and 2 more site(s) | 2012-03 – 2013-02 |
| [NCT02733341](https://clinicaltrials.gov/study/NCT02733341) | The Effect of IV Cangrelor and Oral Ticagrelor Study | Phase 4 | Completed | 100 | The Royal Wolverhampton NHS Trust | 2016-07-21 – 2018-10-01 |
| [NCT02376283](https://clinicaltrials.gov/study/NCT02376283) | P3AMI Antiplatelet Trial | Phase 4 | Completed | 87 | The Royal Wolverhampton NHS Trust | 2015-03-09 – 2016-11 |
| [NCT02169596](https://clinicaltrials.gov/study/NCT02169596) | Is Efficacy of PLAtelet Aggregation Inhibition by Ticagrelor Mediated P2Y12 Blockade Dependent Upon Endogenous Endothelial Nitric OXide? | Phase 4 | Completed | 74 | Castle Hill Hospital (Hull and east Yorkshire Hospitals NHS Trust) | 2015-06 – 2016-07 |
| [NCT03869268](https://clinicaltrials.gov/study/NCT03869268) | The Impact of Aspirin Dose Modification on the Innate Immune Response - Will Lower Dose Aspirin Therapy Reduce the Response to Endotoxin | Phase 4 | Completed | 72 | Sheffield Teaching Hospitals NHS Foundation Trust | 2019-04-24 – 2023-02-09 |
| [NCT01846559](https://clinicaltrials.gov/study/NCT01846559) | The Antiplatelet and Immune Response Trial | Phase 4 | Completed | 30 | Sheffield Clinical Research Facility | 2013-04 – 2014-01 |
| [NCT01225562](https://clinicaltrials.gov/study/NCT01225562) | Prevention of Cardiovascular Events (eg, Death From Heart or Vascular Disease, Heart Attack, or Stroke) in Patients With Prior Heart Attack Using Tica… | Phase 3 | Completed | 21379 | Research Site | 2010-10 – 2014-12 |
| [NCT01991795](https://clinicaltrials.gov/study/NCT01991795) | A Study Comparing Cardiovascular Effects of Ticagrelor Versus Placebo in Patients With Type 2 Diabetes Mellitus | Phase 3 | Completed | 19271 | Research Site | 2014-02-10 – 2019-01-25 |
| [NCT00391872](https://clinicaltrials.gov/study/NCT00391872) | A Comparison of Ticagrelor (AZD6140) and Clopidogrel in Patients With Acute Coronary Syndrome | Phase 3 | Completed | 18624 | Research Site | 2006-10 – 2009-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 30 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ticagrelor-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0209000Z0AAABAB | Ticagrelor 60mg tablets | Ticagrelor |
| 0209000Z0AAACAC | Ticagrelor 90mg orodispersible tablets sugar free | Ticagrelor |
| 0209000Z0AAAAAA | Ticagrelor 90mg tablets | Ticagrelor |
| 0209000Z0BBABAB | Brilique 60mg tablets | Ticagrelor |
| 0209000Z0BBACAC | Brilique 90mg orodispersible tablets | Ticagrelor |
| 0209000Z0BBAAAA | Brilique 90mg tablets | Ticagrelor |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current SmPC, the BNF (antiplatelet drugs, cardiovascular system chapter) and any NICE guidance for the licensed indications.

<!-- review:begin uk-lic-20261106-ticagrelor-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is listed in the compiled data, and it carries no indication text. Please check the current SmPC, the BNF (antiplatelet drugs, cardiovascular system chapter) and any NICE guidance for the licensed indications." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ticagrelor-1 -->

---

<!-- review:begin uk-lf-20261225-ticagrelor-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ticagrelor the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Ticagrelor | 3 |
| BNF product | Brilique | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ticagrelor-1 -->

## Safety Considerations

- **Contraindications recorded in the knowledge graph** (not label text): liver failure, liver disease, gallbladder disease and intracranial haemorrhage. The last is especially important for a prediction in cerebrovascular disease.
- **Drug interactions** (100 recorded; examples from the compiled list):
  - **Major:** clarithromycin.
  - **Moderate:** acetylsalicylic acid (aspirin), morphine, simvastatin, dexamethasone, budesonide, aprepitant, saxagliptin, rolapitant, miconazole and others.
  - **Minor:** naloxegol, prucalopride.

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is plausible and a large Phase 3 trial (CAPTIVA) is under way. However, no completed study has shown benefit or acceptable safety of ticagrelor in intracranial atherosclerosis, and the bleeding risk (including intracranial haemorrhage) is a real concern. Evidence strength is therefore L5 for this specific indication.

**To proceed, the following is needed:**
- CAPTIVA results, particularly the ticagrelor arm's rates of ischaemic stroke and intracerebral haemorrhage compared with clopidogrel
- Results from the genotype-guided pilot trial and larger cohort data in intracranial stenting
- Mechanism of action data and label-based warnings and contraindications to complete safety screening
- Confirmation of the licensed indications of the UK products

<!-- review:begin uk-lic-20261124c-ticagrelor-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the licensed indications on the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ticagrelor-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is listed in the compiled data, and it carries no indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Brilinta (ticagrelor) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f7b3f443-e83d-4bf2-0e96-023448fed9a8) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Acute coronary syndrome (relation recorded in the knowledge graph; no approved indication text is available in the UK licence data compiled for this report) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the licensed indications on the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

