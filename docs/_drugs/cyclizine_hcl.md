---
layout: default
title: Cyclizine Hcl
parent: Model Prediction Only (L5)
nav_order: 200
evidence_level: L5
indication_count: 7
drugbank_id: DB01176
monitor_inn: "Cyclizine"
predicted_indications: ["allergic urticaria", "nasal cavity disease", "cold urticaria", "rosacea conjunctivitis", "headache disorder", "trigeminal autonomic cephalalgia", "recalcitrant atopic dermatitis"]
last_modified_at: 2026-12-22
description: "Cyclizine Hcl: predicted new indication Allergic urticaria (evidence level L5). In the UK: 23 NHSBSA BNF presentation codes"
---

# Cyclizine Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Cyclizine Hcl: Allergic urticaria
{: .text-alpha }

## One-Sentence Summary

Cyclizine is a first-generation piperazine H1-receptor antagonist that is currently marketed in the UK.
The TxGNN model predicts it may be effective for **allergic urticaria**, with a prediction score of **0.9998**.
There are currently **no clinical trials** and **no publications** directly supporting this prediction, so it remains a computational prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Allergic urticaria |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of cyclizine hcl as: Histamine H1 receptor antagonist ([ChEMBL CHEMBL1200497 (cyclizine lactate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200497), CC BY-SA 3.0; accessed 2026-12-21.) Based on known pharmacology, cyclizine is a first-generation piperazine H1-receptor antagonist. Blocking H1 receptors is a plausible way to reduce the histamine-mediated wheals and itch that characterise allergic urticaria.

This mechanistic fit is the main reason the prediction is biologically credible. However, it is a class-level argument rather than cyclizine-specific evidence. Several points limit confidence:

- No clinical trials or publications were found that study cyclizine in allergic urticaria.
- Sedating first-generation antihistamines are generally less preferred than second-generation agents.
- Anticholinergic and sedative effects are a practical concern for any long-term or repeated use.

The very high TxGNN score reflects the strength of the model's pattern matching. It should not be read as confidence, probability or likelihood of clinical benefit.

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
| 0406000F0AABABA | Cyclizine 10mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AAATAT | Cyclizine 12.5mg suppositories | Cyclizine hydrochloride |
| 0406000F0AAASAS | Cyclizine 12.5mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AABCBC | Cyclizine 2.5mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AAAXAX | Cyclizine 250mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AAAEAE | Cyclizine 25mg suppositories | Cyclizine hydrochloride |
| 0406000F0AAAVAV | Cyclizine 25mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AAAZAZ | Cyclizine 30mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AAABAB | Cyclizine 50mg suppositories | Cyclizine hydrochloride |
| 0406000F0AAACAC | Cyclizine 50mg tablets | Cyclizine hydrochloride |
| 0406000G0AAAAAA | Cyclizine 50mg/1ml solution for injection ampoules | Cyclizine lactate |
| 0406000F0AAAQAQ | Cyclizine 50mg/5ml oral solution | Cyclizine hydrochloride |
| 0406000F0AABEBE | Cyclizine 50mg/5ml oral suspension | Cyclizine hydrochloride |
| 0406000F0AABBBB | Cyclizine 5mg/5ml oral liquid | Cyclizine hydrochloride |
| 0406000F0AAAUAU | Cyclizine 62.5mg/5ml oral liquid | Cyclizine hydrochloride |
| 040702020BBAAAA | Cyclimorph 10 solution for injection 1ml ampoules | Morphine tartrate and cyclizine tartrate |
| 040702020BBABAB | Cyclimorph 15 solution for injection 1ml ampoules | Morphine tartrate and cyclizine tartrate |
| 0407020H0BBAAAB | Diconal tablets | Dipipanone hydrochloride |
| 0407020H0AAABAB | Dipipanone 10mg / Cyclizine 30mg tablets | Dipipanone hydrochloride |
| 040702020AAAAAA | Morphine tartrate 10mg/1ml / Cyclizine tartrate 50mg inj amp | Morphine tartrate and cyclizine tartrate |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The full authorisation list is generated separately by the site programme.

The single-ingredient products are available in several formulations:

- Oral liquids and suspensions
- Tablets
- Suppositories
- Solution for injection (ampoules)

Indication text is not recorded for these authorisations in the local data. The combination products are separate products and do not describe how single-ingredient cyclizine is authorised.

For allergic urticaria, none of the formulations has been evaluated, and route compatibility has not yet been assessed.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible because cyclizine is an H1 antagonist, but no clinical trials or publications directly study it in allergic urticaria (Evidence Level L5). Established alternatives, particularly second-generation antihistamines, are generally preferred. There is no cyclizine-specific evidence to justify moving forward.

**To proceed, the following is needed:**
- Clinical or observational data on cyclizine specifically in allergic urticaria
- Detailed mechanism of action data to support the mechanistic-link analysis
- Safety information from the SmPC and BNF for screening, including sedation and anticholinergic effects
- A comparison against current standard treatment, including second-generation antihistamines
- Assessment of which formulation and route of administration would suit this use

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200497 (cyclizine lactate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200497) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

