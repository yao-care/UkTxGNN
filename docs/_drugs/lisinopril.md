---
layout: default
title: Lisinopril
parent: Model Prediction Only (L5)
nav_order: 376
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Lisinopril"
predicted_indications: ["pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "malignant hypertensive renal disease", "Braddock syndrome", "chronic pulmonary heart disease", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome"]
description: "Lisinopril: predicted new indication Pulmonary hypertension with unclear multifactorial mechanism (evidence level L5). In the UK: 41 NHSBSA BNF presentation codes"
---

# Lisinopril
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

## Lisinopril: Pulmonary hypertension with unclear multifactorial mechanism
{: .text-alpha }

## One-Sentence Summary

Lisinopril is an ACE inhibitor, originally used to treat hypertension and myocardial infarction.
but **no clinical trials** and **no publications** specific to this subtype were found. This is an anatomical subtype of an already-established indication rather than a true repurposing candidate.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension with unclear multifactorial mechanism |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (41 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 41 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lisinopril: "Lisinopril inhibits angiotensin-converting enzyme (ACE) in human subjects and animals. ACE is a peptidyl dipeptidase that catalyzes the conversion of angiotensin I to the vasoconstrictor substance, angiotensin II. Angiotensin II also stimulates aldosterone secretion by the adrenal cortex." ([DailyMed: Qbrelis (lisinopril) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9f6e4e57-a489-4b36-b093-b93865d3717c), label version 2025-12-16; accessed 2026-11-19.) Based on known information, lisinopril is an angiotensin-converting enzyme (ACE) inhibitor. Its efficacy in hypertension and myocardial infarction is established, and its effects on remodelling and afterload are the accepted rationale for use after MI.

Posterolateral myocardial infarction is an anatomical subtype of myocardial infarction, which is already an approved indication. The high TxGNN score most likely reflects the ontology relationship with the parent MI term rather than a new therapeutic signal. The same mechanism would apply, but no subtype-specific evidence was provided.

**Other predictions in the list (for context):**

| Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|
| Pulmonary hypertension (unclear multifactorial mechanism) | 0.9989 | L5 | Model prediction only; ACE inhibitors are not established therapy |
| Pulmonary hypertension owing to lung disease/hypoxia | 0.9989 | L5 | Literature is mostly off-target (muscle, retina, pancreas, fish); no lisinopril clinical evidence |
| Malignant hypertensive renal disease | 0.9989 | L5 | Extension of hypertension indication; needs renal function and potassium monitoring |
| Braddock syndrome | 0.9986 | L5 | No mechanistic rationale evident |
| Chronic pulmonary heart disease | 0.9968 | L3 | Two small Russian-language clinical studies of lisinopril; the most interesting research question |
| Autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome | 0.9933 | L5 | COL4A1-related; no mechanistic link evident |

## Clinical Trial Evidence

Currently no related clinical trials registered for posterolateral myocardial infarction.

## Literature Evidence

Currently no related literature available for posterolateral myocardial infarction.

For the lower-ranked prediction **chronic pulmonary heart disease**, the following clinical publications were retrieved (design and sample size could not be verified):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17047621](https://pubmed.ncbi.nlm.nih.gov/17047621/) | 2006 | Clinical study (likely non-randomised) | Kardiologiia | Lisinopril 10 mg/day was associated with attenuated pulmonary hypertension, improved right ventricular systolic function and better diastolic filling in patients with heart failure, ischaemic heart disease and COPD |
| [14524095](https://pubmed.ncbi.nlm.nih.gov/14524095/) | 2003 | Clinical study (likely non-randomised) | Problemy tuberkuleza i boleznei legkikh | Lisinopril in chronic cor pulmonale; no abstract available |
| [26895877](https://pubmed.ncbi.nlm.nih.gov/26895877/) | 2016 | Review | Eur J Pediatr | Discusses ACE inhibitor use in paediatric chronic heart failure; indirect relevance only |

<!-- review:begin uk-lt-20261225-lisinopril-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lisinopril as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02847338](https://clinicaltrials.gov/study/NCT02847338) | Comparison of Optimal Hypertension Regimens | Phase 4 | Completed | 940 | Cambridge University Hospitals NHS Foundation Trust · Queen Elizabeth Hospital · Sandwell & West Birmingham Hospitals NHS Trust and 11 more site(s) | 2016-11 – 2023-10 |
| [NCT00292162](https://clinicaltrials.gov/study/NCT00292162) | Curing Atrial Fibrillation in Heart Failure | N/A | Completed | 41 | Glasgow Royal Infirmary | 2007-01 – 2009-07 |
| [NCT01066572](https://clinicaltrials.gov/study/NCT01066572) | Paramedic Initiated Lisinopril For Acute Stroke Treatment | Phase 1 | Completed | 14 | Wansbeck General Hospital · Royal Victoria Infirmary, Queen Victoria Road · North East Ambulance Service NHS Trust and 1 more site(s) | 2010-10 – 2011-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-lisinopril-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205051L0AAACAC | Lisinopril 10mg tablets | Lisinopril |
| 0205051L0AAAHAH | Lisinopril 10mg/5ml oral liquid | Lisinopril |
| 0205051L0AAATAT | Lisinopril 14mg/5ml oral liquid | Lisinopril |
| 0205051L0AAAKAK | Lisinopril 15mg/5ml oral liquid | Lisinopril |
| 0205051L0AAAAAA | Lisinopril 2.5mg tablets | Lisinopril |
| 0205051L0AAAIAI | Lisinopril 2.5mg/5ml oral liquid | Lisinopril |
| 0205051L0AAADAD | Lisinopril 20mg tablets | Lisinopril |
| 0205051L0AAAYAY | Lisinopril 20mg/5ml oral solution | Lisinopril |
| 0205051L0AAAZAZ | Lisinopril 20mg/5ml oral suspension | Lisinopril |
| 0205051L0AAAJAJ | Lisinopril 30mg/5ml oral liquid | Lisinopril |
| 0205051L0AAASAS | Lisinopril 37.5mg/5ml oral liquid | Lisinopril |
| 0205051L0AAARAR | Lisinopril 40mg/5ml oral suspension | Lisinopril |
| 0205051L0AAAMAM | Lisinopril 500micrograms/5ml oral liquid | Lisinopril |
| 0205051L0AAABAB | Lisinopril 5mg tablets | Lisinopril |
| 0205051L0AAAGAG | Lisinopril 5mg/5ml oral liquid | Lisinopril |
| 0205051L0AAAQAQ | Lisinopril 5mg/5ml oral solution sugar free | Lisinopril |
| 0205051L0AAANAN | Lisinopril 7.5mg/5ml oral liquid | Lisinopril |
| 0205051K0BCABAB | Carace 10 Plus tablets | Lisinopril with diuretic |
| 0205051L0BCACAC | Carace 10mg tablets | Lisinopril |
| 0205051L0BCAAAA | Carace 2.5mg tablets | Lisinopril |

Showing 20 of 41 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above appears to be a BNF-style product code rather than an MHRA PL number, and the record contains no indication or manufacturer text. Please verify against the MHRA product database and the BNF.

<!-- review:begin uk-lf-20261225-lisinopril-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Lisinopril the data hold 41 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 41 |
| Single ingredient or combination | Combination product | 24 |
| Single ingredient or combination | Single ingredient | 17 |
| BNF product | Lisinopril | 17 |
| BNF product | Carace | 4 |
| BNF product | Lisopress | 4 |
| BNF product | Zestril | 4 |
| BNF product | Carace Plus | 2 |
| BNF product | Caralpha | 2 |
| BNF product | 4 further value(s) | 8 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 41 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-lisinopril-1 -->

## Safety Considerations

- **Contraindications and disease associations flagged in the knowledge graph** (not label text, so they should be confirmed against the SmPC): angioedema (including hereditary, acquired and ACE-inhibitor-induced), kidney disease, liver disease and hepatic encephalopathy, pancreatitis, gallbladder disease, aortic stenosis and aortic valve disease, hypotension, diabetes mellitus and diabetic ketoacidosis, potassium deficiency, hyperparathyroidism, neutropenia and agranulocytosis, systemic lupus erythematosus and connective tissue disease, and bone disease.
- **Drug Interactions** (100 interactions recorded; main ones shown):
  - **Major:** potassium citrate, potassium bicarbonate (risk of hyperkalaemia)
  - **Moderate:** corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), antidiabetic agents (metformin, alogliptin, saxagliptin, canagliflozin, dapagliflozin, empagliflozin, chlorpropamide), aspirin, morphine, bupropion, dronabinol, and bowel preparations (picosulfuric acid, polyethylene glycol with electrolytes)
- **Literature safety signals:** a case report of severe bradycardia and hypotension with concomitant tizanidine and lisinopril (PMID 20852161), and a case report of lisinopril-induced small bowel angioedema (PMID 42226836).

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Posterolateral myocardial infarction is a subtype of an indication for which lisinopril is already established, so this is not a genuine repurposing opportunity. The prediction has no subtype-specific trials or literature (L4). Of the other predictions, chronic pulmonary heart disease is the only one with direct lisinopril clinical data (L3), but these are small, likely non-randomised studies.

**To proceed, the following is needed:**
- Confirmation of the UK product details (MHRA PL number, dosage forms, approved indications) from the MHRA database and SmPC
- Label-based warnings and contraindications from the SmPC and BNF to replace the knowledge-graph-derived list
- Mechanism of action data (currently unavailable)
- For chronic pulmonary heart disease: retrieval of full texts to verify design and sample size, followed by a controlled trial if the signal holds
- Review of whether MI subtype terms should be excluded from the repurposing pipeline as ontology duplicates of an approved indication

<!-- review:begin uk-lic-20261124c-lisinopril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details (MHRA PL number, dosage forms, approved indications) from the MHRA database and SmPC" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-lisinopril-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Qbrelis (lisinopril) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9f6e4e57-a489-4b36-b093-b93865d3717c) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details (MHRA PL number, dosage forms, approved indications) from the MHRA database and SmPC" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 41 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

