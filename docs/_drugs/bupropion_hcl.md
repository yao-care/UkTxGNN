---
layout: default
title: Bupropion Hcl
parent: Model Prediction Only (L5)
nav_order: 117
evidence_level: L5
indication_count: 10
drugbank_id: DB01156
monitor_inn: "Bupropion"
predicted_indications: ["attention deficit-hyperactivity disorder", "attention deficit hyperactivity disorder, inattentive type", "faciodigitogenital syndrome", "specific developmental disorder", "chondromyxoid fibroma", "proximal 16p11.2 microdeletion syndrome", "hypervitaminosis", "benign paroxysmal torticollis of infancy", "trigeminal nerve neoplasm", "obsolete hypertelorism (disease)"]
last_modified_at: 2026-12-22
description: "Bupropion Hcl: predicted new indication Attention deficit-hyperactivity disorder (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Bupropion Hcl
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

## Bupropion Hcl: Attention deficit-hyperactivity disorder
{: .text-alpha }

## One-Sentence Summary

Two blocking data gaps (MHRA SmPC warnings and mechanism of action) must be resolved before any meaningful clinical assessment can proceed. A **Hold** decision is recommended pending data remediation.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Attention deficit-hyperactivity disorder |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 — Model prediction only (no predictions generated) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Number of Marketing Authorisations | 4 |
| Recommended Decision | **Hold** |

> ⚠️ **Data Integrity Note**: The Evidence Pack records UK market status as "Not Marketed" with zero licences. This warrants independent verification against the MHRA Product Licence register, as bupropion-containing products have a known international regulatory footprint (e.g., Zyban for smoking cessation). It is possible that the data retrieval step failed or the query was submitted under a non-matching name variant ("BUPROPION HCL" vs "bupropion hydrochloride").

---

## Why is This Prediction Reasonable?

No TxGNN-predicted indication is present in this Evidence Pack; therefore, a mechanism-based rationale for repurposing cannot be constructed from the available data.

According to the Mechanism of Action section of the US FDA-approved prescribing information for bupropion hcl: "The exact mechanism of the antidepressant action of bupropion is not known, but is presumed to be related to noradrenergic and/or dopaminergic mechanisms. Bupropion is a relatively weak inhibitor of the neuronal reuptake of norepinephrine and dopamine, and does not inhibit the reuptake of serotonin." ([DailyMed: Bupropion Hydrochloride Sr (bupropion hydrochloride) prescribing information, Radha Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=161637d2-bc9d-4a2b-ad1f-6cc39ffd69ce), label version 2026-12-10; accessed 2026-12-21.) Based on published pharmacology, bupropion HCl is understood to act as a norepinephrine–dopamine reuptake inhibitor (NDRI), with additional nicotinic acetylcholine receptor antagonism that underlies its use in smoking cessation. However, citing external knowledge to justify a repurposing claim would go beyond the scope of this Evidence Pack and is therefore deferred until:

1. The DrugBank API query for MOA is completed (remediation pathway: DG002).
2. A TxGNN prediction run is successfully completed and returns at least one candidate indication.

Until these prerequisites are met, no mechanistic bridge between an established and a new indication can be responsibly drawn.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for any predicted indication, as no TxGNN prediction has been generated for this drug in this Evidence Pack.

---

## Literature Evidence

Currently no related literature available for any predicted indication, as no TxGNN prediction has been generated for this drug in this Evidence Pack.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0410020A0AAAAAA | Bupropion 150mg modified-release tablets | Bupropion hydrochloride |
| 0405020U0BBAAAA | Mysimba 8mg/90mg modified-release tablets | Naltrexone/bupropion |
| 0405020U0AAAAAA | Naltrexone 8mg / Bupropion 90mg modified-release tablets | Naltrexone/bupropion |
| 0410020A0BBAAAA | Zyban 150mg modified-release tablets | Bupropion hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The following verification steps are recommended before concluding the drug is unlicensed in the United Kingdom:

1. Search the [MHRA Products database](https://products.mhra.gov.uk/) using both "bupropion" and "bupropion hydrochloride".
2. Cross-reference with the [BNF (British National Formulary)](https://bnf.nice.org.uk/) under CNS chapter (antidepressants / smoking cessation).
3. Check NICE technology appraisals for bupropion-based formulations.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the **Yellow Card Scheme** ([yellowcard.mhra.gov.uk](https://yellowcard.mhra.gov.uk/)).

> The Evidence Pack carries two unresolved data gaps that directly affect safety assessment:
> - **DG001 (Blocking)**: MHRA SmPC warnings and contraindications not retrieved. Without this information, a Stage 1 safety screen cannot be completed.
> - **DG002 (High)**: Mechanism of action not available. This limits the ability to assess pharmacodynamic drug–drug interactions and on-target adverse effect risks.

No drug–drug interaction data was returned (query status: not found).

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**

**To proceed, the following is needed:**

- [ ] **Resolve DG001 (Blocking)**: Retrieve MHRA SmPC for Bupropion HCl. Download and parse the SmPC PDF from the MHRA website to extract key warnings, contraindications, and special population restrictions.
- [ ] **Resolve DG002 (High)**: Query DrugBank API using the INN "bupropion" (not salt form "bupropion HCl") to retrieve mechanism of action, pharmacodynamic targets, and toxicity data.
- [ ] **Re-run TxGNN prediction**: Confirm whether the prediction pipeline was executed for this drug. If no prediction score was generated, investigate whether the DrugBank ID lookup failed (DrugBank ID is currently null) and re-attempt mapping using the normalised INN.
- [ ] **Verify UK market status**: Cross-check the MHRA Product Licence register for any current or historic authorisations.
- [ ] **Re-run Evidence Pack generation**: Once DG001 and DG002 are resolved and a TxGNN prediction is available, regenerate the full Evidence Pack (v5+) and resubmit for evaluation.

---

*This report is generated for research reference purposes only and does not constitute medical advice. Any drug repurposing candidate identified requires clinical validation before application. All content should be read in conjunction with current MHRA guidance, the BNF, and relevant NICE appraisals.*

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Currently, detailed mechanism of action data is not available in the Evidence Pack (Data Gap DG002, rated **High** severity)" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bupropion Hydrochloride Sr (bupropion hydrochloride) prescribing information, Radha Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=161637d2-bc9d-4a2b-ad1f-6cc39ffd69ce) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

