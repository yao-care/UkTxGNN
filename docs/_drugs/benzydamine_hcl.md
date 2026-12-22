---
layout: default
title: Benzydamine Hcl
parent: Model Prediction Only (L5)
nav_order: 99
evidence_level: L5
indication_count: 1
drugbank_id: DB09084
monitor_inn: "Benzydamine"
predicted_indications: ["benign prostatic hyperplasia (disease)"]
last_modified_at: 2026-12-23
description: "Benzydamine Hcl: predicted new indication Benign prostatic hyperplasia (disease) (evidence level L5). In the UK: 15 NHSBSA BNF presentation codes"
---

# Benzydamine Hcl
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

<!-- review:begin uk-lic-20261106-benzydamine_hcl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "> **Note on UK market status:** The Evidence Pack records zero active MHRA marketing authorisations. This should be verified directly against the [MHRA Product Licence Register](https://products.mhra.gov.uk/), as Benzydamine HCL preparations (e.g., Difflam oral spray and mouthwash) are known to hold MHRA authorisations in practice. A data retrieval gap or pipeline scope limitation may account for this discrepancy." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-benzydamine_hcl-1 -->

## Benzydamine Hcl: Benign prostatic hyperplasia (disease)
{: .text-alpha }

## One-Sentence Summary

Benzydamine hydrochloride is a locally acting agent marketed in the UK as mouthwashes, sprays, lozenges and a cream.
The TxGNN model predicts it may be effective for **benign prostatic hyperplasia (disease)**,
but **no clinical trials or publications** are currently available in the data compiled for this report to support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Benign prostatic hyperplasia (disease) |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (15 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 15 |
| Number of Marketing Authorisations | 15 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of benzydamine hcl as: Cyclooxygenase inhibitor ([ChEMBL CHEMBL12610 (benzydamine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL12610), CC BY-SA 3.0; accessed 2026-12-22.) Benzydamine is a locally acting anti-inflammatory and analgesic agent used topically in the mouth, throat and on the skin. The data compiled for this report contain no mechanistic link between benzydamine and benign prostatic hyperplasia.

The TxGNN score reflects a computational prediction only. It has not been supported by any study of this drug in this condition, and the pending fields for mechanistic link and similarity to the original use remain unassessed. Any plausibility argument would therefore be speculative. In addition, the available UK products are all topical or oromucosal, so route compatibility with a prostate condition has not been established.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

All 15 listed authorisation records are currently valid (5 single-ingredient, 10 labelled as combination products). The data compiled for this report do not contain indication text or dosage forms for these records. Main records are shown below; combination-product records are not used to describe the single-ingredient drug.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1203010E0AAAAAA | Benzydamine 0.15% mouthwash sugar free | Benzydamine hydrochloride |
| 1203010E0AAABAB | Benzydamine 0.15% oromucosal spray sugar free | Benzydamine hydrochloride |
| 1203010E0AAACAC | Benzydamine 0.30% oromucosal spray sugar free | Benzydamine hydrochloride |
| 1003020F0AAAAAA | Benzydamine 3% cream | Benzydamine hydrochloride |
| 1203030Y0AAAAAA | Benzydamine 3mg lozenges sugar free | Benzydamine hydrochloride |
| 1203010E0BBACAA | Difflam 0.15% Sore Throat Rinse | Benzydamine hydrochloride |
| 1203010E0BBABAB | Difflam 0.15% spray | Benzydamine hydrochloride |
| 1003020F0BBAAAA | Difflam 3% cream | Benzydamine hydrochloride |
| 1203030Y0BCAAAA | Difflam 3mg lozenges eucalyptus | Benzydamine hydrochloride |
| 1203030Y0BCABAA | Difflam 3mg lozenges lemon | Benzydamine hydrochloride |
| 1203030Y0BCACAA | Difflam 3mg lozenges mint | Benzydamine hydrochloride |
| 1203030Y0BCADAA | Difflam 3mg lozenges orange-honey | Benzydamine hydrochloride |
| 1203010E0BBAAAA | Difflam Oral Rinse 0.15% solution | Benzydamine hydrochloride |
| 1003020F0BBABAA | Difflam-P 3% cream | Benzydamine hydrochloride |
| 1203030Y0BBAAAA | Lozamine 3mg lozenges | Benzydamine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. No trials or publications address benign prostatic hyperplasia, and safety and mechanism data are missing. Existing UK products are topical or oromucosal, with no established route to the prostate.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a plausible mechanistic link to benign prostatic hyperplasia
- Preclinical or clinical studies directly addressing this condition
- SmPC warnings and contraindications for a full safety screen
- Assessment of a suitable route and formulation for the intended use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "> **Note on UK market status:** The Evidence Pack records zero active MHRA marketing authorisations. This should be verified directly agains" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-21 | "However, the Evidence Pack flags the mechanism of action as a data gap, and without a confirmed DrugBank ID the pharmacological detail required to assess target-indication plausibility is unavailable" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL12610 (benzydamine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL12610) |
| 2026-12-22 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL12610 (benzydamine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL12610) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

