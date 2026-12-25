---
layout: default
title: Clioquinol
parent: Model Prediction Only (L5)
nav_order: 178
evidence_level: L5
indication_count: 2
monitor_inn: "clioquinol"
predicted_indications: ["ectothrix infectious disease", "endothrix infectious disease"]
last_modified_at: 2026-11-24
description: "Clioquinol: predicted new indication Ectothrix infectious disease (evidence level L5). Approved use: Tinea pedis, tinea corporis, tinea infection…"
---

# Clioquinol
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

## Clioquinol: From Tinea Pedis to Ectothrix Infectious Disease
{: .text-alpha }

## One-Sentence Summary

Clioquinol is a topical antifungal and antimicrobial agent, recorded in the knowledge graph for superficial dermatophyte infections such as tinea pedis and tinea corporis.
The TxGNN model predicts it may be useful for **ectothrix infectious disease** (a dermatophyte infection on the outside of the hair shaft), but there are currently **0 clinical trials** and **0 publications** supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Tinea pedis, tinea corporis, tinea infection, dermatophytosis of groin and perianal area (relations recorded in the knowledge graph; the UK BNF presentation code records compiled for this report contain no indication text) |
| Predicted New Indication | Ectothrix infectious disease |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (17 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 17 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-clioquinol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Tinea pedis, tinea corporis, tinea infection, dermatophytosis of groin and perianal area (relations recorded in the knowledge graph; the licence records compiled for this report contain no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-clioquinol-1 -->

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of clioquinol as: Zinc chelating agent; Copper chelating agent; Iron chelating agent ([ChEMBL CHEMBL497 (clioquinol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL497), CC BY-SA 3.0; accessed 2026-11-19.) Clioquinol is a topical antimicrobial that is thought to act by chelating metals such as zinc and copper, which may disrupt fungal metal homeostasis. This proposed mechanism is not confirmed by the data compiled for this report.

The TxGNN model (deep learning) gives ectothrix infectious disease a score of 0.9926. This score may reflect similarities the model learned between related diseases, such as other dermatophyte infections, not biological evidence. Ectothrix infection is a dermatophyte infection in which fungal arthroconidia form on the outside of the hair shaft (for example, *Microsporum* and some *Trichophyton* species).

An important limitation is that hair and scalp infections generally need systemic therapy, because topical agents penetrate the hair shaft poorly. Topical clioquinol is therefore not expected to be sufficient on its own. A second prediction, endothrix infectious disease (score 0.9919, fungus growing inside the hair shaft), faces the same delivery problem and is also at L5 with a Hold recommendation.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## UK Market Information

Dosage form and approved indication text are not available in them, and some entries are products that combine clioquinol with a corticosteroid, as their names show. The list is therefore not used here to describe how clioquinol alone is approved.

<!-- review:begin uk-lic-20261106-clioquinol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The records compiled for this report list five single-ingredient clioquinol authorisations. Dosage form and approved indication text are not available in them, and some entries are products that combine clioquinol with a corticosteroid, as their names show." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-clioquinol-1 -->

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1304000F0AACACA | Betamethasone valerate 0.1% / Clioquinol 3% cream | Betamethasone valerate |
| 1304000F0AACDCD | Betamethasone valerate 0.1% / Clioquinol 3% ointment | Betamethasone valerate |
| 1304000F0BBAKCA | Betnovate-C cream | Betamethasone valerate |
| 1304000F0BBAMCD | Betnovate-C ointment | Betamethasone valerate |
| 1304000V0AACACA | Clioquinol 3% / Hydrocortisone 1% cream | Hydrocortisone |
| 1201010F0AAAAAA | Flumetasone 0.02% / Clioquinol 1% ear drops | Flumetasone pivalate |
| 1304000N0AACACA | Fluocinolone acetonide 0.025% / Clioquinol 3% cream | Fluocinolone acetonide |
| 1304000N0AACCCC | Fluocinolone acetonide 0.025% / Clioquinol 3% ointment | Fluocinolone acetonide |
| 1304000V0AACLCL | Hydrocortisone 1% / Clioquinol 3% ointment | Hydrocortisone |
| 1304000V0AAEWEW | Ichthammol 1% / Clioquinol 3% in Hydrocortisone 1% ointment | Hydrocortisone |
| 1201010F0BBAAAA | Locorten Vioform ear drops | Flumetasone pivalate |
| 1305010ADBBAAAA | Quinaband bandage 7.5cm x 6m | Zinc paste, calamine and clioquinol |
| 1304000N0BBAKCA | Synalar C cream | Fluocinolone acetonide |
| 1304000N0BBAMCC | Synalar C ointment | Fluocinolone acetonide |
| 1304000V0BZABCA | Vioform-Hydrocortisone cream | Hydrocortisone |
| 1304000V0BZACCL | Vioform-Hydrocortisone ointment | Hydrocortisone |
| 1305010ADAAAAAA | Zinc paste, Calamine and Clioquinol bandage BP 7.5cm x 6m | Zinc paste, calamine and clioquinol |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-clioquinol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Clioquinol the data hold 17 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 15 |
| BNF chapter | Ear, Nose and Oropharynx | 2 |
| Single ingredient or combination | Combination product | 17 |
| BNF product | Hydrocortisone (Topical) | 3 |
| BNF product | Betamethasone valerate (Topical) | 2 |
| BNF product | Betnovate (Topical) | 2 |
| BNF product | Fluocinolone acetonide | 2 |
| BNF product | Synalar | 2 |
| BNF product | Vioform-Hydrocortisone | 2 |
| BNF product | 4 further value(s) | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 17 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-clioquinol-1 -->

## Safety Considerations

The knowledge graph records contraindication relations between clioquinol and the following conditions. These come from the graph, not from label text, and should be checked against the SmPC:

- Adrenocortical insufficiency and Addison disease
- Skin atrophy
- Telangiectasis, capillary disease and hereditary haemorrhagic telangiectasia
- Peripheral vascular disease, intermittent claudication and peripheral arterial disease

No drug interaction records were found.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output and similarity to existing dermatophyte uses only. No trials or publications address ectothrix infection directly, and topical delivery to the hair shaft is a major practical barrier.

**To proceed, the following is needed:**
- Confirmed mechanism of action data
- Any in vitro or clinical data on clioquinol against *Microsporum* and *Trichophyton* hair infections
- Assessment of whether a topical route can reach the hair shaft, compared with standard systemic therapy
- Licence label text (indications, warnings, contraindications) for the UK products

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The records compiled for this report list five single-ingredient clioquinol authorisations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL497 (clioquinol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL497) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Tinea pedis, tinea corporis, tinea infection, dermatophytosis of groin and perianal area (relations recorded in the knowledge graph; the licence records compiled for this report contain no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 17 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

