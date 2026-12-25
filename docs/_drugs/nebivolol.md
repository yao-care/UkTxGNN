---
layout: default
title: Nebivolol
parent: Model Prediction Only (L5)
nav_order: 436
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-20
description: "Nebivolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertension (hypertensive disorder)"
monitor_inn: "Nebivolol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome"]
---

# Nebivolol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Nebivolol: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Nebivolol is a beta-blocker originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but there are currently **no clinical trials** and **no directly relevant publications** supporting this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (hypertensive disorder) |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nebivolol: "The mechanism of action of the antihypertensive response of BYSTOLIC has not been definitively established. Possible factors that may be involved include: decreased heart rate, decreased myocardial contractility, diminution of tonic sympathetic outflow to the periphery from cerebral vasomotor centers, suppression of renin activity and vasodilation and decreased peripheral vascular resistance." ([DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8), label version 2024-08-01; accessed 2026-11-19.) Based on known pharmacology, nebivolol is a highly selective beta-1 blocker that also promotes nitric oxide-mediated vasodilation. Its efficacy in hypertension is established, and it may mechanistically lower blood pressure in hypertensive renal disease.

The high TxGNN score (0.9942) most likely reflects the close relationship between this condition and nebivolol's existing hypertension indication, rather than independent clinical evidence. Malignant hypertension with renal involvement is an acute emergency that is usually managed with intravenous agents, so oral nebivolol has no established role.

Other predictions with the same evidence level (L5, no trials or literature) include:
- **Malignant renovascular hypertension** (score 0.9942): beta-1 blockade reduces renin release, which is theoretically relevant.
- **Pulmonary hypertension with unclear multifactorial mechanism** (score 0.9939): beta-blockers are generally used cautiously in pulmonary arterial hypertension because of concerns about right ventricular function.
- **Pulmonary hypertension owing to lung disease and/or hypoxia** (score 0.9939): the 12 publications retrieved are mostly preclinical organ-protection studies and do not assess pulmonary hypertension outcomes. The eNOS/Hif1α signalling findings offer only a weak mechanistic hint.
- **Braddock syndrome** (score 0.9914): no clear mechanistic rationale can be derived from the available data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top predicted indication (malignant hypertensive renal disease).

<!-- review:begin uk-lt-20261225-nebivolol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nebivolol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT07969936](https://clinicaltrials.gov/study/NCT07969936) | Medicine for Women With ANOCA | Phase 2 | Not Yet Recruiting | 180 | Queen Elizabeth University Hospital · Leeds General Infirmary · Guys and St Thomas Hospital and 2 more site(s) | 2027-03-24 – 2029-04-06 |
| [NCT00125853](https://clinicaltrials.gov/study/NCT00125853) | The Effect of Nebivolol on Insulin Sensitivity | N/A | Completed | 54 | Imperial College London | 2006-07 – 2009-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-nebivolol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0204000ABAAADAD | Nebivolol 1.25mg tablets | Nebivolol |
| 0204000ABAAACAC | Nebivolol 10mg tablets | Nebivolol |
| 0204000ABAAABAB | Nebivolol 2.5mg tablets | Nebivolol |
| 0204000ABAAAAAA | Nebivolol 5mg tablets | Nebivolol |
| 0204000ABBCAAAA | Hypoloc 5mg tablets | Nebivolol |
| 0204000ABBBAAAA | Nebilet 5mg tablets | Nebivolol |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA record, the SmPC and the BNF for the full licensed indications and the product's formal authorisation number.

<!-- review:begin uk-lic-20261106-nebivolol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report list one valid single-ingredient authorisation. Please check the current MHRA record, the SmPC and the BNF for the full licensed indications and the product's formal authorisation number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nebivolol-1 -->

<!-- review:begin uk-lf-20261225-nebivolol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nebivolol the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 6 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Nebivolol | 4 |
| BNF product | Hypoloc | 1 |
| BNF product | Nebilet | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nebivolol-1 -->

## Safety Considerations

- **Contraindication-related conditions (knowledge graph, not label text)**: liver failure, liver disease, gallbladder disease, diabetes mellitus, diabetic ketoacidosis, peripheral vascular disease (including intermittent claudication and peripheral arterial disease), hypoglycaemia, atrioventricular block, bronchial disease, sick sinus syndrome (including familial form).
- **Drug Interactions**: 100 interactions were identified, of which the 20 reviewed are mostly moderate. Examples:
  - Epinephrine
  - Bupropion
  - Morphine
  - Canagliflozin, dapagliflozin and chlorpropamide
  - Systemic corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone)
  - Anticholinergics (atropine, hyoscyamine, glycopyrronium, dicyclomine)
  - Minor interactions include acetylsalicylic acid and magnesium oxide.

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported by model output only (L5). There are no clinical trials or relevant publications, and malignant hypertensive renal disease is an acute emergency normally treated with intravenous agents. The same applies to the other four predicted indications.

**To proceed, the following is needed:**
- Mechanism of action data for nebivolol
- Label-based warnings and contraindications from the SmPC and BNF, to allow safety screening
- Clinical or observational evidence in malignant hypertensive renal disease or renovascular hypertension
- Assessment of whether an oral beta-blocker has any plausible role in the acute setting
- Confirmation of the licensed indication and authorisation details from the MHRA record

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report list one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

