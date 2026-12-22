---
layout: default
title: Propafenone Hcl
parent: Model Prediction Only (L5)
nav_order: 585
evidence_level: L5
indication_count: 6
drugbank_id: DB01182
monitor_inn: "Propafenone"
predicted_indications: ["manic bipolar affective disorder", "periodic paralysis with transient compartment-like syndrome", "Prinzmetal angina", "arrhythmogenic right ventricular cardiomyopathy", "nephrogenic syndrome of inappropriate antidiuresis", "trichotillomania"]
last_modified_at: 2026-12-22
description: "Propafenone Hcl: predicted new indication Manic bipolar affective disorder (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Propafenone Hcl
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

## Propafenone Hcl: Manic bipolar affective disorder
{: .text-alpha }

## One-Sentence Summary

Propafenone is a class 1C sodium channel blocker with weak beta-blocking activity, marketed in the UK as an antiarrhythmic.
The TxGNN model predicts it may be effective for **manic bipolar affective disorder**, but there are **no registered clinical trials** and only **3 publications**. None of these shows a therapeutic benefit, and two describe harm.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for propafenone hcl: "Propafenone is a Class 1C antiarrhythmic drug with local anesthetic effects, and a direct stabilizing action on myocardial membranes. The electrophysiological effect of propafenone manifests itself in a reduction of upstroke velocity (Phase 0) of the monophasic action potential." ([DailyMed: propafenone hydrochloride prescribing information, Northstar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ecd6452-ccc3-493f-9a4a-69f0fbf67a42), label version 2026-06-04; accessed 2026-12-21.) Propafenone is known to block cardiac sodium channels (class 1C) and to have mild beta-blocking activity. Neither property has an established link to the treatment of mania.

The only mechanistic remark in the literature is from a 1985 case report. It noted that propafenone is chemically related to the antidepressant bupropion and may therefore have some antidepressant activity, which could explain why the patient developed mania. This points to a risk of inducing mania, not to a treatment effect.

The high score is therefore best read as a statistical association from the model, not evidence of a treatment relationship. On current information, the prediction is not mechanistically plausible.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2579063](https://pubmed.ncbi.nlm.nih.gov/2579063/) | 1985 | Case report | J Clin Psychiatry | Mania developing secondary to propafenone; described as a previously unrecognised potential complication |
| [11949740](https://pubmed.ncbi.nlm.nih.gov/11949740/) | 2001 | Case report | Int J Psychiatry Med | Organic psychosis in a patient with bipolar affective disorder, attributed to a venlafaxine–propafenone interaction |
| [32124390](https://pubmed.ncbi.nlm.nih.gov/32124390/) | 2020 | Review | Pharmacol Rep | Harmful interactions between antipsychotics and cardiovascular medicines in patients with comorbid bipolar disorder or schizophrenia and cardiovascular disease |

No cited study tests propafenone as a treatment for manic bipolar affective disorder. The literature concerns adverse effects and interactions only.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0203020R0AAAAAA | Propafenone 150mg tablets | Propafenone hydrochloride |
| 0203020R0AAAFAF | Propafenone 150mg/5ml oral liquid | Propafenone hydrochloride |
| 0203020R0AAABAB | Propafenone 300mg tablets | Propafenone hydrochloride |
| 0203020R0AAAEAE | Propafenone 50mg/5ml oral liquid | Propafenone hydrochloride |
| 0203020R0BCAAAA | Arythmol 150mg tablets | Propafenone hydrochloride |
| 0203020R0BCABAB | Arythmol 300mg tablets | Propafenone hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The full licence list is generated separately by the site program and is not reproduced here.

## Safety Considerations

- **Literature safety signals**: Propafenone has been reported to cause mania (1985 case report). A CYP-mediated interaction with venlafaxine has been reported to cause psychosis in a patient with bipolar disorder (2001 case report). Both are directly relevant to the predicted indication.
- **General class concern**: Class 1C antiarrhythmics can be proarrhythmic, particularly in people with structural heart disease.

Structured warning, contraindication and interaction data were not available for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trials exist, and the available literature describes propafenone provoking mania and psychosis, not treating them. With no plausible mechanism, repurposing for this indication is not supported at present.

**To proceed, the following is needed:**
- Mechanism of action data and a credible pharmacological rationale for mood stabilisation or antimanic effect
- Preclinical or clinical evidence that studies propafenone for this disease directly
- A full safety review covering psychiatric adverse effects and CYP-mediated interactions with psychotropic drugs
- Complete SmPC warnings and contraindication data

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: propafenone hydrochloride prescribing information, Northstar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ecd6452-ccc3-493f-9a4a-69f0fbf67a42) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

