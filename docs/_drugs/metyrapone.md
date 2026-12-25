---
layout: default
title: Metyrapone
parent: Model Prediction Only (L5)
nav_order: 410
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Metyrapone: predicted new indication Exercise-induced malignant hyperthermia (evidence level L5). Approved use: Not recorded in the UK BNF prescribing code data compiled for this report (pharmac…"
monitor_inn: "Metyrapone"
predicted_indications: ["exercise-induced malignant hyperthermia", "King-Denborough syndrome", "central core myopathy", "moderate multiminicore disease with hand involvement", "congenital multicore myopathy with external ophthalmoplegia", "myopathy, centronuclear", "familial periodic paralysis", "renal tubular acidosis", "malignant hyperthermia of anesthesia"]
---

# Metyrapone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Metyrapone: From Cortisol Synthesis Inhibition to Exercise-Induced Malignant Hyperthermia
{: .text-alpha }

## One-Sentence Summary

Metyrapone is an inhibitor of adrenal steroid synthesis, used as a diagnostic tool for hypothalamic-pituitary function and occasionally in the treatment of Cushing's syndrome.
The TxGNN model predicts it may be effective for **exercise-induced malignant hyperthermia**, but there are **no clinical trials and no publications** supporting this prediction, so it rests on a computational signal alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the UK BNF prescribing code data compiled for this report (pharmacology sources describe use in diagnostic testing of hypothalamic-pituitary function and in Cushing's syndrome) |
| Predicted New Indication | Exercise-induced malignant hyperthermia |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-metyrapone-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not recorded in the UK licence data compiled for this report (pharmacology sources describe use in diagnostic testing of hypothalamic-pituitary function and in Cushing's syndrome)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-metyrapone-2 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metyrapone: "The pharmacological effect of Metopirone is to reduce cortisol and corticosterone production by inhibiting the 11-beta-hydroxylation reaction in the adrenal cortex. Removal of the strong inhibitory feedback mechanism exerted by cortisol results in an increase in adrenocorticotropic hormone (ACTH) production by the pituitary." ([DailyMed: Metopirone (metyrapone) prescribing information, ESTEVE PHARMACEUTICALS, S.A.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4046b167-7a46-8f4a-e063-6394a90a147f), label version 2026-05-19; accessed 2026-11-19.) From pharmacology sources, metyrapone inhibits 11-beta-hydroxylase (CYP11B1) and, to a lesser extent, CYP11B2, which blocks the final step of cortisol synthesis in the adrenal gland.

Malignant hyperthermia is a different kind of disorder. It is driven by dysregulated calcium release through the skeletal muscle ryanodine receptor (RYR1). Cortisol synthesis inhibition does not address this pathway, and no mechanistic link has been established. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as the myopathies and malignant hyperthermia, not biological evidence or a pharmacological rationale.

The other top-ranked predictions are also muscle or electrolyte disorders (for example malignant hyperthermia susceptibility, King-Denborough syndrome, central core myopathy, centronuclear myopathy and familial periodic paralysis). They share the same weakness: there is no plausible mechanistic connection to steroidogenesis inhibition.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No publications were found for the lead prediction (exercise-induced malignant hyperthermia). For a lower-ranked prediction, familial periodic paralysis, one historical paper was found:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [4322666](https://pubmed.ncbi.nlm.nih.gov/4322666/) | 1971 | Other (historical physiological study) | The Journal of Clinical Investigation | In one patient with hyperkalaemic periodic paralysis, attacks were induced by potassium chloride, corticotropin-gel and several glucocorticoids, but not by mineralocorticoids or by ACTH-gel plus metyrapone. This is a tangential physiological observation, not evidence of therapeutic benefit. |

---

<!-- review:begin uk-lt-20261225-metyrapone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Metyrapone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01375920](https://clinicaltrials.gov/study/NCT01375920) | Antiglucocorticoid Augmentation of antiDepressants in Depression | Phase 3 | Completed | 190 | Stockton Affective Disorders Service · Newcastle Community Mental Health Team · Regional Affective Disorders Service and 8 more site(s) | 2011-02 – 2013-06 |
| [NCT00426608](https://clinicaltrials.gov/study/NCT00426608) | To Investigate Effects GSK561679 on Part of the Body's System That Controls the Balance of Many of the Hormones. | Phase 1 | Completed | 20 | GSK Investigational Site | 2006-10-06 – 2007-01-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-metyrapone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0607030M0AAAAAA | Metyrapone 250mg capsules | Metyrapone |
| 0607030M0BBAAAA | Metopirone 250mg capsules | Metyrapone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code suggests placement in the endocrine chapter, but the approved indication text was not available.

<!-- review:begin uk-lic-20261106-metyrapone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. The BNF classification code suggests placement in the endocrine chapter, but the approved indication text was not available." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-metyrapone-1 -->

---

<!-- review:begin uk-lf-20261225-metyrapone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Metyrapone the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Metyrapone | 1 |
| BNF product | Metopirone | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-metyrapone-1 -->

## Cytotoxicity

Not applicable. Metyrapone is an endocrine agent and not an antineoplastic drug, so this section is omitted.

---

## Safety Considerations

- **Contraindications (from knowledge-graph drug-disease contraindication edges, not label text):** Addison disease, chronic primary adrenal insufficiency, adrenal insufficiency, adrenocortical insufficiency, congenital adrenal hyperplasia, familial glucocorticoid deficiency, X-linked adrenal hypoplasia congenita, familial adrenal hypoplasia with absent pituitary luteinising hormone, and inherited isolated adrenal insufficiency due to partial CYP11A1 deficiency. This is consistent with the drug's cortisol-lowering action.
- **Drug Interactions:** 12 interaction records were found. Ten are of Moderate severity and involve oestrogen-containing products (ethinylestradiol, estradiol, conjugated oestrogens, mestranol, esterified oestrogens, estrone sulfate, and topical forms) and cyproheptadine. The remaining two are pharmacological target records (CYP11B1 and CYP11B2) rather than drug-drug interactions.

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications (evidence level L5), and there is no plausible mechanistic link between inhibition of cortisol synthesis and RYR1-driven malignant hyperthermia. Standard management relies on dantrolene, which acts on RYR1. The drug would also be risky in patients with adrenal insufficiency.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis connecting CYP11B1 inhibition to the pathophysiology of malignant hyperthermia, supported by preclinical data
- Mechanism of action data and the approved indication text from the SmPC and BNF
- Complete label warnings and contraindications for a safety screen
- Any preclinical or clinical evidence before reconsideration, since none exists at present

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Metopirone (metyrapone) prescribing information, ESTEVE PHARMACEUTICALS, S.A.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4046b167-7a46-8f4a-e063-6394a90a147f) |
| 2026-11-24 | Corrected: "Approved use: Not recorded in the UK licence data compiled for this report (pharmac" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not recorded in the UK licence data compiled for this report (pharmacology sources describe use in diagnostic testing of hypothalamic-pituitary function and in Cushing's syndrome) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

