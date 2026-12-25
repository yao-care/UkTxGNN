---
layout: default
title: Telmisartan
parent: Model Prediction Only (L5)
nav_order: 600
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Telmisartan"
predicted_indications: ["Prinzmetal angina", "brain stem infarction", "ABri amyloidosis", "cerebral artery occlusion", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "malignant hypertensive renal disease", "intracerebral hemorrhage", "Braddock syndrome"]
description: "Telmisartan: predicted new indication Prinzmetal angina (evidence level L5). In the UK: 22 NHSBSA BNF presentation codes"
---

# Telmisartan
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

## Telmisartan: Prinzmetal angina
{: .text-alpha }

## One-Sentence Summary

Telmisartan is an angiotensin II receptor blocker, originally used to treat hypertension and to reduce stroke and cerebrovascular risk.
The TxGNN model predicts it may be effective for **Prinzmetal angina** with a very high score, but **no clinical trials and no publications** currently support this specific prediction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 (model prediction only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (22 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 22 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for telmisartan: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin-converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the reninangiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation, and renal reabsorption of sodium. […] Telmisartan blocks the vasoconstrictor and aldosterone-secreting effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in many tissues, such as vascular smooth muscle and the adrenal gland." ([DailyMed: telmisartan prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56a72ddf-c2a2-45ce-91b1-1fcfbff52c10), label version 2026-11-02; accessed 2026-11-19.) Based on known information, telmisartan is an angiotensin II type 1 (AT1) receptor blocker. Its efficacy in hypertension is established, and mechanistically it may be applicable to Prinzmetal angina.

Prinzmetal (vasospastic) angina is caused by episodic coronary artery spasm. Angiotensin II-mediated vasoconstriction and endothelial dysfunction may contribute to this spasm. Telmisartan has been reported to improve endothelial function, which gives a plausible but unproven link.

The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. This should be read as a hypothesis, not as support for use.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

<!-- review:begin uk-lt-20261225-telmisartan-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Telmisartan as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00153101](https://clinicaltrials.gov/study/NCT00153101) | Effectiveness and Safety of Ramipril Alone Compared With Telmisartan Alone and in Combination With Ramipril in Patients at High Risk for Cardiovascula… | Phase 4 | Completed | 31546 | 502.373.1698 Boehringer Ingelheim Investigational Site · 502.373.1706 Boehringer Ingelheim Investigational Site · 502.373.1690 Boehringer Ingelheim Investigational Site and 18 more site(s) | 2001-11 |
| [NCT00865020](https://clinicaltrials.gov/study/NCT00865020) | Efficacy and Safety of Aliskiren 300 mg Compared to Telmisartan 80 mg After 1 Week of Treatment Withdrawal | Phase 4 | Completed | 822 | Investigative Site | 2009-03 – 2010-06 |
| [NCT00274612](https://clinicaltrials.gov/study/NCT00274612) | Prospective Randomised Investigation of the Safety and Efficacy of Micardis® vs Ramipril Using ABPM | Phase 4 | Completed | 801 | Boehringer Ingelheim Investigational Site · York District Hospital | 2002-10 – 2003-11 |
| [NCT02699645](https://clinicaltrials.gov/study/NCT02699645) | Triple Therapy Prevention of Recurrent Intracerebral Disease EveNts Trial | Phase 3 | Completed | 1671 | Royal Infirmary Edinburgh · Royal Devon & Exeter Hospital · Queen Elizabeth University Hospital and 6 more site(s) | 2017-09-28 – 2025-08-27 |
| [NCT04518293](https://clinicaltrials.gov/study/NCT04518293) | Efficacy and Safety of GMRx2 Compared to Dual Combinations for the Treatment of Hypertension | Phase 3 | Completed | 1385 | Steploe Medical Centre · Ashfields Primary Care Centre · Newquay Medical and 22 more site(s) | 2021-07-09 – 2023-09-01 |
| [NCT07207057](https://clinicaltrials.gov/study/NCT07207057) | Edmond J. Safra Accelerating Clinical Trials in Parkinson's Disease: A Multiarm Multi-stage Platform Trial | Phase 3 | Recruiting | 1200 | UCLH · Clinical Ageing Research Unit | 2025-09-12 – 2031-07-31 |
| [NCT00553267](https://clinicaltrials.gov/study/NCT00553267) | Telmisartan/Amlodipine (80/10) vs. Telmisartan/Amlodipine (40/10) vs. amlodipine10 in Resistant Hypertension | Phase 3 | Completed | 947 | 1235.6.44010 Boehringer Ingelheim Investigational Site · 1235.6.44008 Boehringer Ingelheim Investigational Site · 1235.6.44016 Boehringer Ingelheim Investigational Site and 13 more site(s) | 2007-11 |
| [NCT00624052](https://clinicaltrials.gov/study/NCT00624052) | 26-week Open Study of telmisartan40mg+amlodipine10mg or telmisartan80mg+amlodipine10 mg in Hypertension | Phase 3 | Completed | 838 | 1235.8.44010 Boehringer Ingelheim Investigational Site · 1235.8.44008 Boehringer Ingelheim Investigational Site · 1235.8.44016 Boehringer Ingelheim Investigational Site and 12 more site(s) | 2008-03 |
| [NCT04518306](https://clinicaltrials.gov/study/NCT04518306) | Efficacy and Safety of GMRx2 Compared to Placebo for the Treatment of Hypertension | Phase 3 | Completed | 755 | Steploe Medical Centre · Newquay Medical · Burbage Surgery and 7 more site(s) | 2021-06-14 – 2023-10-18 |
| [NCT00274118](https://clinicaltrials.gov/study/NCT00274118) | DETAIL Study: Diabetes Exposed to Telmisartan and Enalapril | Phase 3 | Completed | 250 | Boehringer Ingelheim Investigational Site · Dept. of Diabetes · Department of Respiratory Medicine and 6 more site(s) | 1997-07 – 2004-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-telmisartan-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205052Q0AAACAC | Telmisartan 20mg tablets | Telmisartan |
| 0205052Q0AAAAAA | Telmisartan 40mg tablets | Telmisartan |
| 0205052Q0AAADAD | Telmisartan 40mg/5ml oral suspension | Telmisartan |
| 0205052Q0AAABAB | Telmisartan 80mg tablets | Telmisartan |
| 0205052R0BCAAAA | Actelsar HCT 40mg/12.5mg tablets | Telmisartan with diuretic |
| 0205052R0BCABAB | Actelsar HCT 80mg/12.5mg tablets | Telmisartan with diuretic |
| 0205052R0BCACAC | Actelsar HCT 80mg/25mg tablets | Telmisartan with diuretic |
| 0205052Q0BBACAC | Micardis 20mg tablets | Telmisartan |
| 0205052Q0BBAAAA | Micardis 40mg tablets | Telmisartan |
| 0205052Q0BBABAB | Micardis 80mg tablets | Telmisartan |
| 0205052R0BBAAAA | MicardisPlus 40mg/12.5mg tablets | Telmisartan with diuretic |
| 0205052R0BBABAB | MicardisPlus 80mg/12.5mg tablets | Telmisartan with diuretic |
| 0205052R0BBACAC | MicardisPlus 80mg/25mg tablets | Telmisartan with diuretic |
| 0205052R0AAAAAA | Telmisartan 40mg / Hydrochlorothiazide 12.5mg tablets | Telmisartan with diuretic |
| 0205052R0AAABAB | Telmisartan 80mg / Hydrochlorothiazide 12.5mg tablets | Telmisartan with diuretic |
| 0205052R0AAACAC | Telmisartan 80mg / Hydrochlorothiazide 25mg tablets | Telmisartan with diuretic |
| 0205052R0BDAAAA | Tolucombi 40mg/12.5mg tablets | Telmisartan with diuretic |
| 0205052R0BDABAB | Tolucombi 80mg/12.5mg tablets | Telmisartan with diuretic |
| 0205052R0BDACAC | Tolucombi 80mg/25mg tablets | Telmisartan with diuretic |
| 0205052Q0BCACAC | Tolura 20mg tablets | Telmisartan |

Showing 20 of 22 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA record, the SmPC and the BNF for full licensed indications and NICE guidance.

<!-- review:begin uk-lic-20261106-telmisartan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only valid single-ingredient authorisation recorded. The record does not give the manufacturer, a PL number or indication text. Please check the current MHRA record, the SmPC and the BNF for full licensed indications and NICE guidance." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-telmisartan-1 -->

---

<!-- review:begin uk-lf-20261225-telmisartan-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Telmisartan the data hold 22 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 22 |
| Single ingredient or combination | Combination product | 18 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Telmisartan | 4 |
| BNF product | Actelsar | 3 |
| BNF product | Micardis | 3 |
| BNF product | MicardisPlus | 3 |
| BNF product | Telmisartan/hydrochlorothiazide | 3 |
| BNF product | Tolucombi | 3 |
| BNF product | 1 further value(s) | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 22 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-telmisartan-1 -->

## Safety Considerations

- **Contraindications flagged by the knowledge graph** (not taken from label text, so they must be checked against the SmPC): liver failure, liver disease, cholestasis (including benign recurrent and familial intrahepatic forms), hepatic encephalopathy and coma, kidney disease, anuria, renal artery obstruction, hypotensive disorder, diabetes mellitus, diabetic ketoacidosis, gout, hyperuricaemia, potassium deficiency, hypercalcaemia, nephrocalcinosis, hyperparathyroidism, osteitis fibrosa, phosphorus metabolism disorders, pancreatitis, gallbladder disease, pyoureter, neonatal jaundice and systemic lupus erythematosus (including paediatric).
- **Drug interactions:** 100 interactions were identified, and the first 20 returned are summarised here.
  - **Major:** potassium citrate and potassium bicarbonate. Both carry a risk of raised potassium when combined with an ARB.
  - **Moderate:** systemic corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide), SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin), insulin (human and aspart), exenatide, acetylsalicylic acid, morphine, bupropion, dronabinol and bowel-preparation products (picosulfuric acid, sodium sulfate, polyethylene glycol with electrolytes).
- **Condition-specific concern:** blood-pressure lowering could be problematic in patients with low baseline pressure or significant coronary disease. This has not been assessed for vasospastic angina.

Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score from the TxGNN model (deep learning) is very high, but it may reflect similarities the model learned between related diseases, not biological evidence, together with a plausible endothelial and vasoconstriction hypothesis. No trials or publications were found, so this is an L5 prediction.

**To proceed, the following is needed:**
- A systematic literature search for ARBs (including telmisartan) in vasospastic or coronary spasm disorders, together with preclinical or mechanistic work on coronary vasospasm.
- Detailed mechanism of action data and SmPC warnings and contraindications for the UK products.
- Confirmation of the licence details (PL number, formulation and indication text) from the MHRA record.
- A safety assessment for hypotension and for patients with coronary disease.

<!-- review:begin uk-lic-20261124c-telmisartan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Detailed mechanism of action data and SmPC warnings and contraindications for the UK product." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-telmisartan-1 -->

**Note on other predictions:** Other predictions for telmisartan in the same data are better supported. The most advanced is **intracerebral hemorrhage** (L1, with the Phase 3 TRIDENT trial of a telmisartan-containing triple low-dose pill). It is confounded by the combination design and is a close extension of the existing hypertension and stroke indications. **Cerebral artery occlusion** (L3) has mainly animal data and overlaps with the stroke indications already approved. If a more evidence-based direction is wanted, a separate evaluation of these indications is recommended.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is the only valid single-ingredient authorisation recorded. The record does not give the manufacturer, a PL number or indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: telmisartan prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56a72ddf-c2a2-45ce-91b1-1fcfbff52c10) |
| 2026-11-24 | Corrected: "Detailed mechanism of action data and SmPC warnings and contraindications for the UK product." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 22 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

