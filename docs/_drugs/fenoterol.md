---
layout: default
title: Fenoterol
parent: Model Prediction Only (L5)
nav_order: 284
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-25
description: "Fenoterol: predicted new indication Multiple system atrophy (evidence level L5). Approved use: Not stated in the UK BNF prescribing code data compiled for this report (fenoterol is…"
monitor_inn: "fenoterol"
predicted_indications: ["multiple system atrophy", "postural orthostatic tachycardia syndrome", "variably protease-sensitive prionopathy", "open-angle glaucoma", "Raynaud disease", "primary hereditary glaucoma", "sinoatrial block", "sinoatrial node disease"]
---

# Fenoterol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Fenoterol: From Bronchodilation to Multiple System Atrophy
{: .text-alpha }

## One-Sentence Summary

Fenoterol is a selective beta-2 adrenergic agonist used as a bronchodilator, and it is listed in the UK BNF prescribing codes in combination with ipratropium.
The TxGNN model predicts it may be effective for **multiple system atrophy**, but **no clinical trials and no publications** currently support this direction.
The prediction is computational only, and the mechanistic rationale is weak and potentially unfavourable.

<!-- review:begin uk-lic-20261125-fenoterol-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Fenoterol is a selective beta-2 adrenergic agonist used as a bronchodilator, and it is marketed in the UK in combination with ipratropium." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-fenoterol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF prescribing code data compiled for this report (fenoterol is generally used as a bronchodilator) |
| Predicted New Indication | Multiple system atrophy |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (10 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 10 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-fenoterol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the licence data compiled for this report (fenoterol is generally used as a bronchodilator)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-fenoterol-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of fenoterol as: Beta-2 adrenergic receptor agonist ([ChEMBL CHEMBL32800 (fenoterol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL32800), CC BY-SA 3.0; accessed 2026-11-19.) Pharmacological data show that fenoterol binds beta-1, beta-2 and beta-3 adrenoceptors, and it is known as a beta-2 agonist used as a bronchodilator.

In multiple system atrophy (MSA), a theoretical link could involve modulation of autonomic or neuroinflammatory pathways through beta-2 receptors. However, beta-2 agonism causes vasodilation and could worsen orthostatic hypotension, a core feature of MSA. The mechanistic rationale is therefore weak and may be unfavourable. The high TxGNN score reflects a network-based computational prediction rather than a defined biological pathway.

### Other Predicted Indications

All of the following are prediction-only (L5), with no trials or literature, and all are rated Hold.

| Rank | Predicted Indication | TxGNN Score | Mechanistic Comment |
|------|------|------|------|
| 2 | Postural orthostatic tachycardia syndrome | 0.9961 | Vasodilation and reflex tachycardia would be expected to aggravate symptoms; safety concern |
| 3 | Variably protease-sensitive prionopathy | 0.9954 | No clear link between beta-2 agonism and prion pathology |
| 4 | Open-angle glaucoma | 0.9943 | Class-level effects on aqueous humour dynamics are partially plausible; systemic fenoterol is not an ocular agent |
| 5 | Raynaud disease | 0.9941 | Vasodilation is the most coherent mechanism; limited by systemic effects and no clinical data |
| 6 | Primary hereditary glaucoma | 0.9937 | Often structural in origin; pharmacological IOP lowering is less likely to be disease-modifying |
| 7 | Sinoatrial block | 0.9935 | Chronotropic rationale exists, but arrhythmia risk and better established options (atropine, pacing) |
| 8 | Sinoatrial node disease | 0.9925 | Proarrhythmic and ischaemic risk; pacemaker implantation is standard of care |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0301011F0AAAAAA | Fenoterol 200micrograms/dose inhaler | Fenoterol hydrobromide |
| 0301040M0BCABAD | Berodual N inhaler | Fenoterol hydrobromide |
| 0301011F0BBACAA | Berotec 200micrograms/dose inhaler | Fenoterol hydrobromide |
| 0301040M0BBACAC | Duovent Autohaler | Fenoterol hydrobromide |
| 0301040M0BBABAB | Duovent UDVs nebuliser liquid 4ml | Fenoterol hydrobromide |
| 0301040M0BBAAAA | Duovent inhaler | Fenoterol hydrobromide |
| 0301040M0AAABAB | Fenoterol 1.25mg/Ipratropium 500microg/4ml neb liq ud vials | Fenoterol hydrobromide |
| 0301040M0AAACAC | Fenoterol 100microg/Ipratropium bromide 40microg/dose BA inh | Fenoterol hydrobromide |
| 0301040M0AAAAAA | Fenoterol 100microg/dose / Ipratropium 40microg/dose inh | Fenoterol hydrobromide |
| 0301040M0AAADAD | Fenoterol 50microg/Ipratropium brom 20microg/dose CFC free | Fenoterol hydrobromide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed products are classed under BNF section 3.1 (bronchodilators) based on the code prefix. The identifiers above are BNF codes rather than MHRA PL numbers, and approved indication text was not available.

<!-- review:begin uk-lic-20261124-fenoterol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both products are classed under BNF section 3.1.4 (bronchodilators) based on the code prefix." Corrected: the BNF presentation codes for this drug fall in BNF section 3.1.1 (fenoterol inhalers) and 3.1.4 (fenoterol with ipratropium), both within section 3.1 (bronchodilators), according to the code prefixes in the NHSBSA BNF prescribing code list; "both" did not match the number of codes. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124-fenoterol-1 -->

<!-- review:begin uk-lf-20261225-fenoterol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Fenoterol the data hold 10 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 10 |
| Single ingredient or combination | Combination product | 9 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Fenoterol hydrobromide/ipratropium | 4 |
| BNF product | Duovent | 3 |
| BNF product | Fenoterol hydrobromide | 1 |
| BNF product | Berodual | 1 |
| BNF product | Berotec | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 10 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-fenoterol-1 -->

## Safety Considerations

- **Drug Interactions (pharmacology):** Fenoterol binds beta-1, beta-2 and beta-3 adrenoceptors. No interacting drugs with severity ratings were identified in the data compiled.
- **Class-level concerns relevant to the predictions:** Systemic beta-2 agonism can cause tachycardia, tremor and hypokalaemia, and may worsen orthostatic hypotension.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All eight predictions are supported only by a computational score, with no trials or publications. For the top prediction (multiple system atrophy), and for postural orthostatic tachycardia syndrome, the pharmacology suggests possible harm rather than benefit. Raynaud disease is the most mechanistically coherent candidate but still lacks any clinical data.

**To proceed, the following is needed:**
- Complete safety data from the SmPC and BNF (warnings and contraindications), which are currently missing and block safety screening
- Detailed mechanism of action data
- Approved indication text and dosage form for the UK products
- A systematic literature and trial search, with Raynaud disease as the priority candidate
- A mechanistic and safety review of cardiovascular effects (orthostatic hypotension, tachycardia, arrhythmia) before considering any neurological or cardiac indication
- Assessment of route compatibility, since current products are inhaled or nebulised

<!-- review:begin uk-lic-20261124d-fenoterol-3 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage form for the UK authorisations" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-fenoterol-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL32800 (fenoterol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL32800) |
| 2026-11-24 | Corrected: "Both products are classed under BNF section 3.1.4 (bronchodilators) based on the code prefix." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the licence data compiled for this report (fenoterol is generally used as a bronchodilator) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the licence data compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved indication text and dosage form for the UK authorisations" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Fenoterol is a selective beta-2 adrenergic agonist used as a bronchodilator, and it is marketed in the UK in combination with ipratropium." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 10 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

