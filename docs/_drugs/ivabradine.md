---
layout: default
title: Ivabradine
parent: Model Prediction Only (L5)
nav_order: 347
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Ivabradine"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "nephrogenic syndrome of inappropriate antidiuresis"]
description: "Ivabradine: predicted new indication Hypertrichosis (disease) (evidence level L5). In the UK: 5 NHSBSA BNF presentation codes"
---

# Ivabradine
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

## Ivabradine: Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Ivabradine is a heart-rate-lowering medicine listed in the UK BNF prescribing codes as tablets in several strengths, including 5 mg.
The TxGNN model predicts it may be effective for **hypertrichosis**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction, so it rests on computational prediction alone.

<!-- review:begin uk-lic-20261124b-ivabradine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Ivabradine is a heart-rate-lowering medicine that has a UK marketing authorisation as a 5 mg tablet." Corrected: this site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which does not include MHRA marketing authorisations, and it lists this drug as tablets in more than one strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-ivabradine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertrichosis (disease) |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Ivabradine inhibits HCN (hyperpolarisation-activated cyclic nucleotide-gated) channels, mainly HCN4 in the sinoatrial node, which lowers heart rate. According to the Mechanism of Action section of the US FDA-approved prescribing information for ivabradine: "Corlanor blocks the hyperpolarization-activated cyclic nucleotide-gated (HCN) channel responsible for the cardiac pacemaker I f current, which regulates heart rate. In clinical electrophysiology studies, the cardiac effects were most pronounced in the sinoatrial (SA) node, but prolongation of the AH interval has occurred as has PR interval prolongation." ([DailyMed: Corlanor (ivabradine) prescribing information, Amgen Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=92018a65-38f6-45f7-91d4-a34921b81d0d), label version 2026-11-09; accessed 2026-11-19.) The approved indication text is also missing, so the relationship between the original and predicted uses cannot be assessed directly.

No direct mechanistic link between HCN channel inhibition and hypertrichosis has been established. HCN channels are expressed in some non-cardiac tissues, but a role in hair follicle biology is speculative. Ambras-type hypertrichosis, for example, is linked to genomic rearrangements near TRPS1, which is not an HCN pathway.

The very high score (0.9979) is a TxGNN model (deep learning) prediction only. The other top-ranked predictions are also hair- or developmental-related conditions, and they likely share network neighbours with hypertrichosis rather than providing independent biological support. Other predictions with the same L5 evidence level and a Hold recommendation:

- Ambras type hypertrichosis universalis congenita (0.9972)
- Malformation syndrome with odontal and/or periodontal component (0.9972)
- Syndrome with a Dandy-Walker malformation as major feature (0.9970)
- Isolated genetic hair shaft abnormality (0.9969)
- Nephrogenic syndrome of inappropriate antidiuresis (0.9908)

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-ivabradine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ivabradine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02507050](https://clinicaltrials.gov/study/NCT02507050) | Ivabradine and Post-revascularisation Microcirculatory Dysfunction | Phase 4 | Withdrawn | 0 | Liverpool Heart and Chest Hospital | 2016-03 – 2016-03 |
| [NCT02446990](https://clinicaltrials.gov/study/NCT02446990) | Effects of Ivabradine in Patients With Stable Coronary Artery Disease Without Clinical Heart Failure | Phase 3 | Completed | 19102 | Royal Brompton Hospital | 2009-09 – 2014-01 |
| [NCT00143507](https://clinicaltrials.gov/study/NCT00143507) | The BEAUTIFUL Study: Effects of Ivabradine in Patients With Stable Coronary Artery Disease and Left Ventricular Systolic Dysfunction | Phase 3 | Completed | 10917 | Royal Brompton National Heart and Lung Hospital | 2004-12 – 2008-02 |
| [NCT02354573](https://clinicaltrials.gov/study/NCT02354573) | The Role of Chronotropic Incompetence in Heart Failure With Normal Ejection Fraction (HFNEF) | N/A | Completed | 121 | Univesrtity of Oxford, John Radcliffe Hospital | 2011-12 – 2014-01 |
| [NCT02247245](https://clinicaltrials.gov/study/NCT02247245) | The Influence of Heart Rate Limitation on Exercise Tolerance in Pacemaker Patients. | N/A | Completed | 40 | Leeds Institute of Cardiovascular and Metabolic Medicine | 2014-09 – 2015-09 |
| [NCT02086422](https://clinicaltrials.gov/study/NCT02086422) | Iatrogenic Chronotropic Incompetence and Exercise Tolerance in Heart Failure | N/A | Unknown | – | Leeds Teaching Hospitals NHS Trust | 2013-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ivabradine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0206030Y0AAACAC | Ivabradine 2.5mg tablets | Ivabradine |
| 0206030Y0AAAAAA | Ivabradine 5mg tablets | Ivabradine |
| 0206030Y0AAABAB | Ivabradine 7.5mg tablets | Ivabradine |
| 0206030Y0BBAAAA | Procoralan 5mg tablets | Ivabradine |
| 0206030Y0BBABAB | Procoralan 7.5mg tablets | Ivabradine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed number is a BNF-style product code rather than a PL number. Ivabradine falls within BNF chapter 2 (cardiovascular system).

<!-- review:begin uk-lf-20261225-ivabradine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ivabradine the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 5 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Ivabradine | 3 |
| BNF product | Procoralan | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ivabradine-1 -->

## Safety Considerations

**Drug Interactions**

The data compiled for this report list 100 interacting drugs, of which 20 are shown here. Several are rated **Major**:

- Aprepitant
- Clarithromycin
- Cisapride
- Clotrimazole
- Cobicistat
- Dolasetron
- Granisetron
- Levofloxacin
- Ondansetron
- Palonosetron
- Papaverine

**Moderate** interactions include famotidine, ranitidine, cimetidine, nizatidine, dexamethasone, metreleptin, miconazole and troglitazone.

Many of these are CYP3A4 inhibitors or QT-prolonging agents, so interaction review is essential before any use.

For warnings and contraindications, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported by a model score alone, with no trials, no publications and no plausible mechanistic link between HCN channel inhibition and hair growth or the genetic causes of hypertrichosis.

**To proceed, the following is needed:**
- Confirmed approved indication text and licence details
- Mechanism of action data and a biological rationale linking HCN channels to hair follicle biology
- Preclinical evidence (for example, HCN expression in hair follicles) before any clinical work
- Safety screening using SmPC warnings and contraindications, which are not yet available
- A risk-benefit assessment for non-cardiac use, given the interaction burden

<!-- review:begin uk-lic-20261106-ivabradine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirmed approved indication text and licence details (the regulatory entry is incomplete)" Removed: it said licence data still had to be fetched from the MHRA or that licence records were incomplete; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which does not contain MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ivabradine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "(the regulatory entry is incomplete)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report, and t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Corlanor (ivabradine) prescribing information, Amgen Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=92018a65-38f6-45f7-91d4-a34921b81d0d) |
| 2026-11-24 | Corrected: "Ivabradine is a heart-rate-lowering medicine that has a UK marketing authorisation as a 5 mg tablet." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

