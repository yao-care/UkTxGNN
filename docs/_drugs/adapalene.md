---
layout: default
title: Adapalene
parent: Model Prediction Only (L5)
nav_order: 26
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Adapalene: predicted new indication Zinc, elevated plasma (evidence level L5). Approved use: Acne (disease)"
monitor_inn: "Adapalene"
predicted_indications: ["zinc, elevated plasma"]
---

# Adapalene
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Adapalene: From Acne to zinc, elevated plasma
{: .text-alpha }

## One-Sentence Summary

Adapalene is a topical retinoid originally used to treat acne.
The TxGNN model predicts it may be associated with **elevated plasma zinc**, but this is a computational prediction only, with **no clinical trials** and **no publications** currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acne (disease) |
| Predicted New Indication | Zinc, elevated plasma |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for adapalene: "Adapalene binds to specific retinoic acid nuclear receptors but does not bind to cytosolic receptor protein. Biochemical and pharmacological profile studies have demonstrated that adapalene is a modulator of cellular differentiation, keratinization, and inflammatory processes." ([DailyMed: Differin (adapalene) prescribing information, Galderma Laboratories, L.P.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0031324-92a6-4c11-90e2-c2818f7278ec), label version 2023-12-27; accessed 2026-11-19.) Adapalene is generally understood to be a third-generation topical retinoid that selectively activates retinoic acid receptors (RAR-beta and RAR-gamma). Its efficacy in acne is established.

No direct mechanistic link to this new indication has been identified. Retinoid signalling has been loosely associated with zinc and retinol-binding protein metabolism, but no known pathway connects topical adapalene to regulation of plasma zinc. Elevated plasma zinc is also a laboratory finding rather than a typical treatable disease, and it is usually caused by zinc supplementation or exposure. Systemic exposure after topical adapalene is minimal, which further weakens biological plausibility.

The high TxGNN score (0.9951) should therefore be treated as a hypothesis from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1306010H0AAABAB | Adapalene 0.1% cream | Adapalene |
| 1306010H0AAAAAA | Adapalene 0.1% gel | Adapalene |
| 1306010Z0AAAAAA | Adapalene 0.1% / Benzoyl peroxide 2.5% gel | Adapalene and benzoyl peroxide |
| 1306010Z0AAABAB | Adapalene 0.3% / Benzoyl peroxide 2.5% gel | Adapalene and benzoyl peroxide |
| 1306010H0BBABAB | Differin 0.1% cream | Adapalene |
| 1306010H0BBAAAA | Differin 0.1% gel | Adapalene |
| 1306010Z0BBAAAA | Epiduo 0.1%/2.5% gel | Adapalene and benzoyl peroxide |
| 1306010Z0BBABAB | Epiduo 0.3%/2.5% gel | Adapalene and benzoyl peroxide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; dosage form and approved indication text are not included, so forms are taken from the product names. Please verify against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-adapalene-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report contain one valid single-ingredient authorisation. The authorisation number shown is not in the standard UK "PL" format, and the dosage form and approved indication fields were blank, so the gel form is inferred from the product name." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-adapalene-1 -->

<!-- review:begin uk-lf-20261225-adapalene-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Adapalene the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 8 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Adapalene | 2 |
| BNF product | Adapalene/benzoyl peroxide | 2 |
| BNF product | Differin | 2 |
| BNF product | Epiduo | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-adapalene-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** photoparoxysmal response, photosensitivity disease, exfoliative dermatitis and dermatitis. These should be confirmed against the SmPC.
- **Drug Interactions:** 58 potential interactions were recorded, all with an unclassified severity level. Examples include doxycycline, minocycline, tetracycline, metronidazole, fluconazole, omeprazole, pantoprazole, prednisone, triamcinolone, budesonide, clopidogrel, bupropion and ibuprofen. Their clinical significance is unknown.

For full safety information, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests solely on a TxGNN model (deep learning) score. There are no trials or publications, no plausible mechanism, and the proposed "indication" is a laboratory finding that is typically caused by zinc exposure. Minimal systemic absorption from topical use further weakens the case.

**To proceed, the following is needed:**
- Confirmation that elevated plasma zinc is a clinically meaningful treatment target
- Mechanism of action data and any evidence of a biological link between retinoid signalling and zinc handling
- Route compatibility assessment, since topical adapalene may not achieve relevant systemic exposure
- Complete licence details (dosage form, approved indication) and SmPC-based safety review
- Any preclinical or observational data supporting the association

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report contain one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Differin (adapalene) prescribing information, Galderma Laboratories, L.P.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0031324-92a6-4c11-90e2-c2818f7278ec) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

