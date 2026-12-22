---
layout: default
title: Dapoxetine
parent: Model Prediction Only (L5)
nav_order: 205
drugbank_id: DB04884
evidence_level: L5
indication_count: 3
monitor_inn: "Dapoxetine"
predicted_indications: ["migraine disorder", "dysthymic disorder", "migraine with brainstem aura"]
last_modified_at: 2026-11-25
description: "Dapoxetine: predicted new indication migraine disorder (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Dapoxetine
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

## Dapoxetine: Selective serotonin reuptake inhibitor (SSRI) → migraine disorder
{: .text-alpha }

## One-Sentence Summary

Dapoxetine is a short-acting selective serotonin reuptake inhibitor (SSRI) listed in the UK BNF prescribing codes.
The TxGNN model predicts it may be useful for **migraine disorder**, but there are currently **no registered clinical trials** and **no publications that directly study dapoxetine in migraine**, so the prediction rests on the model alone.

<!-- review:begin uk-lic-20261125-dapoxetine-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Dapoxetine is a short-acting selective serotonin reuptake inhibitor (SSRI) marketed in the UK." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-dapoxetine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | migraine disorder |
| TxGNN Prediction Score | 0.9934 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data for dapoxetine is not available in the data compiled for this report. Pharmacology data identify its target as the serotonin transporter (SERT, gene SLC6A4), and it is described as a short-acting SSRI.

Serotonergic dysregulation is implicated in migraine, and some SSRIs have been explored for migraine prophylaxis. This gives a plausible but indirect rationale. The link rests on class-level inference rather than dapoxetine-specific data.

There are also reasons for caution. Dapoxetine is designed for rapid onset and a short half-life, suited to on-demand use. This fits poorly with chronic migraine prophylaxis, which generally requires sustained exposure. The high TxGNN score (0.9934) is a computational output only and is not evidence of efficacy.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

The two publications retrieved do not directly study dapoxetine in migraine, so they do not support the prediction on their own.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33998993](https://pubmed.ncbi.nlm.nih.gov/33998993/) | 2022 | Review | Current Neuropharmacology | Broad review of off-label uses of SSRIs as a class; not specific to dapoxetine |
| [23504864](https://pubmed.ncbi.nlm.nih.gov/23504864/) | 2013 | Cohort | Urologia | Treatment compliance with dapoxetine in men with premature ejaculation; not related to migraine |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0704060A0AAAAAA | Dapoxetine 30mg tablets | Dapoxetine hydrochloride |
| 0704060A0AAABAB | Dapoxetine 60mg tablets | Dapoxetine hydrochloride |
| 0704060A0BBACAA | Priligy 30mg tablets (A. Menarini Farma) | Dapoxetine hydrochloride |
| 0704060A0BBAAAA | Priligy 30mg tablets (Imported) | Dapoxetine hydrochloride |
| 0704060A0BBADAB | Priligy 60mg tablets (A. Menarini Farma) | Dapoxetine hydrochloride |
| 0704060A0BBABAB | Priligy 60mg tablets (Imported) | Dapoxetine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model. No clinical trials or directly relevant publications address dapoxetine in migraine, and its on-demand pharmacokinetic profile is a poor fit for migraine prophylaxis. Evidence is therefore at level L5.

**To proceed, the following is needed:**
- Dapoxetine-specific mechanistic and pharmacokinetic data relevant to migraine
- Preclinical or clinical studies that directly examine dapoxetine in migraine
- Safety data from the SmPC and BNF, including contraindications and interactions, to support any risk assessment
- Comparison against established migraine prophylaxis options, including other SSRIs and standard-of-care agents

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-25 | Corrected: "Dapoxetine is a short-acting selective serotonin reuptake inhibitor (SSRI) marketed in the UK." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

