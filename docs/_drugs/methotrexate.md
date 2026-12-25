---
layout: default
title: Methotrexate
parent: Model Prediction Only (L5)
nav_order: 401
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "Methotrexate"
predicted_indications: ["pulmonary blastoma", "primary pulmonary lymphoma", "well-differentiated fetal adenocarcinoma of the lung", "Hodgkins lymphoma", "rhabdomyosarcoma (disease)", "parameningeal embryonal rhabdomyosarcoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina"]
description: "Methotrexate: predicted new indication Pulmonary blastoma (evidence level L5). In the UK: 152 NHSBSA BNF presentation codes"
---

# Methotrexate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Methotrexate: Pulmonary blastoma
{: .text-alpha }

## One-Sentence Summary

Methotrexate is an antifolate medicine originally used for acute lymphoblastic leukaemia, rheumatoid arthritis, psoriasis, mycosis fungoides and non-Hodgkin lymphoma.
The TxGNN model predicts it may be effective for **pulmonary blastoma** (top-ranked prediction), but **no clinical trials and no publications** were found for this specific condition, so the prediction rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary blastoma |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (152 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 152 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for methotrexate: "Methotrexate inhibits dihydrofolic acid reductase. Dihydrofolates must be reduced to tetrahydrofolates by this enzyme before they can be utilized as carriers of one-carbon groups in the synthesis of purine nucleotides and thymidylate." ([DailyMed: Jylamvo (methotrexate) prescribing information, SHORLA ONCOLOGY INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=96e931f5-51ae-4bdf-a441-bb0dd26d4c0e), label version 2026-11-05; accessed 2026-11-19.) Methotrexate is generally known as an antifolate that inhibits dihydrofolate reductase (DHFR) and so interferes with DNA synthesis in rapidly dividing cells. It is already used in several haematological and other malignancies, which is why a model that learns from drug-disease networks may extend it to other tumours.

For pulmonary blastoma specifically, the data do not support a specific link. The score appears to reflect a general "antiproliferative drug, malignant lung tumour" signal. Pulmonary blastoma is a very rare lung tumour, and no trials or publications were retrieved.

Other predictions in the same list have more supporting material and may be better starting points for further work:

- **Hodgkin lymphoma** (score 0.9932, evidence level L3): methotrexate-containing VBM (vinblastine, bleomycin, methotrexate) chemotherapy has been used in early-stage disease. However, most of the 44 listed trials are mixed haematological studies in which methotrexate is a supportive or backbone drug, for example graft-versus-host disease prophylaxis.
- **Rhabdomyosarcoma** (score 0.9925, evidence level L3): a phase 2 trial of high-dose methotrexate in children and adolescents with high-risk disease (PMID 9329466) is the closest direct evidence, but it is old and there are no phase 3 data.
- **Primary pulmonary lymphoma** (score 0.9945, evidence level L4): methotrexate is already used in non-Hodgkin lymphoma, so applicability is plausible, but the retrieved literature is mostly case reports and reviews, with no pulmonary-specific trial.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for pulmonary blastoma.

---

## Literature Evidence

Currently no related literature available for pulmonary blastoma.

---

<!-- review:begin uk-lt-20261225-methotrexate-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Methotrexate as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02187055](https://clinicaltrials.gov/study/NCT02187055) | An Efficacy And Safety Study Evaluating Tofacitinib With And Without Methotrexate Compared To Adalimumab With Methotrexate | Phase 4 | Completed | 1152 | The Dudley Group NHS Foundation Trust · The Royal Wolverhamptons NHS Trust · The Leeds Teaching Hospitals NHS Trust and 2 more site(s) | 2014-08 – 2016-12 |
| [NCT00420927](https://clinicaltrials.gov/study/NCT00420927) | Study of the Optimal Protocol for Methotrexate and Adalimumab Combination Therapy in Early Rheumatoid Arthritis | Phase 4 | Completed | 1032 | Site Reference ID/Investigator# 4012 · Site Reference ID/Investigator# 8495 · Site Reference ID/Investigator# 4048 and 5 more site(s) | 2006-12 – 2010-07 |
| [NCT01500278](https://clinicaltrials.gov/study/NCT01500278) | Study to Assess the Short- and Long-term Efficacy of Certolizumab Pegol Plus Methotrexate Compared to Adalimumab Plus Methotrexate in Subjects With Mo… | Phase 4 | Completed | 915 | 86 · 78 · 59 and 5 more site(s) | 2011-12 – 2016-01 |
| [NCT00565409](https://clinicaltrials.gov/study/NCT00565409) | Study Comparing Etanercept in Combination With Methotrexate in Subjects With Rheumatoid Arthritis | Phase 4 | Completed | 834 | Pfizer Investigational Site | 2008-03 – 2011-05 |
| [NCT02831855](https://clinicaltrials.gov/study/NCT02831855) | Methotrexate Withdrawal Study of Tofacitinib Modified Release Formulation in Subjects With Rheumatoid Arthritis | Phase 4 | Completed | 694 | Countess of Chester Hospital NHS Foundation Trust · Pharmacy (dispensary) · Hampshire Hospitals NHS Foundation Trust and 8 more site(s) | 2016-09-01 – 2018-12-17 |
| [NCT01059773](https://clinicaltrials.gov/study/NCT01059773) | A Safety and Efficacy Study of Ustekinumab in Patients With Plaque Psoriasis Who Have Had an Inadequate Response to Methotrexate | Phase 4 | Completed | 490 | Aberdeen · Cardiff · Craigavon and 4 more site(s) | 2009-10 – 2011-08 |
| [NCT01661140](https://clinicaltrials.gov/study/NCT01661140) | A Study of RoActemra/Actemra (Tocilizumab) in Combination With Methotrexate in Patients With Severe Active Rheumatoid Arthritis, Comparing Tapering Ve… | Phase 4 | Terminated | 427 | Aberdeen · Abergavenny · Ashford and 60 more site(s) | 2012-09 – 2015-02 |
| [NCT02814175](https://clinicaltrials.gov/study/NCT02814175) | A Study of Subjects With Psoriatic Arthritis to Investigate the Effectiveness of Adalimumab Introduction Compared With Methotrexate Dose Escalation (C… | Phase 4 | Completed | 246 | Royal National Hosp for Rheuma /ID# 152767 · Western General Hospital /ID# 155195 · Altnagelvin Area Hospital /ID# 152766 and 2 more site(s) | 2016-08-05 – 2020-03-19 |
| [NCT03739853](https://clinicaltrials.gov/study/NCT03739853) | Severe Psoriatic Arthritis - Early intervEntion to Control Disease: the SPEED Trial | Phase 4 | Completed | 192 | Oxford University Hospitals NHS Trust | 2019-05-14 – 2024-10-31 |
| [NCT00706797](https://clinicaltrials.gov/study/NCT00706797) | Study Evaluating Efficacy / Safety of Etanercept + Methotrexate Compared to Usual Treatment in Moderate RA Subjects | Phase 4 | Terminated | 141 | Cambridge · Birmingham · Aintree and 2 more site(s) | 2008-09 – 2010-05 |
| [NCT02433184](https://clinicaltrials.gov/study/NCT02433184) | Very Early Versus Delayed Etanercept in Patients With RA | Phase 4 | Completed | 120 | Institute of Rheumatic & Musculoskeletal Medicine, Chapel Allerton Hospital | 2011-07 – 2019-07 |
| [NCT01308255](https://clinicaltrials.gov/study/NCT01308255) | Infliximab as Induction Therapy in Early Rheumatoid Arthritis (IDEA) | Phase 4 | Completed | 112 | Chapel Allerton Hospital | 2006-09 – 2011-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 110 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-methotrexate-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001030U0AAACAC | Methotrexate 10mg tablets | Methotrexate |
| 1001030U0AACECE | Methotrexate 10mg/0.2ml inj pre-filled disposable devices | Methotrexate |
| 1001030U0AABFBF | Methotrexate 10mg/0.2ml inj pre-filled syringes | Methotrexate |
| 0801030P0AAFNFN | Methotrexate 10mg/0.4ml inj pre-filled disposable devices | Methotrexate |
| 0801030P0AAFHFH | Methotrexate 10mg/0.4ml inj pre-filled syringes | Methotrexate |
| 1001030U0AABBBB | Methotrexate 10mg/1ml inj pre-filled syringes | Methotrexate |
| 1001030U0AAAHAH | Methotrexate 10mg/5ml oral liquid | Methotrexate |
| 1001030U0AACDCD | Methotrexate 12.5mg/0.25ml inj pre-filled disposable devices | Methotrexate |
| 1001030U0AABKBK | Methotrexate 12.5mg/0.25ml inj pre-filled syringes | Methotrexate |
| 0801030P0AAFPFP | Methotrexate 12.5mg/0.5ml inj pre-filled disposable devices | Methotrexate |
| 0801030P0AAFJFJ | Methotrexate 12.5mg/0.5ml inj pre-filled syringes | Methotrexate |
| 1001030U0AAAKAK | Methotrexate 12.5mg/5ml oral liquid | Methotrexate |
| 1001030U0AAASAS | Methotrexate 12mg/5ml oral liquid | Methotrexate |
| 1001030U0AACCCC | Methotrexate 15mg/0.3ml inj pre-filled disposable devices | Methotrexate |
| 1001030U0AABGBG | Methotrexate 15mg/0.3ml inj pre-filled syringes | Methotrexate |
| 0801030P0AAFQFQ | Methotrexate 15mg/0.6ml inj pre-filled disposable devices | Methotrexate |
| 0801030P0AAFKFK | Methotrexate 15mg/0.6ml inj pre-filled syringes | Methotrexate |
| 1001030U0AABCBC | Methotrexate 15mg/1.5ml inj pre-filled syringes | Methotrexate |
| 1001030U0AAARAR | Methotrexate 15mg/5ml oral liquid | Methotrexate |
| 1001030U0AABVBV | Methotrexate 17.5mg/0.35ml inj pre-filled disposable devices | Methotrexate |

Showing 20 of 152 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is as recorded in the data and is not in the usual PL number format, so it should be verified against the MHRA register. Please check the current SmPC and BNF for the authorised indications and dosing.

<!-- review:begin uk-lic-20261106-methotrexate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is recorded, and it is currently valid. The identifier shown is as recorded in the data and is not in the usual PL number format, so it should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-methotrexate-1 -->

---

<!-- review:begin uk-lf-20261225-methotrexate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Methotrexate the data hold 152 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 105 |
| BNF chapter | Malignant Disease and Immunosuppression | 47 |
| Single ingredient or combination | Single ingredient | 82 |
| Single ingredient or combination | Combination product | 70 |
| BNF product | Methotrexate (Rheumatism) | 51 |
| BNF product | Methotrexate | 31 |
| BNF product | Metoject (Rheumatism) | 25 |
| BNF product | Methofill (Rheumatism) | 20 |
| BNF product | Nordimet | 8 |
| BNF product | Zlatal | 8 |
| BNF product | 3 further value(s) | 9 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 152 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-methotrexate-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antimetabolite, antifolate class) |
| Myelosuppression Risk | Please refer to the SmPC warnings and precautions (the knowledge graph lists leukopenia, thrombocytopenia and anaemia as contraindicated conditions, which is consistent with a marrow-suppression risk) |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Monitoring Items | Please refer to the SmPC warnings and precautions (typically FBC, liver and renal function) |
| Handling Protection | Please refer to the SmPC warnings and precautions; follow local cytotoxic drug handling policy |

---

## Safety Considerations

- **Contraindicated conditions (knowledge graph, not label text):** liver failure, liver disease, kidney disease, gallbladder disease, thrombocytopenia, leukopenia, anaemia (including macrocytic anaemia), peptic ulcer disease and gastric ulcer, ulcerative colitis, inflammatory bowel disease, stomatitis, interstitial lung disease, pulmonary fibrosis (including postinflammatory), immune system disease, substance abuse/dependence, and pyoureter. These come from drug-disease network edges and must be checked against the SmPC.
- **Drug interactions:** 100 interactions were recorded. The examples listed in the data compiled include the following.
  - **Major:** rabeprazole, amoxicillin, acetylsalicylic acid.
  - **Moderate:** acarbose, doxycycline, tetracycline, clarithromycin, hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide, mesalazine, balsalazide, pioglitazone, amphotericin B, bupropion, chenodeoxycholic acid.
  - **Minor:** potassium citrate.
- **Literature signal:** methotrexate-associated lymphoproliferative disorders have been reported in patients treated for rheumatoid arthritis.

Label warnings and contraindications were not available in the data compiled. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The pulmonary blastoma prediction has a high model score (0.9945) but no trials, no publications and no mechanistic evidence specific to this tumour (evidence level L5). Methotrexate is also a high-toxicity cytotoxic drug, so a prediction alone is not enough to justify progression.

**To proceed, the following is needed:**
- Detailed mechanism of action data for methotrexate, and a tumour-specific rationale for pulmonary blastoma.
- A targeted literature search, including case series, for methotrexate in pulmonary blastoma.
- SmPC and BNF warnings, contraindications and approved indication text for the UK products (these are currently missing).
- Consideration of whether Hodgkin lymphoma or rhabdomyosarcoma, which have more supporting evidence, should be prioritised over this prediction.

<!-- review:begin uk-lic-20261124c-methotrexate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "SmPC and BNF warnings, contraindications and approved indication text for the UK authorisation (these are currently missing)." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-methotrexate-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is recorded, and it is currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Jylamvo (methotrexate) prescribing information, SHORLA ONCOLOGY INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=96e931f5-51ae-4bdf-a441-bb0dd26d4c0e) |
| 2026-11-24 | Corrected: "SmPC and BNF warnings, contraindications and approved indication text for the UK authorisation (these are currently missing)." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 152 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

