---
layout: default
title: Loteprednol Etabonate
parent: Model Prediction Only (L5)
nav_order: 382
evidence_level: L5
indication_count: 9
monitor_inn: "Loteprednol etabonate"
predicted_indications: ["serous conjunctivitis except viral", "chronic follicular conjunctivitis", "parasitic conjunctivitis", "conjunctival folliculosis", "pseudomembranous conjunctivitis", "Angelucci syndrome", "acute hemorrhagic conjunctivitis", "acute contagious conjunctivitis", "otitis externa"]
last_modified_at: 2026-11-24
description: "Loteprednol Etabonate: predicted new indication Serous conjunctivitis except viral (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Loteprednol Etabonate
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

## Loteprednol Etabonate: Serous conjunctivitis except viral
{: .text-alpha }

## One-Sentence Summary

Loteprednol etabonate is a topical corticosteroid eye drop, with uveitis and allergic or inflammatory conditions of the conjunctiva recorded as its original uses in the knowledge graph.
The TxGNN model predicts it may be effective for **pseudomembranous conjunctivitis** (the top-ranked prediction with any supporting publication), but there are **no clinical trials** and only **1 indirect publication** supporting this direction.
The evidence is therefore very limited.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Serous conjunctivitis except viral |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

**Note on evidence level:** the only publication for pseudomembranous conjunctivitis concerns adenoviral conjunctivitis, a related condition, and does not directly study the predicted disease. Under the evidence rules this is L5, although the underlying data compilation labelled it L4.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for loteprednol etabonate: "Loteprednol etabonate is a corticosteroid. Corticosteroids have been shown to inhibit the inflammatory response to a variety of inciting agents. They inhibit the edema, fibrin deposition, capillary dilation, leukocyte migration, capillary proliferation, fibroblast proliferation, deposition of collagen, and scar formation associated with inflammation." ([DailyMed: Lotemax Sm (loteprednol etabonate) prescribing information, Bausch & Lomb Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f9477b5-699f-4d3b-b9a6-0cc238266237), label version 2026-03-31; accessed 2026-11-19.) Based on known information, loteprednol etabonate is a topical corticosteroid. Corticosteroids as a class suppress inflammation, and the TxGNN model (deep learning) scores it for several inflammatory and allergic eye conditions. These scores may reflect similarities the model learned between related diseases, not biological evidence.

The predicted conditions are mostly forms of conjunctivitis, which share an inflammatory component with the conditions already recorded for this drug. For pseudomembranous conjunctivitis, topical corticosteroids are used clinically in severe adenoviral cases with pseudomembranes or subepithelial infiltrates to reduce inflammation. This is the main rationale for the prediction.

There are important caveats. Many predicted conditions are infectious (viral, parasitic, chlamydial or bacterial), where a steroid does not treat the cause and may worsen infection or prolong viral shedding. The benefit-risk balance is therefore an open question. The high model scores (up to 0.9969) reflect model output, not clinical proof.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40638366](https://pubmed.ncbi.nlm.nih.gov/40638366/) | 2025 | Comparative study (design not verified) | Ocular Immunology and Inflammation | Evaluated topical ganciclovir, povidone-iodine and their combination with loteprednol etabonate for reducing viral load and improving clinical outcomes in adenoviral conjunctivitis, using PCR. Indirect evidence: it addresses adenoviral conjunctivitis, not pseudomembranous conjunctivitis specifically. Results are not available in the data compiled |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1104010W0BBAAAA | Lotemax 0.5% eye drops | Loteprednol etabonate |
| 1104010W0AAAAAA | Loteprednol 0.5% eye drops | Loteprednol etabonate |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The data compiled for this report did not include BNF or NICE indication details for this product.

<!-- review:begin uk-lic-20261106-loteprednol_etabonate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The licence list is complete (1 single-ingredient product, valid). The data compiled for this report did not include BNF or NICE indication details for this product." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-loteprednol_etabonate-1 -->

---

<!-- review:begin uk-lf-20261225-loteprednol_etabonate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Loteprednol Etabonate the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Lotemax | 1 |
| BNF product | Loteprednol etabonate | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-loteprednol_etabonate-1 -->

## Safety Considerations

- **Conditions recorded as contraindications in the knowledge graph** (relations from the knowledge graph, not label text): ocular hypertension, glaucoma, herpes simplex virus keratitis, fungal eye infection, viral eye infection, ocular tuberculosis and ophthalmic herpes zoster. These are particularly relevant to the predicted infectious conjunctivitis indications, where steroid use could be harmful without pathogen control.
- **Drug Interactions:** 30 potential interactions were recorded, all with an unclassified severity level. Examples include other corticosteroids (triamcinolone, prednisone), warfarin, clopidogrel, acetylsalicylic acid, ibuprofen, hydroxychloroquine, simvastatin, rosuvastatin and several proton pump inhibitors. The clinical significance is not established in the data compiled. These interaction records are primarily systemic and their relevance to an eye drop is uncertain.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All nine predictions are supported by model scores only, apart from one indirect publication on adenoviral conjunctivitis. No clinical trials exist for any predicted indication. Several predicted conditions are infectious, and the knowledge graph records viral, fungal and herpetic eye infections as contraindications, so there is a real safety concern.

**To proceed, the following is needed:**
- Direct clinical studies in the predicted condition (for pseudomembranous conjunctivitis, ideally randomised and including safety outcomes on viral shedding)
- Full text of PMID 40638366 to confirm the design, the role of loteprednol and the results
- Mechanism of action data
- Licence indication text and SmPC warnings and contraindications for the UK products
- A clear approach to excluding infectious causes before any steroid use
- For otitis externa, an assessment of formulation, route and tympanic membrane integrity, since this product is an eye drop

<!-- review:begin uk-lic-20261124c-loteprednol_etabonate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-loteprednol_etabonate-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The licence list is complete (1 single-ingredient product, valid)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lotemax Sm (loteprednol etabonate) prescribing information, Bausch & Lomb Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f9477b5-699f-4d3b-b9a6-0cc238266237) |
| 2026-11-24 | Corrected: "Licence indication text and SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

