---
layout: default
title: Demeclocycline Hcl
parent: Model Prediction Only (L5)
nav_order: 224
evidence_level: L5
indication_count: 3
drugbank_id: DB00618
monitor_inn: "Demeclocycline"
predicted_indications: ["chronic ethmoidal sinusitis", "chronic rhinosinusitis", "paranasal sinus neoplasm (disease)"]
last_modified_at: 2026-12-22
description: "Demeclocycline Hcl: predicted new indication Chronic ethmoidal sinusitis (evidence level L5). In the UK: 8 NHSBSA BNF presentation codes"
---

# Demeclocycline Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Demeclocycline Hcl: Chronic ethmoidal sinusitis
{: .text-alpha }

## One-Sentence Summary

Demeclocycline is a tetracycline-class antibiotic that is marketed in the UK in several oral formulations.
The TxGNN model predicts it may be effective for **chronic ethmoidal sinusitis**, but the data compiled for this report contain **no clinical trials and no publications** on this use, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Chronic ethmoidal sinusitis |
| TxGNN Prediction Score | 0.9914 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology and Microbiology sections of the US FDA-approved prescribing information for demeclocycline hcl: "The tetracyclines are primarily bacteriostatic and are thought to exert their antimicrobial effect by the inhibition of protein synthesis. The tetracyclines, including demeclocycline have a similar antimicrobial spectrum of activity against a wide range of gram-negative and gram-positive organisms." ([DailyMed: Demeclocycline Hydrochloride (demeclocycline) prescribing information, Amneal Pharmaceuticals of New York LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=539add06-e0a0-401a-b4f6-20776084aa9c), label version 2026-04-02; accessed 2026-12-21.) Tetracyclines as a class inhibit bacterial protein synthesis by binding the 30S ribosomal subunit. They also have secondary anti-inflammatory and matrix metalloproteinase (MMP)-inhibiting activity. These properties could plausibly relate to chronic sinus inflammation and bacterial colonisation.

This link is inferred from the drug class, not from demeclocycline-specific data. Chronic ethmoidal sinusitis is a subtype of chronic rhinosinusitis, which is also among the model's predictions, so the two predictions are probably not independent. The model's high score is not clinical corroboration and should not be read as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

Demeclocycline is marketed in the UK. Eight records are listed in the local data, including single-ingredient products (capsules, tablets and oral liquids) and Ledermycin capsules. The records carry no dosage form text, manufacturer or indication text, and Ledermycin is recorded as a combination-type entry, so it is not used here to describe the single-ingredient drug.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501030F0AAAAAA | Demeclocycline 150mg capsules | Demeclocycline hydrochloride |
| 0501030F0AAAIAI | Demeclocycline 150mg tablets | Demeclocycline hydrochloride |
| 0501030F0AAAGAG | Demeclocycline 150mg/5ml oral liquid | Demeclocycline hydrochloride |
| 0501030F0AAAJAJ | Demeclocycline 300mg capsules | Demeclocycline hydrochloride |
| 0501030F0AAAFAF | Demeclocycline 300mg/5ml oral liquid | Demeclocycline hydrochloride |
| 0501030F0AAAHAH | Demeclocycline 75mg/5ml oral liquid | Demeclocycline hydrochloride |
| 0501030F0BBAAAA | Ledermycin 150mg capsules | Demeclocycline hydrochloride |
| 0501030F0BBABAJ | Ledermycin 300mg capsules | Demeclocycline hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Structured warnings, contraindications and interaction data were not available for this drug. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Points to keep in mind from the drug class and known profile, which should be confirmed against the SmPC: photosensitivity, and nephrogenic diabetes insipidus as a demeclocycline-specific adverse effect. Antimicrobial resistance and tolerability would also need review in any chronic sinus indication.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The evidence is limited to a TxGNN prediction (Evidence Level L5). No trials or publications address chronic ethmoidal sinusitis, and the mechanistic rationale is inferred from the tetracycline class rather than demeclocycline itself.

**To proceed, the following is needed:**
- A systematic search for demeclocycline and tetracycline-class data in chronic rhinosinusitis, including ethmoidal disease
- Mechanism of action data for demeclocycline
- Warnings, contraindications and interaction data from the SmPC and BNF
- An assessment of antimicrobial resistance and tolerability (photosensitivity, nephrogenic diabetes insipidus) for long-term use in this setting

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data for demeclocycline are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Demeclocycline Hydrochloride (demeclocycline) prescribing information, Amneal Pharmaceuticals of New York LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=539add06-e0a0-401a-b4f6-20776084aa9c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

