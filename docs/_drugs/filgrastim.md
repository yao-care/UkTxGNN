---
layout: default
title: Filgrastim
parent: Model Prediction Only (L5)
nav_order: 288
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Filgrastim: predicted new indication Primary release disorder of platelets (evidence level L5). Approved use: Constitutional neutropenia"
monitor_inn: "Filgrastim"
predicted_indications: ["primary release disorder of platelets", "pseudo-von Willebrand disease", "Glanzmann thrombasthenia", "Scott syndrome", "hemorrhagic disorder due to a constitutional thrombocytopenia", "bleeding diathesis due to a collagen receptor defect", "C1 inhibitor deficiency", "serpinopathy with toxic serpin polymerization", "fetal and neonatal alloimmune thrombocytopenia", "platelet-type bleeding disorder"]
---

# Filgrastim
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

## Filgrastim: From Severe Congenital Neutropenia to Primary Release Disorder of Platelets
{: .text-alpha }

## One-Sentence Summary

Filgrastim is a granulocyte colony-stimulating factor (G-CSF), originally used for constitutional and severe congenital neutropenia, cyclic haematopoiesis and chronic familial neutropenia.
The TxGNN model predicts it may be effective for **primary release disorder of platelets**, but this is a model prediction only, with **no clinical trials** and **no publications** supporting this specific indication.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Constitutional neutropenia; severe congenital neutropenia; cyclic haematopoiesis; chronic familial neutropenia |
| Predicted New Indication | Primary release disorder of platelets |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (26 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 26 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for filgrastim: "Colony-stimulating factors are glycoproteins which act on hematopoietic cells by binding to specific cell surface receptors and stimulating proliferation‚ differentiation commitment‚ and some end-cell functional activation. Endogenous G-CSF is a lineage-specific colony-stimulating factor that is produced by monocytes‚ fibroblasts, and endothelial cells." ([DailyMed: Releuko (filgrastim) prescribing information, Amneal Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74e1ec6e-1630-4654-895c-2bd355f939e7), label version 2026-11-10; accessed 2026-11-19.) Based on known pharmacology, filgrastim acts through the G-CSF receptor on neutrophil-lineage progenitors, promoting their proliferation, differentiation and release. Its efficacy in neutropenia is well established.

Primary release disorder of platelets is a qualitative platelet function defect, in which platelets fail to secrete their granule contents. This is not expected to respond to stimulation of the granulocyte lineage. No plausible mechanistic link was identified from the data compiled for this report, and the very high TxGNN score is not backed by any trial or publication.

The same applies to the other top-ranked predictions, which are all inherited bleeding or protein-disorder conditions with no apparent connection to G-CSF signalling:

- Pseudo-von Willebrand disease (score 1.0000)
- Glanzmann thrombasthenia (99.996%)
- Scott syndrome (99.956%)
- Haemorrhagic disorder due to constitutional thrombocytopenia (99.911%). This has only a weak, indirect rationale, since G-CSF mobilises haematopoietic progenitors but is not a recognised thrombopoietic agent.

---

## Clinical Trial Evidence

Currently no clinical trials are registered for the top-ranked predicted indication, primary release disorder of platelets.

For the related, lower-ranked prediction **platelet-type bleeding disorder** (score 0.9969), seven trials were linked. All were graded as having low relevance. They are stem cell transplantation studies in haematological malignancies or marrow failure, in which filgrastim is at most a supportive or mobilisation agent. Their listing under this indication is likely an ontology-mapping artefact.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00296023](https://clinicaltrials.gov/study/NCT00296023) | NA | Completed | 25 | Low-dose allogeneic PBSC transplant in high-risk low-grade haematological malignancies |
| [NCT00004232](https://clinicaltrials.gov/study/NCT00004232) | Phase 1 | Completed | Not stated | CD34-enriched PBSC to augment bone marrow in allogeneic transplant |
| [NCT00054236](https://clinicaltrials.gov/study/NCT00054236) | Phase 1 | Completed | 55 | Multiple cord blood unit transplant after non-myeloablative conditioning |
| [NCT00301912](https://clinicaltrials.gov/study/NCT00301912) | Phase 2 | Withdrawn | 0 | Busulfan/fludarabine preparative therapy; no participants enrolled, so no evidence |
| [NCT00295997](https://clinicaltrials.gov/study/NCT00295997) | NA | Unknown | 35 | Non-myeloablative allogeneic SCT from matched unrelated donors |
| [NCT00080925](https://clinicaltrials.gov/study/NCT00080925) | Phase 1 | Completed | 20 | T-cell depleted reduced-intensity haploidentical SCT |
| [NCT00004904](https://clinicaltrials.gov/study/NCT00004904) | Phase 1 | Completed | Not stated | T-cell depleted partially matched related donor HSCT with CD34 "veto" cells |

---

<!-- review:begin uk-lt-20261225-filgrastim-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Filgrastim as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00030758](https://clinicaltrials.gov/study/NCT00030758) | Filgrastim or Pegfilgrastim in Preventing Neutropenia in Women Receiving Chemotherapy Following Surgery for Breast Cancer | Phase 4 | Unknown | 816 | City Hospital - Birmingham · Sussex Cancer Centre at Royal Sussex County Hospital · Cheltenham General Hospital and 29 more site(s) | 2001-10 |
| [NCT00002658](https://clinicaltrials.gov/study/NCT00002658) | Combination Chemotherapy, Biological Therapy, and Bone Marrow Transplantation in Treating Patients With Acute Myeloid Leukemia | Phase 3 | Unknown | 2000 | University of Wales College of Medicine | 1994-01 |
| [NCT00017095](https://clinicaltrials.gov/study/NCT00017095) | Biomarker (p53 Gene) Analysis and Combination Chemotherapy Followed by Radiation Therapy and Surgery in Treating Women With Large Operable or Locally… | Phase 3 | Completed | 1856 | Northern Centre for Cancer Treatment at Newcastle General Hospital · Royal South Hants Hospital · Ninewells Hospital and Medical School and 2 more site(s) | 2001-03 |
| [NCT00678327](https://clinicaltrials.gov/study/NCT00678327) | Fludeoxyglucose F 18-PET/CT Imaging in Assessing Response to Chemotherapy in Patients With Newly Diagnosed Stage II, Stage III, or Stage IV Hodgkin Ly… | Phase 3 | Completed | 1202 | Southampton General Hospital | 2008-08-29 – 2024-05-01 |
| [NCT03036488](https://clinicaltrials.gov/study/NCT03036488) | Study of Pembrolizumab (MK-3475) Plus Chemotherapy vs Placebo Plus Chemotherapy as Neoadjuvant Therapy and Pembrolizumab vs Placebo as Adjuvant Therap… | Phase 3 | Completed | 1174 | Colchester General Hospital ( Site 1508) · Barts Cancer Institute ( Site 1500) · St George s Hospital ( Site 1516) and 4 more site(s) | 2017-03-07 – 2025-10-14 |
| [NCT00002757](https://clinicaltrials.gov/study/NCT00002757) | TITLE:Less Intensive Therapy for Children With Non-Hodgkin's Lymphoma | Phase 3 | Completed | 1148 | Children's Hospital - Sheffield | 2001-06 – 2009-10 |
| [NCT00002599](https://clinicaltrials.gov/study/NCT00002599) | Combination Chemotherapy and Interferon Alfa With or Without Bone Marrow or Peripheral Stem Cell Transplantation in Treating Patients With Myeloma | Phase 3 | Unknown | 750 | Leeds Teaching Hospital Trust | 1994-09 |
| [NCT00002868](https://clinicaltrials.gov/study/NCT00002868) | Interferon-alfa With or Without Chemotherapy and Peripheral Stem Cell Transplantation in Treating Patients With Newly Diagnosed Chronic Myelogenous Le… | Phase 3 | Completed | 744 | Royal Infirmary | 1997-11-20 |
| [NCT00002755](https://clinicaltrials.gov/study/NCT00002755) | Standard Chemotherapy Compared With High-Dose Combination Chemotherapy and Peripheral Stem Cell Transplantation in Treating Women With Breast Cancer | Phase 3 | Completed | 600 | Addenbrooke's NHS Trust · Cheltenham General Hospital · Royal Devon and Exeter Hospital and 16 more site(s) | 1995-11 – 1999-06 |
| [NCT00049595](https://clinicaltrials.gov/study/NCT00049595) | Comparison of Two Combination Chemotherapy Regimens in Treating Patients With Stage III or Stage IV Hodgkin's Lymphoma | Phase 3 | Completed | 552 | Queen Elizabeth Hospital at University Hospital of Birmingham NHS Trust · Raigmore Hospital · Kent and Canterbury Hospital and 8 more site(s) | 2002-08 |
| [NCT02582697](https://clinicaltrials.gov/study/NCT02582697) | Accelerated v's Standard BEP Chemotherapy for Patients With Intermediate and Poor-risk Metastatic Germ Cell Tumours | Phase 3 | Recruiting | 500 | Cambridge University Hosptial · Royal Preston Hospital, Lancashire · St Bartholomew's Hospital and 7 more site(s) | 2014-02 – 2029-12-31 |
| [NCT00003643](https://clinicaltrials.gov/study/NCT00003643) | Combination Chemotherapy in Treating Men With Germ Cell Cancer | Phase 2/3 | Unknown | 498 | Addenbrooke's Hospital · Gloucestershire Oncology Centre at Cheltenham General Hospital · Leeds Cancer Centre at St. James's University Hospital and 14 more site(s) | 1998-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 38 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-filgrastim-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901060I0AAAPAP | Filgrastim 12million units/0.2ml inj pre-filled syringes | Filgrastim |
| 0901060I0AAALAL | Filgrastim 30million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0AAAAAA | Filgrastim 30million units/1ml solution for injection vials | Filgrastim |
| 0901060I0AAAMAM | Filgrastim 48million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0AAANAN | Filgrastim 48million units/0.8ml inj pre-filled syringes | Filgrastim |
| 0901060I0AAABAB | Filgrastim 48million units/1.6ml inj vials | Filgrastim |
| 0901060I0AAAQAQ | Filgrastim 70million units/0.73ml inj pre-filled syringes | Filgrastim |
| 0901060I0BGACAP | Accofil 12million units/0.2ml inj pre-filled syringes | Filgrastim |
| 0901060I0BGAAAL | Accofil 30million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0BGABAM | Accofil 48million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0BGADAQ | Accofil 70million units/0.73ml inj pre-filled syringes | Filgrastim |
| 0901060I0BBAAAA | Neupogen 30million units/1ml solution for injection vials | Filgrastim |
| 0901060I0BBABAB | Neupogen 48million units/1.6ml solution for injection vials | Filgrastim |
| 0901060I0BBAEAL | Neupogen Singleject 30million units/0.5ml inj pfs | Filgrastim |
| 0901060I0BBAFAM | Neupogen Singleject 48million units/0.5ml inj pfs | Filgrastim |
| 0901060I0BEAAAP | Nivestim 12million units/0.2ml inj pre-filled syringes | Filgrastim |
| 0901060I0BEABAL | Nivestim 30million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0BEACAM | Nivestim 48million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0BCAAAL | Ratiograstim 30million units/0.5ml inj pre-filled syringes | Filgrastim |
| 0901060I0BCABAN | Ratiograstim 48million units/0.8ml inj pre-filled syringes | Filgrastim |

Showing 20 of 26 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register.

<!-- review:begin uk-lic-20261124d-filgrastim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation number above is as listed in the compiled data and does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-filgrastim-1 -->

---

<!-- review:begin uk-lf-20261225-filgrastim-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Filgrastim the data hold 26 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 26 |
| Single ingredient or combination | Combination product | 19 |
| Single ingredient or combination | Single ingredient | 7 |
| BNF product | Filgrastim | 7 |
| BNF product | Accofil | 4 |
| BNF product | Neupogen | 4 |
| BNF product | Nivestim | 3 |
| BNF product | Ratiograstim | 2 |
| BNF product | Tevagrastim | 2 |
| BNF product | 2 further value(s) | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 26 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-filgrastim-1 -->

## Safety Considerations

**Drug Interactions:** The interaction screen returned 100 interacting drugs, all classified as Moderate. Examples shown include:

- Radiopharmaceuticals and radioimmunotherapy: iobenguane (I-131), fludeoxyglucose (18F), ibritumomab tiuxetan, tositumomab, tositumomab (I-131)
- Cytotoxic and antineoplastic agents: paclitaxel, mercaptopurine, trimetrexate, azacitidine, bendamustine, altretamine, arsenic trioxide, asparaginase (*Escherichia coli*), abemaciclib
- Other agents: levamisole, acalabrutinib, aldesleukin, alemtuzumab, avapritinib, belantamab mafodotin

Please refer to the SmPC and BNF for full safety information, including warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (Evidence Level L5). There are no relevant trials or publications, and no plausible mechanism links G-CSF to platelet release disorders. The only trials found for a related platelet indication are transplant studies unrelated to this question.

**To proceed, the following is needed:**
- Confirmed mechanism of action data, and a mechanistic case for G-CSF activity in platelet function disorders
- Preclinical or case-level evidence of any effect on platelet function
- Review of the ontology mapping that linked the transplant trials to platelet bleeding disorders
- Full UK SmPC and BNF safety information (warnings and contraindications), and approved indication text for the listed authorisation
- The PL numbers of the UK products from the MHRA register

<!-- review:begin uk-lic-20261124d-filgrastim-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the marketing authorisation number against the MHRA register" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-filgrastim-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Releuko (filgrastim) prescribing information, Amneal Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74e1ec6e-1630-4654-895c-2bd355f939e7) |
| 2026-11-24 | Corrected: "The authorisation number above is as listed in the compiled data and does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Verification of the marketing authorisation number against the MHRA register" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 26 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

