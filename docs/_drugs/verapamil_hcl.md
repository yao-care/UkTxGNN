---
layout: default
title: Verapamil Hcl
parent: Model Prediction Only (L5)
nav_order: 730
evidence_level: L5
indication_count: 6
drugbank_id: DB00661
monitor_inn: "Verapamil"
predicted_indications: ["obsolete bundle branch block", "malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "periodic paralysis with transient compartment-like syndrome"]
last_modified_at: 2026-12-22
description: "Verapamil Hcl: predicted new indication Obsolete bundle branch block (evidence level L5). In the UK: 47 NHSBSA BNF presentation codes"
---

# Verapamil Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Verapamil Hcl: Obsolete bundle branch block
{: .text-alpha }

## One-Sentence Summary

Verapamil is a calcium channel blocker that is currently marketed in the UK in oral, liquid and injectable forms.
The TxGNN model predicts it may be relevant to **obsolete bundle branch block**, with a score of 0.9962.
There are **no clinical trials and no publications** supporting this prediction, so it rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Obsolete bundle branch block |
| TxGNN Prediction Score | 0.9962 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (47 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 47 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for verapamil hcl: "Essential hypertension: Verapamil exerts antihypertensive effects by decreasing systemic vascular resistance, usually without orthostatic decreases in blood pressure or reflex tachycardia; bradycardia (rate less than 50 beats/min) is uncommon (1.4%). During isometric or dynamic exercise, verapamil hydrochloride does not alter systolic cardiac function in patients with normal ventricular function." ([DailyMed: verapamil hydrochloride prescribing information, Preferred Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af1249b0-e889-4f02-bdc2-54862de0545e), label version 2026-10-30; accessed 2026-12-21.) Verapamil is a non-dihydropyridine L-type calcium channel blocker. It slows atrioventricular (AV) nodal conduction and reduces cardiac contractility.

The mechanistic link to the predicted condition is weak, and it may be unfavourable. Bundle branch block is a disorder of the heart's conduction system, and slowing conduction in such a setting could be harmful rather than helpful. The word "obsolete" in the disease name also suggests a deprecated ontology entry, so the high score may be an artefact of the model rather than a meaningful signal. The score is a model output only and should not be read as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

The indication text is not recorded in the local licence data. Codes are BNF-style product codes as held in the local records.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0206020T0AAA3A3 | Verapamil 10mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AAAIAI | Verapamil 120mg modified-release capsules | Verapamil hydrochloride |
| 0206020T0AAAUAU | Verapamil 120mg modified-release tablets | Verapamil hydrochloride |
| 0206020T0AAAFAF | Verapamil 120mg tablets | Verapamil hydrochloride |
| 0206020T0AABABA | Verapamil 120mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AAAGAG | Verapamil 160mg tablets | Verapamil hydrochloride |
| 0206020T0AAAJAJ | Verapamil 180mg modified-release capsules | Verapamil hydrochloride |
| 0206020T0AAA2A2 | Verapamil 20mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AAAKAK | Verapamil 240mg modified-release capsules | Verapamil hydrochloride |
| 0206020T0AAAHAH | Verapamil 240mg modified-release tablets | Verapamil hydrochloride |
| 0206020T0AABHBH | Verapamil 240mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AABFBF | Verapamil 250mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AABEBE | Verapamil 30mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AAACAC | Verapamil 40mg tablets | Verapamil hydrochloride |
| 0206020T0AAAZAZ | Verapamil 40mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AAAVAV | Verapamil 40mg/5ml oral solution sugar free | Verapamil hydrochloride |
| 0206020T0AABDBD | Verapamil 45mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AABGBG | Verapamil 50mg/5ml oral liquid | Verapamil hydrochloride |
| 0206020T0AAAAAA | Verapamil 5mg/2ml solution for injection ampoules | Verapamil hydrochloride |
| 0206020T0AAADAD | Verapamil 80mg tablets | Verapamil hydrochloride |

Showing 20 of 47 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Further single-ingredient products are listed in the local records, including modified-release tablets and several oral liquid strengths.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Because verapamil slows AV nodal conduction, any use in a patient with a conduction-system disorder would need specialist cardiology judgement and ECG monitoring.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications (evidence level L5). Slowing cardiac conduction is mechanistically unfavourable in bundle branch block, and the "obsolete" label suggests the disease term may be an artefact.

**To proceed, the following is needed:**
- Confirmation of whether the predicted disease term is a valid, current clinical entity
- Mechanism of action data and a clear mechanistic rationale for conduction-system disease
- Any clinical or preclinical studies that directly address this condition
- Safety data from the SmPC (warnings, contraindications and drug interactions), which were not available for this report

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: verapamil hydrochloride prescribing information, Preferred Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af1249b0-e889-4f02-bdc2-54862de0545e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

