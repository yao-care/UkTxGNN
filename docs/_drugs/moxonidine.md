---
layout: default
title: Moxonidine
parent: Model Prediction Only (L5)
nav_order: 426
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Moxonidine"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "alopecia", "malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome", "primary hereditary glaucoma"]
description: "Moxonidine: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). In the UK: 9 NHSBSA BNF presentation codes"
---

# Moxonidine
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

## Moxonidine: Hypotrichosis simplex of the scalp
{: .text-alpha }

## One-Sentence Summary

Moxonidine is a centrally acting antihypertensive, originally used to treat hypertension.
The TxGNN model predicts it may be effective for **hypotrichosis simplex of the scalp**,
but **no clinical trials and no relevant publications** currently support this direction. It is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of moxonidine as: Nischarin agonist ([ChEMBL CHEMBL19236 (moxonidine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL19236), CC BY-SA 3.0; accessed 2026-11-19.) Based on general pharmacology, moxonidine is an imidazoline I1 / alpha-2 adrenergic agonist that lowers sympathetic outflow, and it is used to lower blood pressure. Pharmacology records also list it as binding the alpha-2A, alpha-2B and alpha-2C adrenoceptors.

The link between this mechanism and scalp hair loss is **speculative**. One could imagine a role for vascular or neurogenic modulation of the hair follicle, but nothing in the supplied data supports it. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so it should not be read as evidence of benefit.

The other top-ranked predictions are also unsupported by clinical data:

- **Other hair disorders** (congenital hypotrichosis milia, diffuse alopecia areata, alopecia): no trials. Alopecia areata is an immune-mediated condition with no established link to sympatholytic action.
- **Hypertension-related conditions** (malignant hypertensive renal disease, malignant renovascular hypertension): these are mechanistically closer to the original indication, but they are hypertensive emergencies usually managed with rapid-acting parenteral agents. They are classed as research questions only.
- **Pulmonary hypertension and other rare conditions** (pulmonary hypertension variants, Braddock syndrome, primary hereditary glaucoma): no supporting evidence. The scores for the pulmonary hypertension entries likely reflect the shared "hypertension" term. Glaucoma has a class-level rationale only, since other alpha-2 agonists lower intraocular pressure.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no relevant literature is available for hypotrichosis simplex of the scalp.

For the related prediction "alopecia", one publication was retrieved: [40007390](https://pubmed.ncbi.nlm.nih.gov/40007390/) (2024, case report, Georgian Medical News), describing Graham-Little-Piccardi-Lasseur syndrome, a variant of lichen planopilaris. It does not appear to involve moxonidine and is likely a spurious retrieval, so it is not evidence of efficacy.

<!-- review:begin uk-lt-20261225-moxonidine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Moxonidine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00518479](https://clinicaltrials.gov/study/NCT00518479) | Pathophysiological Mechanisms of Hypertensive LVH:Optimising Regression | N/A | Completed | 42 | Leeds Teaching Hospital NHS Trust | 2003-09 – 2004-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-moxonidine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205020M0AAAAAA | Moxonidine 200microgram tablets | Moxonidine |
| 0205020M0AAACAC | Moxonidine 300microgram tablets | Moxonidine |
| 0205020M0AAABAB | Moxonidine 400microgram tablets | Moxonidine |
| 0205020M0BBADAA | Physiotens 200microgram tablets (Actavis) | Moxonidine |
| 0205020M0BBAAAA | Physiotens 200microgram tablets (Mylan) | Moxonidine |
| 0205020M0BBAFAC | Physiotens 300microgram tablets (Actavis) | Moxonidine |
| 0205020M0BBACAC | Physiotens 300microgram tablets (Mylan) | Moxonidine |
| 0205020M0BBAEAB | Physiotens 400microgram tablets (Actavis) | Moxonidine |
| 0205020M0BBABAB | Physiotens 400microgram tablets (Mylan) | Moxonidine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers. MHRA licence details should be checked in the MHRA register.

<!-- review:begin uk-lic-20261106-moxonidine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "It should be verified against the MHRA register. The record contains no dosage form, manufacturer or approved indication text." Removed: it conflicted with the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-moxonidine-1 -->

<!-- review:begin uk-lic-20261124d-moxonidine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation number above is the identifier in the compiled record and is not in the standard MHRA "PL" format." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-moxonidine-1 -->

<!-- review:begin uk-lf-20261225-moxonidine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Moxonidine the data hold 9 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 9 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Physiotens | 6 |
| BNF product | Moxonidine | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 9 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-moxonidine-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

The only interaction data compiled are pharmacological target records (alpha-2A, alpha-2B and alpha-2C adrenoceptors). They are not drug-drug interactions, and no clinical interaction information is available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials or relevant publications, and the proposed mechanistic link to scalp hair biology is speculative. Evidence is at the lowest level (L5).

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a credible hypothesis linking alpha-2 / I1-imidazoline signalling to hair follicle biology
- Preclinical studies (for example follicle culture or animal models) to test the hypothesis
- A systematic literature search to identify any moxonidine-specific hair or scalp data
- The SmPC and BNF warnings and contraindications, which are currently missing, before any safety screening
- Review of whether a systemic antihypertensive is appropriate for a non-life-threatening cosmetic or dermatological condition, including the route of administration (for example topical delivery)
- If a hypertension-related prediction is of interest, a separate assessment of its clinical positioning against standard emergency treatments

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record contains no dosage form, manufacturer or approved indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL19236 (moxonidine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL19236) |
| 2026-11-24 | Corrected: "The authorisation number above is the identifier in the compiled record and is not in the standard MHRA "PL" format." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 9 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

