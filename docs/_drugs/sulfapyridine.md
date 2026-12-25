---
layout: default
title: Sulfapyridine
parent: Model Prediction Only (L5)
nav_order: 582
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Sulfapyridine: predicted new indication heparin-induced thrombocytopenia (disease) (evidence level L5). Approved use: Dermatitis herpetiformis"
monitor_inn: "Sulfapyridine"
predicted_indications: ["heparin-induced thrombocytopenia (disease)", "hereditary angioedema", "hereditary angioedema with C1Inh deficiency", "acquired aplastic anemia", "C1 inhibitor deficiency", "autoimmune hemolytic anemia", "serpinopathy with toxic serpin polymerization", "disorder of GPI anchor biosynthesis", "hemoglobinuria", "venous insufficiency (disease)"]
---

# Sulfapyridine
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

## Sulfapyridine: From Dermatitis Herpetiformis to heparin-induced thrombocytopenia (disease)
{: .text-alpha }

## One-Sentence Summary

Sulfapyridine is a sulfonamide originally used to treat dermatitis herpetiformis.
The TxGNN model predicts it may be effective for **heparin-induced thrombocytopenia (HIT)**, but there are currently **no clinical trials and no publications** supporting this prediction. It is a computational signal only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Dermatitis herpetiformis |
| Predicted New Indication | Heparin-induced thrombocytopenia |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sulfapyridine as: Bacterial dihydropteroate synthase inhibitor ([ChEMBL CHEMBL700 (sulfapyridine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL700), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, sulfapyridine is a sulfonamide whose efficacy in dermatitis herpetiformis is established, which is generally attributed to anti-inflammatory and neutrophil-modulating effects.

No mechanistic link to HIT has been identified. HIT is an antibody-mediated (anti-PF4/heparin) prothrombotic disorder, which is very different from the neutrophil-driven skin disease for which sulfapyridine is used. Sulfonamides are also occasionally associated with drug-induced thrombocytopenia, which argues against benefit. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**Other predictions reviewed (all L5 unless stated, all Hold):**

| Predicted Indication | Score | Comment |
|------|------|------|
| Hereditary angioedema | 0.9982 | Unproven hypothesis only; established therapies exist |
| Hereditary angioedema with C1Inh deficiency | 0.9982 | Same as above |
| Acquired aplastic anaemia | 0.9982 | Sulfonamides can cause bone marrow suppression; safety concern |
| C1 inhibitor deficiency | 0.9981 | Prediction only |
| Autoimmune haemolytic anaemia | 0.9981 | Sulfonamides can cause haemolysis; may worsen the condition |
| Serpinopathy with toxic serpin polymerisation | 0.9975 | No identified mechanism |
| Disorder of GPI anchor biosynthesis | 0.9972 | No identified mechanism |
| Haemoglobinuria | 0.9970 | Evidence level L4; only a 1945 case report of an adverse reaction |
| Venous insufficiency | 0.9954 | No identified mechanism |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the lead prediction (HIT).

For the ninth-ranked prediction (haemoglobinuria), the only publication is:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20986275](https://pubmed.ncbi.nlm.nih.gov/20986275/) | 1945 | Case report | Proceedings. Transvaal Mine Medical Officers' Association | Haemoglobinuria following sulfapyridine administration, an adverse reaction rather than a therapeutic effect |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501080V0AAADAD | Sulfapyridine 250mg capsules | Sulfapyridine |
| 0501080V0BDABAD | Concord 693 250mg capsules | Sulfapyridine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is not in the usual MHRA PL format, so it should be verified against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-sulfapyridine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report list one valid single-ingredient authorisation. The identifier shown is not in the usual MHRA PL format, so it should be verified against the MHRA register and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sulfapyridine-1 -->

<!-- review:begin uk-lf-20261225-sulfapyridine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sulfapyridine the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Sulfapyridine | 1 |
| BNF product | Concord 693 | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sulfapyridine-1 -->

## Cytotoxicity

Not applicable (sulfapyridine is not an antineoplastic drug), so this section is omitted.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Note from the prediction review: sulfonamides are recognised causes of blood dyscrasias, including bone marrow suppression, immune-mediated or G6PD-related haemolysis, and thrombocytopenia. This is particularly relevant to the haematological predictions above.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5), with no trials or publications, no plausible mechanism, and a known haematological toxicity profile that runs contrary to the proposed haematological indications. Established HIT management does not involve sulfonamides.

**To proceed, the following is needed:**
- Mechanism of action data for sulfapyridine
- SmPC/BNF warnings and contraindications, and the approved indication text for the UK products
- Verification of the UK product records
- Preclinical or mechanistic evidence for any biological link to HIT (or the other predicted conditions) before further consideration
- A formal haematological safety assessment

<!-- review:begin uk-lic-20261124c-sulfapyridine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "SmPC/BNF warnings and contraindications, and the approved indication text for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sulfapyridine-1 -->

<!-- review:begin uk-lic-20261124c-sulfapyridine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK authorisation record" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sulfapyridine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report list one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL700 (sulfapyridine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL700) |
| 2026-11-24 | Corrected: "SmPC/BNF warnings and contraindications, and the approved indication text for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Verification of the UK authorisation record" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

