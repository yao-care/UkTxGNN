---
layout: default
title: Alfuzosin Hcl
parent: Model Prediction Only (L5)
nav_order: 35
evidence_level: L5
indication_count: 10
drugbank_id: DB00346
monitor_inn: "Alfuzosin"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "familial isolated trichomegaly", "allergic urticaria", "persistent fetal circulation syndrome", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia"]
last_modified_at: 2026-12-22
description: "Alfuzosin Hcl: predicted new indication Ambras type hypertrichosis universalis congenita (evidence level L5). In the UK: 15 NHSBSA BNF presentation codes"
---

# Alfuzosin Hcl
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

## Alfuzosin Hcl: Ambras type hypertrichosis universalis congenita
{: .text-alpha }

## One-Sentence Summary

Alfuzosin HCL is an alpha-1 adrenergic receptor antagonist, recognised in published literature as a treatment for the symptomatic management of benign prostatic hyperplasia (BPH). A substantive repurposing evaluation cannot be completed until the identified data gaps are resolved.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ambras type hypertrichosis universalis congenita |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 — pipeline not yet executed for this drug |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (15 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 15 |
| Number of Marketing Authorisations | 15 |
| Recommended Decision | Hold |

---

## Background: What Is Alfuzosin HCL?

According to the Mechanism of Action section of the US FDA-approved prescribing information for alfuzosin hcl: "Alfuzosin is a selective antagonist of post-synaptic alpha 1 -adrenoreceptors, which are located in the prostate, bladder base, bladder neck, prostatic capsule, and prostatic urethra." ([DailyMed: Uroxatral (alfuzosin hcl) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9fc7f119-f36b-44cf-945d-940160f3afe3), label version 2024-12-05; accessed 2026-12-21.) It acts by relaxing smooth muscle in the prostate and bladder neck, thereby reducing urinary outflow obstruction associated with BPH. It belongs to the same pharmacological class as tamsulosin and doxazosin.

The `predicted_indications` array is empty, which indicates either that the prediction pipeline has not yet been executed for Alfuzosin HCL, or that the DrugBank ID mapping failed upstream (as confirmed by the `null` DrugBank ID in the Evidence Pack).

---

## Clinical Trial Evidence

Currently no related clinical trials registered for a repurposing indication.

---

## Literature Evidence

Currently no related literature available for a repurposing indication.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0704010A0AAADAD | Alfuzosin 10mg modified-release tablets | Alfuzosin hydrochloride |
| 0704010A0AAAFAF | Alfuzosin 10mg/5ml oral solution | Alfuzosin hydrochloride |
| 0704010A0AAAHAH | Alfuzosin 10mg/5ml oral suspension | Alfuzosin hydrochloride |
| 0704010A0AAAAAA | Alfuzosin 2.5mg tablets | Alfuzosin hydrochloride |
| 0704010A0AAABAB | Alfuzosin 5mg modified-release tablets | Alfuzosin hydrochloride |
| 0704010A0BFABAD | Besavar XL 10mg tablets (Actavis UK Ltd) | Alfuzosin hydrochloride |
| 0704010A0BFAAAD | Besavar XL 10mg tablets (Zentiva) | Alfuzosin hydrochloride |
| 0704010A0BHAAAD | Fuzatal XL 10mg tablets | Alfuzosin hydrochloride |
| 0704010A0BJAAAD | Kelanu XL 10mg tablets | Alfuzosin hydrochloride |
| 0704010A0BIAAAD | Vasran XL 10mg tablets | Alfuzosin hydrochloride |
| 0704010A0BBAAAA | Xatral 2.5mg tablets | Alfuzosin hydrochloride |
| 0704010A0BBABAB | Xatral SR 5mg tablets | Alfuzosin hydrochloride |
| 0704010A0BBACAD | Xatral XL 10mg tablets | Alfuzosin hydrochloride |
| 0704010A0BKAAAD | Zochek 10mg modified-release tablets | Alfuzosin hydrochloride |
| 0704010A0BGAAAD | Zufal XL 10mg tablets | Alfuzosin hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

> **Note for reviewers:** Alfuzosin-based products (e.g., Xatral® XL) have historically been available in the UK market.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**

**To proceed, the following is needed:**

- **Resolve DrugBank ID mapping** — the `drugbank_id` field is `null`; query the DrugBank API for Alfuzosin HCL (also try "alfuzosin") to obtain the correct ID (expected: DB00346), then re-run the TxGNN prediction pipeline
- **Re-execute TxGNN predictions** — once the DrugBank ID is confirmed, rerun `scripts/run_kg_prediction.py` to populate `predicted_indications`
- **Retrieve MHRA authorisation data** — query the MHRA Product Licences database for all PL numbers associated with alfuzosin; cross-reference with BNF 7.4.1 and NICE guidance
- **Obtain SmPC safety data** — download the current Summary of Product Characteristics from the MHRA electronic medicines compendium (emc) to populate warnings, contraindications, and drug interactions
- **Retrieve MOA data** — query DrugBank once the ID is resolved to confirm receptor selectivity profile, which is needed for mechanism-based repurposing rationale

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Although detailed mechanism of action data is not available in the current Evidence Pack, Alfuzosin HCL is a selective alpha-1 adrenergic receptor antagonist" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Uroxatral (alfuzosin hcl) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9fc7f119-f36b-44cf-945d-940160f3afe3) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

