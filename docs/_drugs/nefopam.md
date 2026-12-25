---
layout: default
title: Nefopam
parent: Model Prediction Only (L5)
nav_order: 438
drugbank_id: DB12293
evidence_level: L5
indication_count: 10
monitor_inn: "Nefopam"
predicted_indications: ["immature cataract", "mature cataract", "craniostenosis cataract", "tetanic cataract", "diabetes mellitus type 2 associated cataract", "cortical cataract", "nuclear senile cataract", "senile cataract", "diabetic cataract", "lumbar spinal stenosis"]
last_modified_at: 2026-11-25
description: "Nefopam: predicted new indication Immature cataract (evidence level L5). Approved use: Not stated in the UK BNF presentation code records compiled for this report"
---

# Nefopam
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

## Nefopam: From a Centrally Acting Analgesic to Immature Cataract
{: .text-alpha }

## One-Sentence Summary

Nefopam is a centrally acting non-opioid analgesic listed in the UK BNF prescribing codes in several forms, including 30 mg tablets. The TxGNN model predicts it may be effective for **immature cataract**, but **no clinical trials and no publications** support this prediction, so it is a computational signal only.

<!-- review:begin uk-lic-20261124b-nefopam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Nefopam is a centrally acting non-opioid analgesic that is currently marketed in the UK as a 30 mg tablet." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-nefopam-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF presentation code records compiled for this report |
| Predicted New Indication | Immature cataract |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-nefopam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the licence record compiled for this report" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-nefopam-1 -->

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data from DrugBank is not available. From the other information compiled for this report, nefopam is a centrally acting analgesic that inhibits the reuptake of serotonin, noradrenaline and dopamine, and modulates voltage-gated sodium and calcium channels.

No recognised pathway links these actions to lens opacification. Cataract formation is generally driven by oxidative damage, protein modification and, in some subtypes, metabolic or calcium-homeostasis disturbances. Nefopam's calcium channel effects are neuronal and have no known influence on these processes.

The TxGNN model (deep learning) gives a very high score, but near-identical scores appear across many cataract subtypes (for example mature, senile, cortical, nuclear and diabetic cataract). The score comes from the TxGNN model and may reflect similarities the model learned between related diseases, not biological evidence. On the data available, the prediction should be treated as a hypothesis with no supporting mechanism.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

For context, among the other predictions for nefopam, only lumbar spinal stenosis has any publications. These concern perioperative pain and dysesthesia, which is symptom control rather than a disease-modifying effect. They do not bear on cataract.

<!-- review:begin uk-lic-20261106-nefopam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product with a valid status. The licence record contains no indication text, so the original approved indication could not be confirmed from the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nefopam-1 -->

---

<!-- review:begin uk-lt-20261225-nefopam-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nefopam as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04622735](https://clinicaltrials.gov/study/NCT04622735) | Nefopam/Paracetamol Fixed Dose Combination in Acute Pain After Impacted Third Molar Extraction | Phase 3 | Completed | 321 | Birmingham School of Dentistry · University Dental Hospital · Edinburgh Dental Institute and 1 more site(s) | 2020-02-22 – 2022-10-20 |
| [NCT03311022](https://clinicaltrials.gov/study/NCT03311022) | Bioequivalence Study of Nefopam Hydrochloride 30mg Tablets vs Acupan® 30mg Tablets in Healthy Subjects | Phase 1 | Completed | 29 | BioKinetic Europe Ltd | 2015-11-06 – 2015-12-21 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-nefopam-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0407010P0AAAAAA | Nefopam 20mg/1ml solution for injection ampoules | Nefopam hydrochloride |
| 0407010P0AAAEAE | Nefopam 20mg/5ml oral suspension | Nefopam hydrochloride |
| 0407010P0AAABAB | Nefopam 30mg tablets | Nefopam hydrochloride |
| 0407010P0AAAFAF | Nefopam 30mg/5ml oral suspension | Nefopam hydrochloride |
| 0407010P0AAAGAG | Nefopam 60mg tablets | Nefopam hydrochloride |
| 0407010P0BBABAA | Acupan 20mg/1ml solution for injection ampoules | Nefopam hydrochloride |
| 0407010P0BBAAAB | Acupan 30mg tablets | Nefopam hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-nefopam-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nefopam the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 7 |
| Single ingredient or combination | Single ingredient | 5 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Nefopam hydrochloride | 5 |
| BNF product | Acupan | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nefopam-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query returned no results, which means no interaction data are available rather than that none exist.
- **Reported adverse event**: A case report describes status epilepticus attributed to nefopam (PMID 25535527). This is consistent with its known effects on seizure threshold and its anticholinergic and sympathomimetic adverse effects.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. There are no trials or publications on immature cataract, and no plausible mechanistic link. Core safety data are also missing.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a credible biological rationale linking nefopam to lens opacification
- Preclinical evidence (for example lens models) or any clinical study directly addressing cataract
- The SmPC warnings and contraindications, and the licensed indication text, for the UK products
- A route and formulation assessment. Cataract would probably need ocular delivery, while the UK BNF-listed products are tablets, oral suspensions and injections.
- Given the seizure risk, a safety review before any consideration in an older population, in which cataract is most common

<!-- review:begin uk-lic-20261124c-nefopam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The SmPC warnings and contraindications, and the licensed indication text, for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-nefopam-1 -->

<!-- review:begin uk-lic-20261125-nefopam-1 -->

> **Review correction (2026-11-25)**: Originally stated: "A route and formulation assessment. Cataract would probably need ocular delivery, while the marketed product is an oral tablet." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-nefopam-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient product with a valid status. The licence record contains no indication text, so the original approved indication" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Nefopam is a centrally acting non-opioid analgesic that is currently marketed in the UK as a 30 mg tablet." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The SmPC warnings and contraindications, and the licensed indication text, for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the licence record compiled for this report &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the licence record compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "A route and formulation assessment. Cataract would probably need ocular delivery, while the marketed product is an oral tablet." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

