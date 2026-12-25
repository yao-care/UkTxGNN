---
layout: default
title: Theophylline
parent: Model Prediction Only (L5)
nav_order: 611
evidence_level: L5
indication_count: 6
monitor_inn: "Theophylline"
predicted_indications: ["thrombotic disease", "nasal cavity disease", "laryngotracheitis", "tracheal disease", "pharyngitis", "acute laryngopharyngitis"]
last_modified_at: 2026-11-24
description: "Theophylline: predicted new indication Thrombotic disease (evidence level L5). Approved use: Asthma, bronchitis, pulmonary emphysema and related airway diseases"
---

# Theophylline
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

## Theophylline: From Asthma to Thrombotic Disease
{: .text-alpha }

## One-Sentence Summary

Theophylline is a methylxanthine bronchodilator, originally used for asthma and other chronic airway diseases.
The TxGNN model predicts it may be effective for **thrombotic disease**, but the data compiled for this report contain **no clinical trials** and **no publication that directly studies theophylline in thrombotic disease**, so this remains a computational prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Asthma, bronchitis, pulmonary emphysema and related airway diseases (relations recorded in the knowledge graph; no approved indication text is available in the UK BNF presentation code records) |
| Predicted New Indication | Thrombotic disease |
| TxGNN Prediction Score | 0.9962 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (36 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 36 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-theophylline-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Asthma, bronchitis, pulmonary emphysema and related airway diseases (relations recorded in the knowledge graph; no approved indication text is available in the UK licence record)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-theophylline-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for theophylline: "Theophylline has two distinct actions in the airways of patients with reversible obstruction: smooth muscle relaxation (i.e., bronchodilation) and suppression of the response of the airways to stimuli (i.e., non-bronchodilator prophylactic effects)." ([DailyMed: Theo-24 (theophylline anhydrous) prescribing information, ENDO USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7a108fa0-c230-475f-be93-6f864b98a410), label version 2024-07-08; accessed 2026-11-19.) Based on general pharmacology, theophylline is a non-selective phosphodiesterase (PDE) inhibitor and an adenosine receptor antagonist. Raising cyclic AMP (cAMP) in platelets could in principle reduce platelet aggregation, which gives a plausible but unproven link to thrombosis.

The link is not straightforward. Adenosine signalling has antithrombotic effects, so adenosine receptor antagonism could work against any benefit, and the net direction is uncertain. The relationship between the original respiratory indications and thrombotic disease is also not established in the data (similarity analysis is pending).

The very high TxGNN score (0.9962) is a computational prediction only and is not backed by clinical data.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

The retrieved publications are mostly background or methodological papers, not studies of theophylline treating thrombotic disease. A selection is shown below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [8055680](https://pubmed.ncbi.nlm.nih.gov/8055680/) | 1994 | Review | Clinical Pharmacokinetics | Pharmacokinetics of ticlopidine, an antiplatelet drug; does not study theophylline |
| [6771102](https://pubmed.ncbi.nlm.nih.gov/6771102/) | 1980 | Review | CRC Critical Reviews in Biochemistry | Prostaglandins, platelets and atherosclerosis; prostacyclin raises platelet cAMP and inhibits aggregation (background mechanism) |
| [8981060](https://pubmed.ncbi.nlm.nih.gov/8981060/) | 1996 | Laboratory | General Pharmacology | Milrinone and adenosine inhibit human platelet response through cAMP; does not study theophylline |
| [749930](https://pubmed.ncbi.nlm.nih.gov/749930/) | 1978 | Methodological | British Journal of Haematology | Radioimmunoassay for platelet factor 4; theophylline used only as a component of the anticoagulant sample tube |
| [15475744](https://pubmed.ncbi.nlm.nih.gov/15475744/) | 2004 | Observational | Inflammatory Bowel Diseases | Platelet-leukocyte aggregates in inflammatory bowel disease; not about theophylline |
| [21719422](https://pubmed.ncbi.nlm.nih.gov/21719422/) | 2011 | Observational | Rheumatology (Oxford) | Platelet and neutrophil activation in Behçet's disease; not about theophylline |
| [4776567](https://pubmed.ncbi.nlm.nih.gov/4776567/) | 1973 | Clinical (non-indexed abstract) | Minerva Cardioangiologica | Theophylline nicotinate derivative in chronic obliterating peripheral arteriopathy; a vascular, not thrombotic, condition and a different compound |
| [5136470](https://pubmed.ncbi.nlm.nih.gov/5136470/) | 1971 | Clinical (non-indexed abstract) | Cardiologia Pratica | Cardiocirculatory effects of a theophylline nicotinate derivative in cerebral and peripheral angiopathies; different compound |
| [29254574](https://pubmed.ncbi.nlm.nih.gov/29254574/) | 2018 | Analytical method | Analytica Chimica Acta | Aptasensor for theophylline detection; no relevance to thrombosis |

---

<!-- review:begin uk-lt-20261225-theophylline-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Theophylline as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02537691](https://clinicaltrials.gov/study/NCT02537691) | Longitudinal Cohort Study in Participants With Severe Asthma to Assess Biomarkers | Phase 4 | Completed | 483 | Queen Elizabeth Hospital · Bradford Royal Infirmary · Gloucestershire Royal Hospital and 6 more site(s) | 2015-08-28 – 2017-07-10 |
| [NCT03269318](https://clinicaltrials.gov/study/NCT03269318) | PRISTINE - Personalised Approach to Improve aSThma prescrIbing iN childrEn | Phase 4 | Terminated | 2 | BrightonNHS | 2017-07-01 – 2019-08-30 |
| [NCT00119496](https://clinicaltrials.gov/study/NCT00119496) | Rosiglitazone Versus Theophylline in Asthmatic Smokers | Phase 2/3 | Completed | 79 | Asthma Research Group, Gartnavel General Hospital | 2005-07 – 2007-06 |
| [NCT00634413](https://clinicaltrials.gov/study/NCT00634413) | Effect of ADC4022 Co-Administered With Budesonide on Pulmonary Inflammation in Subjects With Moderate to Severe COPD | Phase 2 | Completed | 91 | Glenfield Hospital · The London Chest Hospital · Medicines Evaluation Unit | 2008-02 – 2009-01 |
| [NCT00241631](https://clinicaltrials.gov/study/NCT00241631) | Enhancement of in-Vitro GC Function in Patients With COPD | Phase 2 | Completed | 49 | Windsor chest clinic KEVII Hospital | 2006-04 – 2007-08 |
| [NCT01132781](https://clinicaltrials.gov/study/NCT01132781) | Theophylline in Rhinitis | Phase 2 | Completed | 28 | University of East Anglia | 2010-05 – 2012-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-theophylline-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0301030S0AAAHAH | Theophylline 10mg/5ml oral liquid | Theophylline |
| 0301030S0AABFBF | Theophylline 120mg/5ml oral liquid | Theophylline |
| 0301030S0AAACAC | Theophylline 125mg modified-release capsules | Theophylline |
| 0301030S0AAAJAJ | Theophylline 125mg tablets | Theophylline |
| 0301030S0AABBBB | Theophylline 125mg/5ml oral suspension | Theophylline |
| 0301030S0AAALAL | Theophylline 175mg modified-release tablets | Theophylline |
| 0301030S0AABGBG | Theophylline 175mg/5ml oral liquid | Theophylline |
| 0301030S0AAAMAM | Theophylline 200mg modified-release tablets | Theophylline |
| 0301030S0AAADAD | Theophylline 250mg modified-release capsules | Theophylline |
| 0301030S0AAANAN | Theophylline 250mg modified-release tablets | Theophylline |
| 0301030S0AABEBE | Theophylline 250mg/5ml oral liquid | Theophylline |
| 0301030S0AAAPAP | Theophylline 300mg modified-release tablets | Theophylline |
| 0301030S0AAA3A3 | Theophylline 300mg suppositories | Theophylline |
| 0301030S0AAARAR | Theophylline 400mg modified-release tablets | Theophylline |
| 0301030S0AABKBK | Theophylline 50mg/5ml oral solution | Theophylline |
| 0301030S0AABLBL | Theophylline 50mg/5ml oral suspension | Theophylline |
| 0301030S0AABHBH | Theophylline 5mg/5ml oral solution | Theophylline |
| 0301030S0AAABAB | Theophylline 60mg modified-release capsules | Theophylline |
| 0301030S0AAAGAG | Theophylline 60mg/5ml oral liquid | Theophylline |
| 0301030S0AABJBJ | Theophylline 75mg/5ml oral suspension | Theophylline |

Showing 20 of 36 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

This record appears to be a prescribing-classification style code rather than a standard PL number. Please check the MHRA register and the BNF (respiratory system, bronchodilators) for the authorised indications.

---

<!-- review:begin uk-lf-20261225-theophylline-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Theophylline the data hold 36 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 36 |
| Single ingredient or combination | Single ingredient | 20 |
| Single ingredient or combination | Combination product | 16 |
| BNF product | Theophylline | 20 |
| BNF product | Nuelin | 4 |
| BNF product | Slo-Phyllin | 3 |
| BNF product | Uniphyllin | 3 |
| BNF product | Theo-Dur | 2 |
| BNF product | Franol Plus | 1 |
| BNF product | 3 further value(s) | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 36 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-theophylline-1 -->

## Safety Considerations

**Knowledge-graph contraindication relations** (these come from the knowledge graph, not from label text, and should be checked against the SmPC): hypertension, liver failure and liver disease, epilepsy, anxiety and other neurotic disorders, porphyria, kidney disease, thrombocytopenia, neutropenia and agranulocytosis, hypothyroidism, peptic ulcer disease, open-angle glaucoma, psychotic disorders, diabetes mellitus and diabetic ketoacidosis, benign prostatic hyperplasia, gallbladder disease, and dermatitis herpetiformis.

**Drug interactions** (100 recorded; examples):
- **Major:** bupropion
- **Moderate:** clarithromycin, cimetidine, famotidine, ranitidine, omeprazole, rabeprazole, doxycycline, tetracycline, minocycline, hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone, activated charcoal, and some bowel-preparation products
- **Minor:** ephedrine

Theophylline has a narrow therapeutic window. Please refer to the SmPC and BNF for full safety information, including serum level monitoring. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication directly studies theophylline in thrombotic disease, so the evidence level is L5. The mechanistic link (cAMP elevation in platelets versus adenosine antagonism) points in uncertain directions, and the high TxGNN score is not supported by clinical data.

**To proceed, the following is needed:**
- Mechanism of action data and a clear analysis of the net effect on platelet function
- Preclinical or ex vivo platelet aggregation studies with theophylline at clinically relevant concentrations
- Clinical evidence in a defined thrombotic condition
- Review of safety against the listed contraindications and interactions, and the official SmPC warnings (not available in the compiled data)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Theo-24 (theophylline anhydrous) prescribing information, ENDO USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7a108fa0-c230-475f-be93-6f864b98a410) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Asthma, bronchitis, pulmonary emphysema and related airway diseases (relations recorded in the knowledge graph; no approved indication text is available in the UK licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 36 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

