---
layout: default
title: Trastuzumab
parent: Model Prediction Only (L5)
nav_order: 634
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Trastuzumab"
predicted_indications: ["malignant cutaneous granular cell skin tumor", "ectomesenchymoma", "human herpesvirus 8-related tumor", "middle ear neuroendocrine tumor", "kidney pelvis sarcomatoid transitional cell carcinoma", "prostatic urethra urothelial carcinoma"]
description: "Trastuzumab: predicted new indication Malignant cutaneous granular cell skin tumor (evidence level L5). In the UK: 22 NHSBSA BNF presentation codes"
---

# Trastuzumab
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

## Trastuzumab: Malignant cutaneous granular cell skin tumor
{: .text-alpha }

## One-Sentence Summary

Trastuzumab is a HER2-targeted monoclonal antibody, originally used to treat HER2-positive breast carcinoma.
The prediction is best understood as a receptor-defined subgroup of the already-approved HER2-positive indication rather than a truly novel use.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant cutaneous granular cell skin tumor |
| TxGNN Prediction Score | 0.9948 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (22 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 22 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for trastuzumab: "The HER2 (or c-erbB2) proto-oncogene encodes a transmembrane receptor protein of 185 kDa, which is structurally related to the epidermal growth factor receptor. Trastuzumab products have been shown, in both in vitro assays and in animals, to inhibit the proliferation of human tumor cells that overexpress HER2." ([DailyMed: Ogivri (trastuzumab-dkst) prescribing information, Biocon Biologics Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b6465b44-a6dd-f99c-d009-6851cf05169c), label version 2026-06-26; accessed 2026-11-19.) Based on known information, trastuzumab is an antibody that targets HER2, and its efficacy in HER2-positive breast carcinoma is established.

A subset of progesterone-receptor positive (PR+) breast cancers also overexpress HER2. In these HER2+/hormone receptor-positive tumours, HER2 blockade is already standard care, usually combined with chemotherapy and/or endocrine therapy. The prediction therefore extends the approved indication to a receptor-defined subgroup.

Benefit is expected only in HER2-positive tumours. HER2-negative PR+ tumours are not expected to respond, so HER2 confirmation is essential.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01275677](https://clinicaltrials.gov/study/NCT01275677) | Phase 3 | Completed | 3,270 | Adjuvant chemotherapy with or without trastuzumab in node-positive or high-risk node-negative breast cancer |
| [NCT00194779](https://clinicaltrials.gov/study/NCT00194779) | Phase 2 | Completed | 50 | Neoadjuvant chemotherapy regimen in HER2-positive breast cancer, hormone receptor negative or positive |
| [NCT01750073](https://clinicaltrials.gov/study/NCT01750073) | Phase 2 | Completed | 92 | Neoadjuvant paclitaxel and cyclophosphamide with or without trastuzumab |
| [NCT00134680](https://clinicaltrials.gov/study/NCT00134680) | Phase 2 | Completed | 33 | Letrozole plus trastuzumab in ErbB2-positive, ER and/or PR-positive metastatic breast cancer |
| [NCT02260531](https://clinicaltrials.gov/study/NCT02260531) | Phase 2 | Completed | 36 | Cabozantinib alone or with trastuzumab in breast cancer with brain metastases |
| [NCT04334330](https://clinicaltrials.gov/study/NCT04334330) | Phase 2 | Unknown | 34 | Palbociclib, trastuzumab, pyrotinib and fulvestrant in ER/PR-positive, HER2-positive brain metastases |
| [NCT04886531](https://clinicaltrials.gov/study/NCT04886531) | Phase 2 | Recruiting | 30 | Pre-operative neratinib, endocrine therapy and trastuzumab in ER-positive, HER2-positive cancers |
| [NCT02152943](https://clinicaltrials.gov/study/NCT02152943) | Phase 1 | Completed | 37 | Everolimus, letrozole and trastuzumab in HR+/HER2+ advanced breast cancer and other solid tumours |
| [NCT04629846](https://clinicaltrials.gov/study/NCT04629846) | Phase 3 | Completed | 517 | Pertuzumab biosimilar (QL1209) with trastuzumab and docetaxel in HER2-positive, ER/PR-negative disease |
| [NCT00053339](https://clinicaltrials.gov/study/NCT00053339) | Phase 3 | Withdrawn | 0 | Trastuzumab with or without tamoxifen in HR+/HER2+ breast cancer; no participants enrolled, so no evidence |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16236738](https://pubmed.ncbi.nlm.nih.gov/16236738/) | 2005 | RCT | N Engl J Med | Adjuvant chemotherapy with or without trastuzumab in operable HER2-positive breast cancer (combined analysis of two trials) |
| [32353342](https://pubmed.ncbi.nlm.nih.gov/32353342/) | 2020 | RCT (Phase 2) | Lancet Oncol | monarcHER: abemaciclib plus trastuzumab, with or without fulvestrant, versus trastuzumab plus chemotherapy in HR+/HER2+ advanced breast cancer |
| [27179402](https://pubmed.ncbi.nlm.nih.gov/27179402/) | 2016 | RCT follow-up (Phase 2) | Lancet Oncol | NeoSphere 5-year analysis of neoadjuvant pertuzumab and trastuzumab in HER2-positive breast cancer |
| [26874901](https://pubmed.ncbi.nlm.nih.gov/26874901/) | 2016 | RCT (Phase 3) | Lancet Oncol | ExteNET: neratinib after trastuzumab-based adjuvant therapy in HER2-positive early breast cancer |
| [28945833](https://pubmed.ncbi.nlm.nih.gov/28945833/) | 2017 | RCT (Phase 2) | Ann Oncol | WSG-ADAPT: de-escalation with 12 weeks of neoadjuvant trastuzumab and pertuzumab, with or without paclitaxel |
| [15894097](https://pubmed.ncbi.nlm.nih.gov/15894097/) | 2005 | Meta-analysis | Lancet | EBCTCG overview of chemotherapy and hormonal therapy in early breast cancer: effects on recurrence and 15-year survival |
| [31410192](https://pubmed.ncbi.nlm.nih.gov/31410192/) | 2019 | Cohort/molecular study | Theranostics | Molecular features and trastuzumab responsiveness of ER+/PR+/HER2+ ("triple-positive") breast cancer |
| [35640077](https://pubmed.ncbi.nlm.nih.gov/35640077/) | 2022 | Guideline | J Clin Oncol | ASCO guideline update on systemic therapy for advanced HER2-positive breast cancer |
| [21151204](https://pubmed.ncbi.nlm.nih.gov/21151204/) | 2011 | Review | Nat Rev Clin Oncol | HER2 and hormone receptor-positive breast cancer: combining aromatase inhibitors with anti-HER2 therapy |
| [39631485](https://pubmed.ncbi.nlm.nih.gov/39631485/) | 2024 | Review | Pharmacol Res | Targeted and cytotoxic inhibitors in breast cancer, with management guided by HER2, HR, ER and PR status |

---

<!-- review:begin uk-lt-20261225-trastuzumab-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Trastuzumab as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00490139](https://clinicaltrials.gov/study/NCT00490139) | ALTTO (Adjuvant Lapatinib And/Or Trastuzumab Treatment Optimisation) Study; BIG 2-06/N063D | Phase 3 | Completed | 8381 | Novartis Investigative Site | 2007-05-16 – 2021-07-01 |
| [NCT01358877](https://clinicaltrials.gov/study/NCT01358877) | A Study of Pertuzumab in Addition to Chemotherapy and Trastuzumab as Adjuvant Therapy in Participants With Human Epidermal Growth Receptor 2 (HER2)-Po… | Phase 3 | Completed | 4804 | Royal Berkshire Hospital · Velindre Cancer Centre · Cheltenham General Hospital and 22 more site(s) | 2011-11-08 – 2024-11-28 |
| [NCT00712140](https://clinicaltrials.gov/study/NCT00712140) | Trastuzumab in Treating Women With HER2-Positive Early Breast Cancer | Phase 3 | Unknown | 4000 | Addenbrooke's Hospital · Cumberland Infirmary · Derbyshire Royal Infirmary and 8 more site(s) | 2007-10 |
| [NCT00625898](https://clinicaltrials.gov/study/NCT00625898) | BETH Study: Treatment of HER2 Positive Breast Cancer With Chemotherapy Plus Trastuzumab vs Chemotherapy Plus Trastuzumab Plus Bevacizumab | Phase 3 | Terminated | 3509 | Royal Bournemouth Hospital · Bristol Hematology - Oncology Centre · Ipswich Hospital and 4 more site(s) | 2008-04 – 2014-07 |
| [NCT01702571](https://clinicaltrials.gov/study/NCT01702571) | A Study of Trastuzumab Emtansine in Participants With Human Epidermal Growth Factor Receptor 2 (HER2)-Positive Breast Cancer Who Have Received Prior A… | Phase 3 | Completed | 2185 | Aberdeen Royal Infirmary · University Hospital Birmingham Queen Elizabeth Hospital · Kent & Canterbury Hospital and 26 more site(s) | 2012-11-27 – 2020-07-31 |
| [NCT01966471](https://clinicaltrials.gov/study/NCT01966471) | A Study of Trastuzumab Emtansine (Kadcyla) Plus Pertuzumab (Perjeta) Following Anthracyclines in Comparison With Trastuzumab (Herceptin) Plus Pertuzum… | Phase 3 | Completed | 1846 | Velindre Cancer Centre; Oncology Dept · Cheltenham General Hospital; Gloucestershire Oncology Centre · Royal Cornwall Hospital; Dept of Clinical Oncology and 19 more site(s) | 2014-01-31 – 2021-06-04 |
| [NCT01772472](https://clinicaltrials.gov/study/NCT01772472) | A Study of Trastuzumab Emtansine Versus Trastuzumab as Adjuvant Therapy in Patients With HER2-Positive Breast Cancer Who Have Residual Tumor in the Br… | Phase 3 | Completed | 1486 | University Hospital Birmingham The Cancer Centre, Queen Elizabeth Hospital · Bradford Royal Infirmary · Bristol Haematology and Oncology centre and 11 more site(s) | 2013-04-03 – 2024-05-23 |
| [NCT01572038](https://clinicaltrials.gov/study/NCT01572038) | A Study of Pertuzumab in Combination With Trastuzumab (Herceptin) and a Taxane in First-Line Treatment in Participants With Human Epidermal Growth Fac… | Phase 3 | Completed | 1436 | Royal United Hospital; Oncology Department · City Hospital NHS Trust · Bristol Haematology and Oncology Centre and 28 more site(s) | 2012-06-01 – 2019-09-20 |
| [NCT04873362](https://clinicaltrials.gov/study/NCT04873362) | A Study Evaluating the Efficacy and Safety of Adjuvant Atezolizumab or Placebo and Trastuzumab Emtansine for Participants With HER2-Positive Breast Ca… | Phase 3 | Active Not Recruiting | 1188 | Blackpool Victoria Hospital · Royal Sussex County Hospital · Addenbrookes Hospital and 9 more site(s) | 2021-05-04 – 2034-10-02 |
| [NCT04784715](https://clinicaltrials.gov/study/NCT04784715) | Trastuzumab Deruxtecan (T-DXd) With or Without Pertuzumab Versus Taxane, Trastuzumab and Pertuzumab in HER2-positive Metastatic Breast Cancer (DESTINY… | Phase 3 | Active Not Recruiting | 1157 | Research Site | 2021-04-26 – 2029-12-31 |
| [NCT01120184](https://clinicaltrials.gov/study/NCT01120184) | A Study of Trastuzumab Emtansine (T-DM1) Plus Pertuzumab/Pertuzumab Placebo Versus Trastuzumab [Herceptin] Plus a Taxane in Participants With Metastat… | Phase 3 | Completed | 1095 | Bristol Haematology and Oncology centre · Cambridge University Hospitals NHS Foundation Trust · Royal Cornwall Hospital; Dept of Clinical Oncology and 13 more site(s) | 2010-07-31 – 2016-09-16 |
| [NCT05615818](https://clinicaltrials.gov/study/NCT05615818) | Personalized Medicine for Advanced Biliary Cancer Patients | Phase 3 | Recruiting | 1060 | Queen Elizabeth Hospital · Bristol Haematology and Oncology Centre · Cambridge Addenbrooke's Hospital and 15 more site(s) | 2024-07-18 – 2029-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 117 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-trastuzumab-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801050ADAAAAAA | Trastuzumab 150mg powder for solution for infusion vials | Trastuzumab |
| 0801050ADAAAEAE | Trastuzumab 420mg powder for solution for infusion vials | Trastuzumab |
| 0801050ADAAABAB | Trastuzumab 600mg/5ml solution for injection vials | Trastuzumab |
| 0801050ADAAAFAF | Trastuzumab 60mg powder for solution for infusion vials | Trastuzumab |
| 0801050ADBBAAAA | Herceptin 150mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBBABAB | Herceptin 600mg/5ml solution for injection vials | Trastuzumab |
| 0801050ADBEAAAA | Herzuma 150mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBEABAE | Herzuma 420mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBCAAAC | Kadcyla 100mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBCABAD | Kadcyla 160mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBFAAAA | Kanjinti 150mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBFABAE | Kanjinti 420mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBIABAA | Ogivri 150mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBIAAAE | Ogivri 420mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBDAAAA | Ontruzant 150mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADAAACAC | Trastuzumab emtansine 100mg inf vials | Trastuzumab |
| 0801050ADAAADAD | Trastuzumab emtansine 160mg inf vials | Trastuzumab |
| 0801050ADBGAAAA | Trazimera 150mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBGABAE | Trazimera 420mg pdr for concentrate for inf vials | Trastuzumab |
| 0801050ADBHAAAA | Zercepac 150mg pdr for concentrate for inf vials | Trastuzumab |

Showing 20 of 22 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown appears to be a BNF-style code (BNF section 8.1.5, monoclonal antibodies) rather than an MHRA PL number.

<!-- review:begin uk-lic-20261106-trastuzumab-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One authorisation is recorded, and it is a valid single-ingredient product. The identifier shown appears to be a BNF-style code (BNF section 8.1.5, monoclonal antibodies) rather than an MHRA PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-trastuzumab-1 -->

---

<!-- review:begin uk-lf-20261225-trastuzumab-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Trastuzumab the data hold 22 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 22 |
| Single ingredient or combination | Combination product | 18 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Trastuzumab | 6 |
| BNF product | Zercepac | 3 |
| BNF product | Herceptin | 2 |
| BNF product | Herzuma | 2 |
| BNF product | Kadcyla | 2 |
| BNF product | Kanjinti | 2 |
| BNF product | 3 further value(s) | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 22 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-trastuzumab-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (HER2-directed monoclonal antibody) |
| Myelosuppression Risk | Low as monotherapy; haematological toxicity is mainly driven by concomitant chemotherapy |
| Emetogenicity Classification | Low |
| Monitoring Items | Cardiac function (LVEF) before and during treatment; FBC and liver and renal function when given with chemotherapy. Cardiotoxicity is discussed in the literature (PMID 17687157) |
| Handling Protection | Please refer to the SmPC warnings and precautions |

---

## Safety Considerations

- **Drug Interactions**: 94 interactions were recorded in total. Examples at **Major** level include deferiprone, samarium (153Sm) lexidronam, adalimumab and baricitinib. Examples at **Moderate** level include paclitaxel, warfarin, zidovudine, chloramphenicol, azathioprine, alemtuzumab and anakinra.

Label warnings and contraindications were not available in the data compiled for this report. Please refer to the SmPC and BNF for these, and report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
A large completed Phase 3 randomised adjuvant trial (n=3,270) and pivotal published RCTs support trastuzumab-based therapy in HER2-positive breast cancer, including hormone receptor-positive disease. The prediction extends the approved indication to a receptor-defined subgroup, so benefit depends on confirmed HER2 positivity.

**To proceed, the following is needed:**
- Mandatory HER2 confirmation before treatment, as HER2-negative PR+ tumours are not expected to respond
- Full SmPC and BNF review of warnings and contraindications, which were not available here
- Cardiac function monitoring plan (baseline and periodic LVEF)
- Mechanism of action data to complete the mechanistic analysis
- Confirmation of the MHRA authorisation details, including product name, dosage form and approved indication text
- Clarification of the interaction profile for commonly combined agents, particularly paclitaxel and warfarin

---

## Other Predicted Indications (Brief Notes)

| Predicted Indication | Evidence Level | Decision | Comment |
|------|------|------|------|
| Progesterone-receptor negative breast cancer | L1 | Proceed with Guardrails | Applies to HER2-positive, HR-negative disease only; triple-negative tumours lack the target |
| Breast tumour, luminal A or B | L1 | Proceed with Guardrails | Benefit limited to HER2-positive luminal B; HER2 confirmation mandatory |
| Normal breast-like subtype of breast carcinoma | L4 | Hold | Typically HER2-low or negative; the only trial uses a different molecule and is not yet recruiting |
| Malignant cutaneous granular cell skin tumour, ectomesenchymoma, HHV-8-related tumour, middle ear neuroendocrine tumour | L5 | Hold | Prediction only, with no supporting trials or literature |
| Kidney pelvis sarcomatoid transitional cell carcinoma, prostatic urethra urothelial carcinoma | L5 | Research Question | HER2 is expressed in some urothelial carcinomas, so HER2 testing and biomarker-selected study would come first |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One authorisation is recorded, and it is a valid single-ingredient product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ogivri (trastuzumab-dkst) prescribing information, Biocon Biologics Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b6465b44-a6dd-f99c-d009-6851cf05169c) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 22 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

