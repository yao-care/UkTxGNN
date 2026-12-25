---
layout: default
title: Guaifenesin
parent: Model Prediction Only (L5)
nav_order: 321
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Guaifenesin"
predicted_indications: ["nasal cavity disease", "faucial diphtheria", "cervical disc degenerative disorder", "papillary conjunctivitis"]
description: "Guaifenesin: predicted new indication Nasal cavity disease (evidence level L5). In the UK: 59 NHSBSA BNF presentation codes"
---

# Guaifenesin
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

## Guaifenesin: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Guaifenesin is an expectorant that thins and loosens airway mucus, originally used for conditions such as the common cold, rhinitis and pharyngitis.
The TxGNN model predicts it may be effective for **nasal cavity disease**, but there are **no registered clinical trials** and only **1 publication** (a 2002 review on respiratory allergies in voice users) that touches on this direction. The evidence is weak.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 (model prediction with no actual studies of guaifenesin for this indication; the single review only mentions guaifenesin within a decongestant combination) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (59 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 59 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of guaifenesin as: Unknown ([ChEMBL CHEMBL980 (guaifenesin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL980), CC BY-SA 3.0; accessed 2026-11-19.) Based on general pharmacology, guaifenesin is an expectorant that thins and loosens airway mucus. Its efficacy as a symptomatic treatment in common cold and upper respiratory conditions is established, and mechanistically it may be applicable to disease of the nasal cavity.

The predicted indication overlaps with the drug's existing indications of rhinitis, nasopharyngitis and the common cold, all of which affect the upper airway. This anatomical and symptomatic closeness is the most likely reason for the high TxGNN score.

There are important limits. The only supporting article, a 2002 review on hidden respiratory allergies in voice users, discusses treatment strategies and mentions decongestants with guaifenesin as possibly useful. It does not test guaifenesin as a treatment for nasal cavity disease. "Nasal cavity disease" is also a broad category, so a specific condition would need to be defined before any evaluation.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12487405](https://pubmed.ncbi.nlm.nih.gov/12487405/) | 2002 | Review | Logopedics, Phoniatrics, Vocology | Treatment strategies for allergic voice patients. Antihistamines are generally avoided, decongestants with guaifenesin may be useful, and steroids are helpful in perennial allergic symptoms. Guaifenesin was not tested on its own. |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0309020G0AAABAB | Guaifenesin 100mg/5ml oral solution | Guaifenesin |
| 0309020G0AAAJAJ | Guaifenesin 33.33mg/5ml oral solution sugar free | Guaifenesin |
| 0309020G0AAALAL | Guaifenesin 50mg/5ml oral solution | Guaifenesin |
| 0309020G0AAANAN | Guaifenesin 50mg/5ml oral solution sugar free | Guaifenesin |
| 1002020L0AAACAC | Guaifenesin 600mg modified-release tablets | Guaifenesin |
| 0309020G0AAARAR | Guaifenesin 66.67mg/5ml oral solution | Guaifenesin |
| 0309020G0AAAEAE | Guaifenesin 66.67mg/5ml oral solution sugar free | Guaifenesin |
| 0309020G0AAAAAA | Guaifenesin powder | Guaifenesin |
| 0309020G0BJAFAG | Adult Meltus Chesty Cough with Decongestant oral solution | Guaifenesin |
| 0309020G0BJACAK | Adult Meltus Chesty Coughs Sugar & Colour Free oral solution | Guaifenesin |
| 0309020G0BJAEA0 | Adult Meltus for Chesty Coughs and Catarrh oral solution | Guaifenesin |
| 0309020G0BKAAAJ | Beechams Veno's for Kids Chesty Cough 33.33mg/5ml syrup | Guaifenesin |
| 0309020G0BTAAAB | Bell's Mucus Cough 100mg/5ml oral solution | Guaifenesin |
| 0309020G0BNACAP | Benylin Chesty Coughs Non-Drowsy oral solution | Guaifenesin |
| 0309020G0BNABAM | Benylin Chesty Coughs oral solution 5ml sachets | Guaifenesin |
| 0309020G0BNADAN | Benylin Children's Chesty Coughs 50mg/5ml oral solution | Guaifenesin |
| 0309020G0BNAAA0 | Benylin Children's Chesty Coughs 50mg/5ml soln 5ml sachets | Guaifenesin |
| 0309020G0BNAHAB | Benylin Mucus Cough Max Honey & Lemon Flavour 100mg/5ml syr | Guaifenesin |
| 0309020G0BNAGAB | Benylin Mucus Cough Max Menthol 100mg/5ml oral solution | Guaifenesin |
| 0309020G0BNAFAG | Benylin Mucus Cough Plus Decongestant syrup | Guaifenesin |

Showing 20 of 59 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-guaifenesin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Guaifenesin the data hold 59 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 58 |
| BNF chapter | Musculoskeletal and Joint Diseases | 1 |
| Single ingredient or combination | Combination product | 51 |
| Single ingredient or combination | Single ingredient | 8 |
| BNF product | Guaifenesin (Expectorant/Demulcents) | 15 |
| BNF product | Benylin (Guaifenesin) | 8 |
| BNF product | Meltus (Expectorant/Demulcents) | 6 |
| BNF product | Boots (Guaifenesin) | 6 |
| BNF product | Lemsip (Guaifenesin) | 4 |
| BNF product | Lloydspharmacy (Guaifenasin) | 3 |
| BNF product | 14 further value(s) | 17 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 59 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-guaifenesin-1 -->

## Safety Considerations

The data compiled for this report contain no label-based warnings, contraindications or interaction data for guaifenesin. The knowledge graph does list a large number of disease associations flagged as contraindications. These come from graph edges rather than product label text, so they should not be treated as confirmed label contraindications. They include:

- **Cardiovascular and metabolic:** hypertension, hypothyroidism, adrenocortical insufficiency (Addison disease)
- **Hepatic and renal:** liver failure, liver disease, cirrhosis, kidney disease
- **Respiratory:** chronic obstructive pulmonary disease
- **Gastrointestinal:** gastric ulcer, peptic ulcer disease, inflammatory bowel disease, pancreatitis, gallbladder disease
- **Neuropsychiatric:** epilepsy, insomnia, anxiety disorder, psychotic disorder
- **Other:** porphyria, thrombocytopenia

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but no clinical trials exist, and the one supporting article is a 2002 review that does not test guaifenesin for nasal cavity disease. Mechanism-of-action data and label safety data are also missing, so the prediction cannot yet be advanced.

**Other predictions of note:**
- **Acute laryngopharyngitis** (0.9998) is plausible because it is close to the existing pharyngitis indication, but it has no supporting evidence.
- **Faucial diphtheria** (0.9954) lacks a plausible mechanism, because it needs antitoxin and antibiotics, and the score likely reflects network proximity only.
- Predictions for cervical disc degenerative disorder and papillary conjunctivitis have no evidence and no plausible mechanism. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**To proceed, the following is needed:**
- Mechanism of action data for guaifenesin
- Label warnings, contraindications and interaction data from the SmPC and BNF
- A defined target condition within "nasal cavity disease", followed by a systematic literature search
- Controlled clinical studies of guaifenesin alone, as opposed to in combination products
- Approved indication text and dosage form details for the UK products

<!-- review:begin uk-lic-20261124c-guaifenesin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage form details for the UK licence" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-guaifenesin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL980 (guaifenesin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL980) |
| 2026-11-24 | Corrected: "Approved indication text and dosage form details for the UK licence" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 59 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

