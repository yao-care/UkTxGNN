---
layout: default
title: Melphalan
parent: Model Prediction Only (L5)
nav_order: 390
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Melphalan"
predicted_indications: ["female breast carcinoma", "rectum mucinous adenocarcinoma", "colon mucinous adenocarcinoma", "gallbladder mucinous adenocarcinoma", "cervical mucinous adenocarcinoma", "endometrial mucinous adenocarcinoma"]
description: "Melphalan: predicted new indication Female breast carcinoma (evidence level L5). In the UK: 7 NHSBSA BNF presentation codes"
---

# Melphalan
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

## Melphalan: Female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Melphalan is an alkylating chemotherapy agent, originally used for ovarian cancer.
The TxGNN model predicts it may be effective for **gonadal germ cell tumour**,
with **7 clinical trials** (mostly small, early-phase or mixed-tumour transplant protocols, with melphalan given as part of combination regimens) and **1 publication** (a 1964 paper of limited relevance) currently supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 (one completed Phase 2 trial, but melphalan is part of a combination regimen) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Proceed with Guardrails (research question only) |

---

## Why is This Prediction Reasonable?

Melphalan is a nitrogen mustard DNA alkylating agent. It forms interstrand crosslinks in DNA, which causes cell death in rapidly dividing cells. This description is based on general pharmacological knowledge of the drug class. According to the Mechanism of Action section of the US FDA-approved prescribing information for melphalan: "Melphalan is an alkylating agent of the bischloroethylamine type. As a result, its cytotoxicity appears to be related to the extent of its interstrand cross-linking with DNA, probably by binding at the N 7 position of guanine." ([DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c), label version 2026-09-15; accessed 2026-11-19.)

Ovarian cancer and gonadal germ cell tumours are both tumours arising in the gonads, and germ cell tumours are generally highly chemosensitive to DNA-damaging agents. High-dose melphalan with autologous stem cell rescue has been explored as salvage therapy for relapsed or poor-prognosis disease. This is the only clinical setting in which melphalan has been tested for this indication.

In the available trials, melphalan is usually one component of a multi-drug regimen, so its individual contribution cannot be separated.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00936936](https://clinicaltrials.gov/study/NCT00936936) | Phase 2 | Completed | 64 | Two cycles of high-dose chemotherapy (gemcitabine, docetaxel, melphalan, carboplatin, then ifosfamide, carboplatin, etoposide) for poor-prognosis relapsed germ-cell tumours. The most direct evidence, but melphalan is one component of a combination. |
| [NCT00003425](https://clinicaltrials.gov/study/NCT00003425) | Phase 1/2 | Completed | 25 | Escalating-dose melphalan with autologous stem cell support and amifostine cytoprotection in cancer patients, including solid tumours. |
| [NCT00060255](https://clinicaltrials.gov/study/NCT00060255) | Phase 2 | Completed | 451 | Eight high-dose chemotherapy regimens with autologous transplant for haematological malignancies and selected solid tumours. Germ cell tumours are only a subset. |
| [NCT00638898](https://clinicaltrials.gov/study/NCT00638898) | Phase 1 | Completed | 25 | Pilot of busulfan, melphalan and topotecan followed by autologous stem cell transplant in advanced or recurrent tumours. |
| [NCT00536601](https://clinicaltrials.gov/study/NCT00536601) | N/A | Completed | 174 | Different high-dose chemotherapy regimens, with or without total-body irradiation, before autologous transplant. Not specific to germ cell tumours. |
| [NCT00003926](https://clinicaltrials.gov/study/NCT00003926) | Phase 1 | Terminated | 13 | Focus on the chemoprotectant amifostine with autologous transplant in paediatric solid and brain tumours. Weak relevance to melphalan efficacy. |
| [NCT00002750](https://clinicaltrials.gov/study/NCT00002750) | Phase 1 | Completed | 6 | Intrathecal melphalan for recurrent neoplastic meningitis. Different route and clinical setting. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14151951](https://pubmed.ncbi.nlm.nih.gov/14151951/) | 1964 | Other | Acta Unio Int Contra Cancrum | Study of the effect of hormonal and alkylating drugs on pituitary follicle-stimulating function. No abstract available, and limited direct relevance to germ cell tumour treatment. |

Literature for related ovarian germ cell tumours is limited to a single case report (PMID 9251739, 1997) describing successful mega-dose chemotherapy with peripheral blood progenitor cell rescue in a metastatic ovarian primitive neuroectodermal tumour.

---

<!-- review:begin uk-lt-20261225-melphalan-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Melphalan as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01554852](https://clinicaltrials.gov/study/NCT01554852) | Use of Thalidomide, Lenalidomide, Carfilzomib, Bortezomib and Vorinostat in the Initial Treatment of Newly Diagnosed Multiple Myeloma Patients | Phase 3 | Unknown | 4420 | 112 sites UK wide | 2010-05 – 2022-12 |
| [NCT01704716](https://clinicaltrials.gov/study/NCT01704716) | High Risk Neuroblastoma Study 1 of SIOP-Europe (SIOPEN) | Phase 3 | Completed | 3569 | Aberdeen: Royal Aberdeen Children's Hospital · Royal Belfast Hospital for Sick Children · Birmingham Children's Hospital and 18 more site(s) | 2002-02-01 – 2025-01-30 |
| [NCT00454480](https://clinicaltrials.gov/study/NCT00454480) | Combination Chemotherapy With or Without Gemtuzumab Ozogamicin or Tipifarnib in Treating Patients With Acute Myeloid Leukemia or High-Risk Myelodyspla… | Phase 2/3 | Completed | 2000 | Basingstoke and North Hampshire NHS Foundation Trust · Royal United Hospital · Queen Elizabeth Hospital at University Hospital of Birmingham NHS Trust and 93 more site(s) | 2006-08 |
| [NCT00689936](https://clinicaltrials.gov/study/NCT00689936) | Study to Determine Efficacy and Safety of Lenalidomide Plus Low-dose Dexamethasone Versus Melphalan, Prednisone, Thalidomide in Patients With Previous… | Phase 3 | Completed | 1623 | Gwynedd Hospital · Royal United Hospital · Belfast City Hospital Haematology Department and 14 more site(s) | 2008-08-21 – 2016-07-14 |
| [NCT00002653](https://clinicaltrials.gov/study/NCT00002653) | Combination Chemotherapy With or Without Cyclophosphamide and Prednisone in Treating Older Patients With Multiple Myeloma | Phase 3 | Unknown | 1000 | MRC Myelomatosis Trials Office | 1993-09 |
| [NCT01818752](https://clinicaltrials.gov/study/NCT01818752) | Phase 3 Study of Carfilzomib, Melphalan, Prednisone vs Bortezomib, Melphalan, Prednisone in Newly Diagnosed Multiple Myeloma | Phase 3 | Completed | 955 | Kent and Canterbury Hospital · Maidstone Hospital, Kent Oncology Centre · Northwick Park Hospital and 5 more site(s) | 2013-07-08 – 2016-11-04 |
| [NCT04221035](https://clinicaltrials.gov/study/NCT04221035) | High-Risk Neuroblastoma Study 2 of SIOP-Europa-Neuroblastoma (SIOPEN) | Phase 3 | Recruiting | 800 | Royal Aberdeen Children's Hospital · Royal Belfast Hospital for Sick Children · Birmingham children's Hospital and 15 more site(s) | 2019-11-05 – 2032-11 |
| [NCT00002599](https://clinicaltrials.gov/study/NCT00002599) | Combination Chemotherapy and Interferon Alfa With or Without Bone Marrow or Peripheral Stem Cell Transplantation in Treating Patients With Myeloma | Phase 3 | Unknown | 750 | Leeds Teaching Hospital Trust | 1994-09 |
| [NCT07735637](https://clinicaltrials.gov/study/NCT07735637) | A Phase III, Multicentre Study to Evaluate Consolidation Treatment With AZD0120 Compared With ASCT, in Participants With Newly Diagnosed Multiple Myel… | Phase 3 | Recruiting | 750 | Research Site | 2026-09-24 – 2039-11-17 |
| [NCT02195479](https://clinicaltrials.gov/study/NCT02195479) | A Study of Combination of Daratumumab and Velcade (Bortezomib) Melphalan-Prednisone (DVMP) Compared to Velcade Melphalan-Prednisone (VMP) in Participa… | Phase 3 | Completed | 706 | Birmingham · Cambridge · Colchester and 5 more site(s) | 2014-12-09 – 2024-08-07 |
| [NCT00003603](https://clinicaltrials.gov/study/NCT00003603) | Chemotherapy Plus Steroid Therapy in Treating Patients With Multiple Myeloma | Phase 3 | Unknown | 660 | Hammersmith Hospital | 1998-03 |
| [NCT00003578](https://clinicaltrials.gov/study/NCT00003578) | High Dose Chemotherapy With or Without Bone Marrow Transplantation in Treating Patients With Intermediate- or High-Grade Non-Hodgkin's Lymphoma | Phase 3 | Unknown | 500 | Stoke Mandeville Hospital · Royal United Hospital · City Hospital - Birmingham and 63 more site(s) | 1993-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 38 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-melphalan-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801010S0AAABAB | Melphalan 2mg tablets | Melphalan |
| 0801010S0AAADAD | Melphalan 50mg inj vials | Melphalan |
| 0801010S0AAACAC | Melphalan 5mg tablets | Melphalan |
| 0801010S0BBAAAB | Alkeran 2mg tablets | Melphalan |
| 0801010S0BBADAD | Alkeran 50mg inj vials | Melphalan |
| 0801010S0BBABAC | Alkeran 5mg tablets | Melphalan |
| 0801010S0BCAAAD | Phelinun 50mg pdr and solvent for concentrate for inf vials | Melphalan |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA record, the SmPC and the BNF for the licensed indications.

<!-- review:begin uk-lic-20261106-melphalan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one valid single-ingredient authorisation was recorded. Please check the current MHRA record, the SmPC and the BNF for the licensed indications." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-melphalan-1 -->

---

<!-- review:begin uk-lf-20261225-melphalan-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Melphalan the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 7 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Melphalan | 3 |
| BNF product | Alkeran | 3 |
| BNF product | Phelinun | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-melphalan-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent, nitrogen mustard class) |
| Myelosuppression Risk | High. Bone marrow suppression is the dose-limiting toxicity, and it is more pronounced at high doses requiring stem cell rescue. |
| Emetogenicity Classification | Low to moderate at oral doses; higher with high-dose intravenous regimens |
| Monitoring Items | Full blood count with differential, renal and liver function |
| Handling Protection | Must follow local cytotoxic drug handling regulations |

Please refer to the SmPC warnings and precautions for full detail.

---

## Safety Considerations

- **Conditions flagged in the knowledge graph (not label text):** kidney disease, thrombocytopenia, anaemia (including macrocytic and haemolytic anaemia), leukopenia, agranulocytosis, neutropenia and congenital neutropenia syndromes, interstitial lung disease, pulmonary fibrosis, drug-induced liver injury and vasculitis. These should be checked against the SmPC.
- **Drug interactions:** 100 interactions were recorded. Those listed include moderate interactions with amphotericin B (including the lipid complex, cholesteryl sulfate and liposomal formulations), and minor interactions with cimetidine, levofloxacin, zinc sulfate and zinc gluconate. Several others, including proton pump inhibitors, metformin, vancomycin and prednisone, are of unknown severity.
- Long-term risk of second malignancies, mainly acute leukaemia, is described for alkylating agents in the literature.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (research question only)**

**Rationale:**
There is one completed Phase 2 trial in relapsed germ cell tumours (n=64), but melphalan was part of a multi-drug high-dose regimen and its individual effect cannot be isolated. The remaining trials are small, early-phase or mixed-tumour protocols. Melphalan carries significant myelosuppression risk, so any use should stay within a specialist research or transplant setting. Other predicted indications, such as ovarian primitive germ cell tumour (L3) and female breast carcinoma (L2), have limited or historical evidence. The mucinous adenocarcinoma predictions (rectum, colon, gallbladder, cervix, endometrium), choriocarcinoma of ovary and malignant non-epithelial ovarian tumour are prediction-only (L5) and should be held.

**To proceed, the following is needed:**
- Published results from NCT00936936, including the specific contribution of melphalan and outcomes compared with standard salvage regimens
- Detailed mechanism of action data and the licensed indication text from the MHRA record and SmPC
- A review of the safety profile in this population, including renal function, myelosuppression and secondary malignancy risk
- Confirmation of the formulation and route required (high-dose intravenous melphalan versus the oral 2 mg tablet), since route compatibility has not yet been assessed
- Specialist oncology and NICE guidance review before any clinical use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one valid single-ingredient authorisation was recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism of action data were not available in the data compiled for this report, so this description is based on general pharmacological knowledge of the drug class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

