---
layout: default
title: Mexiletine Hcl
parent: Model Prediction Only (L5)
nav_order: 454
evidence_level: L5
indication_count: 10
drugbank_id: DB00379
monitor_inn: "Mexiletine"
predicted_indications: ["hypertrichosis (disease)", "nephrogenic syndrome of inappropriate antidiuresis", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "migraine disorder", "isolated genetic hair shaft abnormality", "pulmonary hypertension", "migraine with brainstem aura", "headache disorder"]
last_modified_at: 2026-12-22
description: "Mexiletine Hcl: predicted new indication Hypertrichosis (disease) (evidence level L5). In the UK: 18 NHSBSA BNF presentation codes"
---

# Mexiletine Hcl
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

## Mexiletine Hcl: Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Mexiletine is an oral and injectable sodium channel blocker that is currently marketed in the UK.
The TxGNN model predicts it may be relevant to **hypertrichosis**, but **no clinical trials and no publications** directly support this prediction.
It is a model-only signal at this stage.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertrichosis (disease) |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mexiletine hcl: "Mexiletine hydrochloride is a local anesthetic, antiarrhythmic agent, structurally similar to lidocaine, but orally active. In animal studies, mexiletine has been shown to be effective in the suppression of induced ventricular arrhythmias, including those induced by glycoside toxicity and coronary artery ligation." ([DailyMed: mexiletine hydrochloride prescribing information, Ingenus Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6dbf86f7-2b2d-40fb-868b-ee7d7a95556e), label version 2026-12-08; accessed 2026-12-21.) Mexiletine is generally understood to block voltage-gated sodium channels (class IB antiarrhythmic activity).

No plausible link between sodium channel blockade and hair growth regulation is evident from the data compiled for this report. The high TxGNN score is a statistical output of the model. It is not backed by mechanistic, preclinical or clinical evidence, so the prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for hypertrichosis.

Some publications were retrieved for other predicted indications (migraine disorder and headache disorder), which are not the main prediction of this report. They are small, uncontrolled studies and do not inform the hypertrichosis question.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0203020P0AAAMAM | Mexiletine 100mg tablets | Mexiletine hydrochloride |
| 0203020P0AAAFAF | Mexiletine 10mg/5ml oral solution | Mexiletine hydrochloride |
| 0203020P0AAAEAE | Mexiletine 200mg/5ml oral solution | Mexiletine hydrochloride |
| 0203020P0AAACAC | Mexiletine 250mg/10ml solution for injection ampoules | Mexiletine hydrochloride |
| 0203020P0AAAHAH | Mexiletine 25mg capsules | Mexiletine hydrochloride |
| 0203020P0AAADAD | Mexiletine 360mg modified-release capsules | Mexiletine hydrochloride |
| 0203020P0AAALAL | Mexiletine 37.5mg/5ml oral solution | Mexiletine hydrochloride |
| 0203020P0AAAAAA | Mexiletine 50mg capsules | Mexiletine hydrochloride |
| 0203020P0AAAKAK | Mexiletine 50mg/5ml oral solution | Mexiletine hydrochloride |
| 0203020P0AAAJAJ | Mexiletine 50mg/5ml oral suspension | Mexiletine hydrochloride |
| 0203020P0AAAIAI | Mexiletine hydrochloride 100mg (Mexiletine 83mg) capsules | Mexiletine hydrochloride |
| 0203020P0AAANAN | Mexiletine hydrochloride 200mg (Mexiletine 167mg) capsules | Mexiletine hydrochloride |
| 0203020P0BBADAC | Mexitil 250mg/10ml solution for injection ampoules | Mexiletine hydrochloride |
| 0203020P0BBAAAA | Mexitil 50mg capsules | Mexiletine hydrochloride |
| 0203020P0BBAEAD | Mexitil PL Perlongets 360mg capsules | Mexiletine hydrochloride |
| 0203020P0BCAAAN | Namuscla 167mg capsules | Mexiletine hydrochloride |
| 0203020P0BCABAI | Namuscla 83mg capsules | Mexiletine hydrochloride |
| 0203020P0BDAAAN | Ritalmex 200mg capsules | Mexiletine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Indication text, dosage-form details and manufacturers are not recorded in the local data.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no trials, no publications and no apparent mechanistic rationale. There is currently no basis for taking hypertrichosis forward as a repurposing candidate.

**To proceed, the following is needed:**
- Mechanism of action data and a credible biological hypothesis linking sodium channel blockade to hair growth
- Any preclinical or clinical studies that directly address hypertrichosis
- Safety data from the SmPC and BNF for any potential new population, since the safety information compiled for this report is incomplete

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: mexiletine hydrochloride prescribing information, Ingenus Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6dbf86f7-2b2d-40fb-868b-ee7d7a95556e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

