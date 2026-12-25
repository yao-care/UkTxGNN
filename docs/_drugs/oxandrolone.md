---
layout: default
title: Oxandrolone
parent: Model Prediction Only (L5)
nav_order: 466
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Oxandrolone: predicted new indication Breast fibrocystic disease (evidence level L5). Approved use: Not available in the compiled data"
monitor_inn: "Oxandrolone"
predicted_indications: ["breast fibrocystic disease", "pituitary hormone defiency from vascular origin", "hypogonadotropic hypogonadism-frontoparietal alopecia syndrome", "non-acquired combined pituitary hormone deficiencies without extra-pituitary malformations"]
---

# Oxandrolone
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

## Oxandrolone: From an Unspecified Original Indication to Breast Fibrocystic Disease
{: .text-alpha }

## One-Sentence Summary

Oxandrolone is a synthetic anabolic-androgenic steroid. No approved indication text is available in the data compiled for this report.
The TxGNN model predicts it may be effective for **breast fibrocystic disease**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data |
| Predicted New Indication | Breast fibrocystic disease |
| TxGNN Prediction Score | 0.9923 |
| Evidence Level | L5 (model prediction only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of oxandrolone as: Androgen Receptor agonist ([ChEMBL CHEMBL1200436 (oxandrolone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200436), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, oxandrolone is an anabolic-androgenic steroid that acts as an androgen receptor agonist, and a mechanistic link to fibrocystic breast disease is plausible only at the class level.

Androgen-derived agents have historically been used in fibrocystic breast conditions. Danazol, for example, works through anti-gonadotropic and anti-oestrogenic effects. This gives a loose rationale for the prediction. However, the link is inferred only from the model score and drug-class reasoning. No oxandrolone-specific study was found.

The known androgenic side effects and hepatotoxicity of oxandrolone would weigh against its use in a benign condition.

Other predicted indications were also reviewed, all at the same L5 level with no supporting trials or literature, and all with a Hold recommendation:

| Rank | Predicted Indication | TxGNN Score |
|------|------|------|
| 2 | Pituitary hormone deficiency of vascular origin | 0.9923 |
| 3 | Hypogonadotropic hypogonadism-frontoparietal alopecia syndrome | 0.9921 |
| 4 | Non-acquired combined pituitary hormone deficiencies without extra-pituitary malformations | 0.9908 |

For these, oxandrolone does not replace the deficient hormones, which remain the standard of care. Any benefit would be speculative, such as adjunctive anabolic support.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0604030P0AAABAB | Oxandrolone 2.5mg tablets | Oxandrolone |
| 0604030P0BCAAAB | Oxandrin 2.5mg tablets | Oxandrolone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code (0604030P0, within the section on anabolic steroids) is shown in place of a PL number, as no PL number was supplied.

<!-- review:begin uk-lic-20261106-oxandrolone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The BNF classification code (0604030P0, within the section on anabolic steroids) is shown in place of a PL number, as no PL number was supplied. One valid single-ingredient product is listed." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-oxandrolone-1 -->

<!-- review:begin uk-lf-20261225-oxandrolone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Oxandrolone the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Oxandrolone | 1 |
| BNF product | Oxandrin | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-oxandrolone-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (drug-disease links from the TxGNN knowledge graph, not label text):
  - Liver: liver disease, liver neoplasm, liver cancer, hepatocellular carcinoma, peliosis hepatis
  - Renal and urinary: kidney disease, nephrotic syndrome (including familial), lipoid nephrosis, nephrocalcinosis, pyoureter
  - Cardiovascular: congestive heart failure, heart failure, coronary artery disease, arteriosclerosis, atherosclerosis, hypoalphalipoproteinemia
  - Prostate: prostate cancer, neoplasm and carcinoma, benign prostatic hyperplasia
  - Metabolic and other: hypercalcaemia, phosphorus metabolism disease, blood coagulation disease, gallbladder disease
- **Drug Interactions**: 100 interactions were recorded. Those listed are mostly of moderate severity. The one **Major** interaction in the listed data is with **carfilzomib**. Moderate interactions include:
  - Corticosteroids: hydrocortisone, triamcinolone, dexamethasone, betamethasone, budesonide, corticotropin, tetracosactide
  - Asparaginase products and calaspargase pegol
  - Cyclosporine, diclofenac, chlorpropamide, clofarabine, brentuximab vedotin, cannabidiol
  - Topical calcipotriol and calcitriol
  - Human C1-esterase inhibitor

Label-based warnings and contraindications are not available in the compiled data. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a high model score and class-level reasoning. There are no clinical trials or publications, and the safety profile (hepatotoxicity, androgenic effects, many knowledge-graph contraindications) is unfavourable for a benign condition.

**To proceed, the following is needed:**
- Label-based warnings and contraindications from the SmPC and BNF, which is a blocking gap for safety screening
- The approved indication text and PL number for the UK products
- Mechanism of action data from DrugBank
- A systematic literature and trial search for oxandrolone in fibrocystic breast disease
- A benefit-risk assessment against established options for benign breast conditions
- Route and formulation compatibility assessment for the predicted indication

<!-- review:begin uk-lic-20261124c-oxandrolone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The approved indication text and PL number for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-oxandrolone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient product is listed" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200436 (oxandrolone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200436) |
| 2026-11-24 | Corrected: "The approved indication text and PL number for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

