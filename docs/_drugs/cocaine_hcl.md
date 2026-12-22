---
layout: default
title: Cocaine Hcl
parent: Model Prediction Only (L5)
nav_order: 194
evidence_level: L5
indication_count: 10
drugbank_id: DB00907
monitor_inn: "Cocaine"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "papillary conjunctivitis", "rhinitis", "irritable bowel syndrome", "anaphylaxis", "neurocirculatory asthenia", "atopic conjunctivitis", "food-dependent exercise-induced anaphylaxis", "pharyngitis"]
last_modified_at: 2026-12-22
description: "Cocaine Hcl: predicted new indication Cauda equina syndrome (evidence level L5). In the UK: 13 NHSBSA BNF presentation codes"
---

# Cocaine Hcl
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

## Cocaine Hcl: Cauda equina syndrome
{: .text-alpha }

## One-Sentence Summary

Cocaine hydrochloride is a topical local anaesthetic and monoamine reuptake inhibitor, marketed in the UK in several topical and oral preparations.
The TxGNN model predicts it may be effective for **cauda equina syndrome**, but there are **no registered clinical trials** and only **1 publication** (a case report on the condition itself, not on cocaine as a treatment).
The prediction is not supported by any mechanistic or clinical evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (13 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 13 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for cocaine hcl: "Cocaine hydrochloride is a local anesthetic of the ester type. Cocaine hydrochloride prevents conduction in nerve fibers by reversibly blocking sodium channels and preventing the transient rise in sodium conductance necessary for generation of an action potential." ([DailyMed: Goprelto (cocaine hydrochloride) prescribing information, LXO US Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0f897764-fe30-090a-e063-6294a90af106), label version 2024-11-06; accessed 2026-12-21.) Cocaine is generally understood to act as a local anaesthetic (sodium channel blockade) and to inhibit reuptake of noradrenaline, dopamine and serotonin, producing local vasoconstriction.

These properties do not offer a plausible route to treating cauda equina syndrome. This is a compressive neurological emergency that needs urgent surgical decompression. Local anaesthetic effects would not relieve the compression and could mask important symptoms such as saddle numbness and sphincter changes. The high score is therefore most likely an artefact of the model rather than a pharmacologically grounded signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31528422](https://pubmed.ncbi.nlm.nih.gov/31528422/) | 2019 | Case report / Review | Surgical Neurology International | Case report of distal cauda equina syndrome from lumbosacral disc pathology with a literature review; describes presentation and diagnostic difficulty. It does not study cocaine. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1502010G0AAAIAI | Cocaine 10% mouthwash | Cocaine |
| 1502010F0AAAXAX | Cocaine 10% nasal drops | Cocaine hydrochloride |
| 1502010G0AAARAR | Cocaine 10% spray | Cocaine |
| 1107000F0AAADAD | Cocaine 2% eye drops | Cocaine (Eye) |
| 1502010G0AAADAD | Cocaine 2% mouthwash | Cocaine |
| 1502010G0AAATAT | Cocaine 25% oromucosal paste | Cocaine |
| 1107000F0AAAAAA | Cocaine 4% eye drops | Cocaine (Eye) |
| 1107000F0AAAEAE | Cocaine 4% eye drops preservative free | Cocaine (Eye) |
| 1502010G0AAAUAU | Cocaine 4% topical solution | Cocaine |
| 1502010G0AAAAAA | Cocaine 5% mouthwash | Cocaine |
| 1502010G0AAASAS | Cocaine 5% nasal spray | Cocaine |
| 1502010G0AAABAB | Cocaine powder | Cocaine |
| 0407020P0AAAIAI | Morphine and Cocaine elixir | Morphine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The data list 13 records in total (12 single-ingredient products and 1 combination product, morphine and cocaine elixir). Only the first five are shown here. The combination product's licence does not describe how cocaine alone is licensed.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Cocaine is a controlled drug with abuse liability and cardiovascular risk (arrhythmia, hypertensive crisis). Its sympathomimetic action may also mask neurological symptoms in a patient with suspected cauda equina syndrome.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (evidence level L5). No trials exist, the only publication is a general case report that does not evaluate cocaine, and there is no credible mechanistic link. Surgical decompression is the established management.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible pharmacological rationale
- Any preclinical or clinical study directly evaluating cocaine in cauda equina syndrome
- Safety review covering abuse liability, cardiovascular risk and symptom masking

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Goprelto (cocaine hydrochloride) prescribing information, LXO US Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0f897764-fe30-090a-e063-6294a90af106) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

