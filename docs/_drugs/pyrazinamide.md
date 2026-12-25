---
layout: default
title: Pyrazinamide
parent: Model Prediction Only (L5)
nav_order: 529
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Pyrazinamide: predicted new indication Infectious otitis media (evidence level L5). Approved use: Pulmonary tuberculosis, meningeal tuberculosis, tuberculous meningitis"
monitor_inn: "Pyrazinamide"
predicted_indications: ["infectious otitis media", "middle ear disease", "otosalpingitis", "chronic otitis media", "suppurative otitis media", "non-suppurative otitis media", "middle ear cholesterol granuloma", "allergic otitis media", "Lyme disease", "infectious otitis interna"]
---

# Pyrazinamide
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

## Pyrazinamide: From Tuberculosis to Infectious Otitis Media
{: .text-alpha }

## One-Sentence Summary

Pyrazinamide is an antimycobacterial drug originally used to treat pulmonary and meningeal tuberculosis.
The TxGNN model predicts it may be effective for **infectious otitis media**, but **no clinical trials and no publications** currently support this specific prediction. The literature found for related middle ear diagnoses consists of case reports of tuberculous otitis media, which fall under the existing TB indication.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pulmonary tuberculosis, meningeal tuberculosis, tuberculous meningitis (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Infectious otitis media |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (35 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 35 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-pyrazinamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Pulmonary tuberculosis, meningeal tuberculosis, tuberculous meningitis (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-pyrazinamide-1 -->

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of pyrazinamide as: Fatty acid synthase inhibitor; 70S ribosome inhibitor ([ChEMBL CHEMBL614 (pyrazinamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL614), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, pyrazinamide is an antimycobacterial agent used as part of multi-drug anti-tuberculosis regimens. Its activity depends on conversion to pyrazinoic acid by mycobacterial pyrazinamidase, a mechanism specific to *Mycobacterium tuberculosis*.

The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (tuberculosis-related infectious diseases and ear infections), not biological evidence. Common causes of bacterial otitis media (*Streptococcus pneumoniae*, *Haemophilus influenzae*, *Moraxella catarrhalis*) are not susceptible to pyrazinamide. The only plausible link is the rare tuberculous otitis media, which is already covered by the existing TB indication and is not true repurposing.

The other top-ranked predictions are all ear-related (middle ear disease, otosalpingitis, chronic, suppurative, non-suppurative and allergic otitis media, middle ear cholesterol granuloma, infectious otitis interna). Lyme disease is also predicted, but with no mechanistic support. None has a credible mechanism beyond tuberculous involvement.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No publications were found for infectious otitis media itself. The most relevant items come from closely related predicted diagnoses (middle ear disease, chronic and suppurative otitis media):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26785789](https://pubmed.ncbi.nlm.nih.gov/26785789/) | 2013 | Case report | Int J Mycobacteriol | Nasal and middle ear TB in a 55-year-old woman, treated for 9 months with rifampicin, isoniazid and pyrazinamide. No recurrence at one year. |
| [15168420](https://pubmed.ncbi.nlm.nih.gov/15168420/) | 2004 | Case report | Am J Kidney Dis | Tuberculous otitis media in a renal transplant recipient, after recurrent chronic otitis media was treated repeatedly with empiric antibiotics. |
| [41783873](https://pubmed.ncbi.nlm.nih.gov/41783873/) | 2026 | Case report | Cureus | Tuberculous otitis media presenting as otorrhoea; rare and often diagnosed late in low-prevalence regions. |
| [8011030](https://pubmed.ncbi.nlm.nih.gov/8011030/) | 1994 | Clinical observation | Laryngo-Rhino-Otologie | 12 patients with TB first found in the head and neck, including one with middle ear involvement. |
| [21439219](https://pubmed.ncbi.nlm.nih.gov/21439219/) | 2011 | Animal study (mouse) | J Am Assoc Lab Anim Sci | Torticollis in mice infected with *M. tuberculosis*, including those given pyrazinamide-containing regimens. Indirect relevance only. |

These reports describe pyrazinamide as one component of standard anti-TB therapy for tuberculosis at an unusual site. They do not show benefit in non-tuberculous otitis media.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501090N0AACHCH | Pyrazinamide 1.25g/5ml oral liquid | Pyrazinamide |
| 0501090N0AACECE | Pyrazinamide 1.4g/5ml oral liquid | Pyrazinamide |
| 0501090N0AABMBM | Pyrazinamide 1.5g/5ml oral liquid | Pyrazinamide |
| 0501090N0AABIBI | Pyrazinamide 100mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AACFCF | Pyrazinamide 105mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABHBH | Pyrazinamide 125mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABABA | Pyrazinamide 150mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AAA7A7 | Pyrazinamide 175mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABCBC | Pyrazinamide 1g/5ml oral liquid | Pyrazinamide |
| 0501090N0AABFBF | Pyrazinamide 200mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABKBK | Pyrazinamide 250mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABUBU | Pyrazinamide 275mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABJBJ | Pyrazinamide 300mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AACDCD | Pyrazinamide 312.5mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABEBE | Pyrazinamide 350mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABDBD | Pyrazinamide 375mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABTBT | Pyrazinamide 400mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABZBZ | Pyrazinamide 420mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AABRBR | Pyrazinamide 425mg/5ml oral liquid | Pyrazinamide |
| 0501090N0AACBCB | Pyrazinamide 430mg/5ml oral liquid | Pyrazinamide |

Showing 20 of 35 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code suggests section 5.1.9 (antituberculosis drugs). Please confirm the licensed indication and PL number against the MHRA record and SmPC.

<!-- review:begin uk-lic-20261106-pyrazinamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The single authorisation is a valid single-ingredient product. The BNF classification code suggests section 5.1.9 (antituberculosis drugs)." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-pyrazinamide-1 -->

---

<!-- review:begin uk-lf-20261225-pyrazinamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Pyrazinamide the data hold 35 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 35 |
| Single ingredient or combination | Single ingredient | 34 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Pyrazinamide | 34 |
| BNF product | Zinamide | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 35 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-pyrazinamide-1 -->

## Safety Considerations

- **Contraindications and risk conditions (not from label text):** liver failure, acute liver failure, liver disease, hepatitis, inherited porphyria, porphyrin metabolism disease, porphyria, gallbladder disease, diabetes mellitus, diabetic ketoacidosis, gout, peripheral nervous system disease, peripheral neuropathy, substance abuse/dependence, and slow acetylator status. These should be verified against the SmPC.
- **Drug Interactions:** 56 interactions were identified. Those rated Moderate are picosulfuric acid and naltrexone. Others, listed without a severity grade, include pantoprazole, omeprazole, lansoprazole, mesalazine, morphine, vancomycin, prednisone, prednisolone, amphotericin B, potassium chloride, sulfasalazine, ranitidine, famotidine, metronidazole, acetylsalicylic acid, glyburide, amoxicillin and streptomycin.

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no trials, no direct literature, and no plausible mechanism for common otitis media. The only supporting reports are case reports of tuberculous otitis media, which are already covered by the existing TB indication. Exposing patients to a hepatotoxic agent without a rationale is not justified.

**To proceed, the following is needed:**
- Microbiological evidence that a non-tuberculous otitis media pathogen is susceptible to pyrazinamide (currently none)
- Mechanism of action data and licensed indication text for the UK products
- Verified SmPC warnings and contraindications (the label-based safety data were unavailable)
- If of interest, clarify whether the aim is simply to support anti-TB therapy in confirmed tuberculous otitis media, which needs no new indication

<!-- review:begin uk-lic-20261124c-pyrazinamide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data and licensed indication text for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-pyrazinamide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The single authorisation is a valid single-ingredient product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL614 (pyrazinamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL614) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Pulmonary tuberculosis, meningeal tuberculosis, tuberculous meningitis (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Mechanism of action data and licensed indication text for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 35 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

