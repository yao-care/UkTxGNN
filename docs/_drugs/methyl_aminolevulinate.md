---
layout: default
title: Methyl Aminolevulinate
parent: Model Prediction Only (L5)
nav_order: 402
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-25
monitor_inn: "methyl aminolevulinate"
predicted_indications: ["hereditary hemochromatosis", "seborrheic keratosis", "acne (disease)", "vulvar inverted follicular keratosis", "psoriasis", "common wart", "drug-induced osteoporosis", "pityriasis lichenoides", "Wilson disease", "iron metabolism disease"]
description: "Methyl Aminolevulinate: predicted new indication Hereditary hemochromatosis (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Methyl Aminolevulinate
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

## Methyl Aminolevulinate: Hereditary hemochromatosis
{: .text-alpha }

## One-Sentence Summary

Methyl aminolevulinate (MAL) is a topical photosensitiser prodrug used in photodynamic therapy (PDT) of the skin, listed in the UK BNF prescribing codes as Metvix cream 16%.
The TxGNN model's top-ranked prediction was hereditary haemochromatosis, but that prediction has no supporting evidence. The best-supported candidate is **acne (disease)**, which has **2 completed Phase 2 trials** and **8 publications**, mostly reviews.
This report therefore focuses on acne and briefly compares the other predictions.

<!-- review:begin uk-lic-20261125-methyl_aminolevulinate-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Methyl aminolevulinate (MAL) is a topical photosensitiser prodrug used in photodynamic therapy (PDT) of the skin, marketed in the UK as Metvix cream 16%." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-methyl_aminolevulinate-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hereditary hemochromatosis |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 (acne) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold for hereditary haemochromatosis; Proceed with Guardrails (research question only) for acne |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of methyl aminolevulinate as: DNA inhibitor ([ChEMBL CHEMBL1201093 (methyl aminolevulinate hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201093), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, MAL is a prodrug that is converted to protoporphyrin IX (PpIX) through the haem biosynthesis pathway. After illumination with red light, PpIX generates reactive oxygen species that destroy the target cells.

For acne, MAL is taken up by sebaceous glands and *Cutibacterium acnes*, where it is converted to PpIX. Light activation may reduce sebaceous gland activity and bacterial load. This is a plausible extension of MAL-PDT from hyperproliferative skin lesions to a pilosebaceous disease.

Several other predictions (psoriasis, common wart) have a similar rationale. Others lack one. Hereditary haemochromatosis, Wilson disease, iron metabolism disease and drug-induced osteoporosis are systemic metabolic or bone conditions, and a topical photodynamic agent has no plausible role in them.

---

## Clinical Trial Evidence

Trials for acne:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00594425](https://clinicaltrials.gov/study/NCT00594425) | Phase 2 | Completed | 150 | MAL-PDT in moderate to severe facial acne vulgaris. Open-label dose-escalation phase followed by a blinded, randomised, vehicle-controlled dose-response phase. Results were not provided. |
| [NCT00673933](https://clinicaltrials.gov/study/NCT00673933) | Phase 2 | Completed | 20 | Blinded, randomised, intra-individual, vehicle-controlled multicentre study of MAL-PDT in skin type V or VI with acne vulgaris. Results were not provided. |

No registered trials were found for the other predicted indications.

---

## Literature Evidence

Acne:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22949035](https://pubmed.ncbi.nlm.nih.gov/22949035/) | 2013 | Retrospective cohort | Photochem Photobiol Sci | Real-life off-label MAL-PDT in 20 Italian departments (inflammatory and aesthetic indications) |
| [38243786](https://pubmed.ncbi.nlm.nih.gov/38243786/) | 2024 | Review | J Cutan Med Surg | PDT is approved for actinic keratoses and low-risk non-melanoma skin cancers, with emerging indications |
| [15888131](https://pubmed.ncbi.nlm.nih.gov/15888131/) | 2005 | Review | Photodermatol Photoimmunol Photomed | PDT benefit is also evident in inflammatory dermatoses, including acne vulgaris |
| [20944910](https://pubmed.ncbi.nlm.nih.gov/20944910/) | 2010 | Review | An Bras Dermatol | MAL is approved for actinic keratosis, basal cell carcinoma and Bowen's disease |
| [23986167](https://pubmed.ncbi.nlm.nih.gov/23986167/) | 2013 | Review | J Drugs Dermatol | MAL-PDT has efficacy similar to ALA-PDT with a shorter incubation time |
| [16566733](https://pubmed.ncbi.nlm.nih.gov/16566733/) | 2006 | Review | J Environ Pathol Toxicol Oncol | MAL is postulated to have the highest selectivity in topical PDT |
| [28809342](https://pubmed.ncbi.nlm.nih.gov/28809342/) | 2013 | Review | Materials (Basel) | Overview of dye sensitisers, including use in acne vulgaris |
| [17598868](https://pubmed.ncbi.nlm.nih.gov/17598868/) | 2007 | Case series | Photodermatol Photoimmunol Photomed | Seven patients with chronic folliculitis in acne-prone skin successfully treated with MAL-PDT |

Other predictions with some literature (reviews, retrospective analyses and case reports only; ALA-based and combination-technique studies confound attribution to MAL):
- **Common wart:** case reports and a 51-patient case series of recalcitrant warts treated with MAL-PDT ([19614904](https://pubmed.ncbi.nlm.nih.gov/19614904/), [31209587](https://pubmed.ncbi.nlm.nih.gov/31209587/)), a retrospective analysis ([22949076](https://pubmed.ncbi.nlm.nih.gov/22949076/)), and a randomised trial of PDT versus trichloroacetic acid in condylomata ([34333146](https://pubmed.ncbi.nlm.nih.gov/34333146/)).
- **Psoriasis:** reviews and a retrospective off-label analysis ([22949035](https://pubmed.ncbi.nlm.nih.gov/22949035/)). No MAL-specific efficacy has been established.

---

<!-- review:begin uk-lt-20261225-methyl_aminolevulinate-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Methyl Aminolevulinate as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00469417](https://clinicaltrials.gov/study/NCT00469417) | Metvix Photodynamic Therapy (PDT) Versus Cryotherapy in Participants With Primary Superficial Basal Cell Carcinoma | Phase 3 | Completed | 120 | University of Wales · Ninewells Hospital · Falkirk and District Royal Infirmary and 1 more site(s) | 1999-10-18 – 2005-04 |
| [NCT00437320](https://clinicaltrials.gov/study/NCT00437320) | Comparison of Metvix Photodynamic Therapy (PDT) With Its Vehicle in the Treatment of Photoaged Skin | Phase 2 | Completed | 32 | Whittington Hospital · University of Manchester-Hope Hospital | 2007-04-18 – 2008-09-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-methyl_aminolevulinate-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1308010X0AAAAAA | Methyl aminolevulinate 16% cream | Methyl-5-aminolevulinate |
| 1308010X0BBAAAA | Metvix 16% cream | Methyl-5-aminolevulinate |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text were not available in the compiled data. Please check the current MHRA record, the SmPC and the BNF.

<!-- review:begin uk-lic-20261106-methyl_aminolevulinate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid single-ingredient products. Dosage form and indication text were not available in the compiled data." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-methyl_aminolevulinate-1 -->

---

<!-- review:begin uk-lf-20261225-methyl_aminolevulinate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Methyl Aminolevulinate the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Methyl-5-aminolevulinate | 1 |
| BNF product | Metvix | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-methyl_aminolevulinate-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from drug-disease edges, not label text): photosensitivity disease and photoparoxysmal response.
- **Drug Interactions:** no interactions were found in the compiled data.

Please refer to the SmPC and BNF for full warnings and contraindications. Trial outcome data on adverse events such as pain and erythema were not provided. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold for hereditary haemochromatosis and the other systemic predictions; Proceed with Guardrails (research question only) for acne**

**Rationale:**
- Hereditary haemochromatosis ranks highest on score but has no trials or literature, and a topical PDT agent is not a plausible systemic therapy. It should be held.
- Acne has two completed Phase 2 trials, but no results, no Phase 3 confirmation, and mostly review-level literature. It is a credible research question rather than a ready-to-adopt indication.

**To proceed, the following is needed:**
- Published results (efficacy and adverse events) from NCT00594425 and NCT00673933
- Phase 3 or other confirmatory randomised evidence in acne
- The licensed indication, dosage form and label safety information from the SmPC and BNF
- Mechanism of action data for MAL
- A review of the photosensitivity contraindication signals in the intended population
- Further evidence before pursuing common wart or psoriasis, which currently rest on case reports, retrospective analyses and reviews

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Methyl aminolevulinate (MAL) is a topical photosensitiser prodrug used in photodynamic therapy (PDT) of the skin, marketed in the UK as Metvix cream 16%." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1201093 (methyl aminolevulinate hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201093) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

