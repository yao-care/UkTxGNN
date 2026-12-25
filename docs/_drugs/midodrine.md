---
layout: default
title: Midodrine
parent: Model Prediction Only (L5)
nav_order: 416
drugbank_id: DB00211
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Midodrine"
predicted_indications: ["variably protease-sensitive prionopathy", "faciodigitogenital syndrome", "attention deficit-hyperactivity disorder", "hypotensive disorder", "attention deficit hyperactivity disorder, inattentive type", "sinoatrial node disease", "monogenic obesity", "specific developmental disorder", "obsolete hypertelorism (disease)", "sinoatrial block"]
description: "Midodrine: predicted new indication Variably protease-sensitive prionopathy (evidence level L5). In the UK: 9 NHSBSA BNF presentation codes"
---

# Midodrine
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

## Midodrine: Variably protease-sensitive prionopathy
{: .text-alpha }

## One-Sentence Summary

The TxGNN model predicts it may be effective for **hypotensive disorder**, with **1 clinical trial** and **18 publications** currently supporting this direction.
This prediction largely overlaps with the existing indication, so it is not a true novel repurposing.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Variably protease-sensitive prionopathy |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for midodrine: "Midodrine hydrochloride forms an active metabolite, desglymidodrine, that is an alpha 1 -agonist, and exerts its actions via activation of the alpha-adrenergic receptors of the arteriolar and venous vasculature, producing an increase in vascular tone and elevation of blood pressure. Desglymidodrine does not stimulate cardiac beta-adrenergic receptors." ([DailyMed: midodrine hydrochloride prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a6705af-bb72-4edb-863a-93a351bd6dba), label version 2026-11-12; accessed 2026-11-19.) Based on known pharmacology, midodrine is a prodrug whose active metabolite, desglymidodrine, is a peripheral alpha-1 agonist. It increases arterial and venous vascular tone and raises blood pressure.

Orthostatic hypotension and the broader category of hypotensive disorder share the same underlying problem: inadequate blood pressure regulation. A pressor mechanism is therefore directly applicable. A Phase 2 trial has examined normalising blood pressure in hypotensive people with spinal cord injury, and several guidelines and reviews cover midodrine in orthostatic hypotension management.

Because this prediction overlaps with the existing labelled use, it should be treated as an extension or confirmation of known use rather than a novel repurposing opportunity. The evidence level is capped at L2 because the only listed trial is a single Phase 2 study (n=21), with no Phase 3 RCT identified.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02893553](https://clinicaltrials.gov/study/NCT02893553) | Phase 2 | Completed | 21 | Effect of normalising blood pressure on cerebral blood flow in hypotensive individuals with spinal cord injury (2016-12 to 2021-12). Relevant to hypotension and pressor-based treatment, but the small sample and cerebral blood flow endpoint limit generalisability. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25644760](https://pubmed.ncbi.nlm.nih.gov/25644760/) | 2015 | Randomised trial | Hepatology | Terlipressin plus albumin compared with midodrine and octreotide plus albumin for hepatorenal syndrome |
| [38205630](https://pubmed.ncbi.nlm.nih.gov/38205630/) | 2024 | Scientific statement | Hypertension | AHA statement on orthostatic hypotension in adults with hypertension |
| [38123372](https://pubmed.ncbi.nlm.nih.gov/38123372/) | 2024 | Review / expert position | Revue Neurologique | Review and expert position on orthostatic hypotension, including difficult cases with supine hypertension |
| [28050656](https://pubmed.ncbi.nlm.nih.gov/28050656/) | 2017 | Consensus panel | Journal of Neurology | Recommendations for screening, diagnosis and treatment of neurogenic orthostatic hypotension and associated supine hypertension |
| [41941194](https://pubmed.ncbi.nlm.nih.gov/41941194/) | 2026 | Review | JAMA Internal Medicine | Management of orthostatic hypotension, including coexisting supine hypertension and postprandial hypotension |
| [32979782](https://pubmed.ncbi.nlm.nih.gov/32979782/) | 2020 | Review | Autonomic Neuroscience | Pharmacological treatment of neurogenic orthostatic hypotension |
| [31996627](https://pubmed.ncbi.nlm.nih.gov/31996627/) | 2020 | Review | Continuum | Management of orthostatic hypotension, with emphasis on the neurogenic form |
| [35029940](https://pubmed.ncbi.nlm.nih.gov/35029940/) | 2022 | Review | American Family Physician | Practical approach to orthostatic hypotension |
| [42635998](https://pubmed.ncbi.nlm.nih.gov/42635998/) | 2026 | Review | JAMA | Review of postural orthostatic tachycardia syndrome (POTS) |
| [37978969](https://pubmed.ncbi.nlm.nih.gov/37978969/) | 2024 | Clinical practice update | Gastroenterology | AGA update on vasoactive drugs and albumin in cirrhosis |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0207020Y0AAAGAG | Midodrine 10mg tablets | Midodrine hydrochloride |
| 0207020Y0AAAEAE | Midodrine 2.5mg tablets | Midodrine hydrochloride |
| 0207020Y0AAAFAF | Midodrine 5mg tablets | Midodrine hydrochloride |
| 0207020Y0BDACAG | Bramox 10mg tablets | Midodrine hydrochloride |
| 0207020Y0BDAAAE | Bramox 2.5mg tablets | Midodrine hydrochloride |
| 0207020Y0BDABAF | Bramox 5mg tablets | Midodrine hydrochloride |
| 0207020Y0BBAAAE | Gutron 2.5mg tablets | Midodrine hydrochloride |
| 0207020Y0BBABAF | Gutron 5mg tablets | Midodrine hydrochloride |
| 0207020Y0BEAAAE | Midotense 2.5mg tablets | Midodrine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Details of the approved indication, dosage form and manufacturer should be confirmed against the MHRA record, the SmPC and the BNF.

<!-- review:begin uk-lic-20261106-midodrine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. Details of the approved indication, dosage form and manufacturer should be confirmed against the MHRA record, the SmPC and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-midodrine-1 -->

---

<!-- review:begin uk-lf-20261225-midodrine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Midodrine the data hold 9 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 9 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Midodrine hydrochloride | 3 |
| BNF product | Bramox | 3 |
| BNF product | Gutron | 2 |
| BNF product | Midotense | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 9 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-midodrine-1 -->

## Safety Considerations

- **Knowledge-graph contraindications** (from drug–disease contraindication links, not label text): phaeochromocytoma (adrenal gland), sympathetic paraganglioma, thyrotoxicosis, hyperthyroidism, Graves' disease, and several cancers (duodenum, small intestine, heart, adrenal gland).
- **Drug interactions:** 81 interactions are recorded. Examples of moderate-level interactions include:
  - other sympathomimetics and vasoconstrictors: epinephrine (including ophthalmic and topical forms), ephedrine, phentermine, diethylpropion, mazindol, sibutramine, isometheptene
  - others: bupropion, lorcaserin, trospium, rolapitant, glycerol phenylbutyrate
  - Minor-level examples: ranitidine, cimetidine, metformin
- **Clinical cautions** (from general pharmacology): supine hypertension, urinary retention and reflex bradycardia. Caution is especially warranted in patients with sinus node dysfunction, and with beta-blockers or cardiac glycosides.

Please refer to the SmPC and BNF for complete safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
The mechanism is direct and biologically coherent, and a completed Phase 2 trial plus multiple guidelines and reviews support pressor-based management of hypotension. However, this overlaps with midodrine's existing use, and the supporting trial is small (n=21), so evidence is limited to L2.

**To proceed, the following is needed:**
- Confirmation of the approved indication, dosage form and manufacturer for the UK products (MHRA / SmPC)
- Label-based warnings and contraindications from the SmPC and BNF
- Mechanism of action data (DrugBank)
- Phase 3 RCT evidence, or a clear definition of which hypotensive population would be targeted beyond the current indication
- A monitoring plan for supine hypertension, heart rate and urinary retention, and a review of interacting medicines

<!-- review:begin uk-lic-20261124c-midodrine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the approved indication, dosage form and manufacturer for the UK authorisation (MHRA / SmPC)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-midodrine-1 -->

---

*Other predicted indications (variably protease-sensitive prionopathy, faciodigitogenital syndrome, ADHD and its inattentive subtype, sinoatrial node disease and block, monogenic obesity, specific developmental disorder, hypertelorism) have model predictions only, with no supporting trials or no plausible mechanism, and are recommended as **Hold**. Midodrine's bradycardic effect makes the sinoatrial conditions a potential safety concern rather than an opportunity.*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: midodrine hydrochloride prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a6705af-bb72-4edb-863a-93a351bd6dba) |
| 2026-11-24 | Corrected: "Confirmation of the approved indication, dosage form and manufacturer for the UK authorisation (MHRA / SmPC)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 9 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

