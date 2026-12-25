---
layout: default
title: Amiodarone
parent: Model Prediction Only (L5)
nav_order: 52
drugbank_id: DB01118
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Amiodarone"
predicted_indications: ["catecholaminergic polymorphic ventricular tachycardia", "incessant infant ventricular tachycardia", "obsolete bundle branch block", "rheumatoid arthritis", "brachydactyly-syndactyly syndrome", "heparin cofactor 2 deficiency", "trichotillomania", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "gout"]
description: "Amiodarone: predicted new indication Catecholaminergic polymorphic ventricular tachycardia (evidence level L5). In the UK: 38 NHSBSA BNF presentation codes"
---

# Amiodarone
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

## Amiodarone: Catecholaminergic polymorphic ventricular tachycardia
{: .text-alpha }

## One-Sentence Summary

Amiodarone is an antiarrhythmic medicine used for ventricular rhythm disorders. The TxGNN model predicts it may be relevant to **catecholaminergic polymorphic ventricular tachycardia (CPVT)**, with a score of 0.9978. Support is limited: **no registered clinical trials** and **9 publications** (cohorts, a review and case reports), none of which tests amiodarone against comparators in CPVT.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Catecholaminergic polymorphic ventricular tachycardia |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (38 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 38 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for amiodarone: "Amiodarone is considered a class III antiarrhythmic drug, but it possesses electrophysiologic characteristics of all four Vaughan Williams classes. Like class I drugs, amiodarone blocks sodium channels at rapid pacing frequencies, and like class II drugs, amiodarone exerts a noncompetitive antisympathetic action." ([DailyMed: Pacerone (amiodarone hydrochloride) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dcadce9c-d0a0-4235-8ff8-dd93c09e03b3), label version 2025-11-05; accessed 2026-11-19.) Amiodarone is generally described as a multichannel blocker with beta-blocking and calcium-channel effects, and these could plausibly bear on the calcium-handling abnormalities that drive CPVT (mutations in RYR2 or CASQ2 causing delayed afterdepolarisations).

However, the retrieved literature indicates amiodarone is generally less effective than beta-blockers, flecainide and sympathetic denervation in CPVT. The high TxGNN score most likely reflects the shared ventricular arrhythmia phenotype rather than a proven treatment effect. None of the retrieved publications evaluates amiodarone as a treatment for CPVT directly, so the prediction is best treated as a research question.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26513538](https://pubmed.ncbi.nlm.nih.gov/26513538/) | 2015 | Review | Expert Opin Pharmacother | Antiarrhythmic drugs remain important for acute conversion and chronic prevention of ventricular arrhythmias |
| [35892906](https://pubmed.ncbi.nlm.nih.gov/35892906/) | 2022 | Systematic review (cohort data) | Life (Basel) | Clinical, genetic and arrhythmic outcomes of CPVT patients from China; no amiodarone-specific comparison |
| [39076628](https://pubmed.ncbi.nlm.nih.gov/39076628/) | 2022 | Cohort | Rev Cardiovasc Med | Clinical characteristics, genetics, healthcare use and costs in CPVT in a Chinese city |
| [22553997](https://pubmed.ncbi.nlm.nih.gov/22553997/) | 2012 | Case report | Pacing Clin Electrophysiol | Flecainide suppressed defibrillator-induced storming in a boy with CPVT |
| [30116135](https://pubmed.ncbi.nlm.nih.gov/30116135/) | 2018 | Case report | Turk Pediatri Arsivi | Sudden cardiac arrest in a 2-year-old due to CPVT |
| [29668588](https://pubmed.ncbi.nlm.nih.gov/29668588/) | 2018 | Case report | Medicine | Six-year delayed CPVT diagnosis in a child with an RYR2 variant |
| [39735866](https://pubmed.ncbi.nlm.nih.gov/39735866/) | 2024 | Case report | Front Cardiovasc Med | CPVT resolved by right cardiac sympathetic denervation after left-sided denervation |
| [37852665](https://pubmed.ncbi.nlm.nih.gov/37852665/) | 2023 | Case report | BMJ Case Rep | Young child with recurrent pulseless arrhythmias after cardiac arrest; diagnostic dilemma |

<!-- review:begin uk-lt-20261225-amiodarone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Amiodarone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01266681](https://clinicaltrials.gov/study/NCT01266681) | Amiodarone Compared to Dronedarone , Post Cardioversion Maintenance of Sinus Rhythm | N/A | Unknown | 100 | Eastbourne General Hospital | 2011-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-amiodarone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0203020D0AAAAAA | Amiodarone 100mg tablets | Amiodarone hydrochloride |
| 0203020D0AAAUAU | Amiodarone 100mg/5ml oral solution | Amiodarone hydrochloride |
| 0203020D0AACHCH | Amiodarone 100mg/5ml oral suspension | Amiodarone hydrochloride |
| 0203020D0AABGBG | Amiodarone 10mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAAXAX | Amiodarone 125mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAADAD | Amiodarone 150mg/3ml solution for injection ampoules | Amiodarone hydrochloride |
| 0203020D0AABLBL | Amiodarone 150mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AACACA | Amiodarone 155mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABDBD | Amiodarone 15mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAABAB | Amiodarone 200mg tablets | Amiodarone hydrochloride |
| 0203020D0AAAVAV | Amiodarone 200mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABKBK | Amiodarone 20mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABYBY | Amiodarone 22mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABEBE | Amiodarone 250mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AAAWAW | Amiodarone 25mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0BGAABV | Amiodarone 300mg/10ml inj Minijet pre-filled syringes | Amiodarone hydrochloride |
| 0203020D0AABVBV | Amiodarone 300mg/10ml inj pre-filled syringes | Amiodarone hydrochloride |
| 0203020D0AAAZAZ | Amiodarone 30mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AACFCF | Amiodarone 31.25mg/5ml oral liquid | Amiodarone hydrochloride |
| 0203020D0AABSBS | Amiodarone 35mg/5ml oral liquid | Amiodarone hydrochloride |

Showing 20 of 38 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code shown above is in the data in place of a PL number, and no indication text is recorded.

<!-- review:begin uk-lic-20261106-amiodarone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The local data lists one valid single-ingredient authorisation. The BNF classification code shown above is in the data in place of a PL number, and no indication text is recorded." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amiodarone-1 -->

<!-- review:begin uk-lf-20261225-amiodarone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Amiodarone the data hold 38 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 38 |
| Single ingredient or combination | Single ingredient | 31 |
| Single ingredient or combination | Combination product | 7 |
| BNF product | Amiodarone hydrochloride | 30 |
| BNF product | Cordarone X | 3 |
| BNF product | Amyben | 2 |
| BNF product | Darmil | 2 |
| BNF product | Minjet (Amiodarone hydrochloride) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 38 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-amiodarone-1 -->

## Safety Considerations

- **Contraindication-related conditions recorded in the data** (not label text; check against the SmPC): long QT syndrome and torsades de pointes, sick sinus syndrome, atrioventricular block, thyroid disease (hypothyroidism and hyperthyroidism), liver disease and drug-induced liver injury, interstitial lung disease and hypersensitivity pneumonitis, optic neuritis and optic nerve disease, peripheral neuropathy, potassium deficiency, and corneal deposits.
- **Drug interactions** (100 recorded; examples): Major interactions with cisapride, clarithromycin, dolasetron, eliglustat, amphotericin B products, clotrimazole, and corticosteroids such as hydrocortisone and dexamethasone; Moderate with famotidine, cimetidine and aprepitant.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trials exist and no cited study directly evaluates amiodarone in CPVT, while the literature suggests beta-blockers, flecainide and sympathetic denervation are preferred. Amiodarone's safety burden (thyroid, liver, lung, QT effects and many interactions) adds to the case for caution.

**To proceed, the following is needed:**
- Direct comparative or observational data on amiodarone in CPVT
- Mechanism of action data to support the calcium-handling hypothesis
- Label-based warnings and contraindications from the SmPC
- Licence indication text and dosage form for the UK products

<!-- review:begin uk-lic-20261124c-amiodarone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-amiodarone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The local data lists one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Pacerone (amiodarone hydrochloride) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dcadce9c-d0a0-4235-8ff8-dd93c09e03b3) |
| 2026-11-24 | Corrected: "Licence indication text and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 38 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

