---
layout: default
title: Prasugrel
parent: Model Prediction Only (L5)
nav_order: 512
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Prasugrel: predicted new indication Migraine disorder (evidence level L5). Approved use: Acute coronary syndrome"
monitor_inn: "Prasugrel"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "migraine with brainstem aura", "kyphoscoliotic heart disease", "rheumatoid arthritis", "homozygous familial hypercholesterolemia", "hypoalphalipoproteinemia", "brachydactyly-syndactyly syndrome", "leprosy"]
---

# Prasugrel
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

## Prasugrel: From Acute Coronary Syndrome to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Prasugrel is a P2Y12 platelet inhibitor, originally used for acute coronary syndrome.
The TxGNN model predicts it may be effective for **migraine disorder** (the highest-ranked indication with any supporting evidence), with **2 clinical trials** (neither testing prasugrel directly) and **2 relevant publications** currently supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acute coronary syndrome |
| Predicted New Indication | Migraine disorder (the top-ranked prediction, pulmonary hypertension, has no direct supporting evidence, so migraine is evaluated here) |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold (research question only) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for prasugrel: "Prasugrel is an inhibitor of platelet activation and aggregation through the irreversible binding of its active metabolite to the P2Y 12 class of ADP receptors on platelets." ([DailyMed: Effient (prasugrel hydrochloride) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69ea2d58-5353-4222-b61f-cab976fa7e5e), label version 2022-09-07; accessed 2026-11-19.) Based on known information, prasugrel is a thienopyridine antiplatelet drug that acts by P2Y12 receptor antagonism. Its efficacy in acute coronary syndrome is established, and mechanistically it may be applicable to migraine in a specific subgroup.

Some people with migraine have a patent foramen ovale (PFO), a small opening in the heart wall. One proposed explanation is that small paradoxical emboli, or platelet-derived vasoactive substances such as serotonin, may trigger aura or headache. Blocking platelet activation with a P2Y12 inhibitor could therefore reduce migraine in these patients.

The supporting data are indirect. They consist of a retrospective review of thienopyridine therapy (clopidogrel and prasugrel) in migraineurs with PFO, and an open-label pilot study of ticagrelor, a related but different P2Y12 inhibitor. The high TxGNN score is a model prediction and does not by itself demonstrate efficacy.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT07629635](https://clinicaltrials.gov/study/NCT07629635) | Phase 3 | Recruiting | 32 | PFO-directed therapy for migraine cessation. The summary mentions prasugrel as a platelet-inhibiting option, but it is unclear whether prasugrel is the tested agent. Indirect support only. |
| [NCT04100135](https://clinicaltrials.gov/study/NCT04100135) | N/A (device) | Terminated | 7 | GORE CARDIOFORM septal occluder versus sham for migraine relief. Terminated early with 7 participants. Does not evaluate prasugrel. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30478066](https://pubmed.ncbi.nlm.nih.gov/30478066/) | 2018 | Retrospective review | Neurology | Off-label thienopyridine use (including prasugrel) in migraineurs with PFO; clinical experience suggested symptom reduction in some patients. |
| [30478067](https://pubmed.ncbi.nlm.nih.gov/30478067/) | 2018 | Open-label pilot | Neurology | Ticagrelor (a non-thienopyridine P2Y12 inhibitor) for refractory migraine with PFO. Conducted after thienopyridines were observed to reduce migraine in some PFO patients. |
| [42722054](https://pubmed.ncbi.nlm.nih.gov/42722054/) | 2026 | Preclinical | European Journal of Pharmacology | Prasugrel showed neuroprotective, anti-seizure effects in a mouse kindling model. Only indirectly relevant to migraine. |

---

<!-- review:begin uk-lt-20261225-prasugrel-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Prasugrel as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00977938](https://clinicaltrials.gov/study/NCT00977938) | The Dual Antiplatelet Therapy Study (DAPT Study) | Phase 4 | Completed | 25682 | Wycombe General Hospital · Papworth Hospital · Torbay hospital and 14 more site(s) | 2009-10 – 2014-06 |
| [NCT01587651](https://clinicaltrials.gov/study/NCT01587651) | Pharmacodynamic Evaluation of Switching From Ticagrelor to Prasugrel in Subjects With Stable Coronary Artery Disease | Phase 4 | Completed | 110 | University Hospital of Wales · Bristol Heart Institute · University Hospital Leicester and 2 more site(s) | 2012-03 – 2013-02 |
| [NCT02376283](https://clinicaltrials.gov/study/NCT02376283) | P3AMI Antiplatelet Trial | Phase 4 | Completed | 87 | The Royal Wolverhampton NHS Trust | 2015-03-09 – 2016-11 |
| [NCT00699998](https://clinicaltrials.gov/study/NCT00699998) | A Comparison of Prasugrel and Clopidogrel in Acute Coronary Syndrome Subjects | Phase 3 | Completed | 9326 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2008-06 – 2012-04 |
| [NCT01830543](https://clinicaltrials.gov/study/NCT01830543) | A Study Exploring Two Strategies of Rivaroxaban (JNJ39039039; BAY-59-7939) and One of Oral Vitamin K Antagonist in Patients With Atrial Fibrillation W… | Phase 3 | Completed | 2124 | Bath · Birmingham · Blackburn and 20 more site(s) | 2013-05-10 – 2016-07-28 |
| [NCT02866175](https://clinicaltrials.gov/study/NCT02866175) | Edoxaban Treatment Versus Vitamin K Antagonist in Patients With Atrial Fibrillation Undergoing Percutaneous Coronary Intervention | Phase 3 | Completed | 1506 | Blackpool Victoria Hospital · University Hospital of Wales · Golden Jubilee Hospital and 3 more site(s) | 2017-02-24 – 2019-06-06 |
| [NCT01794000](https://clinicaltrials.gov/study/NCT01794000) | A Study of Prasugrel in Pediatric Participants With Sickle Cell Disease (SCD) | Phase 3 | Terminated | 341 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2013-04 – 2015-12 |
| [NCT01178099](https://clinicaltrials.gov/study/NCT01178099) | An Assessment of Prasugrel on Healthy Adults and Sickle Cell Adults | Phase 1 | Completed | 26 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2010-07 – 2011-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-prasugrel-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0209000Y0AAABAB | Prasugrel 10mg tablets | Prasugrel |
| 0209000Y0AAAAAA | Prasugrel 5mg tablets | Prasugrel |
| 0209000Y0BBABAB | Efient 10mg tablets | Prasugrel |
| 0209000Y0BBAAAA | Efient 5mg tablets | Prasugrel |
| 0209000Y0BCABAB | Prafsia 10mg tablets | Prasugrel |
| 0209000Y0BCAAAA | Prafsia 5mg tablets | Prasugrel |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The dosage form, manufacturer and indication text were not available, so please check the current MHRA record, SmPC and BNF.

<!-- review:begin uk-lic-20261106-prasugrel-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report show one valid single-ingredient authorisation. The dosage form, manufacturer and indication text were not available, so please check the current MHRA record, SmPC and BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-prasugrel-1 -->

---

<!-- review:begin uk-lf-20261225-prasugrel-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Prasugrel the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 6 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Prasugrel | 2 |
| BNF product | Efient | 2 |
| BNF product | Prafsia | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-prasugrel-1 -->

## Safety Considerations

**Contraindications (from the TxGNN knowledge graph, not label text):** the graph links prasugrel with the following conditions, which should be checked against the SmPC:
- Liver failure
- Hypotensive disorder
- Blood coagulation disease
- Stroke and cerebrovascular disorders, including cerebral infarction, transient ischaemic attack and vertebrobasilar insufficiency
- Intracranial haemorrhage
- Thrombocytopenic purpura
- Injury

**Drug Interactions:** 100 interactions were recorded. Main ones:
- **Major:** deferasirox, ibritumomab tiuxetan
- **Moderate:** acetylsalicylic acid (aspirin), morphine, opium, fenfluramine, dexfenfluramine, sibutramine
- **Minor:** several proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, pantoprazole, rabeprazole, dexlansoprazole), H2 blockers (famotidine, ranitidine, cimetidine, nizatidine) and bupropion

**Bleeding risk:** In a chronic, non-life-threatening condition such as migraine, the bleeding risk of prasugrel is a significant consideration, particularly given the stroke and intracranial haemorrhage signals above.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
The evidence for migraine is limited to a small retrospective review, a pilot study of a different P2Y12 inhibitor, and trials that do not clearly test prasugrel. Prasugrel carries a notable bleeding risk, which is hard to justify in a non-life-threatening condition without stronger evidence. Other predicted indications (for example pulmonary hypertension, rheumatoid arthritis, leprosy) have only model predictions with no direct supporting evidence.

**To proceed, the following is needed:**
- Confirmation of whether prasugrel is the intervention in NCT07629635
- A randomised, controlled trial of prasugrel in migraine with PFO, with a defined bleeding-risk assessment and monitoring plan
- Mechanism of action data and full MHRA authorisation details (dosage form, indication, SmPC warnings)
- A benefit-risk comparison against established migraine treatments and alternative antiplatelets

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report show one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Effient (prasugrel hydrochloride) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69ea2d58-5353-4222-b61f-cab976fa7e5e) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

