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
last_modified_at: 2026-12-22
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

---

## One-Sentence Summary

Benzydamine HCL is a locally-acting non-steroidal anti-inflammatory compound with anaesthetic and analgesic properties, widely recognised under the brand name Difflam in the United Kingdom for oropharyngeal conditions.
The current Evidence Pack contains **no TxGNN-predicted new indications**, and critical data fields — including mechanism of action, original indication, and safety profile — are all absent.
**A full repurposing evaluation cannot be completed at this stage; immediate data remediation is required before any progression decision can be made.**

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Benign prostatic hyperplasia (disease) |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 — model pipeline incomplete; no predictions generated |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (15 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 15 |
| Number of Marketing Authorisations | 15 |
| Recommended Decision | Hold |

> **Note on UK market status:** The Evidence Pack records zero active MHRA marketing authorisations. A data retrieval gap or pipeline scope limitation may account for this discrepancy.

---

## Why a Full Assessment Cannot Yet Be Completed

No TxGNN prediction is present in this Evidence Pack, so no mechanistic bridge to a new indication can be evaluated.

Benzydamine HCL is understood to act locally at sites of inflammation via inhibition of prostaglandin biosynthesis and stabilisation of cell membranes, with additional local anaesthetic properties. ChEMBL (EMBL-EBI) records the mechanism of action of benzydamine hcl as: Cyclooxygenase inhibitor ([ChEMBL CHEMBL12610 (benzydamine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL12610), CC BY-SA 3.0; accessed 2026-12-21.)

Once a TxGNN prediction is generated and MOA data are retrieved from DrugBank, the "Why is This Prediction Reasonable?" section can be completed in full.

---

## Clinical Trial Evidence

No predicted indication is available in the current Evidence Pack. Clinical trial evidence cannot be presented until a target indication is defined and the evidence collection pipeline is re-run.

---

## Literature Evidence

No predicted indication is available in the current Evidence Pack. Literature evidence cannot be presented until a target indication is defined.

---

## UK Market Information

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

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the [Yellow Card Scheme](https://yellowcard.mhra.gov.uk/).

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All three prerequisite inputs for a repurposing evaluation — a TxGNN-predicted indication, a confirmed mechanism of action, and a complete safety profile — are absent. Proceeding without these would produce an assessment of no clinical or scientific value.

**To proceed, the following actions are required:**

- **Resolve DrugBank ID** — Search DrugBank for "benzydamine" or "benzydamine hydrochloride" to obtain the correct DrugBank ID and populate MOA, pharmacology, categories, and toxicity fields
- **Retrieve MHRA SmPC** — Download and parse the SmPC for a Benzydamine HCL product (e.g., Difflam) from the [MHRA website](https://products.mhra.gov.uk/) to populate original indications, approved dosage forms, key warnings, and contraindications
- **Verify UK market status** — Cross-check the MHRA Product Licence Register to correct the current "not marketed" classification if MHRA authorisations exist
- **Collect supporting evidence** — Once a predicted indication is available, run the ClinicalTrials.gov, EU Clinical Trials Register (EU CTR), ISRCTN, and PubMed collectors to populate the clinical trial and literature evidence sections
- **Complete safety profile** — Re-query DDI databases (e.g., DrugBank DDI, Liverpool DDI Checker) after the DrugBank ID is confirmed

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "> **Note on UK market status:** The Evidence Pack records zero active MHRA marketing authorisations. This should be verified directly agains" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-21 | "However, the Evidence Pack flags the mechanism of action as a data gap, and without a confirmed DrugBank ID the pharmacological detail required to assess target-indication plausibility is unavailable" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL12610 (benzydamine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL12610) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

