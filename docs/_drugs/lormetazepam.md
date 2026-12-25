---
layout: default
title: Lormetazepam
parent: Model Prediction Only (L5)
nav_order: 381
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "Lormetazepam"
predicted_indications: ["alcohol withdrawal delirium", "hallucinogen abuse", "barbiturate abuse", "antidepressant type abuse", "anxiety", "cauda equina syndrome", "anxiety disorder", "benign paroxysmal torticollis of infancy"]
description: "Lormetazepam: predicted new indication Alcohol withdrawal delirium (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Lormetazepam
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Lormetazepam: Alcohol withdrawal delirium
{: .text-alpha }

## One-Sentence Summary

Lormetazepam is a benzodiazepine listed in the UK BNF prescribing codes as tablets and oral suspensions, including 500 microgram tablets. The TxGNN model predicts it may be useful for **alcohol withdrawal delirium**, with a prediction score of 0.9993. However, **no clinical trials and no publications** were found that study lormetazepam in this condition, so the prediction rests on class-level reasoning alone.

<!-- review:begin uk-lic-20261124b-lormetazepam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Lormetazepam is a benzodiazepine marketed in the UK as a 500 microgram tablet." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-lormetazepam-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Alcohol withdrawal delirium |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data for lormetazepam is not available in the data compiled for this report. It is, however, a benzodiazepine, and benzodiazepines enhance GABA-A receptor signalling. This is the same mechanism through which benzodiazepines are the standard of care for alcohol withdrawal, so a class-level rationale exists.

That rationale does not carry over automatically to lormetazepam. It is a relatively short-acting agent, and longer-acting benzodiazepines are usually preferred for alcohol withdrawal. The high model score is therefore not backed by any clinical evidence specific to this drug.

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
| 0401010P0AAAHAH | Lormetazepam 125micrograms/5ml oral suspension | Lormetazepam |
| 0401010P0AAACAC | Lormetazepam 1mg tablets | Lormetazepam |
| 0401010P0AAAGAG | Lormetazepam 1mg/5ml oral suspension | Lormetazepam |
| 0401010P0AAAEAE | Lormetazepam 2mg/5ml oral suspension | Lormetazepam |
| 0401010P0AAABAB | Lormetazepam 500microgram tablets | Lormetazepam |
| 0401010P0AAAFAF | Lormetazepam 500micrograms/5ml oral suspension | Lormetazepam |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed identifier follows the BNF-style product code format rather than a PL number.

<!-- review:begin uk-lic-20261106-lormetazepam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "At least one single-ingredient authorisation is currently valid, and none are cancelled. The listed identifier follows the BNF-style product code format rather than a PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-lormetazepam-1 -->

---

<!-- review:begin uk-lf-20261225-lormetazepam-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Lormetazepam the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 6 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Lormetazepam | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-lormetazepam-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The model score is very high, but there are no lormetazepam-specific trials or publications for alcohol withdrawal delirium, so the evidence level is L5. The class-level GABA-A rationale is plausible, but lormetazepam is not the usual choice within its class for this setting, and the score alone does not justify progressing.

**To proceed, the following is needed:**
- Lormetazepam-specific clinical or comparative data in alcohol withdrawal delirium, including comparison against the long-acting benzodiazepines normally used
- Detailed mechanism of action and pharmacokinetic data to assess suitability for this setting
- Safety information from the SmPC and BNF (warnings, contraindications, interactions), including dependence and misuse considerations
- Confirmation of the approved indication text for the UK products
- Assessment of whether the available oral tablet suits the acute inpatient setting in which this condition is managed

<!-- review:begin uk-lic-20261124c-lormetazepam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the approved indication text for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-lormetazepam-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "At least one single-ingredient authorisation is currently valid, and none are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Lormetazepam is a benzodiazepine marketed in the UK as a 500 microgram tablet." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the approved indication text for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

