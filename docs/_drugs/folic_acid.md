---
layout: default
title: Folic Acid
parent: Model Prediction Only (L5)
nav_order: 303
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Folic Acid: predicted new indication Biotin metabolic disease (evidence level L5). Approved use: Vitamin deficiency disorder"
monitor_inn: "Folic acid"
predicted_indications: ["biotin metabolic disease"]
---

# Folic Acid
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Folic Acid: From Folic Acid Deficiency Anaemia to Biotin Metabolic Disease
{: .text-alpha }

## One-Sentence Summary

Folic acid is a water-soluble B vitamin, originally used to treat vitamin deficiency and folate-deficiency anaemia.
The TxGNN model predicts it may be relevant to **biotin metabolic disease**, but **no clinical trials** and only **general vitamin review literature** (20 publications, none directly testing this use) support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Vitamin deficiency disorder; folic acid deficiency anaemia (approved indication text not available in the UK BNF prescribing code data) |
| Predicted New Indication | Biotin metabolic disease |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (64 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 64 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-folic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Vitamin deficiency disorder; folic acid deficiency anaemia (approved indication text not available in the UK licence data)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-folic_acid-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for folic acid: "Folic acid acts on megaloblastic bone marrow to produce a normoblastic marrow. In man, an exogenous source of folate is required for nucleoprotein synthesis and the maintenance of normal erythropoiesis. Folic acid is the precursor of tetrahydrofolic acid, which is involved as a cofactor for transformylation reactions in the biosynthesis of purines and thymidylates of nucleic acids." ([DailyMed: Quiofic (folic acid) prescribing information, Solubiomix, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b868b314-591d-458b-be82-2bcd0b73cce1), label version 2026-10-05; accessed 2026-11-19.) Based on known information, folic acid is a B vitamin that acts as a cofactor in one-carbon metabolism. Its efficacy in folate-deficiency anaemia is well established.

Folic acid and biotin are both water-soluble B vitamins involved in cellular metabolism, so a shared nutritional or metabolic pathway is plausible. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It is a computational association and not evidence of treatment benefit.

There are important reasons for caution. Folate does not substitute for biotin in biotin-dependent carboxylases, for example in holocarboxylase synthetase or biotinidase deficiency, where the standard treatment is biotin supplementation. The literature supplied contains general vitamin reviews and gives no direct evidence that folic acid treats biotin metabolic disease. The prediction should therefore be regarded as a hypothesis with weak mechanistic support.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No randomised trials were identified. The most relevant publications are reviews of vitamin-responsive and vitamin-related metabolic conditions; none tests folic acid in biotin metabolic disease.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23622402](https://pubmed.ncbi.nlm.nih.gov/23622402/) | 2013 | Review | Handbook of Clinical Neurology | Reviews vitamin-responsive disorders (cobalamin, folate, biotin, B1, E). Describes inborn errors of vitamin metabolism, each with its own specific vitamin treatment |
| [38203763](https://pubmed.ncbi.nlm.nih.gov/38203763/) | 2024 | Review | International Journal of Molecular Sciences | Vitamin B12 deficiency and the nervous system; notes B12, folate and biotin act in linked biochemical reactions |
| [7027768](https://pubmed.ncbi.nlm.nih.gov/7027768/) | 1981 | Review | Acta Vitaminologica et Enzymologica | Vitamins in metabolic diseases: malabsorption, metabolic errors and vitamin-dependent syndromes |
| [37123774](https://pubmed.ncbi.nlm.nih.gov/37123774/) | 2023 | Review | Cureus | Vitamins and type 2 diabetes; lower thiamine, pyridoxine and biotin levels noted in diabetes |
| [25388747](https://pubmed.ncbi.nlm.nih.gov/25388747/) | 2015 | Review | Endocrine, Metabolic & Immune Disorders Drug Targets | Vitamins and type 2 diabetes; biotin among the B vitamins found reduced |
| [41692080](https://pubmed.ncbi.nlm.nih.gov/41692080/) | 2026 | Review | Clinics in Dermatology | Overview of B vitamins in cellular metabolism and dermatology |
| [14989256](https://pubmed.ncbi.nlm.nih.gov/14989256/) | 2004 | Review | Archives of Biochemistry and Biophysics | Micronutrient deficiencies (including folic acid) and DNA damage; general supplementation argument |
| [38350491](https://pubmed.ncbi.nlm.nih.gov/38350491/) | 2025 | Cohort | Nutrition Reviews | Micronutrient status in children with severe wasting; relevant to nutritional rehabilitation, not biotin disease |
| [16183151](https://pubmed.ncbi.nlm.nih.gov/16183151/) | 2006 | Animal study | International Journal of Cardiology | Folic acid reduced VCAM-1 expression in rats with hyperhomocysteinaemia; not related to biotin |
| [13199008](https://pubmed.ncbi.nlm.nih.gov/13199008/) | 1954 | Animal study | Biologica Latina | Biotin deficiency and combined biotin and folic acid deficiency induced in rats; historical |

<!-- review:begin uk-lt-20261225-folic_acid-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Folic Acid as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00514410](https://clinicaltrials.gov/study/NCT00514410) | Folate Augmentation of Treatment - Evaluation for Depression: a Randomised Controlled Trial | Phase 4 | Completed | 730 | North West Wales Trust · Swansea University · Cardiff University | 2007-07 – 2011-05 |
| [NCT01308255](https://clinicaltrials.gov/study/NCT01308255) | Infliximab as Induction Therapy in Early Rheumatoid Arthritis (IDEA) | Phase 4 | Completed | 112 | Chapel Allerton Hospital | 2006-09 – 2011-02 |
| [NCT00124072](https://clinicaltrials.gov/study/NCT00124072) | Study of the Effectiveness of Additional Reductions in Cholesterol and Homocysteine | Phase 3 | Completed | 12064 | CTSU, Richard Doll Building, University of Oxford | 1998-07 – 2008-05 |
| [NCT01355159](https://clinicaltrials.gov/study/NCT01355159) | High Dose Folic Acid Supplementation Throughout Pregnancy for Preeclampsia Prevention | Phase 3 | Completed | 2464 | Hinchingbrooke · Warrington and Halton Hospitals NHS Foundation Trust · Darlington Memorial Hospital and 29 more site(s) | 2011-04 – 2016-09 |
| [NCT01711359](https://clinicaltrials.gov/study/NCT01711359) | A Study in Participants With Moderate to Severe Rheumatoid Arthritis | Phase 3 | Completed | 588 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2012-11 – 2015-08 |
| [NCT02093026](https://clinicaltrials.gov/study/NCT02093026) | Extension Study to Assess the Efficacy and Safety of Repeat Treatment With Rituximab (MabThera) in Participants With Active Rheumatoid Arthritis (RA) | Phase 2 | Completed | 465 | Birmingham · Cambridge · Cannock and 2 more site(s) | 2002-08 – 2012-12 |
| [NCT02504671](https://clinicaltrials.gov/study/NCT02504671) | Study to Evaluate the Efficacy and Safety of GSK3196165 Plus Methotrexate in Subjects With Active Moderate-Severe Rheumatoid Arthritis | Phase 2 | Completed | 222 | GSK Investigational Site | 2015-07-23 – 2017-12-29 |
| [NCT00220532](https://clinicaltrials.gov/study/NCT00220532) | Folate and Protection Against Cervical Cancer | Phase 1/2 | Terminated | 180 | University of Sheffield | 2005-07 – 2007-05 |
| [NCT02379091](https://clinicaltrials.gov/study/NCT02379091) | Dose Finding Study of Namilumab in Combination With Methotrexate in Participants With Moderate to Severe Rheumatoid Arthritis (RA) | Phase 2 | Completed | 108 | Romford · London | 2014-12-17 – 2016-12-05 |
| [NCT01057589](https://clinicaltrials.gov/study/NCT01057589) | A Study for Patients With Recurrent or Metastatic Squamous Cell Head and Neck Cancer | Phase 2 | Completed | 66 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2010-02 – 2012-10 |
| [NCT00300352](https://clinicaltrials.gov/study/NCT00300352) | Effect of Folic Acid Treatment in Coronary Artery Disease | Phase 2 | Unknown | 60 | University of Oxford | 2004-05 |
| [NCT01569919](https://clinicaltrials.gov/study/NCT01569919) | A Phase II Trial to Assess TroVax® Plus Chemotherapy in Patients With Malignant Pleural Mesothelioma | Phase 2 | Unknown | 26 | Velindre Cancer Centre | 2012-12 – 2014-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 23 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-folic_acid-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901020G0AABXBX | Folic acid 1.5mg/5ml oral liquid | Folic acid |
| 0901020G0AABSBS | Folic acid 100microgram tablets | Folic acid |
| 0901020G0AABYBY | Folic acid 100micrograms/5ml oral liquid | Folic acid |
| 0901020G0AACUCU | Folic acid 10mg/5ml oral liquid | Folic acid |
| 0901020G0AACQCQ | Folic acid 12.5mg/5ml oral liquid | Folic acid |
| 0901020G0AACHCH | Folic acid 125micrograms/5ml oral liquid | Folic acid |
| 0901020G0AACYCY | Folic acid 150mg capsules | Folic acid |
| 0901020G0AACSCS | Folic acid 150micrograms/5ml oral liquid | Folic acid |
| 0901020G0AAAAAA | Folic acid 15mg/1ml solution for injection ampoules | Folic acid |
| 0901020G0AACGCG | Folic acid 1mg/5ml oral liquid | Folic acid |
| 0901020G0AABZBZ | Folic acid 2.5mg/5ml oral liquid | Folic acid |
| 0901020G0AACICI | Folic acid 2.5mg/5ml oral solution sugar free | Folic acid |
| 0901020G0AACVCV | Folic acid 200micrograms/5ml oral liquid | Folic acid |
| 0901020G0AACDCD | Folic acid 250micrograms/5ml oral liquid | Folic acid |
| 0901020G0AACMCM | Folic acid 25mg/5ml oral liquid | Folic acid |
| 0901020G0AACBCB | Folic acid 2mg/5ml oral liquid | Folic acid |
| 0901020G0AACFCF | Folic acid 300micrograms/5ml oral liquid | Folic acid |
| 0901020G0AABFBF | Folic acid 400microgram tablets | Folic acid |
| 0901020G0AACACA | Folic acid 400micrograms/5ml oral liquid | Folic acid |
| 0901020G0AACNCN | Folic acid 400micrograms/5ml oral solution sugar free | Folic acid |

Showing 20 of 64 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Refer to the BNF (vitamins and minerals, folic acid) and the SmPC for the licensed indications and dosing.

<!-- review:begin uk-lic-20261106-folic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is recorded as valid. Refer to the BNF (vitamins and minerals, folic acid) and the SmPC for the licensed indications and dosing." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-folic_acid-1 -->

<!-- review:begin uk-lf-20261225-folic_acid-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Folic Acid the data hold 64 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 64 |
| Single ingredient or combination | Combination product | 38 |
| Single ingredient or combination | Single ingredient | 26 |
| BNF product | Folic acid | 26 |
| BNF product | Iron and folic acid | 7 |
| BNF product | Colecalciferol | 2 |
| BNF product | Higher folic acid content | 2 |
| BNF product | FolicA | 2 |
| BNF product | Pro D3 Folic | 2 |
| BNF product | 22 further value(s) | 23 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 64 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-folic_acid-1 -->

## Safety Considerations

Data from the knowledge graph (not label text) link folic acid to a number of conditions listed as contraindication associations, including:
- **Haematological:** sickle cell anaemia, haemolytic anaemia, hereditary haemochromatosis, haemosiderosis, iron metabolism disease
- **Renal and metabolic:** kidney disease, nephrolithiasis, primary hyperoxaluria, hypercalcaemia, hyperparathyroidism, diabetes mellitus, diabetic ketoacidosis
- **Gastrointestinal:** peptic ulcer disease, ulcerative colitis, inflammatory bowel disease, diarrhoeal disease, constipation
- **Other:** bipolar disorder, sarcoidosis, Wilson disease

These associations are computational and should be verified against the SmPC. Many may reflect the wider vitamin and mineral drug class and not folic acid specifically.

**Drug Interactions:** The interaction screen returned 100 potential interactions, mostly of unknown severity. The graded ones are:
- Pancrelipase (Moderate)
- Sulfasalazine (Minor)

Others listed with unknown severity include mesalazine, metformin, omeprazole, pantoprazole, lansoprazole, prednisone and simvastatin.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (Evidence Level L5). There are no registered trials, and the literature gives no direct support. Established biology indicates biotin, not folic acid, is the treatment for biotin metabolic disease.

**To proceed, the following is needed:**
- Clear definition of the target condition (for example, biotinidase or holocarboxylase synthetase deficiency) and a rationale for any role of folic acid beyond biotin
- Mechanism of action data for folic acid
- Mechanistic or preclinical studies showing a benefit of folic acid in biotin-related disease
- Licensed indication text and dosage form details from the SmPC, and verification of label contraindications and warnings

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is recorded as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Quiofic (folic acid) prescribing information, Solubiomix, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b868b314-591d-458b-be82-2bcd0b73cce1) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Vitamin deficiency disorder; folic acid deficiency anaemia (approved indication text not available in the UK licence data) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 64 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

