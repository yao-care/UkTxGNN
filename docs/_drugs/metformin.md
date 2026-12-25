---
layout: default
title: Metformin
parent: Model Prediction Only (L5)
nav_order: 397
drugbank_id: DB00331
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Metformin"
predicted_indications: ["classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy"]
description: "Metformin: predicted new indication Classic stiff person syndrome (evidence level L5). In the UK: 101 NHSBSA BNF presentation codes"
---

# Metformin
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

## Metformin: Classic stiff person syndrome
{: .text-alpha }

## One-Sentence Summary

Metformin is an established oral glucose-lowering medicine, originally used to treat type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **classic stiff person syndrome**,
but there are currently **no registered clinical trials** and **no publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Classic stiff person syndrome |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (101 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 101 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metformin: "Metformin is an antihyperglycemic agent which improves glucose tolerance in patients with type 2 diabetes mellitus, lowering both basal and postprandial plasma glucose. Metformin decreases hepatic glucose production, decreases intestinal absorption of glucose, and improves insulin sensitivity by increasing peripheral glucose uptake and utilization." ([DailyMed: Metformin Hydrochloride Er (metformin hydrochloride) prescribing information, Leading Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3dca884d-ec44-496f-9eeb-31fd8fa3f574), label version 2026-09-21; accessed 2026-11-19.) Based on known information, metformin is a biguanide whose efficacy in type 2 diabetes is well established, and the mechanistic link to stiff person syndrome cannot be verified from the data compiled for this report.

A speculative link is that metformin activates AMPK and has immunomodulatory effects, which might bear on an autoimmune, anti-GAD-associated disorder such as stiff person syndrome. A more likely explanation for the high score is shared autoimmunity: type 2 diabetes and related diabetes types frequently co-occur with stiff person syndrome through anti-GAD65 antibodies. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, rather than any therapeutic effect.

The second-ranked prediction, focal stiff limb syndrome, has an identical score (0.9945). This suggests it is inherited from the closely related disease node rather than from independent evidence.

**Other predicted indications (all L5, Hold, no trials or literature):**

| Rank | Predicted Indication | TxGNN Score | Comment |
|------|------|------|------|
| 2 | Focal stiff limb syndrome | 0.9945 | Score identical to rank 1; likely inherited from a related disease. No plausible direct mechanism. |
| 3 | Opsismodysplasia | 0.9940 | Caused by INPPL1 (SHIP2) loss of function, affecting PI3K/AKT signalling. Only a loose pathway-level link to metformin's AMPK/mTOR effects. |
| 4 | Thiamine-responsive dysfunction syndrome | 0.9940 | Diabetes is a feature of the condition, which probably explains the association. Metformin would treat glycaemia at most; treatment is thiamine supplementation. |
| 5 | Drug-induced localised lipodystrophy | 0.9906 | Metformin improves insulin sensitivity in systemic lipodystrophy, but this localised form is mainly a cosmetic or injection-site issue. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-metformin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Metformin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01864174](https://clinicaltrials.gov/study/NCT01864174) | Phase 4: Investigational Study to Evaluate Metformin XR Monotherapy Versus Metformin IR Monotherapy in Subjects With Type 2 Diabetes | Phase 4 | Completed | 1736 | Local Institution | 2013-06-20 – 2016-06-01 |
| [NCT01758380](https://clinicaltrials.gov/study/NCT01758380) | Vildagliptin Compared to Gliclazide as Dual Therapy With Metformin in Muslim Patients With Type 2 Diabetes Fasting During Ramadan | Phase 4 | Completed | 557 | Novartis Investigative Site | 2013-01 – 2013-09 |
| [NCT00751114](https://clinicaltrials.gov/study/NCT00751114) | Evaluation of Insulin Glargine Versus Sitagliptin in Insulin-naive Patients | Phase 4 | Completed | 515 | Sanofi-Aventis Administrative Office | 2008-11 – 2011-07 |
| [NCT01006590](https://clinicaltrials.gov/study/NCT01006590) | Efficacy and Tolerability of Saxagliptin add-on Compared to Uptitration of Metformin in Patients With Type 2 Diabetes | Phase 4 | Completed | 286 | Research Site | 2009-10 – 2010-12 |
| [NCT02072096](https://clinicaltrials.gov/study/NCT02072096) | A Comparison of Two Treatment Strategies in Older Participants With Type 2 Diabetes Mellitus (T2DM) | Phase 4 | Terminated | 192 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2014-02 – 2015-10 |
| [NCT02511665](https://clinicaltrials.gov/study/NCT02511665) | Metformin And Longevity | Phase 4 | Unknown | 185 | Guy's Hospital | 2015-07 – 2017-07 |
| [NCT00723307](https://clinicaltrials.gov/study/NCT00723307) | Carotid Atherosclerosis: MEtformin for Insulin ResistAnce Study | Phase 4 | Completed | 173 | Glasgow Clinical Research Facility, NHS Greater Glasgow and Clyde | 2009-02 – 2012-12 |
| [NCT02394158](https://clinicaltrials.gov/study/NCT02394158) | Preventing Recurrent Gestational Diabetes With Metformin | Phase 4 | Unknown | 112 | Imperial College NHS Trust · London North West Healthcare Trust | 2015-01-27 – 2019-09-30 |
| [NCT00360698](https://clinicaltrials.gov/study/NCT00360698) | Insulin Glulisine in Type 2 Diabetic Patients | Phase 4 | Completed | 106 | Sanofi-aventis | 2006-07 – 2008-08 |
| [NCT02226510](https://clinicaltrials.gov/study/NCT02226510) | MetfoRmin and Its Effects on Left Ventricular Hypertrophy in Normotensive Patients With Coronary Artery Disease | Phase 4 | Completed | 68 | Ninewells Hospital & Medical School | 2015-03 – 2017-12 |
| [NCT00473876](https://clinicaltrials.gov/study/NCT00473876) | Metformin in Insulin Resistant Left Ventricular (LV) Dysfunction (TAYSIDE Trial) | Phase 4 | Completed | 62 | Medicine and Therapeutics, Ninewells Hospital | 2007-08 – 2009-04 |
| [NCT02586636](https://clinicaltrials.gov/study/NCT02586636) | Impact of OCT1 on Metformin Tolerance | Phase 4 | Completed | 61 | Ninewells Hospital | 2016-03 – 2018-04-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 93 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-metformin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0601022B0AAAVAV | Metformin 1g modified-release tablets | Metformin hydrochloride |
| 0601022B0AAAXAX | Metformin 1g oral powder sachets sugar free | Metformin hydrochloride |
| 0601022B0AABABA | Metformin 1g tablets | Metformin hydrochloride |
| 0601022B0AAAMAM | Metformin 1g/5ml oral solution | Metformin hydrochloride |
| 0601022B0AAAYAY | Metformin 1g/5ml oral solution sugar free | Metformin hydrochloride |
| 0601022B0AAAKAK | Metformin 250mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAALAL | Metformin 425mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAASAS | Metformin 500mg modified-release tablets | Metformin hydrochloride |
| 0601022B0AAAWAW | Metformin 500mg oral powder sachets sugar free | Metformin hydrochloride |
| 0601022B0AAABAB | Metformin 500mg tablets | Metformin hydrochloride |
| 0601022B0AAAIAI | Metformin 500mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAARAR | Metformin 500mg/5ml oral solution sugar free | Metformin hydrochloride |
| 0601022B0AAANAN | Metformin 5mg/5ml oral solution | Metformin hydrochloride |
| 0601022B0AAATAT | Metformin 750mg modified-release tablets | Metformin hydrochloride |
| 0601022B0AAAQAQ | Metformin 850mg capsules | Metformin hydrochloride |
| 0601022B0AABBBB | Metformin 850mg modified-release tablets | Metformin hydrochloride |
| 0601022B0AAADAD | Metformin 850mg tablets | Metformin hydrochloride |
| 0601022B0AAAJAJ | Metformin 850mg/5ml oral liquid | Metformin hydrochloride |
| 0601022B0AAAZAZ | Metformin 850mg/5ml oral solution sugar free | Metformin hydrochloride |
| 0601023AJAAAAAA | Alogliptin 12.5mg / Metformin 1g tablets | Alogliptin/metformin |

Showing 20 of 101 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier is not in the standard MHRA "PL" format and may be a BNF-style product code, so it should be checked against the MHRA register. NICE-appraised indications could not be cross-referenced from the data compiled for this report.

<!-- review:begin uk-lic-20261106-metformin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The record is a single valid, single-ingredient product. The identifier is not in the standard MHRA "PL" format and may be a BNF-style product code, so it should be checked against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-metformin-1 -->

<!-- review:begin uk-lf-20261225-metformin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Metformin the data hold 101 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 101 |
| Single ingredient or combination | Combination product | 82 |
| Single ingredient or combination | Single ingredient | 19 |
| BNF product | Metformin hydrochloride | 19 |
| BNF product | Glucophage | 8 |
| BNF product | Avandamet | 4 |
| BNF product | Empagliflozin/metformin | 4 |
| BNF product | Metabet | 4 |
| BNF product | Metformin hydrochloride/rosiglitazone | 4 |
| BNF product | 30 further value(s) | 58 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 101 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-metformin-1 -->

## Safety Considerations

**Contraindications (from knowledge graph drug-disease edges, not label text):**
The knowledge graph links metformin to the following conditions as contraindications. The list below is grouped and summarised.
- **Hepatic and renal:** liver failure, liver disease, kidney disease
- **Cardiac:** congestive heart failure
- **Pancreatic, biliary and urinary:** pancreatitis, gallbladder disease, pyoureter
- **Endocrine:** adrenocortical insufficiency, thymus gland disease, and a large group of pituitary-related conditions (hypopituitarism, pituitary deficiency, growth hormone deficiency, hypogonadotropic hypogonadism, Kallmann syndrome, Sheehan syndrome)

These come from a model knowledge graph rather than product labelling and must be verified against the SmPC.

**Drug Interactions:**
The interaction query returned 100 records; 20 are available for this report, of which two are rated Major:
- **Major:** acetazolamide, ethanol
- **Moderate (examples):** dolutegravir, abemaciclib, phenylephrine, ranitidine, formoterol, pseudoephedrine, ketorolac, nifedipine, epinephrine, ibuprofen, ethinylestradiol, hydrocortisone, salbutamol, hydrochlorothiazide, acetohexamide
- **Minor (examples):** acarbose, topical hydrocortisone, topical alclometasone

Label-based warnings and contraindications were not available, so please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or publications for any of the five predicted indications, and the apparent link to stiff person syndrome is most plausibly explained by co-occurring autoimmune diabetes rather than a therapeutic effect.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to allow a mechanistic assessment
- Label-based warnings and contraindications from the SmPC and BNF, as the safety screen cannot proceed without them
- A systematic literature and trial search for metformin in stiff person syndrome and related stiff-limb disorders
- Preclinical or mechanistic evidence for an effect on anti-GAD-mediated autoimmunity
- Approved indication text and dosage form for the UK products, plus confirmation of the MHRA licence number
- Route-of-administration compatibility and similarity-to-original-indication assessments, which are still pending

<!-- review:begin uk-lic-20261124c-metformin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage form for the UK licence, plus confirmation of the MHRA licence number" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-metformin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record is a single valid, single-ingredient product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Metformin Hydrochloride Er (metformin hydrochloride) prescribing information, Leading Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3dca884d-ec44-496f-9eeb-31fd8fa3f574) |
| 2026-11-24 | Corrected: "Approved indication text and dosage form for the UK licence, plus confirmation of the MHRA licence number" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 101 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

