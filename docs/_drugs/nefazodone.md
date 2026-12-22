---
layout: default
title: Nefazodone
parent: Moderate Evidence (L3-L4)
nav_order: 437
drugbank_id: DB01149
evidence_level: L4
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Nefazodone"
predicted_indications: ["migraine disorder", "migraine with brainstem aura"]
description: "Nefazodone: predicted new indication Migraine disorder (evidence level L4). In the UK: 6 NHSBSA BNF presentation codes"
---

# Nefazodone
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **2** 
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

## Nefazodone: Migraine disorder
{: .text-alpha }

## One-Sentence Summary

Nefazodone is an antidepressant, originally used for unipolar depression, major depressive disorder and anxiety disorder.
The TxGNN model predicts it may be effective for **migraine disorder**,
but evidence is very limited: **no clinical trials** and only **1 publication** (a 2004 review) support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9960 |
| Evidence Level | L4 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for nefazodone: "The mechanism of action of nefazodone, as with other antidepressants, is unknown. Preclinical studies have shown that nefazodone inhibits neuronal uptake of serotonin and norepinephrine. Nefazodone occupies central 5-HT 2 receptors at nanomolar concentrations, and acts as an antagonist at this receptor." ([DailyMed: nefazodone hydrochloride prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bd4c34a-4f43-4c84-8b98-1d074cba97d5), label version 2025-09-04; accessed 2026-11-19.) Based on general pharmacology, nefazodone is a serotonin 5-HT2A receptor antagonist and a serotonin/norepinephrine reuptake inhibitor. Its efficacy in depression and anxiety is established, and mechanistically it may be applicable to migraine.

Antidepressants with 5-HT2 antagonism have been explored for migraine prevention, so the rationale is plausible but indirect. Serotonergic signalling is thought to play a role in migraine pathophysiology, which is why drugs acting on this system are considered.

The high TxGNN score (0.9960) is a computational prediction only. The single supporting reference is a 2004 review that mentions nefazodone among several emerging preventive options. No nefazodone-specific clinical data for migraine can be confirmed from the data compiled. A related subtype, migraine with brainstem aura, was also predicted (score 0.9960), but it has no trials or literature and its score probably reflects its close relationship to migraine in general rather than independent evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15115635](https://pubmed.ncbi.nlm.nih.gov/15115635/) | 2004 | Review | Current Pain and Headache Reports | Reviews emerging options for migraine prevention (topiramate, levetiracetam, zonisamide, botulinum toxin, tizanidine, nefazodone, lisinopril, candesartan and others). Nefazodone is only one of many agents discussed; no nefazodone-specific efficacy data are summarised in the abstract. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0403040T0AAAAAA | Nefazodone 100mg tablets | Nefazodone hydrochloride |
| 0403040T0AAABAB | Nefazodone 200mg tablets | Nefazodone hydrochloride |
| 0403040T0BBAAAA | Dutonin 100mg tablets | Nefazodone hydrochloride |
| 0403040T0BBABAB | Dutonin 200mg tablets | Nefazodone hydrochloride |
| 0403040T0BBACAC | Dutonin tablets treatment initiation pack | Nefazodone hydrochloride |
| 0403040T0AAACAC | Generic Dutonin tablets treatment initiation pack | Nefazodone hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

- **Contraindications (associations from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence, and not label text):** epilepsy, liver disease, gallbladder disease, hypotensive disorder, stroke and cerebrovascular disorders (including cerebral infarction), myocardial infarction and coronary thrombosis, cardiovascular and heart disease, hemoglobinopathy, and substance-related disorders/substance abuse or dependence.
- **Drug Interactions:** 100 interactions were identified. Those graded **Major** in the examples retrieved include loperamide, bupropion, triamcinolone, lorcaserin, budesonide and dolasetron. Moderate examples include hydrocortisone, dexamethasone, betamethasone, clarithromycin, morphine, aprepitant, pioglitazone, saxagliptin and alosetron. Only part of the list was available for review.
- **Other considerations (general pharmacological knowledge, not confirmed in the compiled data):** nefazodone carries a hepatotoxicity warning and has been withdrawn in many markets. It also inhibits CYP3A4, which is relevant to co-prescribed migraine drugs such as triptans and ergot derivatives.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score and one indirect 2004 review, with no registered trials. Hepatotoxicity concerns, heavy interaction burden and several cardiovascular and cerebrovascular contraindication signals outweigh the weak evidence for migraine.

**To proceed, the following is needed:**
- Confirmed mechanism of action data (for example from DrugBank)
- Full SmPC warnings and contraindications for the UK products, and its approved indication and dosage form
- Evidence of nefazodone-specific efficacy in migraine prevention (clinical studies or a focused literature search)
- A benefit-risk assessment covering hepatotoxicity and CYP3A4 interactions with standard migraine therapies
- Confirmation of current UK availability and the licence details

<!-- review:begin uk-lic-20261124c-nefazodone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Full SmPC warnings and contraindications for the UK product, and its approved indication and dosage form" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-nefazodone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nefazodone hydrochloride prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bd4c34a-4f43-4c84-8b98-1d074cba97d5) |
| 2026-11-24 | Corrected: "Full SmPC warnings and contraindications for the UK product, and its approved indication and dosage form" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

