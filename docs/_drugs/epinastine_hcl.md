---
layout: default
title: Epinastine Hcl
parent: Model Prediction Only (L5)
nav_order: 270
evidence_level: L5
indication_count: 2
drugbank_id: DB00751
monitor_inn: "Epinastine"
predicted_indications: ["rosacea conjunctivitis", "allergic urticaria"]
last_modified_at: 2026-12-22
description: "Epinastine Hcl: predicted new indication Rosacea conjunctivitis (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Epinastine Hcl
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

## Epinastine Hcl: Rosacea conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Epinastine HCl is a topical antihistamine with mast cell stabilising activity, marketed in the UK as eye drops.
The TxGNN model predicts it may be effective for **rosacea conjunctivitis**, but **no clinical trials and no publications** currently support this specific prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rosacea conjunctivitis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for epinastine hcl: "Epinastine is a topically active, direct H 1 -receptor antagonist and an inhibitor of the release of histamine from the mast cell. Epinastine is selective for the histamine H 1 -receptor and has affinity for the histamine H 2 -receptor." ([DailyMed: epinastine hydrochloride prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d4ee45c-e58f-4b7c-b389-898f5c27f54d), label version 2025-03-22; accessed 2026-12-21.) Epinastine is known as a topical H1-receptor antagonist with mast cell stabilising activity, and it is used as eye drops for allergic eye conditions.

A plausible but indirect link exists: an antihistamine and mast cell stabiliser may ease itching and ocular surface irritation. However, conjunctivitis associated with ocular rosacea is driven mainly by meibomian gland dysfunction, innate immune activation, and microbial or Demodex factors, rather than by histamine-mediated allergy. The mechanistic fit is therefore weak to moderate, and the high TxGNN score is a computational prediction only. It should not be read as evidence of clinical benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for rosacea conjunctivitis.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1104020ACAAAAAA | Epinastine 500micrograms/ml eye drops | Epinastine hydrochloride |
| 1104020ACBBAAAA | Relestat 0.5mg/ml eye drops | Epinastine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are BNF-style product codes rather than PL numbers.

## Safety Considerations

Safety data (warnings, contraindications, interactions) is not available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting trials or publications. Its biological basis is also doubtful, because rosacea-related conjunctivitis is not primarily histamine-driven. The evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- Safety information from the SmPC and BNF
- Clinical or preclinical studies of epinastine in ocular rosacea or rosacea-associated conjunctivitis
- Expert ophthalmology review of whether symptom relief of itching or irritation would be clinically meaningful in this population

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data is not currently available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: epinastine hydrochloride prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d4ee45c-e58f-4b7c-b389-898f5c27f54d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

