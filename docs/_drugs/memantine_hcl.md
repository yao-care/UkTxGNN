---
layout: default
title: Memantine Hcl
parent: Model Prediction Only (L5)
nav_order: 428
evidence_level: L5
indication_count: 4
drugbank_id: DB01043
monitor_inn: "Memantine"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "kyphoscoliotic heart disease", "migraine with brainstem aura"]
last_modified_at: 2026-12-22
description: "Memantine Hcl: predicted new indication Pulmonary hypertension (evidence level L5). In the UK: 28 NHSBSA BNF presentation codes"
---

# Memantine Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Memantine Hcl: Pulmonary hypertension
{: .text-alpha }

## One-Sentence Summary

Memantine hydrochloride is an NMDA receptor antagonist that is currently marketed in the UK.
The TxGNN model predicts it may be effective for **pulmonary hypertension**, but **no clinical trials** and only **2 loosely related publications** were found for this disease, so the evidence rests on the model prediction alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (28 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 28 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for memantine hcl: "Persistent activation of central nervous system N-methyl-D-aspartate (NMDA) receptors by the excitatory amino acid glutamate has been hypothesized to contribute to the symptomatology of Alzheimer’s disease. Memantine is postulated to exert its therapeutic effect through its action as a low to moderate affinity uncompetitive (open-channel) NMDA receptor antagonist which binds preferentially to the NMDA receptor-operated cation channels." ([DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e), label version 2026-11-20; accessed 2026-12-21.) Memantine is generally described as a non-competitive NMDA receptor antagonist, and any link to pulmonary hypertension would have to run through that receptor system.

One preclinical paper (Theranostics, 2021) notes that the glutamate/NMDA receptor axis has been linked to acute lung injury, pulmonary arterial hypertension and diabetes. That paper, however, studied insulin sensitivity and lipid metabolism, not pulmonary vascular disease. A 2026 phase 1 study concerns MN-08, a nitrate derivative of memantine under development for pulmonary arterial hypertension. That is a different molecule, tested in healthy volunteers, so it does not show that memantine itself works in this condition.

No direct pathway from NMDA receptor antagonism to pulmonary vascular remodelling has been established in the available evidence. The high score is therefore a computational signal, not a demonstrated mechanism.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33500723](https://pubmed.ncbi.nlm.nih.gov/33500723/) | 2021 | Preclinical/Mechanistic | Theranostics | Activation of the NMDA receptor regulates insulin sensitivity and lipid metabolism. Pulmonary arterial hypertension is mentioned only as background, not studied. |
| [41739394](https://pubmed.ncbi.nlm.nih.gov/41739394/) | 2026 | Phase 1 PK/Safety | Clinical Drug Investigation | Pharmacokinetics, safety and tolerability of MN-08 (a nitrate derivative of memantine, in development for pulmonary arterial hypertension) in healthy Chinese volunteers. It does not study memantine itself or patients with the disease. |

Neither publication directly studies memantine in pulmonary hypertension.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0411000G0AAAFAF | Memantine 10mg orodispersible tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAHAH | Memantine 10mg soluble tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAAAA | Memantine 10mg tablets | Memantine hydrochloride |
| 0411000G0AAABAB | Memantine 10mg/ml oral solution sugar free | Memantine hydrochloride |
| 0411000G0AAAGAG | Memantine 20mg orodispersible tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAIAI | Memantine 20mg soluble tablets sugar free | Memantine hydrochloride |
| 0411000G0AAADAD | Memantine 20mg tablets | Memantine hydrochloride |
| 0411000G0AAAKAK | Memantine 5mg orodispersible tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAJAJ | Memantine 5mg/10mg/15mg/20mg orodispersible initiation pack | Memantine hydrochloride |
| 0411000G0AAAEAE | Memantine 5mg/10mg/15mg/20mg tabs treatment initiation pack | Memantine hydrochloride |
| 0411000G0BGAAAH | Alzhok 10mg soluble tablets | Memantine hydrochloride |
| 0411000G0BGABAI | Alzhok 20mg soluble tablets | Memantine hydrochloride |
| 0411000G0BGACA0 | Alzhok soluble tablets treatment initiation pack | Memantine hydrochloride |
| 0411000G0BBAAAA | Ebixa 10mg tablets | Memantine hydrochloride |
| 0411000G0BBACAD | Ebixa 20mg tablets | Memantine hydrochloride |
| 0411000G0BBABAB | Ebixa 5mg/0.5ml pump actuation oral solution | Memantine hydrochloride |
| 0411000G0BBADAE | Ebixa tablets treatment initiation pack | Memantine hydrochloride |
| 0411000G0BDAAAA | Marixino 10mg tablets | Memantine hydrochloride |
| 0411000G0BDABAD | Marixino 20mg tablets | Memantine hydrochloride |
| 0411000G0BHAAAF | Mentino 10mg orodispersible tablets | Memantine hydrochloride |

Showing 20 of 28 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The authorisation list is generated separately by the site program and is not reproduced here.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high (0.9954), but no clinical trial or publication directly studies memantine in pulmonary hypertension, so the evidence level is L5. The only related work is a preclinical metabolic paper and a phase 1 study of a different compound (MN-08).

**To proceed, the following is needed:**
- Mechanism of action data linking NMDA receptor antagonism to pulmonary vascular biology
- Preclinical studies of memantine in pulmonary hypertension models
- Review of whether MN-08 development findings can be extrapolated to memantine
- Safety data from the SmPC and BNF, assessed for patients with pulmonary hypertension and its usual co-medications
- Interaction screening, as no interaction data were retrieved

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data for memantine is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

