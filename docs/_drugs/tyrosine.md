---
layout: default
title: Tyrosine
parent: Model Prediction Only (L5)
nav_order: 647
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Tyrosine: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Not recorded in the available UK BNF prescribing code data"
monitor_inn: "Tyrosine"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "angle-closure glaucoma", "hyperthyroidism", "postural orthostatic tachycardia syndrome", "hyperthyroxinemia", "resistance to thyroid hormone due to a mutation in thyroid hormone receptor beta", "traumatic glaucoma", "aqueous misdirection", "neovascular glaucoma"]
---

# Tyrosine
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

## Tyrosine: From an Unspecified Original Indication to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Tyrosine is an amino acid and catecholamine and thyroid hormone precursor. The data compiled for this report do not record a specific approved indication for it.
The TxGNN model ranks **cauda equina syndrome** as its top prediction, but **no clinical trials and no publications** support this direction (Evidence Level L5, model prediction only).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the available UK BNF prescribing code data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-tyrosine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not recorded in the available marketing authorisation data" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-tyrosine-1 -->

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available for this drug. Tyrosine is a dietary amino acid and a known precursor of catecholamines (dopamine, noradrenaline) and of thyroid hormones. No approved original indication is recorded in the data compiled for this report, so a link between an established use and the predicted one cannot be drawn.

Cauda equina syndrome is a compressive neurological emergency treated surgically. There is no clear mechanistic link between tyrosine and this condition. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as evidence of benefit.

**Other predictions reviewed (all rated L5 except where noted, all Hold):**

| Rank | Predicted Indication | Score | Comment |
|---|---|---|---|
| 2 | Neurogenic bladder (obsolete term) | 0.9955 | Speculative link via catecholamine control of the bladder. No evidence, and the disease term is ambiguous. |
| 3 | Angle-closure glaucoma | 0.9954 | No direct mechanism. Retrieved papers are association or descriptive studies only. |
| 4 | Hyperthyroidism | 0.9951 | Tyrosine is a thyroid hormone substrate, so benefit is mechanistically doubtful and it may be counterproductive. |
| 5 | Postural orthostatic tachycardia syndrome | 0.9946 | Catecholamine precursor, which is plausible, but the only paper is a case report using a tyrosine hydroxylase inhibitor (opposite pharmacology). Evidence Level L4. |
| 6 | Hyperthyroxinemia | 0.9946 | Tyrosine is a thyroxine precursor, so lowering thyroxine is unlikely. |
| 7 | Resistance to thyroid hormone (TRβ mutation) | 0.9940 | Receptor-level defect that a hormone substrate would not correct. |
| 8 | Aqueous misdirection | 0.9935 | No plausible mechanism. |
| 9 | Traumatic glaucoma | 0.9935 | No direct mechanism. |
| 10 | Neovascular glaucoma | 0.9932 | No direct mechanism. Standard care is anti-VEGF therapy, laser and surgery. |

## Clinical Trial Evidence

Currently no related clinical trials registered for cauda equina syndrome.

For completeness, one trial was found for a lower-ranked prediction (hyperthyroidism):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT06264544](https://clinicaltrials.gov/study/NCT06264544) | Not applicable | Not yet recruiting | 150 | Placebo-controlled trial of a zinc, selenium and L-tyrosine supplement to prevent thyrotoxicosis in adults with the SEPP1 r25191G/A polymorphism and raised TPOAb. Tyrosine is not the sole intervention, so it gives no direct evidence. |

## Literature Evidence

Currently no related literature available for cauda equina syndrome.

The most relevant items found for other predictions are shown below. None tests tyrosine as a treatment.

<!-- review:begin uk-lic-20261106-tyrosine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This record is a single valid single-ingredient authorisation. Its number does not follow the standard MHRA "PL XXXXX/XXXX" format, so the product details should be verified against the MHRA register and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tyrosine-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39063020](https://pubmed.ncbi.nlm.nih.gov/39063020/) | 2024 | Case report | Int J Mol Sci | Stress-related chronic fatigue syndrome responding to alpha-methyl-p-tyrosine, a tyrosine hydroxylase inhibitor. Indirect and pharmacologically opposite to tyrosine (POTS prediction). |
| [42812246](https://pubmed.ncbi.nlm.nih.gov/42812246/) | 2026 | Cohort | Front Med | Plasma amino acid changes associated with ocular parameters in early primary angle-closure glaucoma. An association study, not a treatment study. |
| [36848916](https://pubmed.ncbi.nlm.nih.gov/36848916/) | 2023 | Review | Lancet Diabetes Endocrinol | General review of hyperthyroidism causes, diagnosis and management. |
| [35087972](https://pubmed.ncbi.nlm.nih.gov/35087972/) | 2021 | Review | Rom J Ophthalmol | Review of neovascular glaucoma causes and treatment. No tyrosine content. |
| [10579356](https://pubmed.ncbi.nlm.nih.gov/10579356/) | 1999 | Basic research | Endocrinology | Novel thyroid hormone receptor beta mutations impairing ligand binding. No tyrosine intervention. |

<!-- review:begin uk-lt-20261225-tyrosine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tyrosine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03462303](https://clinicaltrials.gov/study/NCT03462303) | Modulation of Cognitive Flexibility by Tyrosine Depletion and Transcranial Direct Current Stimulation | N/A | Completed | 36 | Department of Psychology labs | 2018-02-12 – 2018-06-30 |
| [NCT03845920](https://clinicaltrials.gov/study/NCT03845920) | Mod of Cognitive Flexibility by tDCS, Tyrosine Polymorphisms in the COMT Gene | N/A | Unknown | 32 | Psychology labs | 2019-02-18 – 2019-09-30 |
| [NCT03068884](https://clinicaltrials.gov/study/NCT03068884) | Dopamine Dorsolateral Prefrontal Cortex Behavioural Flexibility | N/A | Completed | 24 | Psychology laboratories | 2017-03-01 – 2018-01-31 |
| [NCT06584123](https://clinicaltrials.gov/study/NCT06584123) | Molecular Pituitary Imaging Using 18F-FET PET | N/A | Recruiting | 20 | Cambridge University Hospitals | 2024-09-03 – 2026-12-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-tyrosine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 091101000AAFEFE | Tyrosine 500mg capsules | Other amino acidandnutritional agent preparations |
| 0913213A0BHAAAG | L-Tyrosine powder | Powder single L-amino acid supplement (0913213) |
| 091101000BBIFFE | Solgar L-Tyrosine 500mg capsules | Other amino acidandnutritional agent preparations |
| 0913213A0AAAGAG | Tyrosine powder | Powder single L-amino acid supplement (0913213) |
| 0913213A0BCAAAB | Tyrosine1000 oral powder 4g sachets | Powder single L-amino acid supplement (0913213) |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-tyrosine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tyrosine the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 5 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Generic compound preparation BNF 0911010 | 1 |
| BNF product | L-Tyrosine powder single L-amino acid supplement | 1 |
| BNF product | Proprietary compound preparation BNF 0911010 | 1 |
| BNF product | Powder single L-amino acid supplement (0913213) | 1 |
| BNF product | Tyrosine1000 powder single L-amino acid supplement | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tyrosine-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

No drug interaction records were found in the data compiled for this report. Because tyrosine is a thyroid hormone and catecholamine precursor, the thyroid-related predictions in particular would need careful safety assessment before any evaluation.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All ten predictions rest on model scores alone (L5, with one L4 for POTS). None has supporting trials or literature showing benefit from tyrosine. For several, particularly the thyroid conditions, the mechanism argues against benefit.

**To proceed, the following is needed:**
- Product label information (approved indications, warnings, contraindications) for the authorised tyrosine product, which is currently missing and blocks safety screening
- Mechanism of action data
- A clearly defined original indication to anchor the repurposing rationale
- Direct clinical or mechanistic evidence for tyrosine in any candidate indication. POTS, with its catecholamine rationale, would be the most plausible one to explore first.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This record is a single valid single-ingredient authorisation. Its number does not follow the standard MHRA "PL XXXXX/XXXX" format, so the p" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not recorded in the available marketing authorisation data &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not recorded in the available marketing authorisation data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

