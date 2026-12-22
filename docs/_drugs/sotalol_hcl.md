---
layout: default
title: Sotalol Hcl
parent: Model Prediction Only (L5)
nav_order: 642
evidence_level: L5
indication_count: 6
drugbank_id: DB00489
monitor_inn: "Sotalol"
predicted_indications: ["sick sinus syndrome 2, autosomal dominant", "Wildervanck syndrome", "sarcoglycanopathy", "stroke disorder", "manic bipolar affective disorder", "macrocephaly, dysmorphic facies, and psychomotor retardation"]
last_modified_at: 2026-12-22
description: "Sotalol Hcl: predicted new indication Sick sinus syndrome 2, autosomal dominant (evidence level L5). In the UK: 23 NHSBSA BNF presentation codes"
---

# Sotalol Hcl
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

## Sotalol Hcl: Sick sinus syndrome 2, autosomal dominant
{: .text-alpha }

## One-Sentence Summary

Sotalol HCl is an oral and injectable beta-blocker that also blocks cardiac potassium channels (class III antiarrhythmic action).
The TxGNN model predicts it may be relevant to **sick sinus syndrome 2, autosomal dominant**, but **no clinical trials and no publications** currently support this prediction.
The known pharmacology suggests potential harm rather than benefit in this condition.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Sick sinus syndrome 2, autosomal dominant |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for sotalol hcl: "Sotalol has both beta-adrenoreceptor blocking (Vaughan Williams Class II) and cardiac action potential duration prolongation (Vaughan Williams Class III) antiarrhythmic properties. The two isomers of sotalol have similar Class III antiarrhythmic effects, while the l-isomer is responsible for virtually all of the beta-blocking activity." ([DailyMed: Betapace (sotalol hydrochloride) prescribing information, Legacy Pharma USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6a7702f-36c9-45db-b640-453dc324baee), label version 2024-12-16; accessed 2026-12-21.) Based on known pharmacology, sotalol combines non-selective beta-adrenergic blockade with blockade of the delayed rectifier potassium current (IKr/hERG). Together these effects slow the sinus rate and atrioventricular conduction and prolong cardiac repolarisation.

The predicted condition is a genetic sinus node disease linked to HCN4, the channel that generates the sinus node "pacemaker" current. A high model score reflects a network-level association rather than a demonstrated biological rationale. Mechanistically, slowing sinus rate and conduction in a patient with sinus node dysfunction may worsen bradycardia rather than treat the condition. The pharmacology therefore points towards potential harm, and the prediction should be treated as a hypothesis only.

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
| 0204000T0AAASAS | Sotalol 10mg/5ml oral liquid | Sotalol hydrochloride |
| 0204000T0AAAEAE | Sotalol 160mg tablets | Sotalol hydrochloride |
| 0204000T0AAAFAF | Sotalol 200mg tablets | Sotalol hydrochloride |
| 0204000T0AAANAN | Sotalol 20mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAATAT | Sotalol 25mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AABCBC | Sotalol 25mg/5ml oral suspension | Sotalol hydrochloride |
| 0204000T0AAARAR | Sotalol 30mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAAVAV | Sotalol 35mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAABAB | Sotalol 40mg tablets | Sotalol hydrochloride |
| 0204000T0AAAHAH | Sotalol 40mg/4ml solution for injection ampoules | Sotalol hydrochloride |
| 0204000T0AAAMAM | Sotalol 40mg/5ml oral liquid | Sotalol hydrochloride |
| 0204000T0AAAPAP | Sotalol 50mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AABDBD | Sotalol 50mg/5ml oral suspension | Sotalol hydrochloride |
| 0204000T0AAAWAW | Sotalol 5mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0AAACAC | Sotalol 80mg tablets | Sotalol hydrochloride |
| 0204000T0AAAUAU | Sotalol 80mg/5ml oral liquid | Sotalol hydrochloride |
| 0204000T0AABABA | Sotalol 8mg/5ml oral solution | Sotalol hydrochloride |
| 0204000T0BBACAF | Beta-Cardone 200mg tablets | Sotalol hydrochloride |
| 0204000T0BBAAAB | Beta-Cardone 40mg tablets | Sotalol hydrochloride |
| 0204000T0BBABAC | Beta-Cardone 80mg tablets | Sotalol hydrochloride |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Indication text is not recorded in the local licence data. The licence list is supplied separately by the site programme. For prescribing information, please refer to the SmPC and the BNF cardiovascular chapter (antiarrhythmic drugs and beta-blockers).

---

## Safety Considerations

No label-derived warnings, contraindications or interaction records were available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Pharmacology-based concerns relevant to this prediction:
- Beta-blockade and IKr blockade may worsen sinus node dysfunction and bradycardia.
- QT prolongation carries proarrhythmic risk (torsades de pointes), which would need careful consideration in any patient with an underlying conduction or channel disorder.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (0.9976), with no supporting trials or publications. The known pharmacology of sotalol suggests it could aggravate sinus node dysfunction, so there is no basis to advance this indication.

**To proceed, the following is needed:**
- Direct clinical or mechanistic evidence in HCN4-related or other genetic sick sinus syndromes
- Mechanism of action data, including channel-level effects relevant to HCN4
- Label-based safety data (warnings, contraindications, interactions) from the SmPC and BNF
- A formal assessment of bradycardia and proarrhythmia risk in this population before any further consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Betapace (sotalol hydrochloride) prescribing information, Legacy Pharma USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6a7702f-36c9-45db-b640-453dc324baee) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

