---
layout: default
title: Sotalol
parent: Model Prediction Only (L5)
nav_order: 575
drugbank_id: DB00489
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Sotalol"
predicted_indications: ["sick sinus syndrome 2, autosomal dominant", "Wildervanck syndrome", "sarcoglycanopathy", "stroke disorder", "manic bipolar affective disorder", "macrocephaly, dysmorphic facies, and psychomotor retardation"]
description: "Sotalol: predicted new indication Sick sinus syndrome 2, autosomal dominant (evidence level L5). In the UK: 23 NHSBSA BNF presentation codes"
---

# Sotalol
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

## Sotalol: Sick sinus syndrome 2, autosomal dominant
{: .text-alpha }

## One-Sentence Summary

Sotalol is a class III antiarrhythmic with beta-blocking activity, originally used to treat atrial fibrillation.
The TxGNN model's most clinically plausible prediction is **stroke disorder** (an indirect link via atrial fibrillation rhythm control). It is supported by **1 clinical trial** and **20 publications**, none of which examines stroke as a primary endpoint.

*Note: The highest-scoring prediction by TxGNN score is sick sinus syndrome 2 (autosomal dominant), at 0.9976. It has no supporting trials or literature, and sotalol's pharmacology raises a safety concern in that condition. This report therefore focuses on stroke disorder, the prediction with the most evidence.*

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Sick sinus syndrome 2, autosomal dominant |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold (research question only) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for sotalol: "Sotalol has both beta-adrenoreceptor blocking (Vaughan Williams Class II) and cardiac action potential duration prolongation (Vaughan Williams Class III) antiarrhythmic properties. The two isomers of sotalol have similar Class III antiarrhythmic effects, while the l-isomer is responsible for virtually all of the beta-blocking activity." ([DailyMed: Betapace (sotalol hydrochloride) prescribing information, Legacy Pharma USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6a7702f-36c9-45db-b640-453dc324baee), label version 2024-12-16; accessed 2026-11-19.) Based on known pharmacology, sotalol is a class III antiarrhythmic with beta-blocking activity. It prolongs cardiac repolarisation and slows sinus rate and atrioventricular conduction. Its efficacy in maintaining sinus rhythm in atrial fibrillation is established.

Sotalol does not treat stroke directly. The link is indirect: atrial fibrillation increases the risk of thromboembolic stroke, so maintaining sinus rhythm could in principle reduce that risk. However, the retrieved literature concerns AF management and its complications rather than stroke outcomes. Anticoagulation remains the main stroke-prevention strategy in AF.

The other predictions are weaker. Sick sinus syndrome 2 involves sinus node dysfunction and bradycardia, so further slowing of the sinus node is a safety concern rather than a rationale. Wildervanck syndrome, sarcoglycanopathy and macrocephaly with dysmorphic facies and psychomotor retardation have no plausible mechanistic link and no supporting studies. For manic bipolar affective disorder, the retrieved papers describe an interaction risk (additive QT prolongation with antipsychotics), not a therapeutic benefit.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00007605](https://clinicaltrials.gov/study/NCT00007605) | Phase 3 | Completed | 706 | CSP #399: amiodarone and sotalol compared for maintaining sinus rhythm in atrial fibrillation. Stroke was not the stated primary endpoint, so the trial supports the AF rhythm-control context rather than stroke prevention directly. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37485722](https://pubmed.ncbi.nlm.nih.gov/37485722/) | 2023 | Cohort | Circ Arrhythm Electrophysiol | Retrospective comparison of dronedarone and sotalol in antiarrhythmic drug-naive veterans with AF; sotalol requires initial QT and proarrhythmia monitoring. |
| [1281807](https://pubmed.ncbi.nlm.nih.gov/1281807/) | 1992 | Clinical study | Int J Cardiol | Sotalol suppressed complex ventricular arrhythmias in about 50-60% of treatment attempts. |
| [38011245](https://pubmed.ncbi.nlm.nih.gov/38011245/) | 2023 | Review | Circulation | Contemporary AF management in hypertrophic cardiomyopathy, including thromboembolic stroke risk. |
| [25430048](https://pubmed.ncbi.nlm.nih.gov/25430048/) | 2014 | Review | BMJ Clin Evid | Acute-onset AF increases stroke and heart failure risk; many patients need rate or rhythm control. |
| [21718559](https://pubmed.ncbi.nlm.nih.gov/21718559/) | 2011 | Review | BMJ Clin Evid | Acute AF resolves spontaneously within 24-48 hours in over 50% of people. |
| [39077579](https://pubmed.ncbi.nlm.nih.gov/39077579/) | 2023 | Review | Rev Cardiovasc Med | Managing AF in pregnancy, weighing maternal and fetal risks of antiarrhythmic and anticoagulant drugs. |
| [9358515](https://pubmed.ncbi.nlm.nih.gov/9358515/) | 1997 | Review | Pacing Clin Electrophysiol | AF complications: warfarin reduces embolism and stroke risk, and is generally more effective than aspirin. |
| [37676022](https://pubmed.ncbi.nlm.nih.gov/37676022/) | 2024 | Review | J Cardiovasc Electrophysiol | Role of antiarrhythmic drugs in PVC-induced cardiomyopathy. |
| [29954667](https://pubmed.ncbi.nlm.nih.gov/29954667/) | 2019 | Observational | Int J Cardiol | Efficacy and adverse effects of sotalol in adults with congenital heart disease, including proarrhythmic risk. |
| [28496906](https://pubmed.ncbi.nlm.nih.gov/28496906/) | 2013 | Cohort | J Atr Fibrillation | Real-world risk of cardiovascular events, including stroke, with dronedarone versus amiodarone and other antiarrhythmics. |

For manic bipolar affective disorder, two papers address drug interactions rather than benefit: [39179332](https://pubmed.ncbi.nlm.nih.gov/39179332/) (preclinical; beta-blockade augmented the torsadogenic action of risperidone) and [32124390](https://pubmed.ncbi.nlm.nih.gov/32124390/) (review of adverse interactions between antipsychotics and cardiovascular drugs).

---

<!-- review:begin uk-lt-20261225-sotalol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sotalol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT05939076](https://clinicaltrials.gov/study/NCT05939076) | First-line Cryoablation for Early Treatment of Persistent Atrial Fibrillation | Phase 3 | Not Yet Recruiting | 220 | Department of Cardiac Electrophysiology, Liverpool Centre for Cardiovascular Science, University of Liverpool and Liverpool Heart & Chest Hospital | 2023-08-21 – 2028-12 |
| [NCT02624765](https://clinicaltrials.gov/study/NCT02624765) | Prospective Randomized Clinical Trial of Fetal Atrial Flutter & Supraventricular Tachycardia Therapy (FAST RCT) | Phase 3 | Completed | 105 | St George's University Hospital Foundation Trust | 2016-02 – 2024-03-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-sotalol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0204000T0AAASAS | Sotalol 10mg/5ml oral liquid | Sotalol hydrochloride |
| 0204000T0AAAEAE | Sotalol 160mg tablets | Sotalol hydrochloride |
| 0204000T0AAAFAF | Sotalol 200mg tablets | Sotalol hydrochloride |
| 0204000T0AAANAN | Sotalol 20mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAATAT | Sotalol 25mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AABCBC | Sotalol 25mg/5ml oral suspension | Sotalol hydrochloride |
| 0204000T0AAARAR | Sotalol 30mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAAVAV | Sotalol 35mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAABAB | Sotalol 40mg tablets | Sotalol hydrochloride |
| 0204000T0AAAHAH | Sotalol 40mg/4ml solution for injection ampoules | Sotalol hydrochloride |
| 0204000T0AAAMAM | Sotalol 40mg/5ml oral liquid | Sotalol hydrochloride |
| 0204000T0AAAPAP | Sotalol 50mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AABDBD | Sotalol 50mg/5ml oral suspension | Sotalol hydrochloride |
| 0204000T0AAAWAW | Sotalol 5mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAACAC | Sotalol 80mg tablets | Sotalol hydrochloride |
| 0204000T0AAAUAU | Sotalol 80mg/5ml oral liquid | Sotalol hydrochloride |
| 0204000T0AABABA | Sotalol 8mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0BBACAF | Beta-Cardone 200mg tablets | Sotalol hydrochloride |
| 0204000T0BBAAAB | Beta-Cardone 40mg tablets | Sotalol hydrochloride |
| 0204000T0BBABAC | Beta-Cardone 80mg tablets | Sotalol hydrochloride |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The authorisation number appears in a non-standard format, and the dosage form, manufacturer and approved indication were not recorded. Please verify against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-sotalol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The compiled data lists one valid single-ingredient authorisation. The authorisation number appears in a non-standard format, and the dosage form, manufacturer and approved indication were not recorded." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sotalol-1 -->

---

<!-- review:begin uk-lf-20261225-sotalol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sotalol the data hold 23 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 23 |
| Single ingredient or combination | Single ingredient | 17 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Sotalol hydrochloride | 17 |
| BNF product | Beta-Cardone | 3 |
| BNF product | Sotacor | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 23 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sotalol-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (not label text; verify against the SmPC): long QT syndrome (including familial), torsades de pointes, asthma and other bronchial disease, potassium deficiency, diabetes mellitus and diabetic ketoacidosis, hypotension, impaired renal function, atrioventricular block, sick sinus syndrome (including familial), and anaphylaxis.
- **Drug interactions:** 100 interactions were identified. Those classed as **Major** include epinephrine, clarithromycin, picosulfuric acid and polyethylene glycol 3350 with electrolytes. Many others are Moderate, for example famotidine, loperamide, bupropion, morphine, atropine, cimetidine, canagliflozin, dapagliflozin and chlorpropamide.
- **Proarrhythmic risk:** the retrieved literature highlights torsades de pointes risk, the need for QT monitoring and renal dose adjustment, and additive QT prolongation when co-prescribed with antipsychotics.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
The stroke prediction rests on an indirect link through AF rhythm control, and no study examines stroke as an endpoint. Anticoagulation remains the standard stroke-prevention approach. The highest-scoring prediction, sick sinus syndrome 2, has no evidence and raises a safety concern. The remaining predictions have no mechanistic or clinical support. Sotalol also carries substantial proarrhythmic and interaction risks.

**To proceed, the following is needed:**
- Mechanism of action data
- Label-based warnings and contraindications from the SmPC and BNF (currently unavailable, which blocks safety screening)
- Complete licence details (dosage form, approved indication, authorisation number verification)
- Evidence from trials or cohort studies with stroke or thromboembolism as a defined endpoint, compared against anticoagulation-based strategies
- A safety plan covering QT monitoring, renal dosing and co-medication review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The compiled data lists one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Betapace (sotalol hydrochloride) prescribing information, Legacy Pharma USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6a7702f-36c9-45db-b640-453dc324baee) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 23 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

