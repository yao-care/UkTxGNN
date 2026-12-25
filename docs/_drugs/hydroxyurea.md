---
layout: default
title: Hydroxyurea
parent: Model Prediction Only (L5)
nav_order: 328
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Hydroxyurea"
predicted_indications: ["female breast carcinoma", "sickle cell-hemoglobin E disease syndrome", "cervical adenosarcoma", "colon mucinous adenocarcinoma", "rectum mucinous adenocarcinoma", "gallbladder mucinous adenocarcinoma"]
description: "Hydroxyurea: predicted new indication Female breast carcinoma (evidence level L5). In the UK: 12 NHSBSA BNF presentation codes"
---

# Hydroxyurea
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

## Hydroxyurea: Female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Hydroxyurea is an antineoplastic and fetal haemoglobin-inducing drug, originally used for conditions such as melanoma, ovarian cancer and sickle cell anaemia.
The TxGNN model predicts it may be effective for **female breast carcinoma**, but there are **no registered clinical trials** and the **20 publications** retrieved are almost entirely preclinical or not breast-specific.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 (preclinical and mechanistic studies only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for hydroxyurea: "The precise mechanism by which hydroxyurea produces its cytotoxic and cytoreductive effects is not known. However, various studies support the hypothesis that hydroxyurea causes an immediate inhibition of DNA synthesis by acting as a ribonucleotide reductase inhibitor, without interfering with the synthesis of ribonucleic acid or of protein." ([DailyMed: Xromi (hydroxyurea) prescribing information, Nova Laboratories, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4b37d336-86da-4363-aef1-34a7d3ba973b), label version 2026-02-02; accessed 2026-11-19.) From published knowledge, hydroxyurea inhibits ribonucleotide reductase, which depletes the deoxyribonucleotide (dNTP) pool and causes replication stress in dividing cells. This is the basis of its use in cancers and myeloproliferative conditions.

Several preclinical papers use hydroxyurea as a replication-stress tool compound in breast and ovarian cancer cells. These include work on RPA2 hyperphosphorylation and DNA repair, valproic acid sensitisation, and ATR inhibition. They suggest breast cancer cells may be vulnerable to replication stress, which makes the prediction biologically plausible.

However, these studies do not show that hydroxyurea is an effective breast cancer therapy. The older clinical studies (1991–1992) were phase 1 combination regimens in mixed solid tumours, not breast-specific. The very high TxGNN score is a computational prediction and is not clinical evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No randomised trials or breast-specific clinical studies were found. The most relevant items are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38211596](https://pubmed.ncbi.nlm.nih.gov/38211596/) | 2024 | In-silico/Preclinical | Drug Research | Designed hydroxyurea–lipid conjugates to improve cellular uptake in breast cancer, targeting the PI3K/AKT/mTOR pathway |
| [28837865](https://pubmed.ncbi.nlm.nih.gov/28837865/) | 2017 | Preclinical | DNA Repair | Valproic acid sensitised breast cancer cells to hydroxyurea by inhibiting RPA2 hyperphosphorylation-mediated DNA repair |
| [32795962](https://pubmed.ncbi.nlm.nih.gov/32795962/) | 2020 | Preclinical | DNA Repair | A valproic acid analogue influenced RPA2-mediated DNA repair in breast carcinoma cells; hydroxyurea used as the sensitising agent |
| [21730979](https://pubmed.ncbi.nlm.nih.gov/21730979/) | 2011 | Preclinical | Br J Cancer | Identified the ATR inhibitor NU6027 in breast and ovarian cancer cell lines |
| [25814515](https://pubmed.ncbi.nlm.nih.gov/25814515/) | 2015 | Preclinical | Mol Pharmacol | A novel ribonucleotide reductase inhibitor (COH29) inhibited DNA repair in BRCA1-defective breast cancer cells, with hydroxyurea as a reference RNR inhibitor |
| [1957839](https://pubmed.ncbi.nlm.nih.gov/1957839/) | 1991 | Phase 1 | Am J Clin Oncol | Sequential 5-FU/leucovorin then hydroxyurea in 20 patients with advanced gastrointestinal and breast cancers (not breast-specific) |
| [1733549](https://pubmed.ncbi.nlm.nih.gov/1733549/) | 1992 | Phase 1/2 | Cancer Chemother Pharmacol | 5-FU, leucovorin, hydroxyurea and cisplatin with radiotherapy in mixed advanced solid tumours |
| [30159181](https://pubmed.ncbi.nlm.nih.gov/30159181/) | 2018 | Case report | Case Rep Hematol | Management of coexisting breast cancer and essential thrombocythaemia |
| [34661718](https://pubmed.ncbi.nlm.nih.gov/34661718/) | 2022 | Preclinical | Naunyn-Schmiedeberg's Arch Pharmacol | Hydroxyurea-loaded nanoparticles showed pH-dependent release and cell cycle arrest in vitro |

---

<!-- review:begin uk-lt-20261225-hydroxyurea-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Hydroxyurea as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00005823](https://clinicaltrials.gov/study/NCT00005823) | Intensive Compared With Nonintensive Chemotherapy in Treating Older Patients With Acute Myeloid Leukemia or Myelodysplastic Syndrome | Phase 3 | Completed | 2000 | Queen Elizabeth Hospital at University of Birmingham · University College Hospital · University Hospital of Wales | 1998-12 – 2007-12 |
| [NCT00002869](https://clinicaltrials.gov/study/NCT00002869) | Interferon Alfa in Treating Patients With Newly Diagnosed Chronic Myelogenous Leukemia | Phase 3 | Unknown | 800 | Western General Hospital | 1995-04 |
| [NCT00002868](https://clinicaltrials.gov/study/NCT00002868) | Interferon-alfa With or Without Chemotherapy and Peripheral Stem Cell Transplantation in Treating Patients With Newly Diagnosed Chronic Myelogenous Le… | Phase 3 | Completed | 744 | Royal Infirmary | 1997-11-20 |
| [NCT04116502](https://clinicaltrials.gov/study/NCT04116502) | MITHRIDATE: Ruxolitinib Versus Hydroxycarbamide or Interferon as First Line Therapy in High Risk Polycythemia Vera | Phase 3 | Recruiting | 586 | Aberdeen Royal Infirmary · Royal United Hospital · Belfast City Hospital and 52 more site(s) | 2019-10-25 – 2030-04-01 |
| [NCT06456346](https://clinicaltrials.gov/study/NCT06456346) | Bomedemstat vs Hydroxyurea for Essential Thrombocythemia (MK-3543-007) | Phase 3 | Active Not Recruiting | 300 | Glan Clwyd Hospital ( Site 0528) · Gloucestershire Royal Hospital ( Site 0521) · Lincoln County Hospital ( Site 0535) and 6 more site(s) | 2024-07-16 – 2028-03-25 |
| [NCT06093672](https://clinicaltrials.gov/study/NCT06093672) | Study on Efficacy and Safety of Givinostat Versus Hydroxyurea in Patients With Polycythemia Vera | Phase 3 | Recruiting | 220 | Belfast City Hospital · Pilgrim Hospital · Imperial College Healthcare NHS Trust and 3 more site(s) | 2024-03-26 – 2026-07 |
| [NCT01259856](https://clinicaltrials.gov/study/NCT01259856) | Randomized Trial of Pegylated Interferon Alfa-2a Versus Hydroxyurea in Polycythemia Vera (PV) and Essential Thrombocythemia (ET) | Phase 3 | Completed | 168 | Belfast City Hospital · Heart of England NHS Foundation Trust · Guy's and St. Thomas' NHS Foundation Trust | 2011-09 – 2017-06-30 |
| [NCT01632904](https://clinicaltrials.gov/study/NCT01632904) | Randomized Switch Study From Hydroxyurea to Ruxolitinib for RELIEF of Polycythemia Vera Symptoms: The Relief Study | Phase 3 | Completed | 110 | Boston · Leicester · Nottingham and 1 more site(s) | 2012-06 – 2016-05 |
| [NCT02088541](https://clinicaltrials.gov/study/NCT02088541) | Selinexor (KPT-330) in Older Patients With Relapsed AML | Phase 2 | Completed | 317 | Northwick Park Hospital · Royal Liverpool University Hospital, Dept of Cellular and Molecular Physiology, Molecular and Clinical Cancer Medicine · Royal Marsden NHS Trust and 4 more site(s) | 2014-03 – 2018-01-08 |
| [NCT00083187](https://clinicaltrials.gov/study/NCT00083187) | VNP40101M in Treating Patients With Acute Myelogenous Leukemia or High-Risk Myelodysplasia | Phase 2 | Completed | 230 | King's College Hospital | 2005-11 – 2008-08 |
| [NCT05405114](https://clinicaltrials.gov/study/NCT05405114) | Research Study Investigating How Well NDec Works in People With Sickle Cell Disease | Phase 2 | Completed | 96 | University Hospital of Wales · Royal London Hospital_London · University College Hospital - Paediatric Services and 4 more site(s) | 2022-07-07 – 2025-07-24 |
| [NCT07033598](https://clinicaltrials.gov/study/NCT07033598) | Pacritinib vs. Hydroxyurea in Advanced Proliferative Chronic Myelomonocytic Leukemia | Phase 2 | Recruiting | 66 | King's College Hospital, NHS Foundation Trust · The Christie, NHS Foundation Trust | 2026-01-01 – 2028-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 14 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-hydroxyurea-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901030R0AAABAB | Hydroxycarbamide 100mg tablets | Hydroxycarbamide |
| 0901030R0AAAAAA | Hydroxycarbamide 1g tablets | Hydroxycarbamide |
| 0801050P0AAACAC | Hydroxycarbamide 300mg capsules | Hydroxycarbamide |
| 0801050P0AAAAAA | Hydroxycarbamide 500mg capsules | Hydroxycarbamide |
| 0801050P0AAABAB | Hydroxycarbamide 500mg/5ml oral solution | Hydroxycarbamide |
| 0801050P0AAAEAE | Hydroxycarbamide 500mg/5ml oral solution sugar free | Hydroxycarbamide |
| 0801050P0AAADAD | Hydroxycarbamide 500mg/5ml oral suspension | Hydroxycarbamide |
| 0801050P0BCAAAC | Droxia 300mg capsules | Hydroxycarbamide |
| 0801050P0BBAAAA | Hydrea 500mg capsules | Hydroxycarbamide |
| 0901030R0BBAAAA | Siklos 1000mg tablets | Hydroxycarbamide |
| 0901030R0BBABAB | Siklos 100mg tablets | Hydroxycarbamide |
| 0801050P0BDAAAE | Xromi 100mg/ml oral solution | Hydroxycarbamide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

It also has no dosage form or indication text. This record should be verified against the MHRA register before any reliance is placed on it. The data compiled for this report does not include NICE appraisals or BNF classification for this drug.

<!-- review:begin uk-lic-20261106-hydroxyurea-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The single authorisation recorded in the compiled data is listed under a product name (Ichthammol) that does not correspond to hydroxyurea. It also has no dosage form or indication text." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-hydroxyurea-1 -->

---

<!-- review:begin uk-lf-20261225-hydroxyurea-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Hydroxyurea the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 8 |
| BNF chapter | Nutrition and Blood | 4 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 5 |
| BNF product | Hydroxycarbamide | 5 |
| BNF product | Hydroxycarbamide (Sickle Cell) | 2 |
| BNF product | Siklos | 2 |
| BNF product | Droxia | 1 |
| BNF product | Hydrea | 1 |
| BNF product | Xromi | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-hydroxyurea-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antimetabolite; ribonucleotide reductase inhibitor) |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Monitoring Items | FBC with differential, platelet count, renal and liver function |
| Handling Protection | Follow local cytotoxic drug handling procedures |

---

## Safety Considerations

- **Contraindications (associations from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence; not label text)**: kidney disease, pyoureter, thrombocytopenia, anaemia, macrocytic anaemia, leukopenia, cutaneous vasculitis.
- **Drug Interactions**: 100 potential interactions were identified. Only levofloxacin is graded (Minor); the rest, including doxycycline, amphotericin B, hydrocortisone, aspirin, morphine, metformin and simvastatin, have no severity grade, so their clinical significance is unknown.

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Support for breast carcinoma rests on a model prediction and preclinical replication-stress studies, with no registered trials and no breast-specific clinical efficacy data. Hydroxyurea's marrow toxicity also needs weighing against uncertain benefit.

**To proceed, the following is needed:**
- Breast-cancer-specific clinical evidence, starting with phase 2 studies or well-designed preclinical models of efficacy
- Verified MHRA licensing details, SmPC warnings and contraindications for hydroxyurea
- Detailed mechanism-of-action data
- Review of interaction severity for key co-medications, particularly other myelosuppressive agents

---

### Other Predicted Indications (for context)

The same data lists stronger candidates than breast carcinoma elsewhere in the ranking:

- **Sickle cell–haemoglobin C disease** (TxGNN 0.9967, evidence level L2): one terminated phase 2 trial ([NCT00532883](https://clinicaltrials.gov/study/NCT00532883), n=44) plus a 2025 trial publication in NEJM Evidence ([39647172](https://pubmed.ncbi.nlm.nih.gov/39647172/)) and cohort data. This is the best-supported prediction, and adequately powered RCT confirmation is still needed.
- **Sickle cell–beta-thalassaemia** (L3): supportive but not disease-specific evidence.
- **Other sickle cell variants and rare mucinous or cervical tumours**: indirect evidence or model prediction only (L4–L5); Hold.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The single authorisation recorded in the compiled data is listed under a product name (Ichthammol) that does not correspond to hydroxyurea" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism-of-action data was not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xromi (hydroxyurea) prescribing information, Nova Laboratories, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4b37d336-86da-4363-aef1-34a7d3ba973b) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

