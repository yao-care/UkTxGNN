---
layout: default
title: Dronedarone Hcl
parent: High Evidence (L1-L2)
nav_order: 257
evidence_level: L2
indication_count: 9
drugbank_id: DB04855
monitor_inn: "Dronedarone"
predicted_indications: ["stroke disorder", "ABri amyloidosis", "cerebrovascular disorder", "brain stem infarction", "sick sinus syndrome 2, autosomal dominant", "duodenal obstruction", "cerebral artery occlusion", "sarcoglycanopathy", "Wildervanck syndrome"]
last_modified_at: 2026-12-22
description: "Dronedarone Hcl: predicted new indication Stroke disorder (evidence level L2). In the UK: 2 NHSBSA BNF presentation codes"
---

# Dronedarone Hcl
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **9** 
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

## Dronedarone Hcl: Stroke disorder
{: .text-alpha }

## One-Sentence Summary

Dronedarone is a multichannel-blocking antiarrhythmic drug (an amiodarone analogue without iodine).
The TxGNN model predicts it may be useful for **stroke disorder**, with **no registered clinical trials** and **20 publications** in the data compiled for this report. Most of these concern stroke risk in people with atrial fibrillation (AF), not stroke as a stand-alone disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Stroke disorder |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L2 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for dronedarone hcl: "The mechanism of action of dronedarone is unknown. Dronedarone has antiarrhythmic properties belonging to all four Vaughan-Williams classes, but the contribution of each of these activities to the clinical effect is unknown." ([DailyMed: Multaq (dronedarone) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3bd4006a-8bad-4909-ac6d-b6d84390155c), label version 2026-12-01; accessed 2026-12-21.) From the literature, dronedarone is a benzofuran derivative related to amiodarone. It inhibits sodium, potassium and calcium currents (activity across Vaughan-Williams classes), and it also has antiadrenergic effects.

The plausible link to stroke is indirect. Stroke is the most feared complication of AF, and a post hoc analysis of the ATHENA trial reported a lower stroke rate with dronedarone than with placebo in patients with AF or atrial flutter. A meta-analysis of randomised trials in paroxysmal or persistent AF points in the same direction. This is not a direct neuroprotective effect, and ATHENA was not designed with stroke as its primary endpoint.

The applicable population is also narrow. The PALLAS trial in high-risk permanent AF was stopped for harm, with more stroke and heart failure events on dronedarone. Any benefit therefore cannot be extended beyond selected AF populations, and stroke prevention in AF remains the role of anticoagulation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The 20 publications are mostly reviews and AF-focused analyses. The most relevant are listed below. Only the ATHENA post hoc analysis and the meta-analysis address stroke outcomes with dronedarone directly, and both are in AF populations.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22149318](https://pubmed.ncbi.nlm.nih.gov/22149318/) | 2011 | Systematic review and meta-analysis of RCTs | Am J Cardiovasc Drugs | Examines dronedarone and stroke incidence in paroxysmal or persistent AF, following a post hoc signal of reduced stroke risk |
| [20396635](https://pubmed.ncbi.nlm.nih.gov/20396635/) | 2010 | Review | Clin Interv Aging | Reviews the impact of dronedarone on stroke reduction in AF and atrial flutter |
| [22082198](https://pubmed.ncbi.nlm.nih.gov/22082198/) | 2011 | RCT (PALLAS) | N Engl J Med | Tested whether dronedarone reduces major vascular events in high-risk permanent AF; the trial showed harm, including more stroke and heart failure events |
| [22136303](https://pubmed.ncbi.nlm.nih.gov/22136303/) | 2012 | NICE appraisal | PharmacoEconomics | Evidence review of dronedarone's clinical and cost effectiveness in AF and atrial flutter |
| [25820938](https://pubmed.ncbi.nlm.nih.gov/25820938/) | 2015 | Cochrane systematic review | Cochrane Database Syst Rev | Antiarrhythmics for maintaining sinus rhythm after cardioversion of AF; effects on mortality and other outcomes |
| [37485722](https://pubmed.ncbi.nlm.nih.gov/37485722/) | 2023 | Retrospective cohort | Circ Arrhythm Electrophysiol | Compares dronedarone with sotalol for effectiveness and safety in antiarrhythmic-drug-naive veterans with AF |
| [22166900](https://pubmed.ncbi.nlm.nih.gov/22166900/) | 2012 | Review | Lancet | Overview of AF management, including thromboprophylaxis and stroke risk stratification |
| [21930637](https://pubmed.ncbi.nlm.nih.gov/21930637/) | 2011 | Review | Am J Health Syst Pharm | Reviews drugs that cause or worsen heart failure, with precautions for practice |

Stroke-specific analyses of the ATHENA trial (PMID 19752319) appear in the literature retrieved for the related cerebrovascular disorder prediction, but they are not part of the stroke-disorder set above.

## UK Market Information

Indication text is not recorded for either.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0203020X0AAAAAA | Dronedarone 400mg tablets | Dronedarone hydrochloride |
| 0203020X0BBAAAA | Multaq 400mg tablets | Dronedarone hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Safety fields (warnings and contraindications) are not available in the data compiled for this report, and no drug interactions were found. The literature supplies the following points:

- **Permanent AF and heart failure:** PALLAS showed harm in high-risk permanent AF, and dronedarone is contraindicated in permanent AF and in decompensated heart failure.
- **Bleeding with anticoagulants:** Published cohort analyses examine bleeding risk when dronedarone is combined with direct oral anticoagulants such as apixaban.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
The evidence supports a possible reduction in stroke risk only as a secondary, AF-mediated effect, drawn from post hoc analyses and a meta-analysis rather than a trial designed for stroke. The signal is limited to selected AF populations, and PALLAS shows clear harm in permanent AF. Further work should therefore be framed as a research question, not a new indication.

**To proceed, the following is needed:**
- A prospective study or pre-specified analysis with stroke as a primary endpoint in a defined AF population
- Mechanism of action data
- Complete SmPC safety information (warnings, contraindications, interactions), together with approved-indication text for the UK licences
- Clear exclusion of permanent AF and decompensated heart failure, with a monitoring plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Multaq (dronedarone) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3bd4006a-8bad-4909-ac6d-b6d84390155c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

