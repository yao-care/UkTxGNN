---
layout: default
title: Nilotinib
parent: Model Prediction Only (L5)
nav_order: 445
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
description: "Nilotinib: predicted new indication Dermatofibrosarcoma protuberans (evidence level L5). Approved use: Chronic myelogenous leukaemia, BCR-ABL1 positive"
monitor_inn: "Nilotinib"
predicted_indications: ["dermatofibrosarcoma protuberans"]
---

# Nilotinib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Nilotinib: From BCR-ABL1-Positive Chronic Myeloid Leukaemia to Dermatofibrosarcoma Protuberans
{: .text-alpha }

## One-Sentence Summary

Nilotinib is a tyrosine kinase inhibitor originally used to treat BCR-ABL1-positive chronic myeloid leukaemia.
The TxGNN model predicts it may be effective for **dermatofibrosarcoma protuberans (DFSP)**,
but at present there are **no registered clinical trials** and only **1 publication** (a review) supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic myelogenous leukaemia, BCR-ABL1 positive |
| Predicted New Indication | Dermatofibrosarcoma protuberans |
| TxGNN Prediction Score | 0.9931 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nilotinib: "Nilotinib is an inhibitor of the BCR-ABL kinase. Nilotinib binds to and stabilizes the inactive conformation of the kinase domain of ABL protein. In vitro, nilotinib inhibited BCR-ABL mediated proliferation of murine leukemic cell lines and human cell lines derived from patients with Ph+ CML." ([DailyMed: Cavhanza (nilotinib) prescribing information, Cycle Pharmaceuticals Ltd](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98b197ea-bca4-427e-8737-97f70a3262bc), label version 2026-07-20; accessed 2026-11-19.) Based on general knowledge of nilotinib pharmacology, it is a tyrosine kinase inhibitor active against BCR-ABL, KIT, DDR and PDGFR (alpha and beta).

DFSP is characterised by a COL1A1-PDGFB translocation. This produces a constitutively active PDGFB ligand that drives PDGFRB signalling. Inhibiting the PDGFR pathway is therefore a biologically coherent approach. Imatinib, a closely related PDGFR-inhibiting tyrosine kinase inhibitor, is an established therapy for unresectable or metastatic DFSP, which supports plausibility at the class level.

This rationale is inferred from general pharmacology rather than from nilotinib-specific data in the compiled dataset. The very high TxGNN score is consistent with the target overlap, but it is not clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29408302](https://pubmed.ncbi.nlm.nih.gov/29408302/) | 2018 | Review | Pharmacological Research | Reviews small-molecule PDGFR inhibitors in neoplastic disorders, covering the role of the PDGF/PDGFR signalling pathway as a therapeutic target |

<!-- review:begin uk-lt-20261225-nilotinib-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nilotinib as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01061177](https://clinicaltrials.gov/study/NCT01061177) | Nilotinib in Newly Diagnosed Adult Philadelphia Chromosome & /or BCR-ABL Positive Chronic Myeloid Leukaemia in Chronic Phase | Phase 4 | Completed | 1090 | Novartis Investigative Site | 2010-05 – 2014-07 |
| [NCT04877522](https://clinicaltrials.gov/study/NCT04877522) | Asciminib Roll-over Study | Phase 4 | Recruiting | 347 | Novartis Investigative Site | 2022-08-30 – 2030-08-30 |
| [NCT01735955](https://clinicaltrials.gov/study/NCT01735955) | Study to Allow Access to Nilotinib for Patients Who Are on Nilotinib Treatment in a Novartis-sponsored Study | Phase 4 | Completed | 57 | Novartis Investigative Site | 2013-03-29 – 2023-07-07 |
| [NCT00471497](https://clinicaltrials.gov/study/NCT00471497) | A Study of Imatinib Versus Nilotinib in Adult Patients With Newly Diagnosed Philadelphia Chromosome Positive (Ph+) Chronic Myelogenous Leukemia in Chr… | Phase 3 | Completed | 846 | Novartis Investigative Site | 2007-07-31 – 2019-08-21 |
| [NCT00785785](https://clinicaltrials.gov/study/NCT00785785) | A Study of Nilotinib Versus Imatinib in GIST Patients | Phase 3 | Completed | 644 | Novartis Investigative Site | 2009-03 – 2014-10 |
| [NCT01743989](https://clinicaltrials.gov/study/NCT01743989) | A Randomized Phase III Study to Assess the Effect of a Longer Duration of Consolidation Treatment With Nilotinib on TFR in CP CML. | Phase 3 | Completed | 620 | Novartis Investigative Site | 2013-04-15 – 2020-07-08 |
| [NCT05456191](https://clinicaltrials.gov/study/NCT05456191) | A Study to Investigate Tolerability and Efficacy of Asciminib (Oral) Versus Nilotinib (Oral) in Adult Participants (≥18 Years of Age) With Newly Diagn… | Phase 3 | Active Not Recruiting | 568 | Novartis Investigative Site | 2022-11-21 – 2031-07-07 |
| [NCT04971226](https://clinicaltrials.gov/study/NCT04971226) | A Study of Oral Asciminib Versus Other TKIs in Adult Patients With Newly Diagnosed Ph+ CML-CP | Phase 3 | Active Not Recruiting | 405 | Novartis Investigative Site | 2021-10-06 – 2031-01-18 |
| [NCT00109707](https://clinicaltrials.gov/study/NCT00109707) | A Study of Oral AMN107 in Adults With Chronic Myelogenous Leukemia (CML) or Other Hematologic Malignancies | Phase 1/2 | Completed | 507 | Novartis Investigative Site | 2005-04 – 2012-09 |
| [NCT01784068](https://clinicaltrials.gov/study/NCT01784068) | Nilotinib Treatment-free Remission Study in CML (Chronic Myeloid Leukemia) Patients | Phase 2 | Completed | 215 | Novartis Investigative Site | 2013-03-19 – 2025-01-23 |
| [NCT01804985](https://clinicaltrials.gov/study/NCT01804985) | De- Escalation and Stopping Treatment of Imatinib, Nilotinib or sprYcel in Chronic Myeloid Leukaemia | Phase 2 | Completed | 174 | University of Liveprool | 2013-12 – 2018-06 |
| [NCT01698905](https://clinicaltrials.gov/study/NCT01698905) | Treatment-free Remission After Achieving Sustained MR4.5 on Nilotinib (ENESTop) | Phase 2 | Completed | 163 | Novartis Investigative Site | 2012-12-20 – 2025-01-29 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 21 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-nilotinib-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801050ASAAABAB | Nilotinib 150mg capsules | Nilotinib |
| 0801050ASAAAAAA | Nilotinib 200mg capsules | Nilotinib |
| 0801050ASAAACAC | Nilotinib 50mg capsules | Nilotinib |
| 0801050ASBBABAB | Tasigna 150mg capsules | Nilotinib |
| 0801050ASBBAAAA | Tasigna 200mg capsules | Nilotinib |
| 0801050ASBBACAC | Tasigna 50mg capsules | Nilotinib |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The dosage form and approved indication text were not recorded in the compiled data, so the entry should be checked against the current MHRA record, the SmPC and the BNF. The listed number is not in standard PL format and should also be verified.

<!-- review:begin uk-lic-20261106-nilotinib-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation was identified. The dosage form and approved indication text were not recorded in the compiled data, so the entry should be checked against the current MHRA record, the SmPC and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nilotinib-1 -->

<!-- review:begin uk-lf-20261225-nilotinib-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nilotinib the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Nilotinib | 3 |
| BNF product | Tasigna | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nilotinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the SmPC warnings and precautions (the knowledge-graph contraindication list includes neutropenia, thrombocytopenia and anaemia) |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Monitoring Items | Full blood count, liver function, electrolytes (potassium, magnesium), glucose and ECG for QT interval; confirm against the SmPC |
| Handling Protection | Please refer to the SmPC warnings and precautions |

## Safety Considerations

- **Disease-related cautions (from the TxGNN knowledge graph, not label text):** The knowledge graph links nilotinib with the following conditions, which should be verified against the SmPC:
  - Cardiovascular and QT-related: hypertension, long QT syndrome (including familial), torsades de pointes
  - Hepatic and biliary: liver disease, gallbladder disease, hyperbilirubinaemia (including Gilbert syndrome), pancreatitis
  - Haematological: thrombocytopenia, neutropenia, agranulocytosis, anaemia
  - Metabolic: hyperglycaemia, diabetes mellitus, diabetic ketoacidosis, potassium deficiency, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disorders, hypophosphataemia
- **Drug Interactions:** 100 interactions were recorded; examples are shown below.
  - Major: dexamethasone, clarithromycin, picosulfuric acid, polyethylene glycol (3350 with electrolytes)
  - Moderate: acid-suppressing drugs (famotidine, ranitidine, cimetidine, omeprazole, rabeprazole), other corticosteroids (hydrocortisone, betamethasone, budesonide, triamcinolone), pioglitazone, saxagliptin, loperamide, bupropion, aprepitant, bisacodyl

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanistic link (PDGFR inhibition in a PDGFB-driven tumour) is plausible and the TxGNN score is high. However, there are no nilotinib-specific trials in DFSP and only one general review, so the evidence is limited to L4. The compiled safety data are incomplete, and the knowledge graph flags several cardiac (QT), hepatic and haematological cautions.

**To proceed, the following is needed:**
- A targeted literature search for nilotinib in DFSP (case series, phase 2 studies) and comparison with imatinib outcomes
- Mechanism of action data from DrugBank, to confirm PDGFR activity formally
- The MHRA SmPC and BNF warnings and contraindications, which are required for safety screening
- Confirmation of the authorisation details (dosage form, approved indication, licence number)
- A cardiac (QT) and drug-interaction risk plan for any proposed use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation was identified" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cavhanza (nilotinib) prescribing information, Cycle Pharmaceuticals Ltd](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98b197ea-bca4-427e-8737-97f70a3262bc) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

