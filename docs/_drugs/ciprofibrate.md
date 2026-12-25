---
layout: default
title: Ciprofibrate
parent: Model Prediction Only (L5)
nav_order: 172
evidence_level: L5
indication_count: 2
monitor_inn: "Ciprofibrate"
predicted_indications: ["cholesterol-ester transfer protein deficiency", "fibroma of prostate"]
last_modified_at: 2026-11-24
description: "Ciprofibrate: predicted new indication Cholesterol-ester transfer protein deficiency (evidence level L5). Approved use: Hypertriglyceridaemia and familial combined hyperlipidaemia"
---

# Ciprofibrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Ciprofibrate: From Hypertriglyceridaemia to Cholesterol-Ester Transfer Protein Deficiency
{: .text-alpha }

## One-Sentence Summary

Ciprofibrate is a fibrate that acts on PPAR-alpha and is used to treat hypertriglyceridaemia and mixed hyperlipidaemia.
The TxGNN model predicts it may be relevant to **cholesterol-ester transfer protein (CETP) deficiency**, but there are **no clinical trials** and only **1 publication** (a 2003 preclinical mouse study), which does not show a therapeutic benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertriglyceridaemia and familial combined hyperlipidaemia (relations recorded in the knowledge graph; the licence text available for this report contains no indication wording) |
| Predicted New Indication | Cholesterol-ester transfer protein deficiency |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of ciprofibrate as: Peroxisome proliferator-activated receptor alpha agonist ([ChEMBL CHEMBL557555 (ciprofibrate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL557555), CC BY-SA 3.0; accessed 2026-11-19.) Ciprofibrate is known as a fibrate and a PPAR-alpha agonist (the target is listed in the pharmacology records), which modulates lipoprotein metabolism by lowering triglycerides and raising HDL cholesterol.

The proposed link to CETP deficiency runs through shared lipoprotein pathways. However, CETP deficiency is characterised by already markedly raised HDL cholesterol, so there is no clear therapeutic reason to give an HDL-raising drug. The only retrieved publication describes a fibrate-associated paradoxical rise in cholesterol in apolipoprotein E-deficient mice, which is not evidence of benefit in CETP deficiency. The high score is a computational prediction and should be treated as a hypothesis only.

The second-ranked prediction, fibroma of prostate (score 0.9971), has no supporting trials or literature and no identifiable mechanistic link. It is likely a product of network topology and is not pursued here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14570884](https://pubmed.ncbi.nlm.nih.gov/14570884/) | 2003 | Preclinical (animal study) | The Journal of Biological Chemistry | In apoE-deficient mice, ciprofibrate worsened hypercholesterolaemia; adenoviral SR-BI overexpression reversed this. It does not address CETP deficiency directly. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 021200010AAAAAA | Ciprofibrate 100mg tablets | Ciprofibrate |
| 021200010BBAAAA | Modalim 100mg tablets | Ciprofibrate |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Ciprofibrate is described in pharmacology sources as used for severe hypertriglyceridaemia or mixed hyperlipidaemia when a statin is contraindicated or not tolerated, and as not approved by the US FDA or EMA.

<!-- review:begin uk-lic-20261106-ciprofibrate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report show one valid single-ingredient authorisation. The licence record has no indication text, so it does not by itself confirm any approved use. Ciprofibrate is described in pharmacology sources as used for severe hypertriglyceridaemia or mixed hyperlipidaemia when a statin is contraindicated or not tolerated, and as not approved by the US FDA or EMA." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ciprofibrate-1 -->

<!-- review:begin uk-lf-20261225-ciprofibrate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ciprofibrate the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Ciprofibrate | 1 |
| BNF product | Modalim | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ciprofibrate-1 -->

## Safety Considerations

- **Drug Interactions**: The only interaction record is a pharmacological target relation (ciprofibrate acting on PPAR-alpha, gene *PPARA*). It is not a drug-drug interaction with a clinical severity rating.

Please refer to the SmPC and BNF for warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No study directly examines ciprofibrate in CETP deficiency, so the evidence level is L5 (model prediction only). The sole publication is a preclinical study of a different condition and points to a possibly unfavourable lipid effect. The rationale is also weak, since CETP deficiency already involves raised HDL cholesterol.

**To proceed, the following is needed:**
- Independent clinical or mechanistic evidence in CETP deficiency
- Mechanism of action data
- Warnings and contraindications from the SmPC and BNF
- Licence indication text and dosage form for the UK products

<!-- review:begin uk-lic-20261124c-ciprofibrate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ciprofibrate-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report show one valid single-ingredient authorisation. The licence record has no indication text, so it does not " | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL557555 (ciprofibrate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL557555) |
| 2026-11-24 | Corrected: "Licence indication text and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

