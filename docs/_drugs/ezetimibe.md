---
layout: default
title: Ezetimibe
parent: Model Prediction Only (L5)
nav_order: 273
evidence_level: L5
indication_count: 1
monitor_inn: "Ezetimibe"
predicted_indications: ["cholesterol-ester transfer protein deficiency"]
last_modified_at: 2026-11-24
description: "Ezetimibe: predicted new indication Cholesterol-ester transfer protein deficiency (evidence level L5). Approved use: Hyperlipidaemia"
---

# Ezetimibe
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

## Ezetimibe: From Hyperlipidaemia to Cholesterol-Ester Transfer Protein Deficiency
{: .text-alpha }

## One-Sentence Summary

Ezetimibe is a cholesterol-absorption inhibitor, with relations recorded in the knowledge graph for hyperlipidaemia, familial hypercholesterolaemia and sitosterolemia.
The TxGNN model predicts it may be relevant to **cholesterol-ester transfer protein (CETP) deficiency**,
but **no clinical trials** and **no publications that directly study this condition** were found, so the prediction rests on the model alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hyperlipidaemia (relation recorded in the knowledge graph; the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Cholesterol-ester transfer protein deficiency |
| TxGNN Prediction Score | 0.9909 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-ezetimibe-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Hyperlipidaemia (relation recorded in the knowledge graph; the licence record contains no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-ezetimibe-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ezetimibe: "Ezetimibe reduces blood cholesterol by inhibiting the absorption of cholesterol by the small intestine. The molecular target of ezetimibe has been shown to be the sterol transporter, Niemann-Pick C1-Like 1 (NPC1L1), which is involved in the intestinal uptake of cholesterol and phytosterols." ([DailyMed: ezetimibe prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c37c695b-fb40-423c-9b73-d1aa58a34db9), label version 2026-10-08; accessed 2026-11-19.) From general knowledge, ezetimibe inhibits NPC1L1-mediated intestinal cholesterol absorption and lowers LDL-C.

CETP deficiency is a rare genetic condition characterised by markedly raised HDL-C, with LDL-C usually normal or low. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, since both conditions involve lipoprotein regulation. There is no direct mechanistic rationale for a therapeutic benefit. CETP deficiency is mainly a biochemical phenotype and is not a recognised condition requiring LDL-lowering therapy, so the prediction may reflect a similarity learned by the model rather than a real unmet clinical need.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

The two publications retrieved concern lipid-lowering in general and do not study CETP deficiency in patients treated with ezetimibe.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40911366](https://pubmed.ncbi.nlm.nih.gov/40911366/) | 2025 | Review | European Heart Journal | Overview of molecular targets for lipid lowering, covering LDL-C, triglycerides, apoB and Lp(a) in residual cardiovascular risk. |
| [31779098](https://pubmed.ncbi.nlm.nih.gov/31779098/) | 2019 | Animal study | International Journal of Molecular Sciences | Heterozygous Ldlr-deficient hamster model used to evaluate a PCSK9 antibody in hyperlipidaemia and atherosclerosis. |

---

<!-- review:begin uk-lt-20261225-ezetimibe-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ezetimibe as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00125593](https://clinicaltrials.gov/study/NCT00125593) | Study of Heart and Renal Protection | Phase 4 | Completed | 9438 | Clinical Trial Service Unit & Epidemiological Studies Unit, University of Oxford | 2003-06 – 2010-08 |
| [NCT02642159](https://clinicaltrials.gov/study/NCT02642159) | Efficacy and Safety of Alirocumab Versus Usual Care on Top of Maximally Tolerated Statin Therapy in Patients With Type 2 Diabetes and Mixed Dyslipidem… | Phase 4 | Completed | 413 | Investigational Site Number 826104 · Investigational Site Number 826106 · Investigational Site Number 826105 and 3 more site(s) | 2016-03-15 – 2017-05-15 |
| [NCT03750760](https://clinicaltrials.gov/study/NCT03750760) | Early Alirocumab to Reduce LDL-C in Myocardial Infarction | Phase 4 | Withdrawn | 0 | Royal Devon & Exeter Hospital · The Royal Bournemouth General Hospital · East Sussex Healthcare NHS Trust and 14 more site(s) | 2020-01 – 2021-12 |
| [NCT00461630](https://clinicaltrials.gov/study/NCT00461630) | Treatment of HDL to Reduce the Incidence of Vascular Events HPS2-THRIVE | Phase 3 | Completed | 25673 | Clinical Trial Service Unit, University of Oxford | 2007-01 – 2012-10 |
| [NCT01763866](https://clinicaltrials.gov/study/NCT01763866) | LDL-C Assessment With PCSK9 Monoclonal Antibody Inhibition Combined With Statin Therapy-2 | Phase 3 | Completed | 2067 | Research Site | 2013-01-15 – 2013-12-04 |
| [NCT01984424](https://clinicaltrials.gov/study/NCT01984424) | Goal Achievement After Utilizing an Anti-PCSK9 Antibody in Statin Intolerant Subjects-3 | Phase 3 | Completed | 511 | Research Site | 2013-12-10 – 2017-11-21 |
| [NCT01730040](https://clinicaltrials.gov/study/NCT01730040) | Study of the Efficacy and Safety of Alirocumab (REGN727/SAR236553) in Combination With Other Lipid-modifying Treatment (LMT) (ODYSSEY OPTIONS I) | Phase 3 | Completed | 355 | Carmarthen · Chester · Peterborough and 3 more site(s) | 2012-10 – 2014-05 |
| [NCT01709513](https://clinicaltrials.gov/study/NCT01709513) | Study of Alirocumab (REGN727/SAR236553) in Patients With Primary Hypercholesterolemia and Moderate, High, or Very High Cardiovascular (CV) Risk, Who A… | Phase 3 | Completed | 314 | Burton-on-Trent · Chesterfield · Isle of White and 4 more site(s) | 2012-09-30 – 2017-05-31 |
| [NCT01763905](https://clinicaltrials.gov/study/NCT01763905) | Goal Achievement After Utilizing an Anti-PCSK9 Antibody in Statin Intolerant Subjects -2 | Phase 3 | Completed | 307 | Research Site | 2013-01-24 – 2013-11-19 |
| [NCT01730053](https://clinicaltrials.gov/study/NCT01730053) | Study of Alirocumab (REGN727/SAR236553) added-on to Rosuvastatin Versus Other Lipid Modifying Treatments (LMT) (ODYSSEY OPTIONS II) | Phase 3 | Completed | 305 | West Bromwich · Chester · Peterborough and 2 more site(s) | 2012-11-30 – 2014-05-31 |
| [NCT06450366](https://clinicaltrials.gov/study/NCT06450366) | A Study to Evaluate the Efficacy and Safety of Enlicitide (MK-0616, Oral PCSK9 Inhibitor) Compared With Ezetimibe or Bempedoic Acid or Ezetimibe and B… | Phase 3 | Completed | 301 | Barts Health NHS Trust-William Harvey Clinical Research Centre ( Site 0901) · Royal Free Hospital ( Site 0900) · National Institute for Health Research UCLH Clinical Research Facility ( Site 0908) | 2024-07-08 – 2025-03-28 |
| [NCT06742853](https://clinicaltrials.gov/study/NCT06742853) | A Study to Investigate the Pharmacokinetics, Safety, Tolerability, and Efficacy of AZD0780 With Ezetimibe Combinations in Healthy Adults With Elevated… | Phase 1 | Completed | 81 | Research Site | 2024-12-20 – 2025-10-29 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 14 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ezetimibe-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0212000L0AAAAAA | Ezetimibe 10mg tablets | Ezetimibe |
| 0212000APAAAAAA | Atorvastatin 10mg / Ezetimibe 10mg tablets | Atorvastatin/Ezetimibe |
| 0212000APAAABAB | Atorvastatin 20mg / Ezetimibe 10mg tablets | Atorvastatin/Ezetimibe |
| 0212000APAAACAC | Atorvastatin 40mg / Ezetimibe 10mg tablets | Atorvastatin/Ezetimibe |
| 0212000APAAADAD | Atorvastatin 80mg / Ezetimibe 10mg tablets | Atorvastatin/Ezetimibe |
| 0212000ALAAAAAA | Bempedoic acid 180mg / Ezetimibe 10mg tablets | Bempedoic acid/Ezetimibe |
| 0212000L0BBAAAA | Ezetrol 10mg tablets | Ezetimibe |
| 0212000ACBBAAAA | Inegy 10mg/20mg tablets | Simvastatin and ezetimibe |
| 0212000ACBBABAB | Inegy 10mg/40mg tablets | Simvastatin and ezetimibe |
| 0212000ACBBACAC | Inegy 10mg/80mg tablets | Simvastatin and ezetimibe |
| 0212000ALBBAAAA | Nustendi 180mg/10mg tablets | Bempedoic acid/Ezetimibe |
| 0212000ACAAAAAA | Simvastatin 20mg / Ezetimibe 10mg tablets | Simvastatin and ezetimibe |
| 0212000ACAAABAB | Simvastatin 40mg / Ezetimibe 10mg tablets | Simvastatin and ezetimibe |
| 0212000ACAAACAC | Simvastatin 80mg / Ezetimibe 10mg tablets | Simvastatin and ezetimibe |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA record and the BNF for the full licensed indications.

<!-- review:begin uk-lic-20261106-ezetimibe-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report contain one single-ingredient authorisation, currently valid. Please check the current MHRA record and the BNF for the full licensed indications." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ezetimibe-1 -->

---

<!-- review:begin uk-lf-20261225-ezetimibe-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ezetimibe the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 14 |
| Single ingredient or combination | Combination product | 13 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Atorvastatin/Ezetimibe | 4 |
| BNF product | Inegy | 3 |
| BNF product | Simvastatin and ezetimibe | 3 |
| BNF product | Ezetimibe | 1 |
| BNF product | Bempedoic acid/Ezetimibe | 1 |
| BNF product | Ezetrol | 1 |
| BNF product | 1 further value(s) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ezetimibe-1 -->

## Safety Considerations

- **Relations recorded in the knowledge graph (not label text)**: contraindication relations are recorded for pancreatitis, liver disease, gallbladder disease, myopathy, muscular disease, skeletal muscle disease, familial periodic paralysis, substance abuse/dependence, rhabdomyolysis and nodular fasciitis. These must be checked against the SmPC.
- **Drug Interactions**: 100 interactions were identified. Those graded Moderate are:
  - Chenodeoxycholic acid
  - Eluxadoline
  - Rosuvastatin
  - Simvastatin

  Other listed interactions (for example pantoprazole, metformin, omeprazole, morphine and vancomycin) have an unknown severity grade.

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score. No trials or directly relevant publications exist, there is no clear mechanistic rationale, and CETP deficiency is not an established condition needing LDL-lowering treatment.

**To proceed, the following is needed:**
- Evidence that CETP deficiency has a clinical need for lipid-lowering treatment
- Studies that directly examine ezetimibe in CETP deficiency
- Mechanism of action data and a mechanistic rationale
- Licensed indication, dosage form and SmPC safety information for the UK products

<!-- review:begin uk-lic-20261124c-ezetimibe-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licensed indication, dosage form and SmPC safety information for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ezetimibe-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report contain one single-ingredient authorisation, currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: ezetimibe prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c37c695b-fb40-423c-9b73-d1aa58a34db9) |
| 2026-11-24 | Corrected: "Licensed indication, dosage form and SmPC safety information for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Hyperlipidaemia (relation recorded in the knowledge graph; the licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

