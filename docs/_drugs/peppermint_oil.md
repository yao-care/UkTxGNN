---
layout: default
title: Peppermint Oil
parent: Model Prediction Only (L5)
nav_order: 483
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-25
description: "Peppermint Oil: predicted new indication Leprosy (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Peppermint oil"
predicted_indications: ["leprosy", "pneumocystosis", "coronary artery disease", "myocardial ischemia", "echinococcus granulosus infectious disease", "polyp of vocal cord", "uterine polyp", "polyp of middle ear", "cardiovascular disease", "polyp of frontal sinus"]
---

# Peppermint Oil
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

## Peppermint Oil: From an Unspecified Original Indication to Leprosy
{: .text-alpha }

## One-Sentence Summary

Peppermint oil is a long-established product listed in the UK BNF prescribing codes, but no approved indication text is available in the data compiled for this report.
The TxGNN model's highest-scoring prediction is leprosy, but the only prediction with any supporting evidence is **cardiovascular disease**, which is the focus of this report.
That evidence consists of **1 completed clinical trial** and **2 directly linked publications**, all concerning blood pressure and cardiometabolic markers rather than cardiovascular outcomes.

<!-- review:begin uk-lic-20261125-peppermint_oil-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Peppermint oil is a long-established product marketed in the UK, but no approved indication text is available in the data compiled for this report." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-peppermint_oil-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Cardiovascular disease (the highest-ranked prediction with supporting evidence; the top-scoring prediction overall, leprosy, has none) |
| TxGNN Prediction Score | 0.9913 (cardiovascular disease); leprosy 0.9980 |
| Evidence Level | L5 (cardiovascular disease); L5 for all other predictions |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (15 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 15 |
| Recommended Decision | Hold (research question only) |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available. Peppermint oil is rich in menthol and flavonoids, and its original therapeutic use cannot be confirmed from the data compiled for this report.

A small human physiology study (PMID 30070742) found that menthol combined with gastric cooling increased cardiac parasympathetic activity in healthy volunteers, which lowered heart rate. This could plausibly affect blood pressure, and the trial team behind NCT05561543 reported earlier work suggesting oral peppermint may improve systolic blood pressure and blood lipids in healthy people.

This link is plausible but unconfirmed. The evidence concerns blood pressure and cardiometabolic risk markers, not hard cardiovascular outcomes such as myocardial infarction or stroke. The results of the completed trial are not detailed in the data supplied, so the size and direction of any effect cannot be confirmed.

The other nine top-ranked predictions have no trials or literature behind them. They are leprosy, pneumocystosis, coronary artery disease, myocardial ischaemia, echinococcosis, and four polyp-type conditions (vocal cord, uterine, middle ear, frontal sinus). The high scores for the polyp conditions come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05561543](https://clinicaltrials.gov/study/NCT05561543) | Not applicable | Completed | 40 | Peppermint oil versus placebo on cardiometabolic outcomes in mild-to-moderate hypertension (2024–2025). Small, not a classic Phase 2/3 efficacy design; results not detailed in the data supplied |

No clinical trials are registered for the other nine predicted indications.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42024666](https://pubmed.ncbi.nlm.nih.gov/42024666/) | 2026 | Randomised controlled trial report | PLoS One | Twice-daily peppermint oil supplementation on cardiometabolic outcomes in pre- and stage 1 hypertension; placebo-controlled |
| [40333716](https://pubmed.ncbi.nlm.nih.gov/40333716/) | 2025 | Trial protocol | PLoS One | Protocol for the placebo-controlled trial above; hypothesis that menthol and flavonoids may offer blood pressure benefits |
| [30070742](https://pubmed.ncbi.nlm.nih.gov/30070742/) | 2018 | Human physiology study | Experimental Physiology | Gastric cooling and menthol increased cardiac parasympathetic efferent activity in healthy volunteers |
| [25037671](https://pubmed.ncbi.nlm.nih.gov/25037671/) | 2014 | Commentary | Explore | Mentions peppermint oil for irritable bowel syndrome; not cardiovascular |

Other retrieved publications concerned formulation of unrelated antihypertensive drugs or analytical methods and are not relevant.

---

<!-- review:begin uk-lt-20261225-peppermint_oil-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Peppermint Oil as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT05561543](https://clinicaltrials.gov/study/NCT05561543) | Effects of Peppermint Oil in Mild-moderate Hypertension. | N/A | Completed | 40 | University of Central Lancashire | 2024-01-01 – 2025-08-10 |
| [NCT07815899](https://clinicaltrials.gov/study/NCT07815899) | Effects of Peppermint Oil in Pre-metabolic Syndrome | N/A | Completed | 40 | University of Lancashire | 2025-01-01 – 2026-09-01 |
| [NCT05071833](https://clinicaltrials.gov/study/NCT05071833) | Effects of Peppermint Oil in Cardiometabolic Outcomes | N/A | Completed | 36 | Jonathan Sinclair | 2021-11-01 – 2022-11-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-peppermint_oil-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0102000T0AAAAAA | Peppermint oil 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0AAAFAF | Peppermint oil 0.2ml gastro-resistant modified-release caps | Peppermint oil |
| 0102000T0AAABAB | Peppermint oil liquid | Peppermint oil |
| 0102000T0BPAAAA | ActiMint 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0BIAAAA | Apercap 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0BLAAAA | Buscomint 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0BMAAAA | ColoPep 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0BJAAAA | Colomint 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0BBAAAF | Colpermin gastro-resistant modified-release capsules | Peppermint oil |
| 0102000T0BGAAAA | Equilon Herbal 0.2ml gastro-resistant capsules | Peppermint oil |
| 0104020N0BEAAAE | J Collis Browne's mixture | Opium and morphine |
| 0102000T0BCAAAA | Mintec 0.2ml gastro-resistant capsules | Peppermint oil |
| 0104020N0AAAEAE | Morphine 1mg/5ml / Peppermint oil 1.5microlitres/5ml soln | Opium and morphine |
| 0102000T0BKAAAA | PepperMinn 0.2ml gastro-resistant capsules | Peppermint oil |
| 0102000T0BNAAAA | Purosure Peppermint oil 0.2ml gastro-resistant capsules | Peppermint oil |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers above are as recorded in the compiled data and are not in the standard PL number format, so they should be verified against the MHRA and BNF records.

<!-- review:begin uk-lic-20261106-peppermint_oil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both entries are valid single-ingredient products. The identifiers above are as recorded in the compiled data and are not in the standard PL number format, so they should be verified against the MHRA and BNF records." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-peppermint_oil-1 -->

---

<!-- review:begin uk-lf-20261225-peppermint_oil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Peppermint Oil the data hold 15 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Gastro-Intestinal System | 15 |
| Single ingredient or combination | Combination product | 12 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Peppermint oil | 3 |
| BNF product | ActiMint | 1 |
| BNF product | Apercap | 1 |
| BNF product | Buscomint | 1 |
| BNF product | ColoPep | 1 |
| BNF product | Colomint | 1 |
| BNF product | 7 further value(s) | 7 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 15 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-peppermint_oil-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only supported prediction, cardiovascular disease, rests on one small completed trial (n=40) in hypertension and a plausible but unconfirmed mechanism. This is L3 evidence, with surrogate endpoints and no confirmed results. All other predictions, including the highest-scoring one (leprosy), are computational only. Safety data are also unavailable, so the drug cannot yet be screened for safety.

**To proceed, the following is needed:**
- Published results from NCT05561543 and PMID 42024666 (effect size and direction on blood pressure and lipids)
- Safety information (warnings, contraindications, interactions) from the SmPC and BNF
- Mechanism of action data, for example from DrugBank
- Approved indication text, dosage forms and verified authorisation numbers for the UK products
- Larger, adequately powered trials with clinical cardiovascular endpoints, if the hypertension findings are positive

<!-- review:begin uk-lic-20261124b-peppermint_oil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "for the two UK products" Removed the product count ("two" or "both"): the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more presentations of this drug than that, and these are BNF codes rather than authorisations. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-peppermint_oil-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both entries are valid single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "for the two UK products" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Peppermint oil is a long-established product marketed in the UK, but no approved indication text is available in the data compiled for this report." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 15 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

