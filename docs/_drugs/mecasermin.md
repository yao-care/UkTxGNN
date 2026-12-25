---
layout: default
title: Mecasermin
parent: Model Prediction Only (L5)
nav_order: 386
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Mecasermin"
predicted_indications: ["monosomy X", "Wolman disease with hypolipoproteinemia and acanthocytosis", "esophageal varices with bleeding", "esophageal varices without bleeding"]
description: "Mecasermin: predicted new indication Monosomy X (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Mecasermin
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

## Mecasermin: Monosomy X
{: .text-alpha }

## One-Sentence Summary

Mecasermin is recombinant human insulin-like growth factor 1 (IGF-1), originally used for growth hormone insensitivity syndrome and Laron syndrome.
The TxGNN model predicts it may be effective for **monosomy X (Turner syndrome)**, but there are currently **no registered clinical trials and no publications** in the data compiled for this report. The prediction is therefore based on computational modelling alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Monosomy X |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mecasermin: "Insulin-like growth factor-1 (IGF-1) is a key hormonal mediator on statural growth. Under normal circumstances, growth hormone (GH) binds to its receptor in the liver, and other tissues, and stimulates the synthesis/secretion of IGF-1." ([DailyMed: Increlex (mecasermin) prescribing information, Eton Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d5b2b0e1-c523-468d-9a0b-4ae4e4a8dbce), label version 2026-05-18; accessed 2026-11-19.) Based on known information, mecasermin is a recombinant form of IGF-1, the main mediator of growth hormone effects on growth. Its efficacy in growth hormone insensitivity (where the body cannot respond adequately to growth hormone) is established, and mechanistically it may be applicable to other conditions with short stature.

Monosomy X (Turner syndrome) is characterised by short stature, so involvement of the IGF-1 axis is biologically plausible. However, Turner syndrome is usually treated with growth hormone, which works through an intact growth hormone receptor. There is no clear reason, from the data compiled, to expect mecasermin to add benefit. The very high TxGNN score (0.9959) is a computational signal only and is not backed by clinical evidence here.

Other predictions in the top 10 (for example Wolman disease and oesophageal varices) have no identified mechanistic link to IGF-1. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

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
| 0607040A0AAAAAA | Mecasermin 40mg/4ml solution for injection vials | Mecasermin |
| 0607040A0BBAAAA | Increlex 40mg/4ml solution for injection vials | Mecasermin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above is a BNF-style product code (BNF section 6.7.4 area), not a standard MHRA PL number. The PL number, dosage form detail and indication text should be checked in the MHRA register and the current SmPC.

<!-- review:begin uk-lic-20261124d-mecasermin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation number, dosage form detail and indication text should be verified against the MHRA register and the current SmPC." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-mecasermin-1 -->

---

<!-- review:begin uk-lf-20261225-mecasermin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Mecasermin the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Mecasermin | 1 |
| BNF product | Increlex | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-mecasermin-1 -->

## Safety Considerations

**Drug Interactions**

A total of 24 interactions were recorded, all graded Moderate. The main concern is additive blood glucose lowering (risk of hypoglycaemia) with antidiabetic agents:

- **Sulfonylureas:** chlorpropamide, acetohexamide, glimepiride, glipizide, glyburide
- **Meglitinide:** nateglinide
- **Insulins:** human (regular, isophane, zinc, zinc extended, inhaled), aspart (including protamine), degludec, detemir, glargine, glulisine and lispro (including protamine)

Mecasermin has insulin-like glucose-lowering effects, so close glucose monitoring is advisable if it is combined with any of these. Only 20 of the 24 recorded interactions were listed in the data compiled.

Please refer to the SmPC and BNF for warnings and contraindications, as these were not available in the data compiled. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (Evidence Level L5), with no clinical trials or publications, and the mechanistic argument is weak because Turner syndrome patients have an intact growth hormone receptor and already have an established treatment.

**To proceed, the following is needed:**
- A systematic literature search for IGF-1 therapy in Turner syndrome, and for STAT5B-related growth hormone insensitivity as a possible label extension
- Mechanism of action data for mecasermin
- Full warnings and contraindications from the SmPC (a safety screening cannot be completed without them), including consideration of IGF-1's mitogenic effects
- The approved indication text and a verified MHRA authorisation record for the UK products
- Comparison against current standard care (growth hormone) to define any unmet need

<!-- review:begin uk-lic-20261124c-mecasermin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The approved indication text and a verified MHRA authorisation record for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-mecasermin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Increlex (mecasermin) prescribing information, Eton Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d5b2b0e1-c523-468d-9a0b-4ae4e4a8dbce) |
| 2026-11-24 | Corrected: "The approved indication text and a verified MHRA authorisation record for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The authorisation number, dosage form detail and indication text should be verified against the MHRA register and the current SmPC." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

