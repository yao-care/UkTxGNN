---
layout: default
title: Minoxidil
parent: Model Prediction Only (L5)
nav_order: 418
evidence_level: L5
indication_count: 10
monitor_inn: "Minoxidil"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "pseudopelade of Brocq", "pulmonary arterial hypertension", "pulmonary arteriovenous malformation (disease)", "pulmonary arterial hypertension associated with congenital heart disease", "primary hereditary glaucoma", "pulmonary arterial hypertension associated with chronic hemolytic anemia", "pulmonary arterial hypertension associated with connective tissue disease"]
last_modified_at: 2026-11-24
description: "Minoxidil: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). Approved use: Hypertension and alopecia"
---

# Minoxidil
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

## Minoxidil: From Hypertension to Hypotrichosis Simplex of the Scalp
{: .text-alpha }

## One-Sentence Summary

Minoxidil is a vasodilator, with hypertension and hair loss (alopecia) recorded as its original uses in the knowledge graph.
The TxGNN model predicts it may be effective for **hypotrichosis simplex of the scalp**, a rare hereditary hair loss disorder.
Evidence is limited to **3 small case-level reports** and **no registered clinical trials**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension and alopecia (relations recorded in the knowledge graph; the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (17 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 17 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-minoxidil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Hypertension and alopecia (relations recorded in the knowledge graph; the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-minoxidil-1 -->

The three reports on hypotrichosis simplex are case reports or case-level combination-therapy studies. They would otherwise suggest L3, but the rules do not allow L1 to L4 here: the data compiled for this report contains no clinical trial and no controlled or observational study directly assessing minoxidil alone for this disease. I have therefore assigned L5 and treated the case reports as supportive anecdotes.

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of minoxidil as: Sulfonylurea receptor 2, Kir6.2 opener ([ChEMBL CHEMBL802 (minoxidil): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL802), CC BY-SA 3.0; accessed 2026-11-19.) Based on the literature retrieved, minoxidil is a potassium channel opener. Its active metabolite, minoxidil sulfate, relaxes vascular smooth muscle, which explains its blood-pressure-lowering effect. In hair follicles it is thought to prolong the anagen (growth) phase, enlarge follicles and act on dermal papilla cells.

Hypotrichosis simplex of the scalp is a hereditary disorder with reduced hair density, so a drug that stimulates follicle growth is plausible. The score of 1.0000 comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

An important caveat is that all three retrieved reports used minoxidil together with other treatments (growth factors, botanic extracts, or platelet-rich plasma). The contribution of minoxidil alone cannot be separated out.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35761391](https://pubmed.ncbi.nlm.nih.gov/35761391/) | 2022 | Case report/series | Dermatologic Therapy | Hereditary hypotrichosis simplex of the scalp treated with oral minoxidil plus growth factors |
| [39902296](https://pubmed.ncbi.nlm.nih.gov/39902296/) | 2024 | Case report (combination therapy) | Frontiers in Genetics | An 8-year-old boy with CDSN-variant disease treated with botanic extracts plus minoxidil |
| [36651821](https://pubmed.ncbi.nlm.nih.gov/36651821/) | 2023 | Case report | Journal of Dermatological Treatment | A 14-year-old patient treated with platelet-rich plasma injection plus topical minoxidil 2%, described as successful |

---

<!-- review:begin uk-lt-20261225-minoxidil-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Minoxidil as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01226459](https://clinicaltrials.gov/study/NCT01226459) | Clinical Trial in Females for Female Pattern Hair Loss | Phase 3 | Completed | 404 | George Eliot Hospital | 2010-09 – 2011-08 |
| [NCT01145625](https://clinicaltrials.gov/study/NCT01145625) | Clinical Trial in Females With Female Pattern Hair Loss | Phase 3 | Completed | 322 | Royal Hallamshire Hospital | 2010-06 – 2012-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-minoxidil-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205010N0AAACAC | Minoxidil 10mg tablets | Minoxidil |
| 1309000H0AAAKAK | Minoxidil 2% gel | Minoxidil |
| 1309000H0AAAAAA | Minoxidil 2% solution | Minoxidil |
| 0205010N0AAAAAA | Minoxidil 2.5mg tablets | Minoxidil |
| 1309000H0AAALAL | Minoxidil 5% foam | Minoxidil |
| 1309000H0AAAJAJ | Minoxidil 5% solution | Minoxidil |
| 0205010N0AAABAB | Minoxidil 5mg tablets | Minoxidil |
| 1309000H0BCAAAA | Boots Hair Loss Treatment Regular Strength 2% solution | Minoxidil |
| 0205010N0BBACAC | Loniten 10mg tablets | Minoxidil |
| 0205010N0BBAAAA | Loniten 2.5mg tablets | Minoxidil |
| 0205010N0BBABAB | Loniten 5mg tablets | Minoxidil |
| 1309000H0BBAFAK | Regaine for Men 2% gel | Minoxidil |
| 1309000H0BBAGAL | Regaine for Men Extra Strength 5% scalp foam | Minoxidil |
| 1309000H0BBABAJ | Regaine for Men Extra Strength 5% scalp solution | Minoxidil |
| 1309000H0BBAAAA | Regaine for Men Regular Strength 2% solution | Minoxidil |
| 1309000H0BBAHAL | Regaine for Women Once a Day 5% scalp foam | Minoxidil |
| 1309000H0BBADAA | Regaine for Women Regular Strength 2% solution | Minoxidil |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed identifiers are BNF-style codes rather than PL numbers.

<!-- review:begin uk-lic-20261106-minoxidil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only record found (a single-ingredient product), and it is identified by a BNF-style code rather than a PL number. The record carries no approved indication text, so no UK licensed indication can be stated from these data." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-minoxidil-1 -->

---

<!-- review:begin uk-lf-20261225-minoxidil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Minoxidil the data hold 17 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 11 |
| BNF chapter | Cardiovascular System | 6 |
| Single ingredient or combination | Combination product | 10 |
| Single ingredient or combination | Single ingredient | 7 |
| BNF product | Regaine | 6 |
| BNF product | Minoxidil (Scalp) | 4 |
| BNF product | Minoxidil (Systemic) | 3 |
| BNF product | Loniten | 3 |
| BNF product | Boots | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 17 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-minoxidil-1 -->

## Safety Considerations

**Contraindications recorded in the knowledge graph** (disease relations, not label text) include:
- Cardiovascular: myocardial infarction, coronary thrombosis, heart disease, cardiovascular disease, stroke and cerebrovascular disorders, cerebral infarction
- Pericardial: pericarditis, pericardial effusion, haemopericardium, cardiac tamponade
- Blood pressure and autonomic: orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy
- Tumours: phaeochromocytoma and related tumours (adrenal, sympathetic paraganglioma)
- Other: kidney disease, haemoglobinopathy, scalp dermatosis

**Drug interactions** (DDInter, 100 recorded in total; examples at Moderate level):
- Corticosteroids: hydrocortisone, prednisolone, prednisone, dexamethasone, betamethasone, budesonide, triamcinolone
- SGLT2 inhibitors: canagliflozin, dapagliflozin, empagliflozin, ertugliflozin
- Others: bupropion, morphine, opium, dronabinol, nabilone, sapropterin

Package-insert warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but the supporting evidence is three small case-level reports, all using minoxidil in combination with other treatments, and there are no registered trials. The knowledge graph also lists many cardiovascular and pericardial contraindications, which matter for any oral use.

**To proceed, the following is needed:**
- Controlled or observational studies assessing minoxidil alone in hypotrichosis simplex of the scalp
- Mechanism of action data and SmPC warnings and contraindications
- The approved indication text of the UK products from the SmPC, and a decision on route (topical versus low-dose oral)
- A cardiovascular safety plan if oral minoxidil is considered

<!-- review:begin uk-lic-20261124d-minoxidil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "A UK licence record with indication text, and a decision on route (topical versus low-dose oral)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-minoxidil-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record carries no approved indication text, so no UK licensed indication can be stated from these data" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL802 (minoxidil): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL802) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Hypertension and alopecia (relations recorded in the knowledge graph; the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "A UK licence record with indication text, and a decision on route (topical versus low-dose oral)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 17 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

