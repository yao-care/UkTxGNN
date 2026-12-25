---
layout: default
title: Captopril
parent: Model Prediction Only (L5)
nav_order: 130
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Captopril: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertension, hypertensive disorder and diabetic nephropathy"
monitor_inn: "Captopril"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia"]
---

# Captopril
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

## Captopril: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Captopril is an ACE inhibitor originally used to treat hypertension and diabetic nephropathy.
The TxGNN model predicts it may be useful for **malignant hypertensive renal disease**, but there are **no registered clinical trials** and only **1 publication** (a diagnostic case report) bearing on this prediction, so the evidence is very limited.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension, hypertensive disorder and diabetic nephropathy (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9928 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (78 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 78 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-captopril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Hypertension, hypertensive disorder and diabetic nephropathy (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-captopril-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for captopril: "The mechanism of action of captopril tablets have not yet been fully elucidated. Its beneficial effects in hypertension and heart failure appear to result primarily from suppression of the renin-angiotensin-aldosterone system." ([DailyMed: captopril prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ccbffd30-4b21-4522-bdb8-abba8d592017), label version 2026-11-11; accessed 2026-11-19.) Based on known pharmacology, captopril inhibits angiotensin-converting enzyme (ACE), reducing angiotensin II formation and blocking the renin-angiotensin-aldosterone system (RAAS). Its efficacy in hypertension and diabetic nephropathy is established.

Malignant hypertension with renal involvement is a state in which RAAS activation can drive vascular injury, so RAAS blockade is biologically plausible. However, the only retrieved publication is a case report in which captopril renography was used as a *diagnostic* test in a patient with a renal cell carcinoma. It shows no therapeutic benefit. The high TxGNN score probably reflects the disease's closeness to existing hypertension and renal indications rather than direct evidence.

There is also a safety caveat. In malignant hypertension with bilateral renal artery stenosis, ACE inhibitors can precipitate acute kidney injury.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28902735](https://pubmed.ncbi.nlm.nih.gov/28902735/) | 2017 | Case report | Clinical Nuclear Medicine | Positive captopril renography in a patient with a large chromophobe renal cell carcinoma but intact renal arteries. Renin-dependent hypertension resolved after nephrectomy. This is a diagnostic use, not treatment evidence. |

### Related Predictions Considered

Three other predicted indications were assessed. None has enough evidence to support progression.

- **Malignant renovascular hypertension** (score 0.9928, L4): The mechanistic rationale is strong because the condition is renin-dependent. One 1984 clinical report describes captopril in stable and malignant hypertension ([PMID 6145432](https://pubmed.ncbi.nlm.nih.gov/6145432/)). The rest of the literature is mostly case reports, reviews and diagnostic papers. One case report ([PMID 6321850](https://pubmed.ncbi.nlm.nih.gov/6321850/)) described acute, reversible renal failure after captopril and enalapril in a patient with bilateral renal artery occlusion. This is the most plausible research question of the group, but study types were classified from titles only and are tentative.
- **Pulmonary hypertension owing to lung disease and/or hypoxia** (score 0.9915, L5): Only preclinical and indirect findings were retrieved, and most of the retrieved papers appear unrelated. Systemic vasodilators can also worsen ventilation-perfusion matching in hypoxic lung disease.
- **Pulmonary hypertension with unclear multifactorial mechanism** (score 0.9915, L5): No trials or literature. ACE inhibitors are not an established therapy for pulmonary arterial hypertension.

<!-- review:begin uk-lic-20261106-captopril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One marketing authorisation record is held, but it carries no dosage form, manufacturer or approved indication text." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-captopril-1 -->

<!-- review:begin uk-lt-20261225-captopril-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Captopril as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00292162](https://clinicaltrials.gov/study/NCT00292162) | Curing Atrial Fibrillation in Heart Failure | N/A | Completed | 41 | Glasgow Royal Infirmary | 2007-01 – 2009-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-captopril-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205051F0AABVBV | Captopril 1.25mg/5ml oral liquid | Captopril |
| 0205051F0AABKBK | Captopril 1.5mg capsules | Captopril |
| 0205051F0AACNCN | Captopril 1.5mg/5ml oral liquid | Captopril |
| 0205051F0AADDDD | Captopril 1.6mg/5ml oral solution | Captopril |
| 0205051F0AADGDG | Captopril 1.75mg/5ml oral solution | Captopril |
| 0205051F0AADCDC | Captopril 100mg/5ml oral solution | Captopril |
| 0205051F0AACCCC | Captopril 100micrograms/5ml oral solution | Captopril |
| 0205051F0AABRBR | Captopril 10mg/5ml oral liquid | Captopril |
| 0205051F0AADQDQ | Captopril 11.25mg/5ml oral liquid | Captopril |
| 0205051F0AAADAD | Captopril 12.5mg tablets | Captopril |
| 0205051F0AABTBT | Captopril 12.5mg/5ml oral liquid | Captopril |
| 0205051F0AADFDF | Captopril 12mg/5ml oral solution | Captopril |
| 0205051F0AACXCX | Captopril 15.625mg/5ml oral solution | Captopril |
| 0205051F0AACGCG | Captopril 15mg/5ml oral liquid | Captopril |
| 0205051F0AADJDJ | Captopril 17.5mg/5ml oral solution | Captopril |
| 0205051F0AADPDP | Captopril 17mg/5ml oral liquid | Captopril |
| 0205051F0AACZCZ | Captopril 18.5mg/5ml oral solution | Captopril |
| 0205051F0AACJCJ | Captopril 1mg/5ml oral liquid | Captopril |
| 0205051F0AABYBY | Captopril 2.5mg/5ml oral liquid | Captopril |
| 0205051F0AABPBP | Captopril 20mg/5ml oral liquid | Captopril |

Showing 20 of 78 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-captopril-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Captopril the data hold 78 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 78 |
| Single ingredient or combination | Single ingredient | 52 |
| Single ingredient or combination | Combination product | 26 |
| BNF product | Captopril | 52 |
| BNF product | Capoten | 4 |
| BNF product | Acepril | 3 |
| BNF product | Captomex | 3 |
| BNF product | Ecopace | 3 |
| BNF product | Kaplon | 3 |
| BNF product | 5 further value(s) | 10 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 78 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-captopril-1 -->

## Safety Considerations

**Contraindications and cautions from the drug–disease knowledge graph** (these are model-derived associations, not label text):
- Renal and hepatic: kidney disease, liver disease, hepatic encephalopathy and coma, pancreatitis, gallbladder disease
- Angioedema of all types, including hereditary and ACE-inhibitor-related forms
- Haematological: neutropenia, agranulocytosis
- Cardiovascular: aortic stenosis and related valve disease, hypotensive disorders
- Metabolic and endocrine: diabetes mellitus, diabetic ketoacidosis, potassium deficiency, hyperparathyroidism, hyperuricaemia
- Connective tissue disease and systemic lupus erythematosus

**Drug Interactions:** 100 interactions were found. The sample reviewed shows mainly Moderate-level interactions with:
- Corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide)
- Antidiabetic agents (metformin, alogliptin, canagliflozin, dapagliflozin, empagliflozin, ertugliflozin, exenatide, chlorpropamide, acetohexamide)
- Others: bupropion, morphine, acetylsalicylic acid, dronabinol

Minor interactions were noted with aluminium hydroxide and calcium carbonate.

Please also refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model proximity and a single diagnostic case report, with no trials and no therapeutic evidence in malignant hypertensive renal disease. A renal safety concern (acute kidney injury with bilateral renal artery stenosis) also applies.

**To proceed, the following is needed:**
- Therapeutic (not diagnostic) clinical data in malignant hypertensive renal disease, for example a systematic review of ACE inhibitor use in malignant hypertension
- Mechanism of action data and UK label information (SmPC warnings, contraindications, indication text), which are missing from the data compiled for this report
- A renal safety monitoring plan, including exclusion or careful assessment of renal artery stenosis
- If a further direction is wanted, review malignant renovascular hypertension as a research question first, using full-text assessment of the retrieved papers

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One marketing authorisation record is held, but it carries no dosage form, manufacturer or approved indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: captopril prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ccbffd30-4b21-4522-bdb8-abba8d592017) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Hypertension, hypertensive disorder and diabetic nephropathy (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 78 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

