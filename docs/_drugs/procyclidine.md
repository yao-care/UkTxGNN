---
layout: default
title: Procyclidine
parent: Model Prediction Only (L5)
nav_order: 522
drugbank_id: DB00387
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Procyclidine: predicted new indication Rasmussen subacute encephalitis (evidence level L5). Approved use: Parkinson's disease and related parkinsonian and dystonic disorders"
monitor_inn: "Procyclidine"
predicted_indications: ["Rasmussen subacute encephalitis", "myelitis", "PLA2G6-associated neurodegeneration", "attention deficit-hyperactivity disorder", "faciodigitogenital syndrome", "transaldolase deficiency", "progressive supranuclear palsy-corticobasal syndrome", "paralysis agitans, juvenile, of Hunt", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "fructose-1,6-bisphosphatase deficiency"]
---

# Procyclidine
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

## Procyclidine: From Parkinson's Disease to Rasmussen Subacute Encephalitis
{: .text-alpha }

## One-Sentence Summary

Procyclidine is an anticholinergic (muscarinic antagonist) medicine, originally used to treat Parkinson's disease and related movement disorders such as dystonia.
The TxGNN model predicts it may be effective for **Rasmussen subacute encephalitis**, but **no clinical trials and no publications** were found in the data compiled for this report, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Parkinson's disease and related parkinsonian and dystonic disorders (from the knowledge graph; no indication text is recorded on the UK BNF prescribing code data) |
| Predicted New Indication | Rasmussen subacute encephalitis |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 (model prediction only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (13 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 13 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-procyclidine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Parkinson's disease and related parkinsonian and dystonic disorders (from the knowledge graph; no indication text is recorded on the UK authorisation data)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-procyclidine-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of procyclidine as: Muscarinic acetylcholine receptor M1 antagonist ([ChEMBL CHEMBL1761 (procyclidine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1761), CC BY-SA 3.0; accessed 2026-12-01.) Based on its drug class, procyclidine is a muscarinic antagonist. It is used in parkinsonism and dystonia to restore the balance between cholinergic and dopaminergic signalling in the basal ganglia.

Rasmussen encephalitis is a different kind of condition. It is a chronic, immune-mediated, T-cell-driven inflammation of one brain hemisphere, causing focal seizures and progressive atrophy. Blocking muscarinic receptors does not address this inflammation. The very high score of 0.9974 comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

At most, an anticholinergic might relieve secondary movement symptoms. The mechanistic case is therefore weak.

### Other Predicted Indications

The model produced nine further predictions. None has trial or literature support in the compiled data, and all are currently recommended as Hold.

| Rank | Predicted Indication | Score | Comment |
|---|---|---|---|
| 2 | Myelitis | 0.9965 | Anticholinergics could at most ease secondary spasticity or dystonia; inflammation is not addressed |
| 3 | PLA2G6-associated neurodegeneration | 0.9963 | Symptomatic overlap with dystonia-parkinsonism only; not disease-modifying |
| 4 | Attention deficit-hyperactivity disorder | 0.9963 | Mechanistic direction questionable, as anticholinergics may impair cognition and attention |
| 5 | Faciodigitogenital syndrome | 0.9945 | No plausible mechanistic link; the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence |
| 6 | Transaldolase deficiency | 0.9942 | No recognised link to anticholinergic activity |
| 7 | Progressive supranuclear palsy-corticobasal syndrome | 0.9942 | Related to parkinsonism, but limited benefit and added cognitive risk in older patients |
| 8 | Juvenile paralysis agitans (of Hunt) | 0.9937 | Historical term for juvenile parkinsonism; largely redundant with existing indications (L4) |
| 9 | Perisylvian polymicrogyria with cerebellar hypoplasia and arthrogryposis | 0.9934 | Structural developmental disorder; no plausible role |
| 10 | Fructose-1,6-bisphosphatase deficiency | 0.9934 | No mechanistic relationship evident |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0409020S0AAAMAM | Procyclidine 10mg tablets | Procyclidine hydrochloride |
| 0409020S0AAACAC | Procyclidine 10mg/2ml solution for injection ampoules | Procyclidine hydrochloride |
| 0409020S0AAALAL | Procyclidine 2.5mg tablets | Procyclidine hydrochloride |
| 0409020S0AAAKAK | Procyclidine 2.5mg/5ml oral liquid | Procyclidine hydrochloride |
| 0409020S0AAAGAG | Procyclidine 2.5mg/5ml oral solution sugar free | Procyclidine hydrochloride |
| 0409020S0AAAEAE | Procyclidine 5mg tablets | Procyclidine hydrochloride |
| 0409020S0AAAJAJ | Procyclidine 5mg/5ml oral liquid | Procyclidine hydrochloride |
| 0409020S0AAAHAH | Procyclidine 5mg/5ml oral solution sugar free | Procyclidine hydrochloride |
| 0409020S0BBAAAG | Arpicolin 2.5mg/5ml oral solution | Procyclidine hydrochloride |
| 0409020S0BBABAH | Arpicolin 5mg/5ml oral solution | Procyclidine hydrochloride |
| 0409020S0BCABAC | Kemadrin 10mg/2ml solution for injection ampoules | Procyclidine hydrochloride |
| 0409020S0BCAAAE | Kemadrin 5mg tablets | Procyclidine hydrochloride |
| 0409020S0BDAAAE | Muscinil 5mg tablets | Procyclidine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above is a classification-style code, not a standard PL number, and no manufacturer or indication text is recorded. Please check the current MHRA-authorised products, the SmPC and the BNF (Chapter 4, Central nervous system: drugs used in parkinsonism and related disorders) for the licensed indications. No NICE appraisal information was available in the compiled data.

<!-- review:begin uk-lf-20261225-procyclidine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Procyclidine the data hold 13 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 13 |
| Single ingredient or combination | Single ingredient | 8 |
| Single ingredient or combination | Combination product | 5 |
| BNF product | Procyclidine hydrochloride | 8 |
| BNF product | Arpicolin | 2 |
| BNF product | Kemadrin | 2 |
| BNF product | Muscinil | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 13 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-procyclidine-1 -->

## Safety Considerations

Label-based warnings and contraindications were not available in the compiled data. The knowledge graph does, however, link procyclidine to contraindications in the following conditions. These are consistent with the known effects of anticholinergics, but they are not taken from label text.

- **Contraindication-linked conditions (knowledge graph):**
  - Eye: angle-closure glaucoma
  - Gastrointestinal: paralytic ileus, intestinal obstruction, pyloric stenosis, achalasia and megaoesophagus, hiatus hernia, ulcerative colitis and inflammatory bowel disease, toxic megacolon, gastric ulcer
  - Genitourinary: benign prostatic hyperplasia, bladder neck obstruction
  - Neuromuscular: myasthenia gravis
  - Cardiovascular and endocrine: hypertension, coronary artery disease, hyperthyroidism
  - Organ disease: kidney, liver and gallbladder disease
- **Drug interactions:** 70 interactions were identified. The main ones from the first 20 reviewed are below.
  - **Major:** potassium chloride and potassium citrate.
  - **Moderate:** other antimuscarinic agents (hyoscyamine, atropine, glycopyrronium, dicyclomine, trospium, mepenzolate, methscopolamine, clidinium), opioids and related agents (morphine, opium, loperamide, eluxadoline), cannabinoids (dronabinol, nabilone), metoclopramide and pramlintide.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, Rasmussen encephalitis, has no trial or literature support (L5). The proposed mechanism does not address the underlying immune-mediated inflammation. The anticholinergic safety profile (cognitive effects, and the many conditions in which it should be avoided) adds caution.

**To proceed, the following is needed:**
- Mechanism of action data to allow a proper mechanistic analysis
- Any preclinical or clinical evidence linking muscarinic antagonism to Rasmussen encephalitis
- Label-based warnings and contraindications from the current SmPC and BNF
- Confirmation of the licensed indication and product details for the UK products
- If the project is redirected, consider the symptomatic movement-disorder predictions (e.g. PLA2G6-associated neurodegeneration, atypical parkinsonism) for focused literature review, bearing in mind their limited disease-modifying potential

<!-- review:begin uk-lic-20261124c-procyclidine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the licensed indication and product details for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-procyclidine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Parkinson's disease and related parkinsonian and dystonic disorders (from the knowledge graph; no indication text is recorded on the UK authorisation data) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the licensed indication and product details for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1761 (procyclidine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1761) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 13 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

