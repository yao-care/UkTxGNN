---
layout: default
title: Levamisole Hcl
parent: Model Prediction Only (L5)
nav_order: 401
evidence_level: L5
indication_count: 10
drugbank_id: DB00848
monitor_inn: "Levamisole"
predicted_indications: ["drug-induced osteoporosis", "benign neoplasm of tongue", "cervical neuroblastoma", "epiglottis neoplasm", "benign neoplasm of buccal mucosa", "cystic neoplasm", "benign neoplasm of floor of mouth", "schwannoma of jugular foramen", "benign neoplasm of hypopharynx", "abducens nerve neoplasm"]
last_modified_at: 2026-12-22
description: "Levamisole Hcl: predicted new indication Drug-induced osteoporosis (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Levamisole Hcl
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

## Levamisole Hcl: Drug-induced osteoporosis
{: .text-alpha }

## One-Sentence Summary

Levamisole is an immunomodulatory and anthelmintic agent with several UK marketed tablet and oral suspension products.
The TxGNN model predicts it may be relevant to **drug-induced osteoporosis**, but this is a computational prediction only, with **no clinical trials** and **no publications** currently supporting it.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of levamisole hcl as: Nicotinic acetylcholine receptor alpha subunit agonist ([ChEMBL CHEMBL1770 (levamisole hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1770), CC BY-SA 3.0; accessed 2026-12-21.) Levamisole is generally described as an immunomodulator and anthelmintic (an isomer of tetramisole) that also inhibits alkaline phosphatase. However, nothing in the data compiled for this report connects these actions to bone loss.

The TxGNN score is very high, but it reflects a computational prediction only. No trials or publications were found that study levamisole in drug-induced osteoporosis, so no mechanistic link can be established from the available evidence. Alkaline phosphatase is involved in bone mineralisation, which may offer a speculative hypothesis, but this has not been tested in the supplied data.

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
| 0505020L0AAAFAF | Levamisole 25mg tablets | Levamisole hydrochloride |
| 0505020L0AAABAB | Levamisole 50mg tablets | Levamisole hydrochloride |
| 0505020L0AAAGAG | Levamisole 50mg/5ml oral suspension | Levamisole hydrochloride |
| 0505020L0BCAAAB | Ergamisol 50mg tablets | Levamisole hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

A further listing (Ergamisol 50mg tablets) is recorded as a combination product and is not used here to describe the single-ingredient drug.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

No drug interaction records were found in the data compiled for this report. Separately, the literature retrieved for other predicted diseases includes a case report of fixed drug eruption caused by levamisole, and the broader literature notes levamisole's known toxicities, such as agranulocytosis. These should be considered in any future development.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for drug-induced osteoporosis rests on a model score alone. There are no clinical trials, no publications and no mechanism data, so the evidence level is L5. Levamisole's known toxicity profile makes a speculative repurposing without supporting evidence difficult to justify.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a plausible biological link to bone metabolism
- Preclinical or clinical studies directly examining levamisole in drug-induced osteoporosis
- Warnings, contraindications and interaction information from the SmPC and BNF, to allow safety screening
- Approved indication text for the UK levamisole products

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data is not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1770 (levamisole hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1770) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

