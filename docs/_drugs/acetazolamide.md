---
layout: default
title: Acetazolamide
parent: Model Prediction Only (L5)
nav_order: 17
evidence_level: L5
indication_count: 10
monitor_inn: "Acetazolamide"
predicted_indications: ["exercise-induced malignant hyperthermia", "hypertrophic cardiomyopathy", "congenital myopathy with excess of thin filaments", "hypertrophic cardiomyopathy due to intensive athletic training", "distal myopathy, Tateyama type", "cirrhotic cardiomyopathy", "cardiomyopathy", "intestinal obstruction", "glycogen storage disease due to acid maltase deficiency, late-onset", "unclassified intestinal pseudoobstruction"]
last_modified_at: 2026-11-24
description: "Acetazolamide: predicted new indication Exercise-induced malignant hyperthermia (evidence level L5). Approved use: Relations recorded in the knowledge graph: absence epilepsy…"
---

# Acetazolamide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Acetazolamide: From Glaucoma and Altitude Sickness to Exercise-Induced Malignant Hyperthermia
{: .text-alpha }

## One-Sentence Summary

Acetazolamide is a carbonic anhydrase inhibitor, recorded in the knowledge graph for uses such as absence epilepsy, congestive heart failure, open-angle and angle-closure glaucoma, and altitude sickness.
The TxGNN model predicts it may be effective for **exercise-induced malignant hyperthermia** (the top-ranked prediction), but there are **no clinical trials** and **no publications** supporting this direction, so it is a model prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Relations recorded in the knowledge graph: absence epilepsy, congestive heart failure, open-angle glaucoma, angle-closure glaucoma, altitude sickness (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Exercise-induced malignant hyperthermia |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (35 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 35 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-acetazolamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Relations recorded in the knowledge graph: absence epilepsy, congestive heart failure, open-angle glaucoma, angle-closure glaucoma, altitude sickness (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-acetazolamide-1 -->

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for acetazolamide: "Acetazolamide is a potent carbonic anhydrase inhibitor, effective in the control of fluid secretion (e.g., some types of glaucoma), in the treatment of certain convulsive disorders (e.g., epilepsy), and in the promotion of diuresis in instances of abnormal fluid retention (e.g., cardiac edema). Acetazolamide is not a mercurial diuretic." ([DailyMed: acetazolamide prescribing information, Chartwell RX, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e8e48a25-5f6c-4b5a-a5f2-ee87aabea33b), label version 2026-11-10; accessed 2026-11-19.) Based on known information, acetazolamide is a carbonic anhydrase inhibitor, a class that alters acid-base balance and fluid handling. It has long been used in conditions such as glaucoma and altitude sickness.

A speculative link to exercise-induced malignant hyperthermia would involve changes in acid-base balance affecting muscle excitation-contraction coupling. This is not supported by any study compiled for this report. The very high TxGNN score reflects a model prediction, not clinical evidence.

Other top-ranked predictions are also unsupported. For hypertrophic cardiomyopathy and cardiomyopathy, the only literature concerns heart failure in general. For intestinal obstruction and intestinal pseudo-obstruction, the literature points to a possible harm signal (acetazolamide-induced adynamic ileus).

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for exercise-induced malignant hyperthermia.

---

<!-- review:begin uk-lt-20261225-acetazolamide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Acetazolamide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01889498](https://clinicaltrials.gov/study/NCT01889498) | Effectiveness of Acetazolamide in Reducing Paralysis of the Leg in Patients Undergoing Aortic Aneurysm Surgery Surgery | Phase 4 | Unknown | 100 | Liverpool heart & chest hospital | 2014-07 – 2016-06 |
| [NCT01288781](https://clinicaltrials.gov/study/NCT01288781) | Intracranial Pressure in Experimental Models of Headache | N/A | Completed | 23 | School of Sport, Health and Exercise Sciences, Bangor University | 2011-07 – 2011-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-acetazolamide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1106000B0AAA2A2 | Acetazolamide 100mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABDBD | Acetazolamide 10mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAA6A6 | Acetazolamide 110mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAA5A5 | Acetazolamide 120mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAASAS | Acetazolamide 125mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABFBF | Acetazolamide 145mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAA7A7 | Acetazolamide 150mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABJBJ | Acetazolamide 160mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABMBM | Acetazolamide 175mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABCBC | Acetazolamide 18mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAAYAY | Acetazolamide 200mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABLBL | Acetazolamide 20mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABBBB | Acetazolamide 220mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAALAL | Acetazolamide 250mg modified-release capsules | Acetazolamide |
| 1106000B0AAACAC | Acetazolamide 250mg tablets | Acetazolamide |
| 1106000B0AAATAT | Acetazolamide 250mg/5ml oral solution | Acetazolamide |
| 1106000B0AABQBQ | Acetazolamide 250mg/5ml oral suspension | Acetazolamide |
| 1106000B0AABEBE | Acetazolamide 25mg/5ml oral liquid | Acetazolamide |
| 1106000B0AAA1A1 | Acetazolamide 275mg/5ml oral liquid | Acetazolamide |
| 1106000B0AABNBN | Acetazolamide 300mg/5ml oral liquid | Acetazolamide |

Showing 20 of 35 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No indication text or dosage form is recorded, so the licensed indications should be checked against the current SmPC and BNF.

<!-- review:begin uk-lic-20261106-acetazolamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The compiled data list one single-ingredient authorisation, which is currently valid. No indication text or dosage form is recorded, so the licensed indications should be checked against the current SmPC and BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-acetazolamide-1 -->

---

<!-- review:begin uk-lf-20261225-acetazolamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Acetazolamide the data hold 35 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Eye | 35 |
| Single ingredient or combination | Single ingredient | 31 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Acetazolamide | 30 |
| BNF product | Diamox (Systemic) | 2 |
| BNF product | Acetazolamide sodium | 1 |
| BNF product | Diamox (Parenteral) | 1 |
| BNF product | Eytazox | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 35 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-acetazolamide-1 -->

## Safety Considerations

- **Contraindications (relations recorded in the knowledge graph, not label text):** liver failure, liver disease, kidney disease, renal tubular acidosis, adrenal insufficiency (including Addison disease and congenital adrenal hyperplasia), diabetes mellitus (type 1 and type 2), diabetic ketoacidosis, gout, gallbladder disease, haematological disease, respiratory failure, and pyoureter.
- **Drug Interactions:** 100 interactions were identified. Those listed include:
  - **Major:** acetylsalicylic acid (aspirin) and cisapride.
  - **Moderate:** antidiabetic agents (acarbose, acetohexamide, chlorpropamide, alogliptin, canagliflozin, dapagliflozin, albiglutide, dulaglutide), corticosteroids (dexamethasone, betamethasone, beclomethasone), amphotericin B formulations, and laxatives (bisacodyl, castor oil).
  - **Minor:** doxycycline.
- **Case-report signals from the literature:** acetazolamide-induced adynamic ileus (PMID 19653068) and non-cardiogenic pulmonary edema after intravenous use (PMID 29123889).

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the TxGNN score alone. No clinical trials or publications address exercise-induced malignant hyperthermia, so the evidence level is L5. Several knowledge-graph contraindications and case-report safety signals also call for caution.

**To proceed, the following is needed:**
- Mechanism of action data, and a plausible pharmacological link to malignant hyperthermia
- Preclinical or clinical studies that directly address the predicted disease
- Licence indication text and dosage form for the UK products, plus SmPC warnings and contraindications
- A safety assessment against the recorded contraindications and interactions

<!-- review:begin uk-lic-20261124c-acetazolamide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and dosage form for the UK authorisation, plus SmPC warnings and contraindications" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-acetazolamide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The compiled data list one single-ingredient authorisation, which is currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: acetazolamide prescribing information, Chartwell RX, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e8e48a25-5f6c-4b5a-a5f2-ee87aabea33b) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Relations recorded in the knowledge graph: absence epilepsy, congestive heart failure, open-angle glaucoma, angle-closure glaucoma, altitude sickness (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licence indication text and dosage form for the UK authorisation, plus SmPC warnings and contraindications" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 35 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

