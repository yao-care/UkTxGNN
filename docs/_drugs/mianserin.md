---
layout: default
title: Mianserin
parent: Model Prediction Only (L5)
nav_order: 412
drugbank_id: DB06148
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Mianserin: predicted new indication Benign paroxysmal torticollis of infancy (evidence level L5). Approved use: Unipolar depression, endogenous depression, major depressive disorder…"
monitor_inn: "Mianserin"
predicted_indications: ["benign paroxysmal torticollis of infancy", "agoraphobia", "Ohdo syndrome and variants", "neurotic disorder"]
---

# Mianserin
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

## Mianserin: From Unipolar Depression to Benign Paroxysmal Torticollis of Infancy
{: .text-alpha }

## One-Sentence Summary

Mianserin is a tetracyclic antidepressant, originally used for unipolar and endogenous depression, major depressive disorder and anxiety disorder.
The TxGNN model's top-ranked prediction is **benign paroxysmal torticollis of infancy**, but there are **no clinical trials and no publications** supporting it. This is a model prediction only.
Among the other predictions, **dysthymic disorder, melancholia, neurotic depression and neurotic disorder** sit close to mianserin's existing uses and have indirect literature support.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Unipolar depression, endogenous depression, major depressive disorder, anxiety disorder (the UK BNF presentation code records hold no indication text) |
| Predicted New Indication | Benign paroxysmal torticollis of infancy |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-mianserin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Unipolar depression, endogenous depression, major depressive disorder, anxiety disorder (the UK licence record holds no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-mianserin-1 -->

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not currently available in the data compiled for this report. Pharmacology records show that mianserin binds several serotonin receptors (5-HT1B, 5-HT2A, 5-HT2B, 5-HT2C, 5-HT6, 5-HT7), the three alpha-1 adrenoceptor subtypes, the LPA1 receptor and the noradrenaline transporter. Some of these records come from mouse or rat targets. This profile is consistent with its use as an antidepressant, but the records do not by themselves explain any new indication.

For the top-ranked prediction, **no mechanistic link is supported**. Benign paroxysmal torticollis of infancy is a paediatric, migraine-related condition, often associated with CACNA1A variants. Nothing in mianserin's known pharmacology suggests relevance. The high score (0.9949) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as clinical evidence.

Other high-ranking predictions are more plausible, but most are close to existing uses rather than true repurposing:

- **Dysthymic disorder:** a chronic, milder depressive disorder within the spectrum of mianserin's approved depression uses. The only support is a class-level meta-analysis of antidepressants (not specific to mianserin).
- **Melancholia:** essentially equivalent to endogenous depression, so this is an on-label overlap.
- **Neurotic depression and neurotic disorder:** older labels overlapping with dysthymia and anxious-depressive states. Some mianserin-specific comparative studies exist, mostly from the 1980s and 1990s.
- **Agoraphobia:** a conceivable overlap with anxiety disorder, but the only retrieved paper concerns a different drug class (reversible MAO-A inhibitors).
- **Ohdo syndrome and variants:** a rare genetic syndrome with no plausible pharmacological rationale and no evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for the top-ranked prediction, or for any of the other six predictions reviewed.

---

## Literature Evidence

For benign paroxysmal torticollis of infancy, currently no related literature available.

The table below shows the most relevant publications for the closest-to-label predictions. Most are indirect or not specific to mianserin.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21527126](https://pubmed.ncbi.nlm.nih.gov/21527126/) | 2011 | Meta-analysis of RCTs | J Clin Psychiatry | Antidepressant efficacy in dysthymia versus placebo (class-level, not mianserin-specific); relevant to dysthymic disorder |
| [7032887](https://pubmed.ncbi.nlm.nih.gov/7032887/) | 1981 | Analysis of controlled studies | L'Encephale | Three controlled studies of mianserin versus clomipramine showed no significant efficacy difference; mianserin had earlier onset in endogenous depression |
| [7710969](https://pubmed.ncbi.nlm.nih.gov/7710969/) | 1994 | Comparative clinical study | Rom J Neurol Psychiatry | Mianserin versus imipramine in 100 analysed patients with minor depressive disorders over 4 weeks |
| [8722245](https://pubmed.ncbi.nlm.nih.gov/8722245/) | 1996 | Clinical study / review | Psychiatria Polska | 50 depressed patients treated with mianserin monotherapy, including a small neurotic depression group |
| [6824555](https://pubmed.ncbi.nlm.nih.gov/6824555/) | 1983 | Double-blind trial | Br J Clin Pharmacol | Mianserin and doxepin both improved depression with anxiety in 60 outpatients; no consistent difference in efficacy |
| [2864794](https://pubmed.ncbi.nlm.nih.gov/2864794/) | 1985 | Double-blind RCT | Acta Psychiatr Scand Suppl | Mianserin versus nomifensine in 61 patients with depression and anxiety |
| [40616802](https://pubmed.ncbi.nlm.nih.gov/40616802/) | 2025 | Review | Prilozi | Discusses combining SSRIs with alpha-2 antagonists such as mianserin in treatment-resistant depression |
| [7048075](https://pubmed.ncbi.nlm.nih.gov/7048075/) | 1982 | Drug review | Mod Probl Pharmacopsychiatry | Review of mianserin |
| [7717094](https://pubmed.ncbi.nlm.nih.gov/7717094/) | 1995 | Review | Acta Psychiatr Scand Suppl | Reversible MAO-A inhibitors (different drug class); the only paper retrieved for agoraphobia, no direct mianserin evidence |
| [40183137](https://pubmed.ncbi.nlm.nih.gov/40183137/) | 2025 | Network meta-analysis | Br J Psychiatry | Antidepressant efficacy and tolerability in people with physical conditions and depression (class-level) |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0403010T0AAAAAA | Mianserin 10mg tablets | Mianserin hydrochloride |
| 0403010T0AAAFAF | Mianserin 10mg/5ml oral liquid | Mianserin hydrochloride |
| 0403010T0AAABAB | Mianserin 20mg tablets | Mianserin hydrochloride |
| 0403010T0AAADAD | Mianserin 20mg/5ml oral liquid | Mianserin hydrochloride |
| 0403010T0AAACAC | Mianserin 30mg tablets | Mianserin hydrochloride |
| 0403010T0AAAEAE | Mianserin 30mg/5ml oral liquid | Mianserin hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above follows the BNF-style code format rather than a standard PL number. BNF classification (antidepressants, chapter 4.3) should be confirmed against current references.

---

<!-- review:begin uk-lf-20261225-mianserin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Mianserin the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 6 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Mianserin hydrochloride | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-mianserin-1 -->

## Safety Considerations

- **Drug interactions:** The interaction query completed and returned 11 records. These are pharmacological target-binding records, not drug-drug interaction entries with severity grading. They show activity at serotonin receptors, alpha-1 adrenoceptors, the LPA1 receptor and the noradrenaline transporter. No specific interacting drugs were identified.

Please refer to the SmPC and BNF for warnings, contraindications and other safety information. Literature in the data also includes antidepressant safety reviews (for example overdose safety, driving impairment, suicide risk), which are general to the class. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, benign paroxysmal torticollis of infancy, is supported only by a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or publications, and no plausible mechanistic link. Safety and mechanism data are also incomplete. The better-supported prediction (neurotic disorder) is close to existing depression and anxiety uses and is best treated as a research question rather than a new repurposing candidate.

**To proceed, the following is needed:**
- Mechanism of action data for mianserin
- Current UK warnings and contraindications from the SmPC and BNF, plus approved indication text for the UK products
- For dysthymic disorder, any mianserin-specific trial or analysis (current evidence is class-level only)
- For benign paroxysmal torticollis of infancy, preclinical or mechanistic justification before any clinical consideration, including paediatric safety evaluation
- Review of the remaining predictions (agoraphobia, Ohdo syndrome) only if new supporting evidence emerges

<!-- review:begin uk-lic-20261124c-mianserin-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Current UK warnings and contraindications from the SmPC and BNF, plus approved indication text for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-mianserin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Unipolar depression, endogenous depression, major depressive disorder, anxiety disorder (the UK licence record holds no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Current UK warnings and contraindications from the SmPC and BNF, plus approved indication text for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

