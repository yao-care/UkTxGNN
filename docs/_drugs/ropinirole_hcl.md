---
layout: default
title: Ropinirole Hcl
parent: Model Prediction Only (L5)
nav_order: 618
evidence_level: L5
indication_count: 10
drugbank_id: DB00268
monitor_inn: "Ropinirole"
predicted_indications: ["attention deficit-hyperactivity disorder", "faciodigitogenital syndrome", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "retinal dystrophy with or without extraocular anomalies", "schizophrenia", "myopia X-linked", "congenital disorder of glycosylation with defective fucosylation", "atypical glycine encephalopathy", "myopia 26, X-linked, female-limited", "Charcot-Marie-Tooth disease, demyelinating, type 1G"]
last_modified_at: 2026-12-22
description: "Ropinirole Hcl: predicted new indication Attention deficit-hyperactivity disorder (evidence level L5). In the UK: 54 NHSBSA BNF presentation codes"
---

# Ropinirole Hcl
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

## Ropinirole Hcl: Attention deficit-hyperactivity disorder
{: .text-alpha }

## One-Sentence Summary

Ropinirole HCL has been identified as a candidate drug for repurposing analysis; however, the Evidence Pack generated for this evaluation contains critical data gaps across all key assessment domains.
As a result, **a substantive repurposing assessment cannot be completed at this stage** — this report documents the current data status and the remediation steps required before evaluation can proceed.

---

## Quick Overview

| Item | Content |
|------|---------|
| Drug Name (INN) | Ropinirole HCL |
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Attention deficit-hyperactivity disorder |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | **Cannot be determined** |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (54 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 54 |
| Number of Marketing Authorisations | 54 |
| Recommended Decision | **Hold** |

---

## Why This Evaluation Cannot Proceed

The Evidence Pack for this candidate was generated with `inputs_received: []`, indicating that the upstream data pipeline did not successfully populate the core drug record prior to Evidence Pack assembly. Two blocking or high-severity data gaps have been formally logged:

| Gap ID | Category | Missing Item | Severity | Impact |
|--------|----------|-------------|----------|--------|
| DG001 | Drug Level | Regulatory warnings and contraindications | **Blocking** | Cannot complete S1 safety screening |
| DG002 | Drug Level | Mechanism of action (MOA) | High | Cannot perform mechanistic plausibility analysis |

Because `predicted_indications` is an empty array, **no TxGNN repurposing candidate has been surfaced for this drug**. Without a target indication, sections covering clinical trial evidence, literature evidence, and mechanistic rationale cannot be populated.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for any predicted indication.

---

## Literature Evidence

Currently no related literature available for any predicted indication.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0409010H0AAANAN | Ropinirole 12mg/5ml oral liquid | Ropinirole hydrochloride |
| 0409010H0AAAJAJ | Ropinirole 1mg oral powder sachets | Ropinirole hydrochloride |
| 0409010H0AAABAB | Ropinirole 1mg tablets | Ropinirole hydrochloride |
| 0409010H0AAAQAQ | Ropinirole 1mg/5ml oral solution | Ropinirole hydrochloride |
| 0409010H0AAAAAA | Ropinirole 250microgram tablets | Ropinirole hydrochloride |
| 0409010H0AAAKAK | Ropinirole 2mg modified-release tablets | Ropinirole hydrochloride |
| 0409010H0AAACAC | Ropinirole 2mg tablets | Ropinirole hydrochloride |
| 0409010H0AAARAR | Ropinirole 3mg modified-release tablets | Ropinirole hydrochloride |
| 0409010H0AAALAL | Ropinirole 4mg modified-release tablets | Ropinirole hydrochloride |
| 0409010H0AAAHAH | Ropinirole 500microgram tablets | Ropinirole hydrochloride |
| 0409010H0AAADAD | Ropinirole 5mg tablets | Ropinirole hydrochloride |
| 0409010H0AAASAS | Ropinirole 6mg modified-release tablets | Ropinirole hydrochloride |
| 0409010H0AAAMAM | Ropinirole 8mg modified-release tablets | Ropinirole hydrochloride |
| 0409010H0AAATAT | Ropinirole 8mg/5ml oral suspension | Ropinirole hydrochloride |
| 0409010H0BCABAA | Adartrel 250microgram tablets | Ropinirole hydrochloride |
| 0409010H0BCACAC | Adartrel 2mg tablets | Ropinirole hydrochloride |
| 0409010H0BCAAAH | Adartrel 500microgram tablets | Ropinirole hydrochloride |
| 0409010H0BHAAAK | Aimpart XL 2mg tablets | Ropinirole hydrochloride |
| 0409010H0BHABAL | Aimpart XL 4mg tablets | Ropinirole hydrochloride |
| 0409010H0BHACAM | Aimpart XL 8mg tablets | Ropinirole hydrochloride |

Showing 20 of 54 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

> **Note for reviewers:** This result is inconsistent with expected real-world data and is likely a consequence of the pipeline data failure described above.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

> All safety fields — including key warnings, contraindications, and drug–drug interactions — returned either `[Data Gap]` or `not_found` status in this Evidence Pack. No safety data can be presented until DG001 is resolved.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Evidence Pack is structurally incomplete: no predicted indications were generated, no original indications were retrieved, MOA data is absent, and all safety fields are empty. Proceeding to clinical feasibility review is not possible until these gaps are remediated.

**To proceed, the following is required:**

1. **Re-run the data pipeline** — `inputs_received` is empty; verify that source data files were correctly passed to the Evidence Pack generator and re-run the full pipeline for this candidate.
2. **Resolve DG001 (Blocking)** — Download and parse the MHRA SmPC / TFDA product insert PDF to extract approved warnings and contraindications; this is a prerequisite for S1 safety screening.
3. **Resolve DG002 (High)** — Query the DrugBank API (a successful hit with `result_count: 1` was logged on 2026-03-27) to retrieve the DrugBank ID, MOA, pharmacological class, and toxicity data.
4. **Confirm UK market status** — Cross-check the MHRA Product Licence register and the BNF directly to verify whether Ropinirole HCL holds any current or historical UK authorisations.
5. **Confirm DrugBank mapping** — The query log records a successful DrugBank lookup (`result_status: success`, `result_count: 1`), but `drugbank_id` remains null in the drug record. This mapping result should be retrieved and written into the Evidence Pack.
6. **Re-run TxGNN prediction** — Once original indications and DrugBank ID are confirmed, re-execute the TxGNN repurposing model to generate `predicted_indications`.
7. **Re-generate this report** once a complete Evidence Pack (v5+) is available.

---

> *This report is generated for research purposes only and does not constitute medical advice. All drug repurposing candidates require clinical validation before any application. YMYL Disclaimer: the content of this report must not be used to inform prescribing decisions.*
## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

