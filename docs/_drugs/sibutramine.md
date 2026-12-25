---
layout: default
title: Sibutramine
parent: Model Prediction Only (L5)
nav_order: 568
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Sibutramine"
predicted_indications: ["hypervitaminosis", "proximal 16p11.2 microdeletion syndrome", "obsolete hypertelorism (disease)", "frontorhiny"]
description: "Sibutramine: predicted new indication Hypervitaminosis (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Sibutramine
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

## Sibutramine: Hypervitaminosis
{: .text-alpha }

## One-Sentence Summary

Sibutramine was originally used to treat obesity, including monogenic obesity.
The TxGNN model predicts it may be effective for **hypervitaminosis**, but there are **no clinical trials and no publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypervitaminosis |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sibutramine as: Monoamine transporter inhibitor ([ChEMBL CHEMBL3989830 (sibutramine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3989830), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, sibutramine is a serotonin-noradrenaline reuptake inhibitor (SNRI) that was used for appetite suppression, and its use in obesity is its established role.

No plausible mechanistic link to hypervitaminosis has been identified. Hypervitaminosis results from excess vitamin intake and is managed by stopping the offending supplement and providing supportive care. An appetite suppressant has no obvious role in this process. The high score (0.9998) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It has no clinical or literature support.

Other predictions for this drug are equally weak. The proximal 16p11.2 microdeletion syndrome prediction (0.9998) most likely reflects the shared obesity phenotype, while the predictions for obsolete hypertelorism (0.9997) and frontorhiny (0.9995) have no plausible pharmacological basis. All four have no trials or publications and are rated L5 with a recommendation to hold.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-sibutramine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sibutramine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01597609](https://clinicaltrials.gov/study/NCT01597609) | A Study to Characterise the Physiology of Weight Loss and Regain Under Dietary, Behavioural and Pharmacological Interventions in Healthy Obese Subject… | Phase 1 | Completed | 60 | GSK Investigational Site | 2008-05-22 – 2010-03-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-sibutramine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0405020S0AAAAAA | Sibutramine 10mg capsules | Sibutramine |
| 0405020S0AAABAB | Sibutramine 15mg capsules | Sibutramine |
| 0405020S0BBAAAA | Reductil 10mg capsules | Sibutramine |
| 0405020S0BBABAB | Reductil 15mg capsules | Sibutramine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

This identifier looks like a BNF-style classification code rather than a standard MHRA PL number, and the dosage form, manufacturer and approved indication are blank in the compiled record. Sibutramine has been withdrawn in many jurisdictions because of cardiovascular risk.

<!-- review:begin uk-lic-20261106-sibutramine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The marketed status and the single authorisation should be checked against the MHRA register before any decision relies on them. Sibutramine has been withdrawn in many jurisdictions because of cardiovascular risk." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sibutramine-1 -->

<!-- review:begin uk-lf-20261225-sibutramine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sibutramine the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Sibutramine | 2 |
| BNF product | Reductil | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sibutramine-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (these are graph-derived associations, not label text). The list includes:
  - Cardiovascular and cerebrovascular: hypertension, coronary artery disease, myocardial infarction, stroke, cerebral infarction, heart conduction disease, sudden cardiac arrest, and cardiovascular and heart disease in general.
  - Renal and hepatic: liver failure, kidney disease, chronic kidney disease.
  - Neurological and psychiatric: epilepsy, anorexia nervosa, bulimia nervosa.
  - Other: diabetes mellitus, diabetic ketoacidosis, blood coagulation disease, angle-closure glaucoma, neuroleptic malignant syndrome, serotonin syndrome.
- **Drug Interactions**: The interaction screen returned 100 interacting drugs. Examples of **Major** interactions include:
  - Fentanyl
  - Dextromethorphan
  - Tramadol

  Examples of **Moderate** interactions include:
  - Sympathomimetics: phenylephrine, pseudoephedrine, epinephrine
  - Beta-agonists: salbutamol, formoterol
  - NSAIDs: ibuprofen, ketorolac
  - Antiplatelet agent: abciximab
  - Others: codeine, dihydrocodeine, acetazolamide, acarbose

Label-based warnings and contraindications are not available in the compiled data. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no trials, no publications and no plausible mechanism. The drug carries substantial cardiovascular risk and many interactions, so exploratory use is not justified.

**To proceed, the following is needed:**
- Mechanism of action data and a credible pharmacological rationale linking sibutramine to hypervitaminosis
- A systematic literature search for any supporting evidence
- Label warnings and contraindications (SmPC/BNF), and verification of the UK products and their current regulatory status
- A cardiovascular and interaction risk assessment before any further consideration
- If an obesity-related syndrome such as 16p11.2 microdeletion is of interest, a separate review focused on its obesity component rather than the hypervitaminosis prediction

<!-- review:begin uk-lic-20261124c-sibutramine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Label warnings and contraindications (SmPC/BNF), and verification of the UK authorisation and its current regulatory status" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sibutramine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The marketed status and the single authorisation should be checked against the MHRA register before any decision relies on them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Label warnings and contraindications (SmPC/BNF), and verification of the UK authorisation and its current regulatory status" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3989830 (sibutramine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3989830) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

