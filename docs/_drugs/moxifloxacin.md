---
layout: default
title: Moxifloxacin
parent: Model Prediction Only (L5)
nav_order: 425
evidence_level: L5
indication_count: 9
monitor_inn: "Moxifloxacin"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "congenital hematological disorder", "hematopoietic and lymphoid system neoplasm"]
last_modified_at: 2026-11-24
description: "Moxifloxacin: predicted new indication Polyclonal hyperviscosity syndrome (evidence level L5). In the UK: 9 NHSBSA BNF presentation codes"
---

# Moxifloxacin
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

## Moxifloxacin: Polyclonal hyperviscosity syndrome
{: .text-alpha }

## One-Sentence Summary

Moxifloxacin is a fluoroquinolone antibacterial, with relations recorded in the knowledge graph for infections such as bacterial pneumonia, peritonitis, conjunctivitis and plague.
The TxGNN model predicts it may be effective for **polyclonal hyperviscosity syndrome**, but **no clinical trials and no publications** support this prediction, so it rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for moxifloxacin: "Moxifloxacin Tablet is a member of the fluoroquinolone class of antibacterial agents. […] The bactericidal action of moxifloxacin results from inhibition of the topoisomerase II (DNA gyrase) and topoisomerase IV required for bacterial DNA replication, transcription, repair, and recombination." ([DailyMed: Moxifloxacin (moxifloxacin hydrochloride) prescribing information, Kesin Pharma Corportation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a6d3ff1-e853-a3d8-e063-6394a90a18f5), label version 2026-11-06; accessed 2026-11-19.) Moxifloxacin is a fluoroquinolone antibacterial, a class that acts by inhibiting bacterial DNA gyrase and topoisomerase IV. Its recorded uses relate to bacterial infection.

Polyclonal hyperviscosity syndrome results from excess polyclonal immunoglobulin thickening the blood. It is not an infection-driven condition, and no plausible mechanistic link to moxifloxacin was identified. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should be treated as a hypothesis-generating signal, not as evidence of benefit.

The other predictions reviewed (hyperamylasemia, congenital analbuminemia, blood group incompatibility, premalignant haematological disease, monoclonal gammopathy, haematological disease with acquired peripheral neuropathy, congenital haematological disorder, and haematopoietic and lymphoid neoplasm) also lack a direct mechanistic rationale. Where any link exists, it is limited to supportive infection management in immunocompromised or neutropenic patients.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for polyclonal hyperviscosity syndrome.

---

## Literature Evidence

Currently no related literature available for polyclonal hyperviscosity syndrome.

<!-- review:begin uk-lic-20261106-moxifloxacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The list contains one single-ingredient authorisation, which is valid. The licence record gives no indication text, so no approved indication can be stated from it." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-moxifloxacin-1 -->

---

<!-- review:begin uk-lt-20261225-moxifloxacin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Moxifloxacin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00656747](https://clinicaltrials.gov/study/NCT00656747) | Moxifloxacin Versus Amoxicillin Clavulanic Acid in Treatment of Acute Exacerbation of Chronic Bronchitis | Phase 4 | Completed | 1372 | Glasgow · Coventry | 2008-03 – 2010-12 |
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Basildon Hospital · Basingstoke and North Hampshire Hospital · Royal United Hospital, Bath and 150 more site(s) | 2016-04-11 – 2029-02 |
| [NCT00473460](https://clinicaltrials.gov/study/NCT00473460) | Intermittent Moxifloxacin Therapy For The Prevention Of Acute Exacerbations In Patients With Chronic Bronchitis | Phase 3 | Completed | 1404 | Bristol · London · Birmingham and 1 more site(s) | 2004-10 – 2007-01 |
| [NCT00402727](https://clinicaltrials.gov/study/NCT00402727) | Comparison of Sequential IV/PO Moxifloxacin With IV Piperacillin/Tazobactam Followed by PO Amoxicillin/Clavulanic Acid in Patients With a Complicated… | Phase 3 | Completed | 813 | London · Winchester · Inverness and 6 more site(s) | 2006-09 – 2008-06 |
| [NCT00683865](https://clinicaltrials.gov/study/NCT00683865) | Uncomplicated Pelvic Inflammatory Disease. Treatment With Moxifloxacin. | Phase 3 | Completed | 749 | Bristol · London · Southampton and 2 more site(s) | 2003-04 – 2004-10 |
| [NCT00431678](https://clinicaltrials.gov/study/NCT00431678) | Efficacy and Safety of Sequential IV/PO Moxifloxacin in Comparison to IV Levofloxacin Plus IV Ceftriaxone Followed by PO Levofloxacin, in the Treatmen… | Phase 3 | Completed | 738 | Middlesbrough · Dumfries · Hull and 4 more site(s) | 2004-01 – 2005-07 |
| [NCT04310930](https://clinicaltrials.gov/study/NCT04310930) | Finding the Optimal Regimen for Mycobacterium Abscessus Treatment | Phase 2/3 | Recruiting | 300 | Belfast City Hospital · Birmingham Children's Hospital · Birmingham Heartlands Hospital and 14 more site(s) | 2020-03-02 – 2030-06-30 |
| [NCT01398072](https://clinicaltrials.gov/study/NCT01398072) | Development of an Optimal Antibiotic Regime for Long-term Therapy in Stable Chronic Obstructive Pulmonary Disease (COPD) | Phase 3 | Unknown | 200 | Academic Unit of Respiratory Medicine, Royal Free Hospital | 2011-12 – 2013-04 |
| [NCT02241759](https://clinicaltrials.gov/study/NCT02241759) | Study of the Electrocardiographic Effects of TA-8995 | Phase 1 | Completed | 136 | Covance Clinical Research Unit Ltd | 2014-08 – 2014-12 |
| [NCT01521377](https://clinicaltrials.gov/study/NCT01521377) | QTc Study GSK573719+GW642444 | Phase 1 | Completed | 100 | GSK Investigational Site | 2011-12-19 – 2012-06-05 |
| [NCT01209026](https://clinicaltrials.gov/study/NCT01209026) | Corrected QT (QTc) Study With Flucticasone Furoate and GW642444 | Phase 1 | Completed | 85 | GSK Investigational Site | 2010-06-23 – 2011-01-04 |
| [NCT00672399](https://clinicaltrials.gov/study/NCT00672399) | Electrophysiological Effects of a Single 10 μg Dose of Exenatide on the 12-Lead Electrocardiogram QT Interval in Healthy Subjects | Phase 1 | Completed | 70 | Reseach Site · Research Site | 2008-04 – 2008-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 35 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-moxifloxacin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1108020U0AAABAB | Moxifloxacin 0.5% eye drops | Moxifloxacin hydrochloride |
| 0501120Y0AAAAAA | Moxifloxacin 400mg tablets | Moxifloxacin |
| 0501120Y0AAACAC | Moxifloxacin 400mg/250ml infusion bags | Moxifloxacin |
| 0501120Y0AAABAB | Moxifloxacin 400mg/250ml solution for infusion bottles | Moxifloxacin |
| 0501120Y0AAADAD | Moxifloxacin 400mg/5ml oral solution | Moxifloxacin |
| 0501120Y0BBAAAA | Avelox 400mg tablets | Moxifloxacin |
| 0501120Y0BBABAB | Avelox 400mg/250ml solution for infusion bottles | Moxifloxacin |
| 0501120Y0BBACAC | Avelox I.V. 400mg/250ml infusion bags | Moxifloxacin |
| 1108020U0BCAAAB | Moxivig 0.5% eye drops | Moxifloxacin hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-moxifloxacin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Moxifloxacin the data hold 9 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 7 |
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Single ingredient | 5 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Moxifloxacin | 4 |
| BNF product | Avelox | 3 |
| BNF product | Moxifloxacin hydrochloride (Eye) | 1 |
| BNF product | Moxivig | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 9 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-moxifloxacin-1 -->

## Safety Considerations

- **Contraindications and warnings recorded in the knowledge graph (not label text):** long QT syndrome (familial and acquired), torsades de pointes, sudden cardiac arrest, heart conduction disease, myocardial ischaemia, coronary artery disease, epilepsy, cirrhosis of the liver, drug-induced liver injury, potassium deficiency, tendinitis, peripheral neuropathy, myasthenia gravis, *Clostridium difficile* colitis, and others. These relations should be checked against the SmPC.
- **Drug Interactions:** 100 interactions were found in total. Major-level examples include hydrocortisone, dexamethasone, betamethasone, triamcinolone (corticosteroids; tendon risk), bupropion and chlorpropamide. Moderate-level examples include antidiabetic agents (acarbose, metformin, pioglitazone, alogliptin, canagliflozin, albiglutide), famotidine, loperamide, acetylsalicylic acid, bisacodyl, and calcium and potassium salts.
- **Context-specific concerns:** fluoroquinolones carry warnings for peripheral neuropathy and dysglycaemia. This is relevant to the hypoglycaemia seen in congenital analbuminemia and to the neuropathy-associated haematological disease.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or publications on polyclonal hyperviscosity syndrome and no plausible mechanism, so the evidence level is L5. The safety profile also gives no reason to favour use in this setting.

**To proceed, the following is needed:**
- Mechanistic evidence linking fluoroquinolone activity to hyperviscosity or immunoglobulin excess
- Mechanism of action data and SmPC warnings and contraindications for the UK products
- Licence indication text and dosage form for the UK products
- Any preclinical or clinical study directly addressing polyclonal hyperviscosity syndrome

<!-- review:begin uk-lic-20261124c-moxifloxacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data and SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-moxifloxacin-1 -->

<!-- review:begin uk-lic-20261124c-moxifloxacin-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-moxifloxacin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The list contains one single-ingredient authorisation, which is valid. The licence record gives no indication text, so no approved indicatio" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Moxifloxacin (moxifloxacin hydrochloride) prescribing information, Kesin Pharma Corportation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a6d3ff1-e853-a3d8-e063-6394a90a18f5) |
| 2026-11-24 | Corrected: "Mechanism of action data and SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licence indication text and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 9 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

