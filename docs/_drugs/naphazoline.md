---
layout: default
title: Naphazoline
parent: Model Prediction Only (L5)
nav_order: 433
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Naphazoline: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). Approved use: Temporary relief of eye redness"
monitor_inn: "naphazoline"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "alopecia", "primary hereditary glaucoma", "hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "open-angle glaucoma", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature"]
---

# Naphazoline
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

## Naphazoline: From Ocular Redness (Decongestant Eye Drops) to Hypotrichosis Simplex of the Scalp
{: .text-alpha }

## One-Sentence Summary

Naphazoline is an alpha-adrenergic vasoconstrictor used in eye drops to reduce redness by narrowing swollen blood vessels in the eye.
The TxGNN model predicts it may be effective for **hypotrichosis simplex of the scalp**,
but there are **no clinical trials and no publications** supporting this prediction. It is a model output only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Temporary relief of eye redness (vasoconstrictor eye drops; the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-naphazoline-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Temporary relief of eye redness (vasoconstrictor eye drops; the authorisation record contains no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-naphazoline-1 -->

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of naphazoline as: Adrenergic receptor alpha agonist ([ChEMBL CHEMBL1706 (naphazoline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1706), CC BY-SA 3.0; accessed 2026-12-01.) Based on known pharmacology, naphazoline is a topical alpha-adrenergic agonist. It acts on alpha-1A, alpha-2A and alpha-2C adrenoceptors and narrows blood vessels, which is why it is used in decongestant eye drops.

On review, **the prediction is not biologically plausible**. Local vasoconstriction is not a recognised way to promote hair growth, and it could in theory reduce blood flow to hair follicles. Established hair-loss treatments act through different pathways: minoxidil (a vasodilator and potassium channel opener), finasteride, and JAK inhibitors.

The same pattern appears across the other top predictions: alopecia, alopecia areata, hypertrichosis (excess hair growth, the opposite direction) and several rare congenital syndromes. This suggests the high scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence or a true pharmacological effect. The score should be treated as a computational signal only.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for the predicted indication.

For context, the only publication retrieved for any of the top ten predictions relates to open-angle glaucoma (rank 8): [PMID 1295525](https://pubmed.ncbi.nlm.nih.gov/1295525/) (1992, Aust N Z J Ophthalmol). It examined topical corticosteroids after argon laser trabeculoplasty, not naphazoline, so it provides no support for naphazoline use.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1104020R0AAAAAA | Naphazoline 0.012% eye drops | Naphazoline hydrochloride |
| 1104020ABBBAAAA | Eye drew blue/clear | Hamamalis |
| 1104020ABAAAAAA | Hamamelis water 12.5% / Naphazoline 0.01% eye drops | Hamamalis |
| 1104020R0BBAAAA | Murine irritation & redness relief 0.012% eye drops | Naphazoline hydrochloride |
| 1104020ABBCAAAA | Optrex Bloodshot eye drops | Hamamalis |
| 1104020ABBCABAA | Optrex Red Eyes eye drops | Hamamalis |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text were not recorded in the data compiled for this report. Please check the current SmPC and BNF entry.

<!-- review:begin uk-lic-20261106-naphazoline-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient authorisation record for a witch hazel (hamamelis) and naphazoline eye drop product. Dosage form and indication text were not recorded in the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-naphazoline-1 -->

---

<!-- review:begin uk-lf-20261225-naphazoline-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Naphazoline the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Eye | 6 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Optrex | 2 |
| BNF product | Naphazoline hydrochloride | 1 |
| BNF product | Eye dew | 1 |
| BNF product | Hamamalis (Eye) | 1 |
| BNF product | Murine | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-naphazoline-1 -->

## Safety Considerations

- **Contraindications and cautions (knowledge-graph-derived, not label text):** The TxGNN knowledge graph links naphazoline with caution in the following conditions: hypertension, cardiovascular and heart disease, hyperglycaemia, diabetes mellitus and diabetic ketoacidosis, angle-closure (closed-angle) glaucoma, hyperthyroidism (Graves' disease, thyrotoxicosis), and eye infections including conjunctivitis. These should be verified against the SmPC.
- **Receptor interactions:** Pharmacology data show activity at alpha-1A, alpha-2A and alpha-2C adrenoceptors in humans. No drug-drug interactions with a graded severity level were identified.
- **Relevance to predicted uses:** Sympathomimetic mydriasis may risk angle closure in susceptible eyes, so use in glaucoma is a concern rather than a benefit.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5). There are no trials or relevant publications, and the mechanism (local vasoconstriction) does not plausibly support hair growth and may be counterproductive.

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis linking alpha-adrenergic agonism to follicle biology, supported by preclinical data
- Mechanism of action data and the product's SmPC (indication, dosage form, warnings and contraindications), which are missing from the data compiled
- Confirmation of route compatibility, since the licensed product is an ophthalmic preparation and the predicted use would be on the scalp
- Any clinical or observational evidence in hair disorders before further investment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient authorisation record for a witch hazel (hamamelis) and naphazoline eye drop product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Temporary relief of eye redness (vasoconstrictor eye drops; the authorisation record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available from the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1706 (naphazoline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1706) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

