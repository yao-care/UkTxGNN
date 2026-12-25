---
layout: default
title: Atenolol
parent: Model Prediction Only (L5)
nav_order: 77
evidence_level: L5
indication_count: 5
monitor_inn: "Atenolol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome", "chronic pulmonary heart disease"]
last_modified_at: 2026-11-24
description: "Atenolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertension and myocardial infarction"
---

# Atenolol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Atenolol: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Atenolol is a beta-1 selective blocker originally used for hypertension and myocardial infarction.
The TxGNN model predicts it may be useful for **malignant hypertensive renal disease**,
but the data compiled for this report contain **no clinical trials and no publications** for this indication, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension and myocardial infarction (relations recorded in the knowledge graph; no licence indication text is available for the UK products) |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (38 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 38 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-atenolol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Hypertension and myocardial infarction (relations recorded in the knowledge graph; no licence indication text is available for the UK product)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-atenolol-1 -->

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for atenolol: "TENORMIN is a beta 1 -selective (cardioselective) beta-adrenergic receptor blocking agent without membrane stabilizing or intrinsic sympathomimetic (partial agonist) activities. This preferential effect is not absolute, however, and at higher doses, TENORMIN inhibits beta 2 -adrenoreceptors, chiefly located in the bronchial and vascular musculature." ([DailyMed: Tenormin (atenolol) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e850b1e-28a4-4ff8-8ed7-bb0b29faa28a), label version 2025-09-18; accessed 2026-11-19.) Based on general pharmacology, atenolol is a beta-1 selective blocker that lowers blood pressure and reduces renin release. That is biologically plausible for hypertensive renal disease.

Malignant hypertensive renal disease is a severe form of hypertension with kidney involvement. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

There are important caveats. Malignant hypertension with renal involvement is usually managed acutely with intravenous agents, and beta-blockers are not first line. Atenolol is cleared by the kidney, so dose adjustment is needed in renal impairment. The score is a model prediction only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-atenolol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Atenolol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01295047](https://clinicaltrials.gov/study/NCT01295047) | Comparison of Medical Therapies in Marfan Syndrome. | Phase 4 | Completed | 18 | Wales Heart Research Institute, Cardiff University | 2006-07 – 2008-12 |
| [NCT03082014](https://clinicaltrials.gov/study/NCT03082014) | Effects of Amlodipine and Other Blood Pressure Lowering Agents on Microvascular Function | Phase 3 | Terminated | 101 | Nuffield Department of Clinical Neurosciences · Centre for Clinical Brain Sciences | 2018-02-22 – 2022-07-28 |
| [NCT00125853](https://clinicaltrials.gov/study/NCT00125853) | The Effect of Nebivolol on Insulin Sensitivity | N/A | Completed | 54 | Imperial College London | 2006-07 – 2009-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-atenolol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0204000E0AAACAC | Atenolol 100mg tablets | Atenolol |
| 0204000E0AAASAS | Atenolol 10mg/5ml oral liquid | Atenolol |
| 0204000E0AAAQAQ | Atenolol 12.5mg/5ml oral liquid | Atenolol |
| 0204000E0AAAGAG | Atenolol 25mg tablets | Atenolol |
| 0204000E0AAANAN | Atenolol 25mg/5ml oral liquid | Atenolol |
| 0204000E0AAAAAA | Atenolol 25mg/5ml oral solution sugar free | Atenolol |
| 0204000E0AAAMAM | Atenolol 3.125mg/5ml oral liquid | Atenolol |
| 0204000E0AAAPAP | Atenolol 3mg/5ml oral liquid | Atenolol |
| 0204000E0AAABAB | Atenolol 50mg tablets | Atenolol |
| 0204000E0AAARAR | Atenolol 50mg/5ml oral liquid | Atenolol |
| 0204000E0AAADAD | Atenolol 5mg/10ml solution for injection ampoules | Atenolol |
| 0204000E0BEABAC | Antipressan 100mg tablets | Atenolol |
| 0204000E0BEACAG | Antipressan 25mg tablets | Atenolol |
| 0204000E0BEAAAB | Antipressan 50mg tablets | Atenolol |
| 0204000E0BCADAC | Atenix 100 tablets | Atenolol |
| 0204000E0BCAEAG | Atenix 25 tablets | Atenolol |
| 0204000E0BCACAB | Atenix 50 tablets | Atenolol |
| 020400040BDABAB | Atenix Co 100 tablets | Co-tenidone (Atenolol/chlortalidone) |
| 020400040BDAAAA | Atenix Co 50 tablets | Co-tenidone (Atenolol/chlortalidone) |
| 0204000A0AAAAAA | Atenolol 25mg / Bendroflumethiazide 1.25mg capsules | Atenolol with thiazides |

Showing 20 of 38 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier appears to be a BNF-style product code rather than a PL number. The list is complete.

<!-- review:begin uk-lic-20261106-atenolol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is one single-ingredient product record, listed as valid. The identifier appears to be a BNF-style product code rather than a PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-atenolol-1 -->

<!-- review:begin uk-lf-20261225-atenolol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Atenolol the data hold 38 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 38 |
| Single ingredient or combination | Combination product | 27 |
| Single ingredient or combination | Single ingredient | 11 |
| BNF product | Atenolol | 11 |
| BNF product | Tenormin | 5 |
| BNF product | Antipressan | 3 |
| BNF product | Atenix | 3 |
| BNF product | Co-tenidone | 3 |
| BNF product | Atenix Co | 2 |
| BNF product | 10 further value(s) | 11 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 38 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-atenolol-1 -->

## Safety Considerations

- **Contraindications recorded in the knowledge graph (not label text):** liver failure, asthma (including intrinsic and allergic asthma), type 1 and type 2 diabetes mellitus, diabetic ketoacidosis, atrioventricular block, Raynaud disease, anaphylaxis, anuria, systemic lupus erythematosus, pancreatitis, gout, psoriasis, anxiety and related disorders, and several electrolyte or metabolic disorders (potassium deficiency, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disease). These are knowledge-graph relations and should be checked against the SmPC.
- **Drug interactions:** 100 interactions were found. Those listed include moderate-level interactions with epinephrine, hydrocortisone, hyoscyamine, bupropion, triamcinolone, morphine, acetohexamide, atropine, betamethasone, budesonide and several calcium salts. Minor interactions include acetylsalicylic acid, aluminium hydroxide and attapulgite.
- **Renal consideration:** atenolol is cleared renally, so dose adjustment is needed in renal impairment, which is directly relevant to the predicted indication.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but no trial or publication studies atenolol in malignant hypertensive renal disease (Evidence Level L5). Guideline practice favours intravenous agents in the acute setting, and renal clearance adds a dosing concern.

**To proceed, the following is needed:**
- Clinical or observational studies of atenolol in hypertensive renal disease
- Mechanism of action data to support the link
- Licence indication text and SmPC safety information for the UK products
- A review of dosing and safety in renal impairment

<!-- review:begin uk-lic-20261124c-atenolol-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and SmPC safety information for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-atenolol-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is one single-ingredient product record, listed as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tenormin (atenolol) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e850b1e-28a4-4ff8-8ed7-bb0b29faa28a) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Hypertension and myocardial infarction (relations recorded in the knowledge graph; no licence indication text is available for the UK product) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licence indication text and SmPC safety information for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 38 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

