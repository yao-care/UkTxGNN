---
layout: default
title: Prilocaine Hcl
parent: Model Prediction Only (L5)
nav_order: 576
evidence_level: L5
indication_count: 10
drugbank_id: DB00750
monitor_inn: "Prilocaine"
predicted_indications: ["papillary conjunctivitis", "manic bipolar affective disorder", "bronchitis", "migraine disorder", "neuralgia", "migraine with brainstem aura", "atopic eczema", "allergic asthma", "rhinitis", "rosacea conjunctivitis"]
last_modified_at: 2026-12-22
description: "Prilocaine Hcl: predicted new indication Papillary conjunctivitis (evidence level L5). In the UK: 21 NHSBSA BNF presentation codes"
---

# Prilocaine Hcl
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

## Prilocaine Hcl: Papillary conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Prilocaine HCl is an amide local anaesthetic that blocks voltage-gated sodium channels.
The TxGNN model predicts it may be relevant to **papillary conjunctivitis**, with a score of 0.9978.
There are currently **no clinical trials and no publications** supporting this prediction, so it rests on the model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Papillary conjunctivitis |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (21 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 21 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for prilocaine hcl: "Prilocaine stabilizes the neuronal membrane by inhibiting the ionic fluxes required for the initiation and conduction of impulses, thereby effecting local anesthetic action." ([DailyMed: Citanest Plain (prilocaine hydrochloride) prescribing information, Dentsply Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=db23a56f-1e41-4843-9220-1b2e3059db41), label version 2021-11-10; accessed 2026-12-21.) Prilocaine is an amide local anaesthetic, a class that blocks voltage-gated sodium channels in sensory nerves and so reduces pain signalling.

The only plausible link to papillary conjunctivitis is short-lived, symptomatic anaesthesia of the ocular surface. This would not treat the allergic or mechanical cause of the condition. The high TxGNN score is a computational prediction. No trials or publications were identified to show that prilocaine benefits this condition, so the mechanistic rationale is speculative.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1502010S0AAACAC | Prilocaine 200mg/20ml solution for injection vials | Prilocaine hydrochloride |
| 1502010S0AAADAD | Prilocaine 500mg/50ml solution for injection vials | Prilocaine hydrochloride |
| 1502010S0BBACAC | Citanest 1% solution for injection 20ml vials | Prilocaine hydrochloride |
| 1502010S0BBADAD | Citanest 1% solution for injection 50ml vials | Prilocaine hydrochloride |
| 1502010S0BBAHAI | Citanest 3% with Octapressin Dental 0.054units/1.8ml inj | Prilocaine hydrochloride |
| 1502010S0BBAJAJ | Citanest 3% with Octapressin Dental 0.066units/2.2ml inj | Prilocaine hydrochloride |
| 1502010S0BBAKAK | Citanest 3% with Octapressin Dental 1.19microg/2.2ml inj | Prilocaine hydrochloride |
| 1502010J0BUAABY | Denela 5% cream | Lidocaine hydrochloride |
| 1502010J0BEAABY | Emla 5% cream | Lidocaine hydrochloride |
| 0704060B0BBAAAA | Fortacin 150mg/ml / 50mg/ml cutaneous spray (Plethora) | Lidocaine/prilocaine (Premature Ejaculation) |
| 0704060B0BCAAAA | Fortacin 150mg/ml / 50mg/ml cutaneous spray (Recorati) | Lidocaine/prilocaine (Premature Ejaculation) |
| 0704060B0AAAAAA | Lidocaine 150mg/ml / Prilocaine 50mg/ml cutaneous spy | Lidocaine/prilocaine (Premature Ejaculation) |
| 1502010J0AABYBY | Lidocaine 2.5% / Prilocaine 2.5% cream | Lidocaine hydrochloride |
| 1502010I0AAAJAJ | Lidocaine 25mg/Prilocaine 25mg/g gel 1.7g with applicator SF | Lidocaine |
| 1502010I0AAAIAI | Lidocaine 25mg/Prilocaine 25mg/g periodontal gel 1.7g SF | Lidocaine |
| 1502010J0BXAABY | Nulbia 5% cream | Lidocaine hydrochloride |
| 1502010I0BFABAJ | Oraqix 25mg/25mg/g periodontal gel 1.7g cart with dispenser | Lidocaine |
| 1502010I0BFAAAI | Oraqix 25mg/25mg/g periodontal gel 1.7g cartridges | Lidocaine |
| 1502010S0AAAIAI | Prilocaine 54mg/Felypressin 0.054units/1.8ml inj | Prilocaine hydrochloride |
| 1502010S0AAAJAJ | Prilocaine 66mg/Felypressin 0.066units/2.2ml inj | Prilocaine hydrochloride |

Showing 20 of 21 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Prilocaine HCl is currently marketed in the United Kingdom. Combination licences do not describe how single-ingredient prilocaine is approved.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Prilocaine is generally recognised to carry a risk of methemoglobinaemia and, at higher systemic exposure, central nervous system toxicity. These risks would need careful consideration before any new ophthalmic use.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a high model score. There are no related trials or publications, and the plausible mechanism offers symptomatic relief at most, with no effect on the underlying disease.

**To proceed, the following is needed:**
- Any preclinical or clinical evidence that directly studies prilocaine in papillary conjunctivitis
- Mechanism of action data and a clear rationale beyond transient surface anaesthesia
- Assessment of an ophthalmic route and formulation, as no suitable route is currently identified
- Safety review covering ocular tolerability, methemoglobinaemia and hypersensitivity risks

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Citanest Plain (prilocaine hydrochloride) prescribing information, Dentsply Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=db23a56f-1e41-4843-9220-1b2e3059db41) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

