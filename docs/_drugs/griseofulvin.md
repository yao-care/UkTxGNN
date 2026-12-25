---
layout: default
title: Griseofulvin
parent: Model Prediction Only (L5)
nav_order: 320
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Griseofulvin: predicted new indication Myiasis (evidence level L5). Approved use: Tinea pedis, tinea corporis, tinea unguium, tinea barbae…"
monitor_inn: "Griseofulvin"
predicted_indications: ["myiasis", "wound myiasis", "creeping myiasis", "furuncular myiasis", "echinococcus granulosus infectious disease"]
---

# Griseofulvin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Griseofulvin: From Tinea Infections to Myiasis
{: .text-alpha }

## One-Sentence Summary

Griseofulvin is an oral antifungal originally used to treat dermatophyte (tinea) infections of the skin, scalp, nails and groin.
The TxGNN model predicts it may be effective for **myiasis**, but there are currently **no registered clinical trials and no publications** supporting this direction.
The prediction rests on model output alone and has no clear mechanistic rationale.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Tinea pedis, tinea corporis, tinea unguium, tinea barbae, dermatophytosis of the scalp/beard and of the groin/perianal area (the approved indication text for the UK products is not available) |
| Predicted New Indication | Myiasis |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (72 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 72 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-griseofulvin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Tinea pedis, tinea corporis, tinea unguium, tinea barbae, dermatophytosis of the scalp/beard and of the groin/perianal area (the approved indication text for the UK licence is not available)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-griseofulvin-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for griseofulvin: "The mechanism of griseofulvin consists of binding microtubular proteins, which are required for mitosis. […] The mechanism of griseofulvin consists of binding microtubular proteins, which are required for mitosis. Activity In Vivo Griseofulvin may be active against most strains of the following dermatophytes as described in the INDICATIONS AND USAGE section: Epidermophyton floccosum, Microsporum audouinii, Microsporum canis, Microsporum gypseum, Trichophyton crateriformis, Trichophyton gallinae, Trichophyton interdigitalis, Trichophyton megnini, Trichophyton mentagrophytes, Trichophyton rubrum, Trichophyton sulphureum, Trichophyton schoenleini, Trichophyton tonsurans and Trichophyton verrucosum." ([DailyMed: griseofulvin prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98829d90-b289-4bec-a625-7af412a5cb2d), label version 2025-05-14; accessed 2026-11-19.) Griseofulvin is a systemic antifungal whose efficacy in dermatophyte infections is established. It is generally understood to disrupt microtubule function and mitosis in fungal cells.

Myiasis is an infestation of tissue by fly larvae. It is usually managed by larval removal, occlusion, wound debridement and care, or antiparasitic drugs such as ivermectin. No established pharmacological rationale supports griseofulvin activity against fly larvae. The high TxGNN score appears to reflect network proximity to anti-infective or anti-parasitic agents rather than biology specific to myiasis.

The other highly ranked predictions are closely related and share the same weakness:

- **Wound myiasis, creeping myiasis and furuncular myiasis** have identical scores (0.9934). This suggests the prediction is propagated through the disease hierarchy rather than reflecting subtype-specific biology.
- **Echinococcus granulosus infection** (score 0.9932) has a weak, speculative conceptual parallel. Griseofulvin binds tubulin, and benzimidazoles (albendazole, mebendazole), the standard medical therapy for cystic echinococcosis, also act on parasite tubulin. There is no evidence that griseofulvin has scolicidal or anti-cyst activity.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1310020Q0AAABAB | Griseofulvin 1% spray | Griseofulvin |
| 0502050B0AACDCD | Griseofulvin 1.25g/5ml oral suspension | Griseofulvin |
| 0502050B0AAALAL | Griseofulvin 100mg/5ml oral suspension | Griseofulvin |
| 0502050B0AABWBW | Griseofulvin 105mg/5ml oral suspension | Griseofulvin |
| 0502050B0AACBCB | Griseofulvin 10mg/5ml oral suspension | Griseofulvin |
| 0502050B0AACFCF | Griseofulvin 110mg/5ml oral suspension | Griseofulvin |
| 0502050B0AAANAN | Griseofulvin 112.5mg/5ml oral suspension | Griseofulvin |
| 0502050B0AABGBG | Griseofulvin 12.5mg/5ml oral suspension | Griseofulvin |
| 0502050B0AABJBJ | Griseofulvin 120mg/5ml oral suspension | Griseofulvin |
| 0502050B0AAABAB | Griseofulvin 125mg tablets | Griseofulvin |
| 0502050B0AACUCU | Griseofulvin 125mg/5ml oral suspension | Griseofulvin |
| 0502050B0AACLCL | Griseofulvin 130mg/5ml oral suspension | Griseofulvin |
| 0502050B0AACJCJ | Griseofulvin 135mg/5ml oral suspension | Griseofulvin |
| 0502050B0AAASAS | Griseofulvin 140mg/5ml oral suspension | Griseofulvin |
| 0502050B0AAAPAP | Griseofulvin 150mg/5ml oral suspension | Griseofulvin |
| 0502050B0AABABA | Griseofulvin 160mg/5ml oral suspension | Griseofulvin |
| 0502050B0AACQCQ | Griseofulvin 165mg/5ml oral suspension | Griseofulvin |
| 0502050B0AABRBR | Griseofulvin 167mg/5ml oral suspension | Griseofulvin |
| 0502050B0AAAVAV | Griseofulvin 170mg/5ml oral suspension | Griseofulvin |
| 0502050B0AACVCV | Griseofulvin 175mg/5ml oral suspension | Griseofulvin |

Showing 20 of 72 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above is a drug-code-style reference, not a standard MHRA "PL" number. Please verify the licence details and indication wording against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-griseofulvin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only authorisation identified (single-ingredient product, valid). The identifier above is a drug-code-style reference, not a standard MHRA "PL" number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-griseofulvin-1 -->

---

<!-- review:begin uk-lf-20261225-griseofulvin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Griseofulvin the data hold 72 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 69 |
| BNF chapter | Skin | 3 |
| Single ingredient or combination | Single ingredient | 68 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Griseofulvin (Systemic) | 67 |
| BNF product | Grisol | 2 |
| BNF product | Grisovin | 2 |
| BNF product | Griseofulvin (Topical) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 72 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-griseofulvin-1 -->

## Safety Considerations

**Contraindications (from knowledge-graph drug–disease contraindication links, not label text):**
- Liver failure
- Porphyria (including inherited porphyria and porphyrin metabolism disease)
- Systemic lupus erythematosus (including paediatric SLE)
- Substance abuse/dependence
- Neutropenia and related disorders, including agranulocytosis, cyclic haematopoiesis, severe congenital neutropenia (and its genetic subtypes), Kostmann syndrome, adult idiopathic neutropenia, constitutional neutropenia and Rowell syndrome

**Drug Interactions:** The data compiled for this report list 100 interactions. The first 20 are shown below, all graded Moderate except where stated.
- **Anticoagulants and antiplatelets:** warfarin, dicoumarol, apixaban, rivaroxaban, ticagrelor (all Moderate); acetylsalicylic acid (Minor)
- **Antidiabetic agents:** saxagliptin, linagliptin, repaglinide (Moderate); liraglutide (Minor)
- **Antiemetics and related agents:** aprepitant, rolapitant, naloxegol (Moderate)
- **Antimalarials and antiparasitics:** artemether, mefloquine, praziquantel (Moderate)
- **Others:** eliglustat, nitisinone, macimorelin, fostamatinib (Moderate)

Warfarin and other anticoagulant combinations warrant particular attention. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported by model score only (Evidence Level L5), with no clinical trials or publications. There is no credible mechanistic link between griseofulvin and fly-larval infestation, and established effective treatments exist. The near-identical scores across the myiasis subtypes suggest a hierarchy artefact rather than a real signal.

**To proceed, the following is needed:**
- Mechanism of action data for griseofulvin
- In vitro or preclinical evidence of larvicidal activity (and, for the echinococcosis prediction, protoscolex viability assays)
- Confirmation of the UK product details (MHRA licence number, dosage form, approved indication) and the full SmPC warnings and contraindications
- A comparison against standard myiasis management (larval removal, ivermectin) to establish any unmet need

<!-- review:begin uk-lic-20261124c-griseofulvin-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK licence details (MHRA licence number, dosage form, approved indication) and the full SmPC warnings and contraindications" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-griseofulvin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is the only authorisation identified (single-ingredient product, valid)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: griseofulvin prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98829d90-b289-4bec-a625-7af412a5cb2d) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Tinea pedis, tinea corporis, tinea unguium, tinea barbae, dermatophytosis of the scalp/beard and of the groin/perianal area (the approved indication text for the UK licence is not available) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the UK licence details (MHRA licence number, dosage form, approved indication) and the full SmPC warnings and contraindications" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 72 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

