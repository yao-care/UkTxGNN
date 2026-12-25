---
layout: default
title: Fluticasone
parent: Model Prediction Only (L5)
nav_order: 302
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-25
description: "Fluticasone: predicted new indication Migraine disorder (evidence level L5). Approved use: Not stated in the data compiled for this report (the products are inh…"
monitor_inn: "fluticasone"
predicted_indications: ["migraine disorder", "Prinzmetal angina", "migraine with brainstem aura"]
---

# Fluticasone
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

## Fluticasone: From Respiratory Disease (Inhaled Combination Products) to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Fluticasone is an inhaled glucocorticoid, listed in the UK BNF prescribing codes in many forms, including combination inhalers with salmeterol or formoterol.
The TxGNN model predicts it may be effective for **migraine disorder**, but there are **no clinical trials** and only **1 publication** (a pharmacovigilance review of adverse events, not efficacy) in the data compiled for this report.
This prediction rests on model output alone and is not supported by direct evidence.

<!-- review:begin uk-lic-20261125-fluticasone-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Fluticasone is an inhaled glucocorticoid, available in the UK within combination inhalers with salmeterol or formoterol." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-fluticasone-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the products are inhaled fluticasone combination inhalers) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9920 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (119 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 119 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fluticasone: "Fluticasone propionate is a synthetic trifluorinated corticosteroid with anti-inflammatory activity. Fluticasone propionate has been shown in vitro to exhibit a binding affinity for the human glucocorticoid receptor that is 18 times that of dexamethasone, almost twice that of beclomethasone-17-monopropionate (BMP), the active metabolite of beclomethasone dipropionate, and over 3 times that of budesonide." ([DailyMed: Xhance (fluticasone propionate) prescribing information, Paratek Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=44fcea33-8cfa-3a5c-e063-6394a90aafb2), label version 2026-10-23; accessed 2026-11-19.) Based on known information, fluticasone is a glucocorticoid used in combination with long-acting beta-2 agonists (salmeterol, formoterol) in inhaled products. Its anti-inflammatory activity is established in airway disease, but this has not been shown to carry over to migraine.

Neuroinflammation has been proposed as a contributor to migraine, which is the only plausible conceptual link. However, inhaled fluticasone acts mainly locally and has low systemic bioavailability, so there is no established route by which it would reach a central neurological target. The very high score (0.9920) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The same applies to the other two predictions in the data: **Prinzmetal angina** (score 0.9919) and **migraine with brainstem aura** (score 0.9909). Both are L5 with no trials or publications. Prinzmetal angina is driven by coronary vasospasm, for which calcium channel blockers and nitrates are standard, and there is no recognised pathway for fluticasone. Migraine with brainstem aura is a rare subtype, and its prediction likely reflects the same signal as migraine generally.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18681087](https://pubmed.ncbi.nlm.nih.gov/18681087/) | 2008 | Review | Annals of Allergy, Asthma & Immunology | WHO pharmacovigilance review of neuropsychiatric disturbances reported with intranasal corticosteroids. It addresses adverse events, not efficacy, and if anything raises a safety signal rather than supporting therapeutic use. |

---

<!-- review:begin uk-lt-20261225-fluticasone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fluticasone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01475721](https://clinicaltrials.gov/study/NCT01475721) | SAS115359: A 6-month Study to Assess the Safety and Benefit of Inhaled Fluticasone Propionate/Salmeterol Combination Compared With Inhaled Fluticasone… | Phase 4 | Completed | 11751 | GSK Investigational Site | 2011-11-18 – 2015-06-23 |
| [NCT01462344](https://clinicaltrials.gov/study/NCT01462344) | 6-month Safety and Benefit Study of ADVAIR in Children 4-11 Years Old | Phase 4 | Completed | 6250 | GSK Investigational Site | 2011-11-17 – 2015-11-03 |
| [NCT00975195](https://clinicaltrials.gov/study/NCT00975195) | Inhaled Corticosteroid Withdrawal in Patients With Chronic Obstructive Pulmonary Disease | Phase 4 | Completed | 2488 | 352.2046.44008 Boehringer Ingelheim Investigational Site · 352.2046.44009 Boehringer Ingelheim Investigational Site · 352.2046.44018 Boehringer Ingelheim Investigational Site and 13 more site(s) | 2009-02 – 2013-07 |
| [NCT00361959](https://clinicaltrials.gov/study/NCT00361959) | SERETIDE 50/500mcg Versus Tiotropium Bromide On Exacerbation Rates In Severe Chronic Obstructive Pulmonary Disease | Phase 4 | Completed | 1270 | GSK Investigational Site | 2003-06 – 2006-02 |
| [NCT02603393](https://clinicaltrials.gov/study/NCT02603393) | Evaluation of the Efficacy and Safety of QVA149 (110/50 μg o.d.) vs Tiotropium (18 µg o.d.) + Salmeterol/Fluticasone Propionate FDC (50/500 µg b.i.d.)… | Phase 4 | Completed | 1053 | Novartis Investigative Site | 2015-11-20 – 2017-07-18 |
| [NCT00479739](https://clinicaltrials.gov/study/NCT00479739) | CONCEPT: A 1-Year Comparison Of A Stable Dose Of SERETIDE® Inhaler With An Adjustable Maintenance Dose Of SYMBICORT® Inhaler. SERETIDE® Inhaler is a T… | Phase 4 | Completed | 700 | GSK Investigational Site | 2002-11 – 2004-07 |
| [NCT00542880](https://clinicaltrials.gov/study/NCT00542880) | Evaluation of Onset of Effect in Patients With Severe Chronic Obstructive Pulmonary Disease (COPD) Treated With Symbicort® Compared to Seretide® | Phase 4 | Completed | 442 | Research Site | 2007-09 – 2008-08 |
| [NCT00440687](https://clinicaltrials.gov/study/NCT00440687) | Withdrawal of Inhaled Corticosteroids in Patients With COPD in Primary Care | Phase 4 | Completed | 256 | Centre for Health Sciences, Queen Mary's School of Medicine and Dentistry, Barts and The London, 2 Newark Street,. | 2001-01 – 2004-03 |
| [NCT02388373](https://clinicaltrials.gov/study/NCT02388373) | A Guideline Approach to Therapy Step-down Utilising Flutiform Change and Step-down | Phase 4 | Completed | 225 | Research in Real Life Ltd | 2014-07 – 2016-03 |
| [NCT02972476](https://clinicaltrials.gov/study/NCT02972476) | Microbiome Use to Stratify Use of Inhaled Corticosteroids: MUSIC Trial | Phase 4 | Completed | 158 | NHS Tayside · Blackpool Teaching Hospital NHS Foundation Trust · NHS Lothian and 3 more site(s) | 2016-12 – 2019-07-22 |
| [NCT03152149](https://clinicaltrials.gov/study/NCT03152149) | INvestigating COPD Outcomes, Genomics and Neutrophilic Inflammation With Tiotropium and Olodaterol | Phase 4 | Completed | 80 | NHS Tayside · NHS Greater Glasgow and Clyde · Northumbria Healthcare NHS Foundation Trust and 1 more site(s) | 2017-06-01 – 2019-11-26 |
| [NCT00169546](https://clinicaltrials.gov/study/NCT00169546) | Study In Airway Physiology In Children SERETIDE DISKUS ® Inhlaer and FLIXOTIDE® Inhaler Are Trademarks of GSK Group of Companies. | Phase 4 | Completed | 64 | GSK Investigational Site | 2003-01 – 2005-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 68 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-fluticasone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1304000S0AAABAB | Fluticasone 0.005% ointment | Fluticasone propionate (Topical) |
| 1304000S0AAAAAA | Fluticasone 0.05% cream | Fluticasone propionate (Topical) |
| 0302000N0AABABA | Fluticasone 125micrograms/dose inhaler CFC free | Fluticasone propionate (Inhalation) |
| 0302000N0AABCBC | Fluticasone 250micrograms/dose inhaler CFC free | Fluticasone propionate (Inhalation) |
| 0302000N0AAAGAG | Fluticasone 25micrograms/dose inhaler | Fluticasone propionate (Inhalation) |
| 0302000N0AAAWAW | Fluticasone 2mg/2ml nebuliser liquid unit dose vials | Fluticasone propionate (Inhalation) |
| 1202010M0AAABAB | Fluticasone 400microgram/unit dose nasal drops | Fluticasone propionate (Nasal) |
| 0302000N0AAAVAV | Fluticasone 500micrograms/2ml neb liq unit dose vials | Fluticasone propionate (Inhalation) |
| 0302000N0AABHBH | Fluticasone 50micrograms/dose inhaler CFC free | Fluticasone propionate (Inhalation) |
| 1202010W0AAAAAA | Fluticasone furoate 27.5micrograms/dose nasal spray | Fluticasone furoate |
| 0302000N0AAADAD | Fluticasone propionate 100microgram inhalation pdr blist | Fluticasone propionate (Inhalation) |
| 0302000N0AAASAS | Fluticasone propionate 100micrograms/dose dry powder inhaler | Fluticasone propionate (Inhalation) |
| 0302000N0AAAEAE | Fluticasone propionate 250mcg inhalation pdr blist + dev | Fluticasone propionate (Inhalation) |
| 0302000N0AAAFAF | Fluticasone propionate 250microgram inhalation pdr blist | Fluticasone propionate (Inhalation) |
| 0302000N0AAATAT | Fluticasone propionate 250micrograms/dose dry powder inhaler | Fluticasone propionate (Inhalation) |
| 0302000N0AAAPAP | Fluticasone propionate 500microg inhalation pdr blist | Fluticasone propionate (Inhalation) |
| 0302000N0AAAQAQ | Fluticasone propionate 500microgram inhalation pdr blist | Fluticasone propionate (Inhalation) |
| 0302000N0AAAUAU | Fluticasone propionate 500micrograms/dose dry powder inhaler | Fluticasone propionate (Inhalation) |
| 0302000N0AAAAAA | Fluticasone propionate 50microg inhalation pdr blist | Fluticasone propionate (Inhalation) |
| 0302000N0AAABAB | Fluticasone propionate 50microgram inhalation pdr blist | Fluticasone propionate (Inhalation) |

Showing 20 of 119 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers shown are those in the compiled data and are not in the standard PL number format. Approved indication text and manufacturer details were not available.

<!-- review:begin uk-lic-20261106-fluticasone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both products are listed as valid single-entry records. The identifiers shown are those in the compiled data and are not in the standard PL number format." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-fluticasone-1 -->

---

<!-- review:begin uk-lf-20261225-fluticasone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Fluticasone the data hold 119 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 95 |
| BNF chapter | Ear, Nose and Oropharynx | 20 |
| BNF chapter | Skin | 4 |
| Single ingredient or combination | Combination product | 96 |
| Single ingredient or combination | Single ingredient | 23 |
| BNF product | Fluticasone propionate (Inhalation) | 31 |
| BNF product | Flixotide | 18 |
| BNF product | Seretide | 6 |
| BNF product | Flutiform | 5 |
| BNF product | Sereflo | 4 |
| BNF product | AirFluSal | 3 |
| BNF product | 31 further value(s) | 52 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 119 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-fluticasone-1 -->

## Safety Considerations

- **Drug Interactions**: 474 potential interactions were identified in the interaction database. Those with a defined severity include:
  - **Major**: clarithromycin (a strong CYP3A4 inhibitor, which can raise systemic corticosteroid exposure)
  - **Moderate**: aprepitant, inhaled rapid-acting human insulin
  - Many other entries (for example prednisone, triamcinolone, simvastatin, omeprazole, morphine) have no severity grading recorded.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a score from the TxGNN model (deep learning). There are no trials, and the single publication concerns adverse neuropsychiatric events, not benefit. There is no plausible mechanism by which a locally acting inhaled corticosteroid would treat migraine disorder, Prinzmetal angina or migraine with brainstem aura.

**To proceed, the following is needed:**
- Mechanism of action data and a credible pathway linking fluticasone to migraine pathophysiology
- Preclinical or clinical evidence of efficacy in migraine
- Warnings and contraindications from the SmPC and BNF, plus approved indication text for the UK products
- Assessment of route and systemic exposure, given that the available products are inhaled and migraine is a central condition
- Review of the neuropsychiatric safety signal reported with corticosteroids

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both products are listed as valid single-entry records" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xhance (fluticasone propionate) prescribing information, Paratek Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=44fcea33-8cfa-3a5c-e063-6394a90aafb2) |
| 2026-11-25 | Corrected: "Fluticasone is an inhaled glucocorticoid, available in the UK within combination inhalers with salmeterol or formoterol." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 119 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

