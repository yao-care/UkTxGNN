---
layout: default
title: L-Lysine
parent: Model Prediction Only (L5)
nav_order: 354
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "L-Lysine: predicted new indication gastroparesis (disease) (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "L-Lysine"
predicted_indications: ["gastroparesis (disease)", "congenital prothrombin deficiency", "obsolete vitamin D deficiency"]
---

# L-Lysine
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

## L-Lysine: From an Unspecified Original Indication to gastroparesis (disease)
{: .text-alpha }

## One-Sentence Summary

L-Lysine is an essential amino acid listed in the UK BNF prescribing codes as tablets and powders, including 1 g tablets, but no approved indication text is available in the data compiled for this report.
The TxGNN model predicts it may be effective for **gastroparesis**, but there are **no related clinical trials** and the only retrieved publication does not study L-Lysine as a treatment.
This prediction rests on model output alone and is not supported by actual studies.

<!-- review:begin uk-lic-20261124b-l-lysine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "L-Lysine is an essential amino acid marketed in a single-ingredient 1 g tablet," Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-l-lysine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Gastroparesis |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. L-Lysine is an essential amino acid, and no established pharmacological pathway linking it to gastric motility could be identified from the data compiled.

The model's high score appears to be a model-based association only. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The single publication retrieved concerns delivering mesenchymal stem cells from gelatin-alginate hydrogels to the stomach lumen. It does not use L-Lysine as a therapeutic agent.

Two other predictions were also generated: congenital prothrombin deficiency (score 0.9913) and vitamin D deficiency, a term now marked obsolete (score 0.9902). Neither has any trials or literature. Lysine's role in fibrinolysis (lysine analogues such as tranexamic acid are antifibrinolytics) does not correct a prothrombin deficiency, which is treated by factor replacement. No direct mechanism links L-Lysine to vitamin D status. These are noted for context only; the report focuses on the top-ranked prediction.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29414870](https://pubmed.ncbi.nlm.nih.gov/29414870/) | 2018 | Preclinical (biomaterials delivery) | Bioengineering (Basel) | Delivery of mesenchymal stem cells from gelatin-alginate hydrogels to the stomach lumen as a possible gastroparesis therapy. It does not involve L-Lysine and is not evidence for this drug. |

<!-- review:begin uk-lt-20261225-l-lysine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name L-Lysine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04524442](https://clinicaltrials.gov/study/NCT04524442) | Post-Authorization Safety Study (PASS) of LysaKare® in Adult Gastroenteropancreatic Neuroendocrine Tumor (GEP-NET) Patients | Phase 4 | Completed | 42 | University Hospitals Birmingham NHS Foundation Trust · University Hospitals Coventry & Warwickshire NHS Trust · Royal Surrey Country Hospital and 1 more site(s) | 2021-01-25 – 2023-11-18 |
| [NCT03696290](https://clinicaltrials.gov/study/NCT03696290) | Value of Inhaled Treatment With Aztreonam Lysine in Bronchiectasis | Phase 4 | Terminated | 34 | Torbay Hospital · Royal Papworth hospital NHS Foundation Trust · Cardiff & Vale University Local Health Board and 11 more site(s) | 2019-10-19 – 2025-03-04 |
| [NCT03972488](https://clinicaltrials.gov/study/NCT03972488) | Study to Evaluate the Efficacy and Safety of Lutathera in Patients With Grade 2 and Grade 3 Advanced GEP-NET | Phase 3 | Active Not Recruiting | 226 | Bristol Haematology and Oncology Centre · Guys And St Thomas Hospital · Kings College Hospital - Oncology and 2 more site(s) | 2020-01-08 – 2027-10-29 |
| [NCT03612869](https://clinicaltrials.gov/study/NCT03612869) | Study of AAVrh10-h.SGSH Gene Therapy in Patients With Mucopolysaccharidosis Type IIIA (MPS IIIA) | Phase 2/3 | Unknown | 20 | Great Ormond Street Hospital | 2018-12-17 – 2022-03 |
| [NCT04273269](https://clinicaltrials.gov/study/NCT04273269) | A Safety and Efficacy Study of LYS-GM101 Gene Therapy in Patients With GM1 Gangliosidosis | Phase 1/2 | Terminated | 5 | Manchester University NHS Foundation Trust | 2021-05-11 – 2023-05-22 |
| [NCT04802967](https://clinicaltrials.gov/study/NCT04802967) | A Study on Ketoprofen Lysine Salt (KLS) + Gabapentin (GABA) vs KLS to Investigate Their Pharmacodynamic in Healthy Males | Phase 1 | Completed | 141 | MAC Clinical Research Early Phase Unit | 2021-02-08 – 2022-04-25 |
| [NCT03180879](https://clinicaltrials.gov/study/NCT03180879) | Ibuprofen Bioavailability Study | Phase 1 | Completed | 36 | Simbec Research | 2017-04-10 – 2017-06-13 |
| [NCT02744820](https://clinicaltrials.gov/study/NCT02744820) | Multiple Ascending Dose Study of GMC-252-L-Lys Salt in Healthy Subjects and Type 2 Diabetics | Phase 1 | Terminated | 34 | BioKinetic Europe Ltd. · Simbec Research Ltd | 2016-04 – 2017-09 |
| [NCT06379217](https://clinicaltrials.gov/study/NCT06379217) | NEPC Study: An Exploratory Safety and Efficacy Study With PSMA, SSTR2 and GRPR Targeted Radioligand Therapy in Metastatic Neuroendocrine Prostate Canc… | Phase 1 | Terminated | 31 | Novartis Investigative Site | 2024-07-29 – 2026-10-16 |
| [NCT02974361](https://clinicaltrials.gov/study/NCT02974361) | Impact of Excipients on Pharmacokinetics of OXPzero(TM) Ibuprofen | Phase 1 | Completed | 30 | Simbec Orion Ltd | 2016-12 – 2017-05-03 |
| [NCT02686281](https://clinicaltrials.gov/study/NCT02686281) | Safety and Pharmacokinetics Study of a New Drug for Type 2 Diabetes | Phase 1 | Terminated | 19 | Simbec Research Ltd | 2012-09 – 2014-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 11 record(s) found; 11 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-l-lysine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 091101000AAFDFD | Lysine 1g tablets | Other amino acidandnutritional agent preparations |
| 091101000AAFXFX | Lysine 500mg tablets | Other amino acidandnutritional agent preparations |
| 091101000BBUIFX | EN-Lysine 500mg tablets | Other amino acidandnutritional agent preparations |
| 091101000BBKUFX | HealthAid L-Lysine hydrochloride 500mg tablets | Other amino acidandnutritional agent preparations |
| 0913445A0BEAAAE | L-Lysine powder | Pdr disc/non ACBS single L-amino acid supplement (0913445) |
| 091101000BBMFFX | Lamberts L-Lysine 500mg tablets | Other amino acidandnutritional agent preparations |
| 0913445A0AAAEAE | Lysine powder | Pdr disc/non ACBS single L-amino acid supplement (0913445) |
| 091101000BBUQFD | Quest L-Lysine High Potency 1000mg tablets | Other amino acidandnutritional agent preparations |
| 091101000BBNAFD | Solgar L-Lysine 1000mg tablets | Other amino acidandnutritional agent preparations |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The authorisation number above is shown as it appears in the compiled data. It does not follow the usual MHRA PL format, so it should be verified against MHRA records.

<!-- review:begin uk-lf-20261225-l-lysine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For L-Lysine the data hold 9 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 9 |
| Single ingredient or combination | Combination product | 7 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Proprietary compound preparation BNF 0911010 | 5 |
| BNF product | Generic compound preparation BNF 0911010 | 2 |
| BNF product | L-Lysine pdr disc/non ACBS single L-amino acid supplement | 1 |
| BNF product | Pdr disc/non ACBS single L-amino acid supplement (0913445) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 9 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-l-lysine-1 -->

## Safety Considerations

- **Disease associations flagged as potential contraindications** (from the TxGNN knowledge graph, not from product label text): kidney disease (including chronic kidney disease, chronic renal failure and end-stage renal failure), nephrolithiasis and nephrocalcinosis, acute urate nephropathy, hypercalcaemia (including humoral hypercalcaemia of malignancy), sarcoidosis, phosphorus metabolism disorders, heart and cardiovascular disease, digitalis poisoning, ventricular fibrillation, phenylketonuria and other disorders of phenylalanine metabolism, and pyoureter.

No drug interaction data were found. Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score. There are no clinical trials, and the sole publication is unrelated to L-Lysine as a treatment. No mechanistic link could be identified, and the original indication and mechanism are both missing.

**To proceed, the following is needed:**
- Original indication and approved indication text for the UK products (including dosage form), verified against MHRA records
- Mechanism of action data for L-Lysine
- SmPC warnings and contraindications to complete the safety review
- Any primary evidence (preclinical or clinical) linking L-Lysine to gastric motility or gastroparesis
- A review of the kidney, calcium and cardiovascular contraindication signals before any further consideration

<!-- review:begin uk-lic-20261124c-l-lysine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original indication and approved indication text for the UK authorisation (including dosage form), verified against MHRA records" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-l-lysine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "L-Lysine is an essential amino acid marketed in a single-ingredient 1 g tablet," | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Original indication and approved indication text for the UK authorisation (including dosage form), verified against MHRA records" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 9 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 11 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

