---
layout: default
title: Periciazine
parent: Model Prediction Only (L5)
nav_order: 485
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Periciazine: predicted new indication Migraine disorder (evidence level L5). Approved use: Schizophrenia and other psychoses"
monitor_inn: "periciazine"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "dysthymic disorder", "ulerythema ophryogenesis"]
---

# Periciazine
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

## Periciazine: From Psychotic Disorders to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Periciazine is a phenothiazine antipsychotic, used in the UK for schizophrenia and other psychoses, and for short-term adjunctive management of severe anxiety, psychomotor agitation and violent or dangerously impulsive behaviour.
The TxGNN model predicts it may be effective for **migraine disorder**, but there are **no clinical trials** and **no publications** for periciazine in this indication, so the prediction rests on model output and class-level reasoning alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Schizophrenia and other psychoses; short-term adjunctive management of severe anxiety, psychomotor agitation and violent or dangerously impulsive behaviour (the UK BNF presentation code records compiled for this report contain no indication text, so this is taken from pharmacology data) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-periciazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Schizophrenia and other psychoses; short-term adjunctive management of severe anxiety, psychomotor agitation and violent or dangerously impulsive behaviour (the licence records compiled for this report contain no indication text, so this is taken from pharmacology data)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-periciazine-1 -->

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not currently available for periciazine. Based on known pharmacology, it is a phenothiazine antipsychotic with dopamine D2 antagonism, plus antihistaminic, anticholinergic and alpha-adrenergic blocking activity. The data compiled for this report also list the dopamine D1 receptor (DRD1) as a target, although a primary molecular target has not been confirmed in peer-reviewed data.

Other phenothiazines, such as chlorpromazine and prochlorperazine, are used for acute migraine and migraine-associated nausea. This gives a class-level rationale for dopamine antagonism being relevant to migraine. However, no periciazine-specific evidence supports this, and the TxGNN score is a computational prediction only.

**Other predicted indications** (all L5, all Hold):
- **Migraine with brainstem aura** and **migraine with or without aura, susceptibility to**: These share the migraine rationale. The first likely reflects the wider migraine cluster rather than subtype-specific biology, and brainstem aura adds sedation and neurological-monitoring concerns. The second describes a genetic susceptibility phenotype rather than a treatable condition.
- **Dysthymic disorder**: There is only a weak, indirect rationale. Periciazine's sedative and extrapyramidal profile argues against use in chronic low-grade depression.
- **Atrophoderma vermiculata** and **ulerythema ophryogenesis**: No plausible mechanistic link was identified. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0402010P0AAAEAE | Pericyazine 10mg tablets | Pericyazine |
| 0402010P0AAACAC | Pericyazine 10mg/5ml oral solution | Pericyazine |
| 0402010P0AAADAD | Pericyazine 2.5mg tablets | Pericyazine |
| 0402010P0AAAGAG | Pericyazine 2.5mg/5ml oral liquid | Pericyazine |
| 0402010P0BBABAE | Neulactil 10mg tablets | Pericyazine |
| 0402010P0BBAAAD | Neulactil 2.5mg tablets | Pericyazine |
| 0402010P0BBADAC | Neulactil Forte syrup | Pericyazine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers shown are BNF-style codes (BNF chapter 4.2.1, antipsychotic drugs), not MHRA "PL" numbers. Dosage form is inferred from the product names, as it is not recorded in the compiled data. No NICE-appraised indication for migraine was identified.

<!-- review:begin uk-lic-20261106-periciazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both products are valid single-ingredient authorisations. The identifiers shown are BNF-style codes (BNF chapter 4.2.1, antipsychotic drugs), not MHRA "PL" numbers." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-periciazine-1 -->

<!-- review:begin uk-lf-20261225-periciazine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Periciazine the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 7 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Pericyazine | 4 |
| BNF product | Neulactil | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-periciazine-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query completed and returned only one pharmacological entry (the dopamine D1 receptor target), with no drug-drug interactions listed. This is not evidence that none exist. Phenothiazines have well-known interactions, including additive CNS depression and anticholinergic effects, so please check the BNF.

Please refer to the SmPC and BNF for warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score and a class-level argument from other phenothiazines. There are no trials or publications for periciazine in migraine, and the mechanism of action and safety data are incomplete. The other predicted indications have weaker or no plausible rationale.

**To proceed, the following is needed:**
- Complete safety data (warnings and contraindications) from the SmPC and BNF, which currently blocks safety screening
- Confirmed mechanism of action and receptor binding data
- A literature review for periciazine or close phenothiazine analogues in migraine, compared with established agents such as prochlorperazine and chlorpromazine
- Assessment of route compatibility, since migraine treatment often needs non-oral or rapid-onset routes and only oral preparations are recorded
- Review of the sedation and extrapyramidal burden relative to existing migraine options

<!-- review:begin uk-lic-20261124b-periciazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "and only oral tablets are recorded" Removed or corrected only the premise that the UK data list a single product or dosage form; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in other dosage forms. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-periciazine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both products are valid single-ingredient authorisations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "and only oral tablets are recorded" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Schizophrenia and other psychoses; short-term adjunctive management of severe anxiety, psychomotor agitation and violent or dangerously impulsive behaviour (the licence records compiled for this report contain no indication text, so this is taken from pharmacology data) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

