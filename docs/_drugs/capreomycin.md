---
layout: default
title: Capreomycin
parent: Model Prediction Only (L5)
nav_order: 128
evidence_level: L5
indication_count: 9
monitor_inn: "Capreomycin"
predicted_indications: ["gout", "rheumatoid arthritis", "osteoarthritis", "sclerosing cholangitis", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "meningococcal infection", "pseudoachondroplasia", "acromesomelic dysplasia, Hunter-Thompson type"]
last_modified_at: 2026-11-24
description: "Capreomycin: predicted new indication Gout (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Capreomycin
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

## Capreomycin: Antimycobacterial cyclic peptide antibiotic → Gout
{: .text-alpha }

## One-Sentence Summary

Capreomycin is an injectable antibiotic used against mycobacterial infection. The TxGNN model predicts it may be relevant to **gout**, but this rests on a model score alone: **0 clinical trials** and **0 publications** support this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gout |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of capreomycin as: 70S ribosome inhibitor ([ChEMBL CHEMBL2218913 (capreomycin sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2218913), CC BY-SA 3.0; accessed 2026-12-01.) Capreomycin is a cyclic peptide antibiotic that is generally understood to act by binding bacterial ribosomes and inhibiting protein synthesis.

Gout is driven by urate crystal-induced inflammation, which has no obvious connection to this antibacterial action. No mechanistic link has been established. The high TxGNN score (0.9991) is a model-based output only, so this prediction should be treated as a hypothesis, not as a reasoned repurposing opportunity.

Capreomycin is also associated with nephrotoxicity and electrolyte disturbance (such as low potassium and magnesium). These are potential concerns in a condition where renal urate handling matters.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lic-20261106-capreomycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report records one valid single-ingredient licence for an injectable capreomycin product (1 g vial). The licence record carries no dosage form, manufacturer or approved indication text, and its number is not in the usual MHRA PL format, so UK authorisation details should be confirmed against the MHRA register and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-capreomycin-1 -->

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501090C0AAAAAA | Capreomycin 1g powder for solution for injection vials | Capreomycin |
| 0501090C0BBAAAA | Capastat 1g powder for solution for injection vials | Capreomycin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

## Safety Considerations

**Drug Interactions** (58 interactions recorded; selected examples):
- **Major**: kanamycin, neomycin (additive nephrotoxicity, ototoxicity and neuromuscular risk with other aminoglycosides)
- **Moderate**: amphotericin B (including lipid, cholesteryl sulfate and liposomal forms), systemic corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, beclomethasone), proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, dexlansoprazole, rabeprazole), aminosalicylates (mesalazine, balsalazide, olsalazine) and exenatide

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials or publications addressing gout, so the evidence level is L5. There is no plausible mechanistic link, and the known toxicity (kidney, hearing) and injectable-only route are unfavourable for a chronic condition.

**To proceed, the following is needed:**
- Mechanistic or preclinical evidence linking capreomycin to urate-driven inflammation
- Complete mechanism of action data
- Full safety information from the SmPC and BNF, including renal and ototoxicity risk in a gout population
- Confirmation of the UK product details, dosage form and route

<!-- review:begin uk-lic-20261124c-capreomycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details, dosage form and route" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-capreomycin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report records one valid single-ingredient licence for an injectable capreomycin product (1 g vial). The licence " | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details, dosage form and route" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL2218913 (capreomycin sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2218913) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

