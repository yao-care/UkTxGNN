---
layout: default
title: Alfentanil Hcl
parent: Model Prediction Only (L5)
nav_order: 33
evidence_level: L5
indication_count: 1
drugbank_id: DB00802
monitor_inn: "Alfentanil"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
last_modified_at: 2026-12-23
description: "Alfentanil Hcl: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). In the UK: 9 NHSBSA BNF presentation codes"
---

# Alfentanil Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Alfentanil Hcl: Nephrogenic syndrome of inappropriate antidiuresis
{: .text-alpha }

## One-Sentence Summary

Alfentanil is a short-acting opioid (mu-opioid receptor agonist) with several UK marketing authorisations.
The TxGNN model predicts it may be relevant to **nephrogenic syndrome of inappropriate antidiuresis**,
but **no clinical trials and no publications** currently support this direction, and the mechanistic reasoning points the opposite way.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Number of Marketing Authorisations | 9 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of alfentanil hcl as: Mu opioid receptor agonist ([ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531), CC BY-SA 3.0; accessed 2026-12-22.) Alfentanil is a mu-opioid receptor agonist, and that is the basis of the mechanistic assessment below.

Nephrogenic syndrome of inappropriate antidiuresis (NSIAD) is caused by gain-of-function variants in the vasopressin V2 receptor gene (*AVPR2*, e.g. R137C/R137L) or, in some cases, GNAS-related signalling changes. The receptor is constitutively active, so the kidney retains water even though arginine vasopressin is undetectable.

No clinically supported mechanistic link to alfentanil was identified. Opioids can increase vasopressin release and cause SIADH-like antidiuresis through central mechanisms, so an opioid would be expected to worsen, not improve, water retention. The high TxGNN score (0.9951) is a model-based prediction only, and no trial or publication in the compiled data supports it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

The records contain no dosage form, manufacturer or indication text. The formulations recorded are:

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1501043A0AAAEAE | Alfentanil 0.1% nasal spray | Alfentanil hydrochloride |
| 1501043A0AAABAB | Alfentanil 1mg/2ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0AAAHAH | Alfentanil 25mg/50ml solution for injection vials | Alfentanil hydrochloride |
| 1501043A0AAAFAF | Alfentanil 500micrograms/1ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0AAACAC | Alfentanil 5mg/10ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0AAADAD | Alfentanil 5mg/1ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0BBAAAB | Rapifen 1mg/2ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0BBABAC | Rapifen 5mg/10ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0BBADAD | Rapifen Intensive Care 5mg/1ml inj ampoules | Alfentanil hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Note that opioids can promote vasopressin release and antidiuresis, which is relevant to any consideration of use in a water-retention disorder.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trials or publications address this disease, and the known pharmacology of opioids suggests possible harm rather than benefit in a condition of excess water retention.

**To proceed, the following is needed:**
- Any direct clinical or preclinical evidence in NSIAD (none was found)
- A plausible mechanistic rationale that addresses the constitutive V2 receptor activity
- Complete mechanism-of-action data for alfentanil
- Safety data from the SmPC and BNF, including interaction information, which were not available in the compiled data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is inconsistent with known UK practice, where alfentanil (e.g., Rapifen®) holds MHRA authorisation for use in anaesthesia" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-21 | "Currently, detailed mechanism of action data is not available in the evidence pack" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531) |
| 2026-12-22 | "Detailed mechanism-of-action data for alfentanil are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

