---
layout: default
title: Tetracycline
parent: Model Prediction Only (L5)
nav_order: 610
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-20
monitor_inn: "Tetracycline"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "chronic ethmoidal sinusitis", "chronic rhinosinusitis", "paranasal sinus neoplasm (disease)"]
description: "Tetracycline: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Tetracycline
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

## Tetracycline: Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Tetracycline is a broad-spectrum antibiotic, originally used for infections such as urinary tract infection, bronchitis, acne, gonorrhoea and conjunctivitis.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis** (top-ranked prediction), although the best-supported of the four predicted indications is **chronic rhinosinusitis**.
Across the predictions there are **no registered clinical trials** for tetracycline itself, and the supporting literature is indirect (mostly case reports, microbiology studies and class-level reviews).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 (literature is indirect; no tetracycline-specific trials) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

Other predictions evaluated:

| Predicted Indication | TxGNN Score | Evidence Level | Recommendation |
|------|------|------|------|
| Punctate epithelial keratoconjunctivitis | 0.9958 | L5 | Hold |
| Chronic ethmoidal sinusitis | 0.9915 | L5 | Hold |
| Chronic rhinosinusitis | 0.9915 | L5 | Research question |
| Paranasal sinus neoplasm | 0.9910 | L5 | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of tetracycline as: Bacterial 70S ribosome inhibitor ([ChEMBL CHEMBL1440 (tetracycline): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1440), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, tetracycline is a broad-spectrum antibiotic with proven efficacy in several infections, including conjunctivitis, and it may be mechanistically applicable to the predicted eye and sinus conditions.

**Punctate epithelial keratoconjunctivitis.** Tetracycline is active against *Chlamydia trachomatis*, a recognised cause of follicular conjunctivitis that can be followed by superficial punctate keratitis. Tetracyclines also have anti-inflammatory and matrix metalloproteinase (MMP)-inhibiting properties that may help ocular surface inflammation. The link is indirect, however: the only paper is a 1992 case report of keratitis persisting *after* chlamydial conjunctivitis had resolved, and it does not test tetracycline as a treatment for the keratitis.

**Chronic rhinosinusitis (CRS) and chronic ethmoidal sinusitis.** Tetracycline-class drugs cover common sinus pathogens and have immunomodulatory effects relevant to mucosal inflammation. The CRS evidence concerns doxycycline and omadacycline rather than tetracycline itself, so it supports the class only. For ethmoidal sinusitis, the sole paper is a 2006 susceptibility study with no clinical outcomes.

**Paranasal sinus neoplasm.** No trials or literature were found. The prediction likely reflects network proximity to sinus diseases rather than a true anti-tumour mechanism, and it is not credible without independent evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for any of the predicted indications.

---

## Literature Evidence

Publications are shown for the most-supported predictions.

**Chronic rhinosinusitis**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35919933](https://pubmed.ncbi.nlm.nih.gov/35919933/) | 2023 | Systematic review/meta-analysis | J Laryngol Otol | Evaluates the role of doxycycline in CRS (doxycycline, not tetracycline) |
| [27113482](https://pubmed.ncbi.nlm.nih.gov/27113482/) | 2016 | Cochrane systematic review | Cochrane Database Syst Rev | Systemic and topical antibiotics in CRS; evidence limited and of low certainty |
| [32278453](https://pubmed.ncbi.nlm.nih.gov/32278453/) | 2020 | Review | Immunol Allergy Clin North Am | Macrolides and doxycycline as adjuncts in recalcitrant CRS through immunomodulatory effects, including MMP inhibition |
| [42382267](https://pubmed.ncbi.nlm.nih.gov/42382267/) | 2026 | Case series | IDCases | Omadacycline used in CRS and recurrent acute rhinosinusitis |
| [31490466](https://pubmed.ncbi.nlm.nih.gov/31490466/) | 2019 | Retrospective cohort | Rhinology | Antibiotic prescribing in CRS in England and Wales primary care |
| [18646442](https://pubmed.ncbi.nlm.nih.gov/18646442/) | 2008 | Resistance trend study | Ann Otol Rhinol Laryngol | Trends in antimicrobial resistance in CRS |
| [34898473](https://pubmed.ncbi.nlm.nih.gov/34898473/) | 2022 | Microbiological study | Acta Microbiol Immunol Hung | Multidrug-resistant coagulase-negative staphylococci isolated from CRS (Poland) |

**Punctate epithelial keratoconjunctivitis**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1424659](https://pubmed.ncbi.nlm.nih.gov/1424659/) | 1992 | Case report | Cornea | Two cases of punctate epithelial keratitis after chlamydial follicular conjunctivitis treated with oral tetracycline or doxycycline |

**Chronic ethmoidal sinusitis**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16763410](https://pubmed.ncbi.nlm.nih.gov/16763410/) | 2006 | In vitro susceptibility study | Kulak Burun Bogaz Ihtis Derg | Antibiotic sensitivities of streptococci from maxillary and ethmoid sinuses; no clinical outcomes |

---

<!-- review:begin uk-lt-20261225-tetracycline-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tetracycline as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00669955](https://clinicaltrials.gov/study/NCT00669955) | Efficacy and Safety of Quadruple Therapy in Eradication of H. Pylori: A Comparison to Triple Therapy | Phase 3 | Completed | 440 | Dr. I. Orpen | 2008-06 – 2009-08 |
| [NCT00003151](https://clinicaltrials.gov/study/NCT00003151) | Antibiotic Therapy in Treating Patients With Low Grade Gastric Lymphoma | Phase 2 | Completed | 96 | Royal United Hospital · University Birmingham N.H.S. Trust · Royal Free Hospital and 19 more site(s) | 1997-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-tetracycline-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501030V0AAARAR | Tetracycline 125mg/5ml oral solution | Tetracycline |
| 0501030V0AAAAAA | Tetracycline 250mg capsules | Tetracycline |
| 0501030V0AAAFAF | Tetracycline 250mg tablets | Tetracycline |
| 0501030V0BBAAAA | Achromycin 250mg capsules | Tetracycline |
| 1306010W0AAAAAA | Tetracycline 2.2mg/ml topical solution | Tetracycline hydrochloride |
| 1306010W0BBAAAA | Topicycline 2.2mg/ml topical solution | Tetracycline hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification is section 5.1.3 (tetracyclines). The data compiled for this report did not include a PL number or indication text; please verify against the MHRA product listing and the SmPC.

---

<!-- review:begin uk-lf-20261225-tetracycline-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tetracycline the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 4 |
| BNF chapter | Skin | 2 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Tetracycline (Systemic) | 3 |
| BNF product | Achromycin (Systemic) | 1 |
| BNF product | Tetracycline (Acne) | 1 |
| BNF product | Topicycline | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tetracycline-1 -->

## Safety Considerations

**Contraindications and conditions of concern** (not taken from label text, so confirm against the SmPC): liver failure and liver disease, kidney disease, kidney failure, uraemia and glomerulonephritis, epilepsy, diabetes and diabetic ketoacidosis, neutropenia and agranulocytosis, blood coagulation disorders, *Clostridium difficile* colitis, G6PD deficiency, peripheral neuropathy, respiratory failure, atrioventricular block and atrial fibrillation, gout, and others.

**Drug Interactions** (100 interactions recorded; examples shown):
- **Major:** isotretinoin, acitretin, aminolevulinic acid
- **Moderate:** ethinylestradiol, amoxicillin, ampicillin, aminophylline, atovaquone, aluminium hydroxide, bismuth subcitrate potassium, sodium citrate, atracurium
- **Minor:** acetazolamide, hydrochlorothiazide, amiloride

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All four predictions rest on indirect evidence (L4 or L5) and no tetracycline-specific trials exist. Chronic rhinosinusitis has the strongest class-level support, via doxycycline, and is worth pursuing as a research question, but the Cochrane review rates antibiotic evidence in CRS as low certainty and resistance and stewardship concerns apply. The sinus neoplasm prediction is not credible on current data.

**To proceed, the following is needed:**
- Tetracycline-specific clinical evidence, for example a trial or comparative analysis against doxycycline in CRS
- Mechanism of action data
- Authorisation details (PL number, indication text, dosage form) and SmPC-based warnings and contraindications
- For the ocular indication, studies evaluating tetracycline as a treatment, not only a description of post-infection keratitis
- A stewardship and antimicrobial resistance assessment for long-term or repeated use in chronic conditions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1440 (tetracycline): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1440) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

