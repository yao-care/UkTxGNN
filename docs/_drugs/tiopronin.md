---
layout: default
title: Tiopronin
parent: Model Prediction Only (L5)
nav_order: 620
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Tiopronin"
predicted_indications: ["renal tubular acidosis", "adult polyglucosan body disease", "tricarboxylic acid cycle disorder", "disease of transporter activity", "pyruvate metabolism disorder", "inborn disorder of fatty acid oxidation and ketone body metabolism"]
description: "Tiopronin: predicted new indication Renal tubular acidosis (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Tiopronin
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

## Tiopronin: Renal tubular acidosis
{: .text-alpha }

## One-Sentence Summary

Tiopronin is a thiol-based agent, originally used to treat cystinuria (a condition in which cystine stones form in the kidneys and urinary tract).
The TxGNN model predicts it may be effective for **renal tubular acidosis**, but this is a computational prediction only, with **no clinical trials** and **no publications** currently supporting it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Renal tubular acidosis |
| TxGNN Prediction Score | 0.9963 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tiopronin: "The goal of therapy is to reduce urinary cystine concentration below its solubility limit. Tiopronin is an active reducing agent which undergoes thiol-disulfide exchange with cystine to form a mixed disulfide of tiopronin-cysteine." ([DailyMed: Venxxiva (tiopronin) prescribing information, Cycle Pharmaceuticals Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=02e24443-04c6-4b98-a395-49aec4a468de), label version 2025-12-22; accessed 2026-11-19.) Based on known information, tiopronin is a thiol-based agent that forms soluble mixed disulfides with cysteine. This is the basis of its use in cystinuria, where it reduces the formation of poorly soluble cystine stones.

The link to renal tubular acidosis is loose. Renal tubular acidosis is a defect in the kidney's acid-base transport, which is not a mechanism that thiol exchange is known to address. The only connection is that both conditions involve renal tubular handling of solutes and can feature kidney stones or calcium deposition in the kidney (nephrocalcinosis).

The high TxGNN score (0.9963) is a model prediction only. It should be treated as a hypothesis for further investigation, not as evidence of benefit.

**Other predicted indications**

The model also produced other high-scoring predictions, all at evidence level L5 with no trials or literature, and all with a recommendation of Hold:

| Predicted Indication | TxGNN Score | Comment |
|------|------|------|
| Adult polyglucosan body disease | 0.9953 | Caused by glycogen branching enzyme (GBE1) deficiency; no known mechanism by which tiopronin would correct this |
| Tricarboxylic acid cycle disorder | 0.9948 | Speculative antioxidant rationale only |
| Disease of transporter activity | 0.9942 | Very broad category that includes cystinuria; too nonspecific to be a repurposing target |
| Pyruvate metabolism disorder | 0.9926 | No established link; speculative redox rationale |
| Inborn disorder of fatty acid oxidation and ketone body metabolism | 0.9914 | Likely reflects shared metabolic disease categories |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001030Q0AAAAAA | Tiopronin 100mg tablets | Tiopronin |
| 1001030Q0AAABAB | Tiopronin 250mg tablets | Tiopronin |
| 1001030Q0BDAAAB | Acadione 250mg tablets | Tiopronin |
| 1001030Q0BCAAAB | Captimer 250mg tablets | Tiopronin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and approved indication text were not available, and the number above is the identifier recorded in the data rather than a standard MHRA PL number. Please confirm the details against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-tiopronin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one valid single-ingredient authorisation was identified in the data compiled for this report. Dosage form and approved indication text were not available, and the number above is the identifier recorded in the data rather than a standard MHRA PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tiopronin-1 -->

<!-- review:begin uk-lf-20261225-tiopronin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tiopronin the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Tiopronin | 2 |
| BNF product | Acadione | 1 |
| BNF product | Captimer | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tiopronin-1 -->

## Safety Considerations

No label-based warnings, contraindications or drug interaction data were available.

**Contraindication signals from the knowledge graph (not label text):** The TxGNN knowledge graph links tiopronin to contraindications in the following disease groups. These should be verified against the SmPC.
- **Kidney conditions:** kidney disease, nephrotic syndrome (including familial forms), lipoid nephrosis, proteinuria, anti-glomerular basement membrane disease, granulomatosis with polyangiitis, pyoureter
- **Blood disorders:** thrombocytopenia, leukopenia, agranulocytosis, neutropenia (including several congenital and idiopathic forms), aplastic anaemia
- **Liver and gallbladder disease**
- **Neuromuscular disorders:** myasthenia gravis, neuromuscular junction disease

The kidney and blood-related signals are particularly relevant, as renal tubular acidosis is itself a kidney condition and any trial would need close renal and haematological monitoring.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predictions rest on model scores alone (evidence level L5), with no trials or publications, and no plausible mechanism linking tiopronin's thiol chemistry to renal tubular acidosis or the other predicted conditions. The knowledge graph also flags kidney and blood disorders as contraindications.

**To proceed, the following is needed:**
- Mechanism of action data for tiopronin, and a defined mechanistic hypothesis for renal tubular acidosis
- Preclinical or case-level evidence supporting benefit in any predicted indication
- Verified UK label information (approved indication, dosage form, warnings, contraindications and interactions) from the SmPC and BNF
- Review of the knowledge-graph contraindication signals, particularly renal and haematological, against the SmPC
- A more specific disease target, since several predictions are broad categories or ultra-rare subtypes that are difficult to test

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one valid single-ingredient authorisation was identified in the data compiled for this report" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Venxxiva (tiopronin) prescribing information, Cycle Pharmaceuticals Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=02e24443-04c6-4b98-a395-49aec4a468de) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

