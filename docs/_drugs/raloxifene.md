---
layout: default
title: Raloxifene
parent: Model Prediction Only (L5)
nav_order: 532
drugbank_id: DB00481
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-20
description: "Raloxifene: predicted new indication Duodenal ulcer (evidence level L5). Approved use: Postmenopausal osteoporosis"
monitor_inn: "Raloxifene"
predicted_indications: ["duodenal ulcer (disease)", "hypoalphalipoproteinemia", "duodenal obstruction", "duodenogastric reflux"]
---

# Raloxifene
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

## Raloxifene: From Postmenopausal Osteoporosis to Duodenal Ulcer
{: .text-alpha }

## One-Sentence Summary

Raloxifene is a selective oestrogen receptor modulator (SERM), originally used to treat postmenopausal osteoporosis.
The TxGNN model predicts it may be effective for **duodenal ulcer**, but **no clinical trials and no publications** were found in the data compiled for this report. The prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Postmenopausal osteoporosis |
| Predicted New Indication | Duodenal ulcer |
| TxGNN Prediction Score | 0.9972 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for raloxifene: "Raloxifene is an estrogen agonist/antagonist, commonly referred to as a selective estrogen receptor modulator (SERM). The biological actions of raloxifene are largely mediated through binding to estrogen receptors. This binding results in activation of estrogenic pathways in some tissues (agonism) and blockade of estrogenic pathways in others (antagonism)." ([DailyMed: Evista (raloxifene hydrochloride) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fcaaa6dc-74e8-4fb8-800c-5574bf0f8de9), label version 2026-02-11; accessed 2026-11-19.) Based on known information, raloxifene is a SERM that acts on bone, breast and uterine tissue. Its efficacy in postmenopausal osteoporosis is established.

No clear mechanistic link to duodenal ulcer was identified. Duodenal ulcer is driven mainly by *Helicobacter pylori* infection and NSAID use, and no established oestrogen receptor pathway explains a therapeutic benefit. The high score (0.9972) is a TxGNN model (deep learning) prediction only and should be read with caution.

Other predicted indications in the data (hypoalphalipoproteinaemia, duodenal obstruction and duodenogastric reflux) also have scores above 99%, but all are L5 with no supporting studies. Among them, only hypoalphalipoproteinaemia has even a weak, indirect plausibility, through raloxifene's known effects on LDL and total cholesterol. These are not evaluated further here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lic-20261106-raloxifene-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation record is incomplete: the dosage form and approved indication text are missing, and the identifier is not in the standard MHRA "PL" format. It should be verified against the MHRA register and the BNF before any use." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-raloxifene-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0604011X0AAAAAA | Raloxifene 60mg tablets | Raloxifene hydrochloride |
| 0604011X0BFAAAA | Evirex 60mg tablets | Raloxifene hydrochloride |
| 0604011X0BBAAAA | Evista 60mg tablets | Raloxifene hydrochloride |
| 0604011X0BEAAAA | Ostiral 60mg tablets | Raloxifene hydrochloride |
| 0604011X0BDAAAA | Razylan 60mg tablets | Raloxifene hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (not label text; to be confirmed against the SmPC): hypertensive disorder, hypertension, liver disease, gallbladder disease, atrial fibrillation, hypertriglyceridaemia, thrombophlebitis, coronary artery disease, stroke and cerebrovascular disorders, cerebral infarction, transient ischaemic attack, pulmonary embolism, retinal artery occlusion, thrombophilia, impaired renal function, vertebrobasilar insufficiency, and antiphospholipid syndrome. The venous and arterial thromboembolic conditions are the most prominent theme.
- **Drug Interactions**: 100 potential interactions were identified, but none has a graded severity. Examples include calcitriol, pantoprazole, glimepiride, mesalazine, doxycycline, metformin, omeprazole, lansoprazole, simvastatin, sucralfate, rosiglitazone and tetracycline. Interaction significance needs checking in the BNF.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical, literature or mechanistic support (L5), and no plausible oestrogen-receptor-based rationale for duodenal ulcer exists. The patient group is also likely to carry thromboembolic and cardiovascular risks listed above.

**To proceed, the following is needed:**
- Detailed mechanism of action data, and a testable biological hypothesis linking SERM activity to duodenal ulcer
- Systematic literature and trial registry searches (including ISRCTN and EU CTR) to confirm there is truly no evidence
- Preclinical studies if a mechanistic hypothesis emerges
- Verification of the MHRA authorisation details (PL number, dosage form, indication) and the SmPC safety information
- Graded interaction severity for the key co-medications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The authorisation record is incomplete: the dosage form and approved indication text are missing, and the identifier is not in the standard " | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Evista (raloxifene hydrochloride) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fcaaa6dc-74e8-4fb8-800c-5574bf0f8de9) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

