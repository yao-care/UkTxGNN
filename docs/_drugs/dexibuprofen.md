---
layout: default
title: Dexibuprofen
parent: Model Prediction Only (L5)
nav_order: 217
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
description: "Dexibuprofen: predicted new indication Brachydactyly-syndactyly syndrome (evidence level L5). Approved use: Rheumatoid arthritis, osteoarthritis, juvenile idiopathic arthritis…"
monitor_inn: "Dexibuprofen"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "pseudoachondroplasia", "WHIM syndrome"]
---

# Dexibuprofen
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Dexibuprofen: From Rheumatoid Arthritis and Osteoarthritis to Brachydactyly-Syndactyly Syndrome
{: .text-alpha }

## One-Sentence Summary

Dexibuprofen (the S-enantiomer of ibuprofen) is an NSAID originally used for arthritic and inflammatory conditions such as rheumatoid arthritis and osteoarthritis.
The TxGNN model's top-ranked prediction is **brachydactyly-syndactyly syndrome**, but there are **no clinical trials and no publications** supporting it.
The only prediction with any supporting literature in the data compiled for this report is **ankylosing spondylitis**, and that literature is general rather than disease-specific.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Rheumatoid arthritis, osteoarthritis, juvenile idiopathic arthritis, spondyloarthropathy and related conditions (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Brachydactyly-syndactyly syndrome (top-ranked) |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-dexibuprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Rheumatoid arthritis, osteoarthritis, juvenile idiopathic arthritis, spondyloarthropathy and related conditions (the UK authorisation record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-dexibuprofen-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of dexibuprofen as: Cyclooxygenase inhibitor ([ChEMBL CHEMBL175 (dexibuprofen): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL175), CC BY-SA 3.0; accessed 2026-11-19.) Based on known pharmacology, dexibuprofen is a cyclooxygenase (COX) inhibitor. It reduces prostaglandin-mediated inflammation and pain, and its efficacy in inflammatory and degenerative joint disease is established.

For the top-ranked prediction, there is **no credible mechanistic link**. Brachydactyly-syndactyly syndromes are congenital limb malformations of developmental genetic origin, which an NSAID would not be expected to modify. The high score is a computational output only, with no trials or literature behind it.

The same applies to most of the other top-ten predictions, which are rare genetic or developmental conditions:

| Predicted Condition | Score | Assessment |
|------|------|------|
| Brachydactyly-syndactyly syndrome | 0.9987 | No credible mechanism |
| Colobomatous microphthalmia-rhizomelic dysplasia syndrome | 0.9985 | No plausible mechanism |
| Acromesomelic dysplasia, Hunter-Thompson type | 0.9984 | Caused by GDF5 loss of function; no COX link |
| Brachyolmia-amelogenesis imperfecta syndrome | 0.9983 | No credible mechanism |
| Myosclerosis | 0.9982 | At most hypothetical symptomatic relief |
| Brachyolmia | 0.9980 | No COX link to genetic cause |
| Pseudoachondroplasia | 0.9974 | Possible symptomatic relief of secondary joint pain only; no disease-modifying rationale |
| WHIM syndrome | 0.9968 | CXCR4 gain-of-function; no COX link |

**Ankylosing spondylitis** is the one biologically plausible candidate. NSAIDs are first-line symptomatic therapy, and dexibuprofen is already used in related arthritic conditions, so this would be largely an extension within the labelled class. No dexibuprofen-specific trials in ankylosing spondylitis were identified.

## Clinical Trial Evidence

Currently no related clinical trials registered for the top-ranked prediction, or for any of the other nine predictions.

## Literature Evidence

No literature is available for the top-ranked prediction. The only supporting publications relate to ankylosing spondylitis (rank 9) and are general reviews rather than disease-specific studies:

<!-- review:begin uk-lic-20261106-dexibuprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report show one valid single-ingredient authorisation. Its dosage form and indication details are incomplete, and the number does not follow the usual MHRA PL format, so it should be verified against the MHRA register and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-dexibuprofen-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11771569](https://pubmed.ncbi.nlm.nih.gov/11771569/) | 2001 | Review | Clinical Rheumatology | Overview of dexibuprofen clinical data: eight GCP trials (1,463 patients), including double-blind comparisons with placebo, racemic ibuprofen and diclofenac, plus a tolerability meta-analysis |
| [9013382](https://pubmed.ncbi.nlm.nih.gov/9013382/) | 1996 | Review | Journal of Clinical Pharmacology | Reevaluation of double-blind randomised studies of dexibuprofen in inflammatory and degenerative diseases, including rheumatoid arthritis, gonarthrosis and ankylosing spondylitis |
| [21175420](https://pubmed.ncbi.nlm.nih.gov/21175420/) | 2010 | Review | Critical Reviews in Therapeutic Drug Carrier Systems | Microencapsulation as a drug-delivery approach for NSAIDs in arthritis, including ankylosing spondylitis |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001010AMAAAAAA | Dexibuprofen 300mg tablets | Dexibuprofen |
| 1001010AMAAABAB | Dexibuprofen 400mg tablets | Dexibuprofen |
| 1001010AMBBACAA | Seractil 300mg tablets (Gebro Pharma GmbH) | Dexibuprofen |
| 1001010AMBBAAAA | Seractil 300mg tablets (Thornton & Ross) | Dexibuprofen |
| 1001010AMBBABAB | Seractil 400mg tablets | Dexibuprofen |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-dexibuprofen-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Dexibuprofen the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 5 |
| Single ingredient or combination | Combination product | 3 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Seractil | 3 |
| BNF product | Dexibuprofen | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-dexibuprofen-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, brachydactyly-syndactyly syndrome, has no trials, no literature and no credible mechanism, so it is effectively a model artefact. Of the ten predictions reviewed, only ankylosing spondylitis is biologically plausible (L4, flagged as a research question), and even there the evidence is general review literature.

**To proceed, the following is needed:**
- Verified SmPC and BNF safety data (warnings, contraindications and interactions), which are currently missing and block safety screening
- Mechanism of action data, for example from DrugBank
- Complete UK authorisation details (dosage form, approved indications, manufacturer)
- For ankylosing spondylitis: a focused literature search and, if warranted, comparison with established NSAIDs, since it is an extension of existing NSAID use rather than a distinct repurposing opportunity
- No further investment in the rare genetic and developmental predictions unless new mechanistic evidence emerges

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report show one valid single-ingredient authorisation. Its dosage form and indication details are incomplete, and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL175 (dexibuprofen): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL175) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Rheumatoid arthritis, osteoarthritis, juvenile idiopathic arthritis, spondyloarthropathy and related conditions (the UK authorisation record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

