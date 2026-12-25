---
layout: default
title: Etoposide
parent: Model Prediction Only (L5)
nav_order: 267
evidence_level: L5
indication_count: 10
monitor_inn: "Etoposide"
predicted_indications: ["well-differentiated fetal adenocarcinoma of the lung", "primary pulmonary lymphoma", "pulmonary blastoma", "Ewing sarcoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina", "rhabdomyosarcoma (disease)", "embryonal extrahepatic bile duct rhabdomyosarcoma", "parameningeal embryonal rhabdomyosarcoma", "extrahepatic bile duct rhabdomyosarcoma", "prostate embryonal rhabdomyosarcoma"]
last_modified_at: 2026-11-24
description: "Etoposide: predicted new indication well-differentiated fetal adenocarcinoma of the lung (evidence level L5). In the UK: 12 NHSBSA BNF presentation codes"
---

# Etoposide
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

## Etoposide: topoisomerase II inhibitor → well-differentiated fetal adenocarcinoma of the lung
{: .text-alpha }

## One-Sentence Summary

Etoposide is a topoisomerase II-inhibiting cytotoxic chemotherapy agent.
The TxGNN model predicts it may be effective for **well-differentiated fetal adenocarcinoma of the lung**,
but there are **no registered clinical trials** and only **1 publication** (a case report and review of pulmonary blastoma, not this specific entity) supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | well-differentiated fetal adenocarcinoma of the lung |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for etoposide: "Etoposide causes the induction of DNA strand breaks by an interaction with DNA-topoisomerase II or the formation of free radicals, leading to cell cycle arrest, primarily at the G2 stage of the cell cycle, and cell death." ([DailyMed: Avopef (etoposide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acc1e443-ef7b-486f-a638-710a20e81059), label version 2026-10-07; accessed 2026-11-19.) Etoposide is generally known as a topoisomerase II inhibitor that causes DNA double-strand breaks, and it has established activity in lung malignancies such as small cell lung carcinoma.

Well-differentiated fetal adenocarcinoma is a component of the rare pulmonary blastoma family, so a mechanistic rationale for a DNA-damaging agent is plausible. However, the single retrieved publication describes classic biphasic pulmonary blastoma treated with nedaplatin plus paclitaxel, not etoposide, and not well-differentiated fetal adenocarcinoma as a separate entity. The link therefore remains a model-based hypothesis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

<!-- review:begin uk-lic-20261106-etoposide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "At least one valid single-ingredient licence is recorded for the UK market." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-etoposide-1 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33107372](https://pubmed.ncbi.nlm.nih.gov/33107372/) | 2020 | Case report/Review | J Int Med Res | Classic biphasic pulmonary blastoma managed with lobectomy and adjuvant nedaplatin plus paclitaxel; no standard treatment guidelines exist because of the rarity of the disease |

<!-- review:begin uk-lt-20261225-etoposide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Etoposide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01704716](https://clinicaltrials.gov/study/NCT01704716) | High Risk Neuroblastoma Study 1 of SIOP-Europe (SIOPEN) | Phase 3 | Completed | 3569 | Aberdeen: Royal Aberdeen Children's Hospital · Royal Belfast Hospital for Sick Children · Birmingham Children's Hospital and 18 more site(s) | 2002-02-01 – 2025-01-30 |
| [NCT00002658](https://clinicaltrials.gov/study/NCT00002658) | Combination Chemotherapy, Biological Therapy, and Bone Marrow Transplantation in Treating Patients With Acute Myeloid Leukemia | Phase 3 | Unknown | 2000 | University of Wales College of Medicine | 1994-01 |
| [NCT00003436](https://clinicaltrials.gov/study/NCT00003436) | Combination Chemotherapy With or Without Bone Marrow Transplantation in Treating Children With Acute Myeloid Leukemia | Phase 3 | Completed | 2000 | Christie Hospital N.H.S. Trust | 1998-07 – 2005-12 |
| [NCT00005823](https://clinicaltrials.gov/study/NCT00005823) | Intensive Compared With Nonintensive Chemotherapy in Treating Older Patients With Acute Myeloid Leukemia or Myelodysplastic Syndrome | Phase 3 | Completed | 2000 | Queen Elizabeth Hospital at University of Birmingham · University College Hospital · University Hospital of Wales | 1998-12 – 2007-12 |
| [NCT03067181](https://clinicaltrials.gov/study/NCT03067181) | Active Surveillance, Bleomycin, Etoposide, Carboplatin or Cisplatin in Treating Pediatric and Adult Patients With Germ Cell Tumors | Phase 3 | Recruiting | 1780 | Sheffield Children's Hospital · Addenbrookes Hospital-Medical School · Saint Bartholomew's Hospital and 12 more site(s) | 2017-05-25 – 2027-06-30 |
| [NCT01450761](https://clinicaltrials.gov/study/NCT01450761) | Trial in Extensive-Disease Small Cell Lung Cancer (ED-SCLC) Subjects Comparing Ipilimumab Plus Etoposide and Platinum Therapy to Etoposide and Platinu… | Phase 3 | Completed | 1351 | Local Institution | 2011-12-13 – 2017-05-17 |
| [NCT00678327](https://clinicaltrials.gov/study/NCT00678327) | Fludeoxyglucose F 18-PET/CT Imaging in Assessing Response to Chemotherapy in Patients With Newly Diagnosed Stage II, Stage III, or Stage IV Hodgkin Ly… | Phase 3 | Completed | 1202 | Southampton General Hospital | 2008-08-29 – 2024-05-01 |
| [NCT00002757](https://clinicaltrials.gov/study/NCT00002757) | TITLE:Less Intensive Therapy for Children With Non-Hodgkin's Lymphoma | Phase 3 | Completed | 1148 | Children's Hospital - Sheffield | 2001-06 – 2009-10 |
| [NCT00363415](https://clinicaltrials.gov/study/NCT00363415) | Study of Pemetrexed and Carboplatin Compared With Etoposide Carboplatin to Treat Extensive-Stage Small Cell Lung Cancer | Phase 3 | Completed | 908 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2006-08 – 2008-06 |
| [NCT00006455](https://clinicaltrials.gov/study/NCT00006455) | Combination Chemotherapy in Treating Children With Anaplastic Large Cell Lymphoma (ALCL 99) | Phase 3 | Completed | 885 | Addenbrooke's Hospital | 1999-11-26 – 2020-09-03 |
| [NCT04380636](https://clinicaltrials.gov/study/NCT04380636) | Study of Pembrolizumab With Concurrent Chemoradiation Therapy Followed by Pembrolizumab With or Without Olaparib in Stage III Non-Small Cell Lung Canc… | Phase 3 | Active Not Recruiting | 870 | Weston Park Hospital ( Site 1406) · Guys and St Thomas NHS Foundation Trust ( Site 1410) · University College Hospital NHS Foundation Trust ( Site 1403) and 4 more site(s) | 2020-07-06 – 2029-07-06 |
| [NCT00041210](https://clinicaltrials.gov/study/NCT00041210) | Combination Chemotherapy in Treating Patients With Previously Untreated Advanced Hodgkin's Lymphoma | Phase 3 | Unknown | 850 | Basildon University Hospital · Royal United Hospital · Kent and Canterbury Hospital and 34 more site(s) | 2001-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 117 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-etoposide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801040D0AAABAB | Etoposide 100mg capsules | Etoposide |
| 0801040D0AAAGAG | Etoposide 100mg powder for solution for injection vials | Etoposide |
| 0801040D0AAADAD | Etoposide 100mg/5ml solution for infusion vials | Etoposide |
| 0801040D0AAAEAE | Etoposide 200mg/10ml solution for infusion vials | Etoposide |
| 0801040D0AAAFAF | Etoposide 500mg/25ml solution for infusion vials | Etoposide |
| 0801040D0AAAAAA | Etoposide 50mg capsules | Etoposide |
| 0801040D0BCAAAD | Eposin 100mg/5ml concentrate for solution for infusion vials | Etoposide |
| 0801040D0BCABAF | Eposin 500mg/25ml concentrate for inf vials | Etoposide |
| 0801040D0BDAAAG | Etopophos 100mg powder for solution for injection vials | Etoposide |
| 0801040D0BBABAB | Vepesid 100mg capsules | Etoposide |
| 0801040D0BBADAD | Vepesid 100mg/5ml solution for infusion vials | Etoposide |
| 0801040D0BBAAAA | Vepesid 50mg capsules | Etoposide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-etoposide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Etoposide the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 12 |
| Single ingredient or combination | Single ingredient | 6 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Etoposide | 6 |
| BNF product | Vepesid | 3 |
| BNF product | Eposin | 2 |
| BNF product | Etopophos | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-etoposide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (topoisomerase II inhibitor) |
| Myelosuppression Risk | High; thrombocytopenia, neutropenia and leukopenia are among the recorded concerns |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Monitoring Items | Full blood count with differential, liver and renal function |
| Handling Protection | Follow local cytotoxic drug handling procedures |

## Safety Considerations

- **Conditions of concern:** The data compiled for this report flag thrombocytopenia, neutropenia, agranulocytosis, anaemia, leukopenia, interstitial lung disease, pulmonary fibrosis, impaired renal function, metabolic acidosis and drug-induced liver injury as concerns. These come from relationship data, not from label text, and should be checked against the SmPC.
- **Drug Interactions:** 100 interactions were identified. Those graded moderate include aprepitant, rolapitant, metronomidazole, tinidazole, eliglustat, rosuvastatin and simvastatin. Levofloxacin is graded minor. Several others (for example cimetidine, doxycycline, pantoprazole, morphine) have unknown severity grades.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but no trial or publication directly studies etoposide in this disease. The only cited paper is a single case report of a related tumour treated with other drugs, so the evidence is model prediction only.

**To proceed, the following is needed:**
- Direct clinical or case-series evidence of etoposide-containing regimens in well-differentiated fetal adenocarcinoma of the lung
- Mechanism of action data
- Complete SmPC warnings and contraindications for the UK products
- A myelosuppression and monitoring plan for this rare-tumour setting

<!-- review:begin uk-lic-20261124c-etoposide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Complete SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-etoposide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "At least one valid single-ingredient licence is recorded for the UK market" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Avopef (etoposide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acc1e443-ef7b-486f-a638-710a20e81059) |
| 2026-11-24 | Corrected: "Complete SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

