---
layout: default
title: Mazindol
parent: Model Prediction Only (L5)
nav_order: 384
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
description: "Mazindol: predicted new indication Hypervitaminosis (evidence level L5). Approved use: Obesity disorder"
monitor_inn: "Mazindol"
predicted_indications: ["hypervitaminosis", "proximal 16p11.2 microdeletion syndrome", "obsolete hypertelorism (disease)", "frontorhiny", "postural orthostatic tachycardia syndrome", "pentosuria", "lethal polymalformative syndrome, Boissel type"]
---

# Mazindol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Mazindol: From Obesity to Hypervitaminosis
{: .text-alpha }

## One-Sentence Summary

Mazindol is a sympathomimetic appetite suppressant, originally used to treat obesity, including monogenic obesity.
The TxGNN model predicts it may be effective for **hypervitaminosis**, but there are **no clinical trials** and **no publications** supporting this prediction, so it rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Obesity disorder; monogenic obesity (the UK BNF presentation code records contain no approved indication text) |
| Predicted New Indication | Hypervitaminosis |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-mazindol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Obesity disorder; monogenic obesity (the UK licence record contains no approved indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-mazindol-1 -->

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of mazindol as: Monoamine transporter inhibitor ([ChEMBL CHEMBL781 (mazindol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL781), CC BY-SA 3.0; accessed 2026-11-19.) From general pharmacology, mazindol is a sympathomimetic appetite suppressant that inhibits catecholamine (norepinephrine and dopamine) reuptake. Its efficacy in obesity rests on reduced appetite.

No plausible mechanistic link to hypervitaminosis could be identified. Vitamin excess and its clearance are unrelated to catecholamine reuptake inhibition. The very high TxGNN score is therefore best read as a TxGNN model (deep learning) artefact rather than a biologically grounded signal.

Other predictions in the same list include:
- **Proximal 16p11.2 microdeletion syndrome** (score 1.0000): this has a weak, indirect rationale, because the deletion is associated with severe early-onset obesity. The drug would not address the neurodevelopmental features of the syndrome.
- **Postural orthostatic tachycardia syndrome** (score 0.9960): norepinephrine reuptake inhibition has some biological plausibility. However, the same sympathomimetic action could worsen tachycardia and raise blood pressure, so the safety direction is uncertain.
- **Obsolete hypertelorism, frontorhiny, pentosuria and lethal polymalformative syndrome (Boissel type)**: no plausible mechanism; the scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

None of these has supporting trials or literature.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0405020N0AAABAB | Mazindol 1mg tablets | Mazindol |
| 0405020N0AAAAAA | Mazindol 2mg tablets | Mazindol |
| 0405020N0BBABAB | Teronac 1mg tablets | Mazindol |
| 0405020N0BBAAAA | Teronac 2mg tablets | Mazindol |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-mazindol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Mazindol the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Mazindol | 2 |
| BNF product | Teronac | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-mazindol-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 entries (the 20 shown in the data compiled for this report include the following).
  - **Major**: tramadol, bupropion, methylene blue, lorcaserin.
  - **Moderate** (examples): sympathomimetics and bronchodilators (phenylephrine, pseudoephedrine, epinephrine, salbutamol, formoterol, arformoterol, isometheptene); opioids (fentanyl, alfentanil); antidiabetic agents (acarbose, alogliptin, pioglitazone, albiglutide); amitriptyline; amifampridine; and ethanol.
- **Class-related caution**: Because mazindol is a sympathomimetic, additive cardiovascular effects (raised heart rate and blood pressure) should be considered. This is a pharmacological expectation, not data from the compiled record.

Warnings and contraindications from the product label were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for hypervitaminosis is supported only by a model score, with no trials, no literature and no plausible mechanism. The evidence level is L5, and the drug's sympathomimetic profile and major interactions argue for caution.

**To proceed, the following is needed:**
- Mechanism of action data to allow a proper mechanistic-link analysis
- Label warnings and contraindications (SmPC/BNF) to complete safety screening
- Confirmation of the UK product details (PL number, dosage form, approved indication)
- Any preclinical or clinical evidence linking mazindol to vitamin excess or clearance
- If a repurposing direction is wanted, consider re-prioritising candidates with a more plausible rationale (for example, the obesity-related 16p11.2 microdeletion syndrome or postural orthostatic tachycardia syndrome), each requiring its own evidence review and cardiovascular safety assessment

<!-- review:begin uk-lic-20261124c-mazindol-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details (PL number, dosage form, approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-mazindol-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL781 (mazindol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL781) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Obesity disorder; monogenic obesity (the UK licence record contains no approved indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details (PL number, dosage form, approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

