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
last_modified_at: 2026-12-22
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

---

## One-Sentence Summary

Alfentanil HCL is a short-acting synthetic opioid analgesic commonly used for analgesia and sedation during anaesthetic procedures.
The TxGNN model did not generate any repurposing predictions for this drug candidate in the current evidence pack.
As a result, no repurposing indication, clinical trial evidence, or literature evidence is available for evaluation at this time.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 — Model prediction absent; no supporting studies |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Number of Marketing Authorisations | 9 |
| Recommended Decision | **Hold** |

> ⚠️ **Data integrity note:** The evidence pack contains no UK marketing authorisation records for Alfentanil HCL and lists market status as "not marketed." The regulatory dataset should be verified before any further evaluation proceeds.

<!-- review:begin uk-lic-20261106-alfentanil_hcl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is inconsistent with known UK practice, where alfentanil (e.g., Rapifen®) holds MHRA authorisation for use in anaesthesia. The regulatory dataset should be verified before any further evaluation proceeds." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-alfentanil_hcl-1 -->

---

## Why is This Prediction Reasonable?

No repurposing prediction has been generated for Alfentanil HCL in this evidence pack, so a mechanism-based rationale for a new indication cannot be provided.

ChEMBL (EMBL-EBI) records the mechanism of action of alfentanil hcl as: Mu opioid receptor agonist ([ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531), CC BY-SA 3.0; accessed 2026-12-21.) Based on general pharmacological knowledge, Alfentanil HCL is a potent short-acting μ-opioid receptor agonist used principally as an analgesic adjunct in anaesthesia and procedural sedation. Its ultra-short duration of action and rapid onset make it distinct from other opioids in the same class.

Until TxGNN predictions are generated and MOA data is retrieved from DrugBank, no mechanistic bridge to a repurposed indication can be assessed.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for a repurposing indication, as no predicted indication has been generated.

---

## Literature Evidence

Currently no related literature available for a repurposing indication, as no predicted indication has been generated.

---

## UK Market Information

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

> **Note for reviewers:** Alfentanil hydrochloride is a Schedule 2 Controlled Drug regulated under the Misuse of Drugs Regulations 2001 in the UK. Any repurposing pathway would require engagement with both MHRA and the Home Office. The DrugBank query on 27 March 2026 returned one result; however, the regulatory data fields were not populated.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

> As Alfentanil HCL is a controlled opioid analgesic, particular attention should be paid to risks of respiratory depression, dependence, and interaction with CNS depressants when reviewing the SmPC. No safety data, contraindications, or drug–drug interaction records are present in this evidence pack.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The evidence pack for Alfentanil HCL is incomplete: no TxGNN repurposing predictions were generated, regulatory data is absent, MOA data is missing, and all safety fields contain data gaps. No meaningful repurposing evaluation can be conducted without resolving these blockers first.

**To proceed, the following is needed:**

- **[Blocking]** Re-run TxGNN prediction pipeline to generate candidate indications for Alfentanil HCL; confirm the drug is correctly mapped to its DrugBank ID before re-run
- **[Blocking]** Retrieve UK MHRA marketing authorisation records (Rapifen® and any generic alfentanil products) to populate the regulatory section
- **[High]** Retrieve MOA data from DrugBank API to support mechanism-of-action analysis
- **[High]** Retrieve SmPC warnings and contraindications (key safety data for a Schedule 2 opioid)
- **[Medium]** Confirm DrugBank ID mapping — the `drugbank_id` field is currently null despite a successful DrugBank query; investigate whether the query returned a match without extracting the ID
- **[Medium]** Clarify data pipeline input: `inputs_received` is empty in the meta block, suggesting the evidence pack may not have been correctly initialised with drug identifiers

---

*This report is for research purposes only and does not constitute medical advice. All repurposing candidates require clinical validation before any application to patient care. Suspected adverse reactions should be reported via the MHRA Yellow Card Scheme at [yellowcard.mhra.gov.uk](https://yellowcard.mhra.gov.uk).*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is inconsistent with known UK practice, where alfentanil (e.g., Rapifen®) holds MHRA authorisation for use in anaesthesia" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-21 | "Currently, detailed mechanism of action data is not available in the evidence pack" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

