---
layout: default
title: Cyclopentolate
parent: Model Prediction Only (L5)
nav_order: 194
drugbank_id: DB00979
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Cyclopentolate: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Cycloplegia"
monitor_inn: "Cyclopentolate"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome"]
---

# Cyclopentolate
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

## Cyclopentolate: From Cycloplegia to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Cyclopentolate is an antimuscarinic eye drop, originally used to produce cycloplegia (temporary paralysis of the eye's focusing muscle).
The TxGNN model predicts it may be effective for **cauda equina syndrome**,
but there are currently **no clinical trials** and **no publications** supporting this direction, so it rests on computational prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Cycloplegia |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for cyclopentolate: "This anticholinergic preparation blocks the responses of the sphincter muscle of the iris and the accommodative muscle of the ciliary body to cholinergic stimulation, producing pupillary dilation (mydriasis) and paralysis of accommodation (cycloplegia). It acts rapidly, but has a shorter duration than atropine." ([DailyMed: Cyclogyl (cyclopentolate hydrochloride) prescribing information, Alcon Laboratories, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1d008c76-7210-4ace-90fa-7cd22762e12e), label version 2024-06-25; accessed 2026-11-19.) Based on known pharmacology, cyclopentolate is a muscarinic antagonist (anticholinergic). Its use in cycloplegia is established, and mechanistically the same class effect could be relevant to conditions involving muscarinic-driven smooth muscle activity.

Cauda equina syndrome causes bladder, bowel and sexual dysfunction through nerve compression. An antimuscarinic could theoretically ease secondary detrusor overactivity symptoms. It would not treat the underlying compression, which needs surgical decompression. The high TxGNN score is a computational prediction only.

There are also practical concerns. Cyclopentolate is formulated only as an ophthalmic solution, so systemic exposure would be uncharacterised. Systemic anticholinergic effects, including CNS effects and urinary retention, would be a particular risk in this condition.

Two other predictions were also generated, both with L5 evidence and a Hold recommendation:
- **Neurogenic bladder (obsolete ontology term)**, score 0.9940. Antimuscarinics such as oxybutynin and tolterodine are established for neurogenic detrusor overactivity, so a class-level rationale exists. However, cyclopentolate has no clinical data here, and better-characterised, bladder-selective options are available. The term should be mapped to current terminology (neurogenic detrusor overactivity) before further work.
- **Irritable bowel syndrome**, score 0.9927. Anticholinergic antispasmodics such as dicyclomine and hyoscyamine are used for IBS symptoms. There is no evidence for cyclopentolate specifically, no oral or systemic formulation, and established alternatives already exist.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1105000E0AAAEAE | Cyclopentolate 0.5% eye dps 0.5ml ud preservative free | Cyclopentolate hydrochloride |
| 1105000E0AAABAB | Cyclopentolate 0.5% eye drops | Cyclopentolate hydrochloride |
| 1105000E0AAAFAF | Cyclopentolate 1% eye dps 0.5ml unit dose preservative free | Cyclopentolate hydrochloride |
| 1105000E0AAACAC | Cyclopentolate 1% eye drops | Cyclopentolate hydrochloride |
| 1105000E0BBAAAE | Minims cyclopentolate hydrochloride 0.5% eye dps 0.5ml ud | Cyclopentolate hydrochloride |
| 1105000E0BBABAF | Minims cyclopentolate hydrochloride 1% eye dps 0.5ml ud | Cyclopentolate hydrochloride |
| 1105000E0BCAAAB | Mydrilate 0.5% solution | Cyclopentolate hydrochloride |
| 1105000E0BCABAC | Mydrilate 1% solution | Cyclopentolate hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register. The product is a topical ophthalmic preparation.

<!-- review:begin uk-lic-20261124d-cyclopentolate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation number above is as recorded in the compiled data and does not follow the usual PL format, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-cyclopentolate-1 -->

<!-- review:begin uk-lf-20261225-cyclopentolate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Cyclopentolate the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Eye | 8 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Cyclopentolate hydrochloride | 4 |
| BNF product | Minims cyclopentolate hydrochloride | 2 |
| BNF product | Mydrilate | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-cyclopentolate-1 -->

## Safety Considerations

The compiled data holds no label-based warnings, contraindications or interaction records for this drug. The following comes from knowledge-graph drug-disease contraindication links, not from label text, and should be confirmed against the SmPC:

- **Contraindication links in the knowledge graph:**
  - Eye: angle-closure (closed-angle) glaucoma
  - Cardiovascular: hypertension, heart disease, coronary artery disease, sudden cardiac arrest, heart conduction disease, arteriosclerosis and atherosclerosis
  - Metabolic and endocrine: diabetes mellitus, diabetic ketoacidosis, hyperthyroidism, Graves disease, thyrotoxicosis
  - Other: benign prostatic hyperplasia, brain injury, brain disease, Down syndrome

For full safety information, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All three predicted indications rest on model prediction only (L5), with no trials or publications. The ophthalmic-only formulation and the anticholinergic risks in a neurological and urological setting, together with established alternatives, give little incentive to pursue repurposing now.

**To proceed, the following is needed:**
- Confirmed mechanism of action data (for example from DrugBank)
- SmPC-based warnings and contraindications, as the current safety data are incomplete
- Evidence of adequate systemic or target-organ exposure, and a suitable non-ophthalmic formulation
- Preclinical or clinical evidence in the target condition
- Reconciliation of the obsolete neurogenic bladder term with current terminology
- Verification of the UK product details, including approved indication and dosage form

<!-- review:begin uk-lic-20261124d-cyclopentolate-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the marketing authorisation record, including approved indication and dosage form" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-cyclopentolate-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cyclogyl (cyclopentolate hydrochloride) prescribing information, Alcon Laboratories, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1d008c76-7210-4ace-90fa-7cd22762e12e) |
| 2026-11-24 | Corrected: "The authorisation number above is as recorded in the compiled data and does not follow the usual PL format, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Verification of the marketing authorisation record, including approved indication and dosage form" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

