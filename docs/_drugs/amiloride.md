---
layout: default
title: Amiloride
parent: Model Prediction Only (L5)
nav_order: 49
drugbank_id: DB00594
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
monitor_inn: "Amiloride"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "chronic pulmonary heart disease"]
description: "Amiloride: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 48 NHSBSA BNF presentation codes"
---

# Amiloride
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Amiloride: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Amiloride is a potassium-sparing diuretic, originally used for hypertension and congestive heart failure.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**, but there are currently **no clinical trials** and **no directly relevant publications** supporting this prediction.
Of the other predicted indications reviewed, only pulmonary hypertension due to lung disease or hypoxia and chronic pulmonary heart disease have any supporting literature, and it is indirect.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (48 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 48 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for amiloride: "Amiloride HCl is a potassium-conserving (antikaliuretic) drug that possesses weak (compared with thiazide diuretics) natriuretic, diuretic, and antihypertensive activity. These effects have been partially additive to the effects of thiazide diuretics in some clinical studies." ([DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68), label version 2026-11-11; accessed 2026-11-19.) Based on known pharmacology, amiloride blocks the epithelial sodium channel (ENaC) in the distal nephron. This reduces sodium reabsorption and conserves potassium, which lowers blood pressure and fluid retention. Its efficacy in hypertension and heart failure is well established.

Hypertensive renal disease is closely related to the original indication, so a high model score is understandable. However, the prediction most likely reflects amiloride's existing use in hypertension rather than a genuinely new therapeutic signal. Malignant hypertension is a hypertensive emergency and is not managed with potassium-sparing diuretics. Hyperkalaemia risk is also a significant concern when renal function is impaired.

Other predictions were also reviewed:
- **Malignant renovascular hypertension (0.9982):** ENaC inhibition is relevant to mineralocorticoid-driven hypertension. However, the only linked paper is a general 2003 review on investigating mineralocorticoid hypertension, not a study of amiloride.
- **Pulmonary hypertension due to lung disease or hypoxia (0.9981):** Preclinical work suggests hypoxia downregulates alveolar ENaC, and ASIC1a channels (also targeted by amiloride) contribute to hypoxic pulmonary hypertension. No study shows amiloride treats this condition in patients. This is the only alternative with a research-question rationale (L4).
- **Chronic pulmonary heart disease (0.9968):** Heart failure studies exist, but they address congestive heart failure, an existing indication, not cor pulmonale specifically. Evidence is indirect (L4).
- **Pulmonary hypertension with unclear multifactorial mechanism and Braddock syndrome:** No trials, no literature, and no clear mechanistic link. The scores are likely TxGNN model (deep learning) artefacts.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No literature directly supports the lead prediction (malignant hypertensive renal disease). The most relevant publications found for related predicted indications are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2888942](https://pubmed.ncbi.nlm.nih.gov/2888942/) | 1987 | RCT (crossover) | Lancet | Captopril alone compared with furosemide plus amiloride in 14 patients with mild heart failure. Ten remained stable on captopril alone; four deteriorated, all with prior pulmonary oedema. |
| [1888694](https://pubmed.ncbi.nlm.nih.gov/1888694/) | 1991 | Clinical study (double-blind, placebo-controlled crossover) | Cardiovasc Drugs Ther | Amiloride improved haemodynamics in 11 men with chronic heart failure on digoxin and diuretics. Relevant to heart failure, not cor pulmonale. |
| [25398716](https://pubmed.ncbi.nlm.nih.gov/25398716/) | 2015 | Review | Exp Physiol | Smooth muscle ASIC1 contributes to hypoxic pulmonary hypertension, providing a preclinical rationale. |
| [9376126](https://pubmed.ncbi.nlm.nih.gov/9376126/) | 1997 | Preclinical | Am J Respir Cell Mol Biol | Hypoxia reduced amiloride-sensitive sodium channel activity in rat alveolar epithelial cells. |
| [15219007](https://pubmed.ncbi.nlm.nih.gov/15219007/) | 2004 | Cohort/physiological study | Eur Respir J | High altitude impaired nasal sodium transport in subjects prone to high-altitude pulmonary oedema (indirect human physiology). |
| [16222038](https://pubmed.ncbi.nlm.nih.gov/16222038/) | 2005 | Review | Proc Am Thorac Soc | Reviews effects of hypoxia on alveolar epithelial function. |
| [12929904](https://pubmed.ncbi.nlm.nih.gov/12929904/) | 2003 | Review | J Hypertens Suppl | General discussion of investigating mineralocorticoid hypertension; not an amiloride study. |
| [8615380](https://pubmed.ncbi.nlm.nih.gov/8615380/) | 1996 | Case report | Am J Med Sci | Severe hyperkalaemia (K⁺ 9.3 mEq/L) in a 96-year-old woman with heart failure on trimethoprim-sulfamethoxazole. Highlights a key safety concern. |

Many other retrieved papers (ovarian cancer pH, choroid plexus transport, hepatic ischaemia-reperfusion, neonatal brain injury, patch-clamp assay development) were off-topic and are not listed.

---

<!-- review:begin uk-lt-20261225-amiloride-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Amiloride as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02847338](https://clinicaltrials.gov/study/NCT02847338) | Comparison of Optimal Hypertension Regimens | Phase 4 | Completed | 940 | Cambridge University Hospitals NHS Foundation Trust · Queen Elizabeth Hospital · Sandwell & West Birmingham Hospitals NHS Trust and 11 more site(s) | 2016-11 – 2023-10 |
| [NCT02351973](https://clinicaltrials.gov/study/NCT02351973) | Comparison of Single and Combination Diuretics in Low-Renin Hypertension | Phase 4 | Unknown | 423 | Clinical Pharmacology Unit, Box 110, Level 3 ACCI, Addenbrookes Hospital | 2009-11 – 2015-08 |
| [NCT01910259](https://clinicaltrials.gov/study/NCT01910259) | MS-SMART: Multiple Sclerosis-Secondary Progressive Multi-Arm Randomisation Trial | Phase 2 | Completed | 445 | Anne Rowling Regenerative Neurology Clinic, Royal Infirmary of Edinburgh · Gartnavel Royal Hospital, 1055 Great Western Road · Brighton and Sussex University Hospitals and 10 more site(s) | 2014-12-18 – 2018-07-04 |
| [NCT01802489](https://clinicaltrials.gov/study/NCT01802489) | Amiloride Clinical Trial In Optic Neuritis | Phase 2 | Completed | 46 | John Radcliffe Hospital | 2013-02 – 2015-11 |
| [NCT00141596](https://clinicaltrials.gov/study/NCT00141596) | Extracellular Fluid in Resistant Hypertension | N/A | Terminated | 32 | Blood Pressure Unit, Dept. Cardiac & Vascular Sciences, SGUL | 2003-07 – 2006-10 |
| [NCT00429897](https://clinicaltrials.gov/study/NCT00429897) | Double Blind Crossover Comparison of Diuretics in the Young | N/A | Unknown | 30 | University of Cambridge - Addenbrookes Hospital | 2006-08 – 2007-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-amiloride-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0202030C0AAA8A8 | Amiloride 1.5mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABBBB | Amiloride 1.7mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAAZAZ | Amiloride 10mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABABA | Amiloride 12.5mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA1A1 | Amiloride 1mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABEBE | Amiloride 2.3mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA4A4 | Amiloride 2.5mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA6A6 | Amiloride 2mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA5A5 | Amiloride 300micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA2A2 | Amiloride 3mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAAYAY | Amiloride 400micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAA3A3 | Amiloride 4mg/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AABDBD | Amiloride 500micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202030C0AAACAC | Amiloride 5mg tablets | Amiloride hydrochloride |
| 0202030C0AAASAS | Amiloride 5mg/5ml oral solution sugar free | Amiloride hydrochloride |
| 0202030C0AAAXAX | Amiloride 5mg/5ml oral suspension | Amiloride hydrochloride |
| 0202030C0AABCBC | Amiloride 800micrograms/5ml oral liquid | Amiloride hydrochloride |
| 0202040C0BBAAAA | Amil-Co 5mg/50mg tablets | Co-amilozide (Amiloride hydrochloride/hydrochlorothiazide) |
| 0202030C0BFAAAS | Amilamont 5mg/5ml oral solution sugar free | Amiloride hydrochloride |
| 0202040C0BGAAAA | Amilmaxco 5mg/50mg tablets | Co-amilozide (Amiloride hydrochloride/hydrochlorothiazide) |

Showing 20 of 48 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current SmPC and BNF (potassium-sparing diuretics) for the licensed indications and dosing.

<!-- review:begin uk-lic-20261106-amiloride-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. Please check the current SmPC and BNF (potassium-sparing diuretics) for the licensed indications and dosing." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amiloride-1 -->

---

<!-- review:begin uk-lf-20261225-amiloride-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Amiloride the data hold 48 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 48 |
| Single ingredient or combination | Combination product | 31 |
| Single ingredient or combination | Single ingredient | 17 |
| BNF product | Amiloride hydrochloride | 17 |
| BNF product | Co-amilofruse | 8 |
| BNF product | Co-amilozide | 3 |
| BNF product | Frumil (Systemic) | 3 |
| BNF product | Synuretic | 2 |
| BNF product | Amil-Co | 1 |
| BNF product | 14 further value(s) | 14 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 48 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-amiloride-1 -->

## Safety Considerations

- **Hyperkalaemia:** This is the key concern. A case report describes severe hyperkalaemia in an elderly patient with heart failure given trimethoprim-sulfamethoxazole. Risk is higher in renal impairment, which is directly relevant to the predicted renal indications.
- **Conditions linked to contraindications in the knowledge graph:** These come from the TxGNN knowledge graph, not from label text, so confirm them against the SmPC.
  - Renal and urinary: kidney disease, anuria, diabetic nephropathy, pyoureter
  - Liver and biliary: liver disease, gallbladder disease, hepatic coma, hepatic encephalopathy, neonatal jaundice
  - Metabolic: diabetes mellitus, diabetic ketoacidosis, potassium deficiency disease, hyperuricaemia, gout, acidosis, acquired lactic acidosis
  - Other: pancreatitis, systemic lupus erythematosus (including paediatric), hyperparathyroidism, osteitis fibrosa
- **Drug interactions (100 recorded, mostly Moderate or Minor):**
  - Moderate: metformin, SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin), exenatide, corticosteroids (hydrocortisone, betamethasone, budesonide, dexamethasone), bupropion, dronabinol, and laxatives (bisacodyl, castor oil, glycerin, lactitol, lactulose)
  - Minor: doxycycline, amoxicillin, cimetidine

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but the evidence is model-only (L5) for the lead indication, with no trials and no relevant literature. The signal likely reflects the existing hypertension indication, and malignant hypertension is not appropriately treated with a potassium-sparing diuretic, particularly given the hyperkalaemia risk in renal impairment. Pulmonary hypertension due to lung disease or hypoxia and chronic pulmonary heart disease (both L4) may be worth exploring as research questions only.

**To proceed, the following is needed:**
- Mechanism of action data confirmed from DrugBank
- Approved indication text and dosage form from the MHRA/SmPC record, plus warnings and contraindications from the SmPC and BNF
- Clinical studies of amiloride in the predicted conditions, particularly hypoxic pulmonary hypertension and cor pulmonale
- A renal and potassium monitoring plan, with review of the knowledge-graph contraindications (kidney disease, diabetes, liver disease) against label text

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 48 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

