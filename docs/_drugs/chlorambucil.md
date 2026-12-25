---
layout: default
title: Chlorambucil
parent: Model Prediction Only (L5)
nav_order: 155
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
monitor_inn: "Chlorambucil"
predicted_indications: ["ALK-positive large B-cell lymphoma", "primary pulmonary lymphoma", "well-differentiated fetal adenocarcinoma of the lung", "pulmonary blastoma", "small cell lung carcinoma"]
description: "Chlorambucil: predicted new indication ALK-positive large B-cell lymphoma (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Chlorambucil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Chlorambucil: ALK-positive large B-cell lymphoma
{: .text-alpha }

## One-Sentence Summary

Chlorambucil is an oral nitrogen mustard alkylating agent, originally used for Hodgkin lymphoma, follicular lymphoma, mature B-cell neoplasms and related haematological cancers.
The TxGNN model predicts it may be effective for **chronic lymphocytic leukaemia/small lymphocytic lymphoma with immunoglobulin heavy chain variable-region (IGHV) gene somatic hypermutation**, a molecular subtype of a disease the drug is already used in.
No clinical trials and **no subtype-specific publications** are currently available for this top prediction, so the support is mainly model-based and indirect.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | ALK-positive large B-cell lymphoma |
| TxGNN Prediction Score | 0.9961 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for chlorambucil: "Chlorambucil, an aromatic nitrogen mustard derivative, is an alkylating agent. Chlorambucil interferes with DNA replication and induces cellular apoptosis via the accumulation of cytosolic p53 and subsequent activation of Bax, an apoptosis promoter." ([DailyMed: Leukeran (chlorambucil) prescribing information, Waylis Therapeutics LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58a3c995-5ad6-465d-8437-5970c9088213), label version 2025-01-08; accessed 2026-11-19.) Based on known information, chlorambucil is a DNA-alkylating nitrogen mustard. Its efficacy in B-cell malignancies is established, and mechanistically it may be applicable to CLL/SLL subtypes.

The predicted indication is a molecular subset of CLL/SLL. This is therefore largely an existing use, or a subtype of one, rather than true repurposing.

The second-ranked prediction, pregerminal centre CLL/SLL (the unmutated IGHV subtype), has the same score and the same rationale. Its single supporting paper (PMID 12577769, 2003) is a review advocating risk-adapted CLL management, not subtype-specific efficacy data.

Other predictions are weaker:
- **Primary pulmonary lymphoma** (rank 4): mostly pulmonary MALT lymphoma, an indolent lymphoma where alkylators are used. It has the most literature (case reports, retrospective series, guidelines), but this is largely indirect.
- **ALK-positive large B-cell lymphoma, well-differentiated fetal adenocarcinoma of the lung, pulmonary blastoma**: model prediction only, with no trials or literature.
- **Acute lymphoblastic leukaemia**: already a listed original indication, and the supplied papers are indirect.
- **Small cell lung carcinoma**: only dated clinical studies and preclinical work, which do not support current use.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for the top-ranked predicted indication or for the other predictions reviewed.

---

## Literature Evidence

There is no literature for the top-ranked indication. The table below lists the most relevant papers for the other predictions. Findings are summarised from titles and abstract excerpts only, so conclusions are limited.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12577769](https://pubmed.ncbi.nlm.nih.gov/12577769/) | 2003 | Review | Ned Tijdschr Geneeskd | Risk-adapted approach to CLL; describes pre-germinal centre (unmutated) and mutated subtypes. Not drug-specific. |
| [36672456](https://pubmed.ncbi.nlm.nih.gov/36672456/) | 2023 | Cohort (retrospective) | Cancers | RESONATE-2 long-term follow-up; ibrutinib was superior to chlorambucil in older untreated CLL/SLL. |
| [3307632](https://pubmed.ncbi.nlm.nih.gov/3307632/) | 1987 | Phase II | Gan To Kagaku Ryoho | Chlorambucil in 8 patients with haematological malignancies; partial remission in 2 CLL, 1 follicular lymphoma and 1 pseudolymphoma of the lung. |
| [19541720](https://pubmed.ncbi.nlm.nih.gov/19541720/) | 2009 | Cohort (retrospective) | Eur Respir J | Clinical features and prognosis of 63 cases of pulmonary MALT lymphoma. |
| [18603558](https://pubmed.ncbi.nlm.nih.gov/18603558/) | 2008 | Guideline | Haematologica | Italian guidelines for primary lung and mediastinal lymphomas. |
| [25452791](https://pubmed.ncbi.nlm.nih.gov/25452791/) | 2015 | Case report/Review | Exp Ther Med | Pulmonary MALT lymphoma case and literature review. |
| [3699123](https://pubmed.ncbi.nlm.nih.gov/3699123/) | 1986 | Case series | Eur J Respir Dis | Primary pulmonary non-Hodgkin lymphoma treated with chlorambucil. |
| [6248988](https://pubmed.ncbi.nlm.nih.gov/6248988/) | 1980 | Case report | Sem Hop | Primary pulmonary lymphosarcoma with 3-year remission on continuous chlorambucil. |
| [2825510](https://pubmed.ncbi.nlm.nih.gov/2825510/) | 1987 | Phase II | Am J Clin Oncol | High-dose chlorambucil in non-small cell lung cancer: no responses and significant toxicity (including seizures). Not recommended. |
| [41025286](https://pubmed.ncbi.nlm.nih.gov/41025286/) | 2026 | Preclinical | Int J Cancer | Chlorambucil-conjugated polyamide targeting STMN1 in small cell lung cancer. |

Two further papers (PMIDs 11250989 and 9000608) describe lung cancer and second malignancies after Hodgkin disease treatment. They concern treatment-related harm, not efficacy.

---

<!-- review:begin uk-lt-20261225-chlorambucil-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Chlorambucil as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01056510](https://clinicaltrials.gov/study/NCT01056510) | A Study of MabThera Added to Bendamustine or Chlorambucil in Patients With Chronic Lymphocytic Leukemia (MaBLe) | Phase 4 | Completed | 357 | Blackpool · Bournemouth · Edinburgh and 8 more site(s) | 2010-03 – 2014-03 |
| [NCT00003421](https://clinicaltrials.gov/study/NCT00003421) | Combination Chemotherapy in Treating Patients With Advanced Hodgkin's Disease | Phase 3 | Completed | 800 | St. James's Hospital · Weston Park Hospital | 1998-06 – 2005-11 |
| [NCT01010061](https://clinicaltrials.gov/study/NCT01010061) | CLL11: A Study of Obinutuzumab (RO5072759 [GA101]) With Chlorambucil in Patients With Previously Untreated Chronic Lymphocytic Leukemia (Stage 1a) | Phase 3 | Completed | 787 | Bournemouth · Cambridge · Canterbury and 8 more site(s) | 2009-12-21 – 2017-08-23 |
| [NCT01998880](https://clinicaltrials.gov/study/NCT01998880) | CLL11: A Study of Rituximab With Chlorambucil or Chlorambucil Alone in Patients With Previously Untreated Chronic Lymphocytic Leukemia (Stage 1b) | Phase 3 | Completed | 787 | Bournemouth · Cambridge · Canterbury and 8 more site(s) | 2009-12-22 – 2017-08-23 |
| [NCT02053610](https://clinicaltrials.gov/study/NCT02053610) | CLL11: A Study of Obinutuzumab (RO5072759 [GA101]) With Chlorambucil in Patients With Previously Untreated Chronic Lymphocytic Leukemia (Stage 2) | Phase 3 | Completed | 787 | Bournemouth · Cambridge · Canterbury and 8 more site(s) | 2009-12-31 – 2017-08-23 |
| [NCT01678430](https://clinicaltrials.gov/study/NCT01678430) | A Trial Looking at Ofatumumab for People With Chronic Lymphocytic Leukaemia Who Cannot Have More Intensive Treatment | Phase 3 | Unknown | 670 | Countess of Chester Hospital · Derriford Hospital · Torbay Hospital and 23 more site(s) | 2011-12 – 2017-12 |
| [NCT02612311](https://clinicaltrials.gov/study/NCT02612311) | Ublituximab + TGR-1202 Compared to Obinutuzumab + Chlorambucil in Participants With Untreated and Previously Treated Chronic Lymphocytic Leukemia | Phase 3 | Terminated | 603 | TG Therapeutics Investigational Trial Site | 2015-11-19 – 2023-02-22 |
| [NCT02475681](https://clinicaltrials.gov/study/NCT02475681) | Acalabrutinib, Obinutuzumab and Chlorambucil in Treatment naïve CLL | Phase 3 | Completed | 535 | Research Site | 2015-06-26 – 2026-09-03 |
| [NCT00006250](https://clinicaltrials.gov/study/NCT00006250) | Combination Chemotherapy in Treating Patients With Newly Diagnosed Stage III or Stage IV Non-Hodgkin's Lymphoma | Phase 3 | Unknown | 500 | Stoke Mandeville Hospital · Basildon University Hospital · Birmingham Heartlands Hospital and 56 more site(s) | 2000-05 |
| [NCT00210353](https://clinicaltrials.gov/study/NCT00210353) | Randomized Trial of Chlorambucil Versus Chlorambucil Plus Rituximab Versus Rituximab in MALT Lymphoma | Phase 3 | Completed | 454 | Aberdeen Royal Infirmary · Heartlands · Victoria Hospital and 23 more site(s) | 2003-01 – 2016-02-17 |
| [NCT00910910](https://clinicaltrials.gov/study/NCT00910910) | Study Of The Effectiveness & Safety Of Lenalidomide Versus Chlorambucil As First Line Therapy For Elderly Patients With B-Cell CLL (The ORIGIN Trial) | Phase 3 | Completed | 450 | Royal Bournemouth General Hospital · St. Bartholomew's and The Royal London Hospital · St George's Healthcare NHS Trust | 2009-10-13 – 2018-05-09 |
| [NCT00748189](https://clinicaltrials.gov/study/NCT00748189) | Ofatumumab + Chlorambucil vs Chlorambucil Monotherapy in Previously Untreated Patients With Chronic Lymphocytic Leukemia | Phase 3 | Terminated | 447 | Novartis Investigative Site | 2008-12-22 – 2018-05-17 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 25 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-chlorambucil-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801010F0AAAAAA | Chlorambucil 2mg tablets | Chlorambucil |
| 0801010F0AAABAB | Chlorambucil 5mg tablets | Chlorambucil |
| 0801010F0BBAAAA | Leukeran 2mg tablets | Chlorambucil |
| 0801010F0BBABAB | Leukeran 5mg tablets | Chlorambucil |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA-approved indications in the SmPC and the BNF.

<!-- review:begin uk-lic-20261106-chlorambucil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation was recorded. Please check the current MHRA-approved indications in the SmPC and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-chlorambucil-1 -->

---

<!-- review:begin uk-lf-20261225-chlorambucil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Chlorambucil the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Chlorambucil | 2 |
| BNF product | Leukeran | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-chlorambucil-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent, nitrogen mustard class) |
| Myelosuppression Risk | High. The knowledge graph lists neutropenia, leukopenia, lymphopenia, thrombocytopenia, anaemia and agranulocytosis as contraindicated conditions, and a 1987 study reports myelosuppression. |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Monitoring Items | Full blood count with differential, liver function and renal function. Please refer to the SmPC for the full schedule. |
| Handling Protection | Must follow local cytotoxic drug handling regulations |

---

## Safety Considerations

Label-based warnings and contraindications are not available in the data compiled for this report.

- **Contraindicated conditions (knowledge graph, not label text)**: epilepsy; thrombocytopenia, neutropenia, leukopenia, lymphopenia, agranulocytosis and anaemia; nephrotic syndrome; interstitial lung disease and pulmonary fibrosis; drug-induced liver injury; and acute leukaemia (including mixed phenotype acute leukaemia). These must be checked against the SmPC.
- **Dose-related neurotoxicity**: seizures and CNS toxicity appeared at high doses in older trials (PMIDs 2825510 and 3179770).
- **Second malignancies**: the Hodgkin disease follow-up studies describe raised risks of secondary cancers, including acute leukaemia, after treatment.
- **Drug interactions** (100 recorded in total; examples):
  - **Major**: deferiprone, samarium (153Sm) lexidronam.
  - **Moderate**: amphotericin B (including lipid formulations), mercaptopurine, chloramphenicol, roflumilast, palifermin, strontium-89 chloride.
  - **Minor**: levofloxacin.
  - Several others are of unknown severity (for example warfarin, prednisolone, prednisone, omeprazole, simvastatin, mesalazine, levothyroxine).

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction is a molecular subtype of CLL/SLL, a disease where chlorambucil is already established, so it adds little new repurposing value. Its evidence is L4 (indirect, with no trials or subtype-specific publications). Chlorambucil has also been displaced as first-line therapy in older CLL patients by agents such as ibrutinib, as the RESONATE-2 data show. The other predictions rest on model scores alone or on dated and preclinical studies. Primary pulmonary lymphoma is the most plausible of them, but its evidence is case-level and retrospective.

**To proceed, the following is needed:**
- Current MHRA SmPC and BNF text, including approved indications, warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data (for example from DrugBank)
- Subtype-specific data on chlorambucil in IGHV-mutated and unmutated CLL/SLL, and review against current NICE guidance
- A focused evidence review for primary pulmonary (MALT) lymphoma if that indication is to be pursued
- A safety monitoring plan covering myelosuppression, neurotoxicity, secondary malignancy and interaction checks

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation was recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Leukeran (chlorambucil) prescribing information, Waylis Therapeutics LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58a3c995-5ad6-465d-8437-5970c9088213) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

