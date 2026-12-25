---
layout: default
title: Topotecan
parent: Model Prediction Only (L5)
nav_order: 630
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Topotecan: predicted new indication Female breast carcinoma (evidence level L5). Approved use: Ovarian cancer"
monitor_inn: "Topotecan"
predicted_indications: ["female breast carcinoma", "adult germ cell tumor"]
---

# Topotecan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Topotecan: From Ovarian Cancer to Female Breast Carcinoma
{: .text-alpha }

## One-Sentence Summary

Topotecan is a topoisomerase I inhibitor chemotherapy, originally used for ovarian cancer.
The TxGNN model predicts it may be effective for **female breast carcinoma**,
with **3 clinical trials** (none breast-specific and with interpretable results) and **20 publications** compiled for this direction, mostly early-phase studies, reviews and preclinical work.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Ovarian cancer (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-topotecan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Ovarian cancer (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-topotecan-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for topotecan: "Topoisomerase I relieves torsional strain in DNA by inducing reversible single-strand breaks. Topotecan binds to the topoisomerase I-DNA complex and prevents re-ligation of these single-strand breaks. The cytotoxicity of topotecan is thought to be due to double-strand DNA damage produced during DNA synthesis, when replication enzymes interact with the ternary complex formed by topotecan, topoisomerase I, and DNA." ([DailyMed: Hycamtin (topotecan) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b23b46f5-c276-47f5-8bbd-940680b3f579), label version 2023-09-18; accessed 2026-11-19.) Based on known pharmacology, topotecan is a topoisomerase I inhibitor. It stabilises the topoisomerase I-DNA cleavable complex and causes DNA damage in rapidly dividing cells. Its efficacy in ovarian cancer is established, and mechanistically the same DNA-damage effect may apply to breast cancer.

Ovarian and breast cancers are both hormone-influenced gynaecological malignancies and share some biology, including hereditary BRCA-related syndromes. Preclinical work (PMID 37987734) suggests topoisomerase I inhibition may cause synthetic lethality in MYC-driven cancers, relevant to subtypes such as triple-negative breast cancer.

One limitation is that topotecan is a substrate of the efflux transporter BCRP/ABCG2, which is expressed in breast cancer. Efflux-mediated resistance is therefore possible. The literature also includes laboratory studies of topotecan-resistant breast cancer cell lines.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00006032](https://clinicaltrials.gov/study/NCT00006032) | Phase 2 | Terminated | Not reported | High-dose topotecan, ifosfamide/mesna and etoposide (TIME) followed by autologous stem cell rescue in metastatic breast cancer. Tests topotecan directly, but terminated with no reported enrolment, so evidence is limited. |
| [NCT02419495](https://clinicaltrials.gov/study/NCT02419495) | Phase 1 | Terminated | 221 | Safety of selinexor combined with several standard chemotherapies, including topotecan, in advanced malignancies. Not breast-specific. |
| [NCT06840886](https://clinicaltrials.gov/study/NCT06840886) | Phase 1 | Recruiting | 426 | First-in-human dose-escalation study of PHST001 in relapsed or refractory solid tumours. Topotecan's role is unclear and no results are available. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9413954](https://pubmed.ncbi.nlm.nih.gov/9413954/) | 1997 | Phase 2 trial | Br J Cancer | Continuous infusional topotecan in advanced breast cancer and NSCLC; no evidence of increased efficacy. |
| [11455218](https://pubmed.ncbi.nlm.nih.gov/11455218/) | 2001 | Pilot study | Onkologie | Topotecan as primary chemotherapy for brain metastases in metastatic breast cancer. |
| [9425961](https://pubmed.ncbi.nlm.nih.gov/9425961/) | 1997 | Review | Semin Oncol | Potential role of topotecan in advanced breast cancer. |
| [27084985](https://pubmed.ncbi.nlm.nih.gov/27084985/) | 2016 | Review | Aging | Metronomic chemotherapy for triple-negative breast cancer. |
| [25236865](https://pubmed.ncbi.nlm.nih.gov/25236865/) | 2015 | Review | AAPS J | BCRP/ABCG2 efflux transporter; topotecan is a substrate, relevant to resistance. |
| [37987734](https://pubmed.ncbi.nlm.nih.gov/37987734/) | 2023 | Preclinical | Cancer Res | Topoisomerase 1 inhibition in MYC-driven cancer causes R-loop accumulation and synthetic lethality. |
| [10472342](https://pubmed.ncbi.nlm.nih.gov/10472342/) | 1999 | Preclinical | Anticancer Res | Xenograft comparison of doxorubicin, cisplatin, irinotecan and topotecan in colon, lung and breast carcinoma. |
| [10930538](https://pubmed.ncbi.nlm.nih.gov/10930538/) | 2000 | Preclinical | Biochem Pharmacol | BCRP expression in topotecan-resistant MCF7 breast cancer cells. |
| [15836850](https://pubmed.ncbi.nlm.nih.gov/15836850/) | 2005 | Preclinical | J Surg Res | Quercetin effect on topotecan cytotoxicity in breast cancer cell lines. |
| [39013199](https://pubmed.ncbi.nlm.nih.gov/39013199/) | 2024 | Expert consensus | Rev Colomb Obstet Ginecol | Management of advanced epithelial ovarian cancer (original-indication context). |

<!-- review:begin uk-lt-20261225-topotecan-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Topotecan as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT07213804](https://clinicaltrials.gov/study/NCT07213804) | A Three-Part Phase 3 Study of Sofetabart Mipitecan in Participants With Platinum-Resistant (Part A) and Platinum-Sensitive (Parts B and C) Ovarian Can… | Phase 3 | Recruiting | 1630 | Royal United Hospitals NHS Foundation Trust · St James's University Hospital · Royal Marsden Hospital (Sutton) and 3 more site(s) | 2025-10-22 – 2031-08 |
| [NCT07218809](https://clinicaltrials.gov/study/NCT07218809) | AZD5335 vs. Mirvetuximab Soravtansine in FRα-high and AZD5335 vs. Chemotherapy in FRα-low Platinum-resistant Ovarian Cancer | Phase 3 | Recruiting | 1100 | Research Site | 2025-12-29 – 2029-12-27 |
| [NCT06161025](https://clinicaltrials.gov/study/NCT06161025) | A Study of Raludotatug Deruxtecan (R-DXd) in Subjects With Platinum-resistant, High-grade Ovarian, Primary Peritoneal, or Fallopian Tube Cancer | Phase 2/3 | Recruiting | 920 | Royal United Hospital · Beatson West of Scotland Cancer Centre · Churchill Hospital and 2 more site(s) | 2024-02-27 – 2030-04-30 |
| [NCT00043927](https://clinicaltrials.gov/study/NCT00043927) | Extensive Small Cell Lung Cancer Treatment Using An Investigational Drug Plus Chemotherapy In Chemotherapy-Naive Adults | Phase 3 | Completed | 760 | GSK Clinical Trials Call Center | 2001-04 |
| [NCT00049998](https://clinicaltrials.gov/study/NCT00049998) | Oral Topotecan Versus Intravenous Docetaxel In Pretreated, Advanced Non-Small Cell Lung Cancer | Phase 3 | Completed | 760 | GSK Investigational Site | 2001-10 |
| [NCT05153239](https://clinicaltrials.gov/study/NCT05153239) | Clinical Trial of Lurbinectedin as Single-agent or in Combination With Irinotecan Versus Topotecan or Irinotecan in Patients With Relapsed Small-cell… | Phase 3 | Completed | 705 | Belfast Health and Social Care Trust · The Princess Alexandra Hospital · Guys and St Thomas NHS Foundation Trust and 4 more site(s) | 2022-07-22 – 2026-04-10 |
| [NCT06801834](https://clinicaltrials.gov/study/NCT06801834) | Study of Sacituzumab Govitecan Versus Standard of Care in Participants With Previously Treated Extensive Stage Small Cell Lung Cancer | Phase 3 | Recruiting | 695 | The Christie NHS Foundation Trust | 2025-04-04 – 2029-10 |
| [NCT06459180](https://clinicaltrials.gov/study/NCT06459180) | A Study to Compare Sacituzumab Tirumotecan (MK-2870) Monotherapy Versus Treatment of Physician's Choice as Second-line Treatment for Participants With… | Phase 3 | Active Not Recruiting | 686 | ROYAL MARSDEN HOSPITAL (CHELSEA)-Gynaecology Research Centre ( Site 2807) · Royal Marsden Hospital (Sutton)-Gynaecology Unit ( Site 2801) · Gartnavel General Hospital-Clinical Trials Unit ( Site 2800) and 3 more site(s) | 2024-07-24 – 2028-06-15 |
| [NCT00547651](https://clinicaltrials.gov/study/NCT00547651) | AMR PH GL 2007 CL001 Phase 3 Trial in Patients With Small Cell Lung Cancer After Failure of First-Line Chemotherapy | Phase 3 | Completed | 637 | Edinburgh Cancer Research Centre · Beatson West of Scotland Cancer Centre · Christie Hospital NHS Foundation Trust and 1 more site(s) | 2007-09-01 – 2011-05-01 |
| [NCT02566993](https://clinicaltrials.gov/study/NCT02566993) | Clinical Trial of Lurbinectedin (PM01183)/Doxorubicin Versus CAV or Topotecan as Treatment in Patients With Small-Cell Lung Cancer | Phase 3 | Completed | 613 | The Christie NHS Fundation Trust · The Clatterbridge Cancer Centre NHS Foundation Trust · Bristol Cancer Institute, UHB NHS Foundation Trust and 3 more site(s) | 2016-08-30 – 2020-02-24 |
| [NCT00379457](https://clinicaltrials.gov/study/NCT00379457) | Combination Chemotherapy in Treating Young Patients With Nonmetastatic Rhabdomyosarcoma | Phase 3 | Unknown | 600 | Birmingham Children's Hospital · Institute of Child Health at University of Bristol · Addenbrooke's Hospital and 16 more site(s) | 2006-06 |
| [NCT02481830](https://clinicaltrials.gov/study/NCT02481830) | Effectiveness Study of Nivolumab Compared to Chemotherapy in Patients With Relapsed Small-cell Lung Cancer | Phase 3 | Completed | 569 | Local Institution - 0157 · Local Institution - 0082 · Local Institution - 0083 and 2 more site(s) | 2015-09-14 – 2022-08-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 41 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-topotecan-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801050AFAAADAD | Topotecan 1mg capsules | Topotecan |
| 0801050AFAAAAAA | Topotecan 1mg powder for solution for infusion vials | Topotecan |
| 0801050AFAAAFAF | Topotecan 1mg/1ml solution for infusion vials | Topotecan |
| 0801050AFAAACAC | Topotecan 250microgram capsules | Topotecan |
| 0801050AFAAABAB | Topotecan 4mg powder for solution for infusion vials | Topotecan |
| 0801050AFAAAEAE | Topotecan 4mg/4ml solution for infusion vials | Topotecan |
| 0801050AFBBACAC | Hycamtin 0.25mg capsules | Topotecan |
| 0801050AFBBADAD | Hycamtin 1mg capsules | Topotecan |
| 0801050AFBBAAAA | Hycamtin 1mg pdr for concentrate for inf vials | Topotecan |
| 0801050AFBBABAB | Hycamtin 4mg pdr for concentrate for inf vials | Topotecan |
| 0801050AFBCAAAA | Potactasol 1mg pdr for concentrate for inf vials | Topotecan |
| 0801050AFBCABAB | Potactasol 4mg pdr for concentrate for inf vials | Topotecan |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

NICE appraisal status and the BNF classification should be checked directly.

<!-- review:begin uk-lic-20261106-topotecan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single valid single-ingredient product record, and the licence record provides no dosage form or indication text. NICE appraisal status and the BNF classification should be checked directly." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-topotecan-1 -->

<!-- review:begin uk-lf-20261225-topotecan-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Topotecan the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 12 |
| Single ingredient or combination | Single ingredient | 6 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Topotecan | 6 |
| BNF product | Hycamtin | 4 |
| BNF product | Potactasol | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-topotecan-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (topoisomerase I inhibitor, camptothecin derivative) |
| Myelosuppression Risk | High. Neutropenia, thrombocytopenia and anaemia are listed as contraindication-related conditions in the knowledge graph, and myelosuppression is the main dose-limiting toxicity |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Monitoring Items | Full blood count with differential, renal and liver function; monitor for diarrhoea and respiratory symptoms |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Conditions flagged in the knowledge graph (not label text):** thrombocytopenia, neutropenia, agranulocytosis, anaemia (including macrocytic anaemia), interstitial lung disease, pulmonary fibrosis (including postinflammatory), diarrhoeal disease and impaired renal function. These should be verified against the SmPC.
- **Drug Interactions** (100 interactions recorded; selected examples):
  - **Major:** deferiprone, samarium (153Sm) lexidronam
  - **Moderate:** eliglustat, rolapitant, iobenguane (I-131), palifermin, strontium chloride Sr-89, ibritumomab tiuxetan
  - **Minor:** levofloxacin, caffeine
  - Several others (for example ondansetron, dexamethasone, omeprazole) have an unclassified severity.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high (0.9992), but the supporting evidence for breast cancer is thin. The only breast-specific trial was terminated with no reported enrolment. The published clinical data are old, small phase 2 or pilot studies, one of which found no evidence of increased efficacy. Resistance via BCRP is a recognised concern, and topotecan's toxicity profile, particularly myelosuppression, is significant.

**To proceed, the following is needed:**
- A systematic review of the phase 2 topotecan data in breast cancer, including comparison with current standard options
- Mechanism of action data, and exploration of BCRP-related resistance and biomarker selection (for example MYC-driven or triple-negative subtypes)
- The full SmPC warnings and contraindications and the licence indication text for the UK products, which are missing from the compiled data
- A population-specific safety and haematological monitoring plan

<!-- review:begin uk-lic-20261124c-topotecan-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The full SmPC warnings and contraindications and the licence indication text for the UK product, which are missing from the compiled data" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-topotecan-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single valid single-ingredient product record, and the licence record provides no dosage form or indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Hycamtin (topotecan) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b23b46f5-c276-47f5-8bbd-940680b3f579) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Ovarian cancer (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The full SmPC warnings and contraindications and the licence indication text for the UK product, which are missing from the compiled data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

