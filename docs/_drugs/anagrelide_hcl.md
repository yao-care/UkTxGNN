---
layout: default
title: Anagrelide Hcl
parent: Model Prediction Only (L5)
nav_order: 64
evidence_level: L5
indication_count: 2
drugbank_id: DB00261
monitor_inn: "Anagrelide"
predicted_indications: ["reactive thrombocytosis", "inverse Klippel-Trenaunay syndrome"]
last_modified_at: 2026-12-22
description: "Anagrelide Hcl: predicted new indication Reactive thrombocytosis (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Anagrelide Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Anagrelide Hcl: Reactive thrombocytosis
{: .text-alpha }

## One-Sentence Summary

Anagrelide HCL (INN: anagrelide) is a phosphodiesterase 3 inhibitor used in the management of essential thrombocythaemia, a chronic myeloproliferative disorder characterised by excess platelet production.
A full repurposing evaluation cannot proceed until the data gaps identified below are resolved.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Reactive thrombocytosis |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | Not assessable |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Number of Marketing Authorisations | 2 |
| Recommended Decision | Hold |

---

## Why Is No Prediction Available?

Anagrelide is a well-characterised medicine with a clear mechanism of action: it inhibits phosphodiesterase 3 (PDE3), which in turn reduces megakaryocyte maturation and lowers platelet counts. Its established pharmacology makes it a plausible candidate for investigation in other myeloproliferative conditions. However, the TxGNN knowledge graph requires drug entries to be matched via a standardised INN or DrugBank identifier — and in this pipeline run, no DrugBank ID was linked to this compound.

The most likely cause of the missing prediction is a **drug name mismatch**.

The DrugBank query did return one successful result (`result_count: 1`), confirming the compound is identifiable — but the DrugBank ID was not propagated to the rest of the pipeline. Resolving this linkage issue is the critical first step before any repurposing evaluation can begin.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901040A0AAAAAA | Anagrelide 500microgram capsules | Anagrelide hydrochloride |
| 0901040A0BDAAAA | Xagrid 500microgram capsules | Anagrelide hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

> **Note for clinicians**: Anagrelide is marketed in the United Kingdom as **Xagrid** with a valid MHRA marketing authorisation for essential thrombocythaemia. The absence of data in this evidence pack reflects a **retrieval issue**, not actual non-availability in the UK market. Please verify current authorisation status and prescribing information directly via the [MHRA Product Licence database](https://products.mhra.gov.uk/) or the [British National Formulary (BNF)](https://bnf.nice.org.uk/drugs/anagrelide/).

---

## Safety Considerations

No safety data was retrieved in this evidence pack. Please refer to the **Xagrid SmPC** and the **BNF** for full prescribing information, including warnings regarding cardiovascular monitoring requirements. Report suspected adverse reactions via the **[Yellow Card Scheme](https://yellowcard.mhra.gov.uk/)**.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN model generated no repurposing predictions for this compound, and MHRA regulatory data was not retrieved — both failures stem from an unresolved drug name and identifier mismatch in the data pipeline. There is no evidence pack to evaluate at this stage.

**To proceed, the following is needed:**

- **Re-run the pipeline using the correct INN**: `anagrelide` (not `ANAGRELIDE HCL`)
- **Resolve the DrugBank linkage**: The query returned one result but did not populate a DrugBank ID; retrieve and propagate this identifier to unlock MOA data, DDI data, and TxGNN node matching
- **Re-retrieve MHRA data**: Search under `anagrelide` or brand name `Xagrid` to obtain valid UK marketing authorisation records
- **Retrieve SmPC safety data**: Including boxed warnings, contraindications, and drug interactions — this is currently rated as a blocking data gap (DG001)

---

> ⚠️ **Disclaimer**: This report is generated for research purposes only and does not constitute medical advice. Any drug repurposing candidate requires clinical validation before therapeutic application.
## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

