---
layout: default
title: Flunisolide
parent: Model Prediction Only (L5)
nav_order: 294
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Flunisolide: predicted new indication Atopic eczema (evidence level L5). Approved use: Asthma, intrinsic asthma, allergic asthma, allergic rhinitis…"
monitor_inn: "Flunisolide"
predicted_indications: ["atopic eczema", "bronchitis", "dermatitis, atopic", "2-hydroxyethyl methacrylate sensitization", "polyp of vocal cord", "polyp of middle ear", "fibroepithelial polyp", "polyp of frontal sinus", "polyp of external auditory canal"]
---

# Flunisolide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Flunisolide: From Asthma and Rhinitis to Atopic Eczema
{: .text-alpha }

## One-Sentence Summary

Flunisolide is a synthetic corticosteroid, originally used for asthma and allergic or vasomotor rhinitis.
The TxGNN model predicts it may be effective for **atopic eczema**, but there are **no registered clinical trials** and only **1 indirect publication** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Asthma, intrinsic asthma, allergic asthma, allergic rhinitis, vasomotor rhinitis (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Atopic eczema |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-flunisolide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Asthma, intrinsic asthma, allergic asthma, allergic rhinitis, vasomotor rhinitis (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-flunisolide-1 -->

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for flunisolide: "Flunisolide has demonstrated potent glucocorticoid and weak mineralocorticoid activity in classical animal test systems. As a glucocorticoid, it is several hundred times more potent than the cortisol standard. Clinical studies with flunisolide have shown therapeutic activity on nasal mucous membranes with minimal evidence of systemic activity at the recommended doses." ([DailyMed: flunisolide prescribing information, Oceanside Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=50d87523-e1fb-4342-825f-9dba972c6a25), label version 2025-05-02; accessed 2026-11-19.) Flunisolide is a synthetic corticosteroid, and as a class, corticosteroids act through the glucocorticoid receptor to produce anti-inflammatory and immunosuppressive effects.

Asthma, allergic rhinitis and atopic eczema are all allergic (atopic) inflammatory conditions that often occur together. Topical corticosteroids are already standard therapy for atopic eczema, so a corticosteroid being predicted for this condition is biologically plausible.

However, the high TxGNN score mainly reflects a class-level similarity. The only retrieved paper is an observational study of exhaled breath condensate in children with asthma and atopic dermatitis. It did not test flunisolide as a treatment for eczema. Flunisolide is also available as an intranasal or inhaled product, so a suitable formulation and route for skin disease would need to be considered.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18926054](https://pubmed.ncbi.nlm.nih.gov/18926054/) | 2008 | Cohort | Allergy and Asthma Proceedings | Measured cytokines and pH in exhaled breath condensate in children with asthma and atopic dermatitis, and looked at the effect of a short course of inhaled corticosteroid. It was a biomarker study and did not assess flunisolide for eczema. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1202010L0AAACAC | Flunisolide 25micrograms/dose nasal spray | Flunisolide |
| 1202010L0BBAAAC | Syntaris 0.025% nasal spray | Flunisolide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-flunisolide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Flunisolide the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Ear, Nose and Oropharynx | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Flunisolide | 1 |
| BNF product | Syntaris | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-flunisolide-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** liver disease, gallbladder disease, measles, herpes simplex virus keratitis, adrenocortical insufficiency, Addison disease, varicella zoster infection, fungal infectious disease, dermatophytosis, glaucoma, parasitic infection, infectious disease, lower respiratory tract disease, paranasal sinus disease, nasal cavity disease and upper respiratory tract disease. These should be verified against the SmPC.
- **Drug Interactions:** 100 potential interactions were identified. The ones graded Moderate are **clarithromycin**, **cobicistat** and **inhaled rapid-acting human insulin**. The most clinically relevant are likely the CYP3A4 inhibitors (clarithromycin and cobicistat), which may increase systemic corticosteroid exposure. Other listed drugs have no severity grade, including prednisone, dexamethasone, morphine, omeprazole, simvastatin, glyburide, glipizide, rosiglitazone and acetylsalicylic acid.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by class-level plausibility and one indirect observational study, with no trials of flunisolide in atopic eczema. Established topical corticosteroids already exist for this condition, so there is little reason to proceed without direct evidence.

**To proceed, the following is needed:**
- Mechanism of action data for flunisolide
- Direct clinical or preclinical evidence of flunisolide in atopic eczema
- Assessment of a suitable formulation and route, as the licensed product is a nasal spray
- Comparison with existing topical corticosteroids
- Licence details (dosage form, indication text) and SmPC safety information for the UK products
- Review of the other predictions with some supporting evidence, such as bronchitis (a dated 1981 clinical study of uncertain design), as possible alternative research questions

<!-- review:begin uk-lic-20261124c-flunisolide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence details (dosage form, indication text) and SmPC safety information for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-flunisolide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: flunisolide prescribing information, Oceanside Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=50d87523-e1fb-4342-825f-9dba972c6a25) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Asthma, intrinsic asthma, allergic asthma, allergic rhinitis, vasomotor rhinitis (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licence details (dosage form, indication text) and SmPC safety information for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

