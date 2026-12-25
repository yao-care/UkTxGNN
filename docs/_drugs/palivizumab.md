---
layout: default
title: Palivizumab
parent: Model Prediction Only (L5)
nav_order: 475
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Palivizumab: predicted new indication Benign neoplasm of tongue (evidence level L5). Approved use: Respiratory syncytial virus infection (the approved indication text f…"
monitor_inn: "Palivizumab"
predicted_indications: ["benign neoplasm of tongue", "epiglottis neoplasm", "cervical neuroblastoma", "benign neoplasm of hypopharynx", "benign neoplasm of floor of mouth", "tumor of testis and paratestis", "cystic neoplasm", "schwannoma of jugular foramen", "mesenchymoma", "thyroglossal duct cyst"]
---

# Palivizumab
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

## Palivizumab: From Respiratory Syncytial Virus Infection to Benign Neoplasm of Tongue
{: .text-alpha }

## One-Sentence Summary

Palivizumab is a monoclonal antibody originally used to prevent respiratory syncytial virus (RSV) infection.
The TxGNN model predicts it may be effective for **benign neoplasm of tongue**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Respiratory syncytial virus infection (the approved indication text for the UK products is not available) |
| Predicted New Indication | Benign neoplasm of tongue |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-palivizumab-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Respiratory syncytial virus infection (the approved indication text for the UK authorisation is not available)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-palivizumab-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of palivizumab as: Fusion glycoprotein F0 inhibitor ([ChEMBL CHEMBL1201586 (palivizumab): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201586), CC BY-SA 3.0; accessed 2026-11-19.) Palivizumab is known to be a humanised monoclonal antibody directed against the F protein of RSV, and its role in RSV infection is well established. It neutralises the virus rather than acting on human tissue.

Benign tongue neoplasms are not driven by RSV, and palivizumab has no known antitumour activity. No plausible mechanistic link has been identified. The high TxGNN score is a model output only. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top-ranked predictions show the same pattern. They are epiglottis neoplasm, cervical neuroblastoma, benign neoplasm of hypopharynx, benign neoplasm of floor of mouth, tumour of testis and paratestis, cystic neoplasm, schwannoma of jugular foramen, mesenchymoma and thyroglossal duct cyst. All have scores of 0.9994, none has any trial or literature support, and none has a mechanistic rationale. This suggests a systematic pattern in the model rather than a drug-specific signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-palivizumab-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Palivizumab as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00129766](https://clinicaltrials.gov/study/NCT00129766) | Study of MEDI-524 (Motavizumab) for the Prophylaxis of Serious Respiratory Syncytial Virus (RSV) Disease in High-Risk Children | Phase 3 | Completed | 6635 | Birmingham Heartlands Hospital · Dumfries and Galloway Royal Infirmary · Children's Respiratory Medicine Division of Maternal and Child Health Sciences Ninewells Hospital and 8 more site(s) | 2004-11 – 2006-05 |
| [NCT04938830](https://clinicaltrials.gov/study/NCT04938830) | Clesrovimab (MK-1654) in Infants and Children at Increased Risk for Severe Respiratory Syncytial Virus (RSV) Disease (MK-1654-007) | Phase 3 | Completed | 1003 | Whipps Cross University Hospital ( Site 0846) · St. George's Hospital ( Site 0845) · Queen Elizabeth University Hospital ( Site 0842) and 5 more site(s) | 2021-11-30 – 2025-08-01 |
| [NCT03959488](https://clinicaltrials.gov/study/NCT03959488) | A Study to Evaluate the Safety of MEDI8897 for the Prevention of Medically Attended Respiratory Syncytial Virus(RSV) Lower Respiratory Track Infection… | Phase 2/3 | Completed | 925 | Research Site | 2019-07-30 – 2023-01-20 |
| [NCT00538785](https://clinicaltrials.gov/study/NCT00538785) | A Study to Evaluate MEDI-524 In Children With Hemodynamically Significant Congenital Heart Disease | Phase 2 | Completed | 1236 | Royal Belfast Hospital for Sick Children · Bristol Royal Hospital for Children · Medway Maritime Hospital and 4 more site(s) | 2005-10 – 2008-06 |
| [NCT04540627](https://clinicaltrials.gov/study/NCT04540627) | Exploratory Study to Estimate the Prophylactic Efficacy of Palivizumab in Healthy Adult Participants Inoculated With RSV | Phase 1 | Completed | 56 | hVIVO Services Limited | 2020-07-06 – 2020-10-23 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-palivizumab-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503050A0AAAAAA | Palivizumab 100mg inj vials | Palivizumab |
| 0503050A0AAADAD | Palivizumab 100mg/1ml solution for injection vials | Palivizumab |
| 0503050A0AAABAB | Palivizumab 50mg inj vials | Palivizumab |
| 0503050A0AAACAC | Palivizumab 50mg/0.5ml solution for injection vials | Palivizumab |
| 0503050A0BBAAAA | Synagis 100mg inj vials | Palivizumab |
| 0503050A0BBADAD | Synagis 100mg/1ml solution for injection vials | Palivizumab |
| 0503050A0BBABAB | Synagis 50mg inj vials | Palivizumab |
| 0503050A0BBACAC | Synagis 50mg/0.5ml solution for injection vials | Palivizumab |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

This entry appears to be a classification-style code rather than a standard MHRA PL number, so the MHRA authorisation details should be verified against the SmPC and the BNF.

<!-- review:begin uk-lf-20261225-palivizumab-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Palivizumab the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Palivizumab | 4 |
| BNF product | Synagis | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-palivizumab-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model score (Evidence Level L5). There are no clinical trials, no publications and no plausible mechanistic link between RSV F-protein neutralisation and benign tongue neoplasm.

**To proceed, the following is needed:**
- A credible biological rationale linking RSV F-protein targeting to the predicted condition
- Any preclinical or clinical evidence supporting the new indication
- Mechanism of action data
- Verified MHRA authorisation details, including the PL number, dosage form and approved indication
- Label-based warnings and contraindications from the SmPC and BNF

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1201586 (palivizumab): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201586) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Respiratory syncytial virus infection (the approved indication text for the UK authorisation is not available) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

