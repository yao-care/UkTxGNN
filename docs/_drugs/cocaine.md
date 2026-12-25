---
layout: default
title: Cocaine
parent: Model Prediction Only (L5)
nav_order: 188
drugbank_id: DB00907
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Cocaine: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Not stated in the UK BNF prescribing code data"
monitor_inn: "Cocaine"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "papillary conjunctivitis", "rhinitis", "irritable bowel syndrome", "anaphylaxis", "neurocirculatory asthenia", "atopic conjunctivitis", "food-dependent exercise-induced anaphylaxis", "pharyngitis"]
---

# Cocaine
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

## Cocaine: From Local Anaesthesia to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Cocaine is a topical local anaesthetic and monoamine reuptake inhibitor, used in nasal, oral and laryngeal surgery.
The TxGNN model predicts it may be effective for **cauda equina syndrome**, but there are **no registered clinical trials** and only **1 publication** (a case report that does not involve cocaine treatment).
This prediction rests on model output alone and is not supported by direct evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF prescribing code data; the drug is described as a local anaesthetic for nasal, oral and laryngeal surgery |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (13 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 13 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-cocaine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the UK authorisation data; the drug is described as a local anaesthetic for nasal, oral and laryngeal surgery" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-cocaine-2 -->

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for cocaine: "Cocaine hydrochloride is a local anesthetic of the ester type. Cocaine hydrochloride prevents conduction in nerve fibers by reversibly blocking sodium channels and preventing the transient rise in sodium conductance necessary for generation of an action potential." ([DailyMed: Goprelto (cocaine hydrochloride) prescribing information, LXO US Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0f897764-fe30-090a-e063-6294a90af106), label version 2024-11-06; accessed 2026-11-19.) Based on known information, cocaine is a local anaesthetic and a blocker of monoamine reuptake (including dopamine and noradrenaline). Its anaesthetic efficacy in mucosal surgery is established.

Cauda equina syndrome is a compressive neurological emergency, usually caused by disc herniation, and it requires urgent surgical decompression. We could not identify a credible mechanistic link between cocaine and this condition. The single publication retrieved is a case report of lumbosacral disc pathology that does not involve cocaine. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other predicted indications were also reviewed. All are rated Hold. The most evidence-rich (rhinitis, anaphylaxis, pharyngitis) are dominated by reports of cocaine causing harm, not treating disease.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31528422](https://pubmed.ncbi.nlm.nih.gov/31528422/) | 2019 | Case report/Review | Surgical Neurology International | Case report and literature review of distal cauda equina syndrome from lumbosacral disc pathology. It describes the diagnostic challenge of the condition and does not involve cocaine treatment. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1502010G0AAAIAI | Cocaine 10% mouthwash | Cocaine |
| 1502010F0AAAXAX | Cocaine 10% nasal drops | Cocaine hydrochloride |
| 1502010G0AAARAR | Cocaine 10% spray | Cocaine |
| 1107000F0AAADAD | Cocaine 2% eye drops | Cocaine (Eye) |
| 1502010G0AAADAD | Cocaine 2% mouthwash | Cocaine |
| 1502010G0AAATAT | Cocaine 25% oromucosal paste | Cocaine |
| 1107000F0AAAAAA | Cocaine 4% eye drops | Cocaine (Eye) |
| 1107000F0AAAEAE | Cocaine 4% eye drops preservative free | Cocaine (Eye) |
| 1502010G0AAAUAU | Cocaine 4% topical solution | Cocaine |
| 1502010G0AAAAAA | Cocaine 5% mouthwash | Cocaine |
| 1502010G0AAASAS | Cocaine 5% nasal spray | Cocaine |
| 1502010G0AAABAB | Cocaine powder | Cocaine |
| 0407020P0AAAIAI | Morphine and Cocaine elixir | Morphine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Note: the identifiers above are NHS BNF product codes, not MHRA "PL" numbers, and the data compiled do not give approved indication text. Please verify the licensing details against the MHRA register and the SmPC.

<!-- review:begin uk-lf-20261225-cocaine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Cocaine the data hold 13 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Anaesthesia | 9 |
| BNF chapter | Eye | 3 |
| BNF chapter | Central Nervous System | 1 |
| Single ingredient or combination | Single ingredient | 12 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Cocaine | 8 |
| BNF product | Cocaine (Eye) | 3 |
| BNF product | Cocaine hydrochloride (Anaesthetic) | 1 |
| BNF product | Morphine hydrochloride | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 13 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-cocaine-1 -->

## Safety Considerations

- **Knowledge-graph contraindications** (from drug-disease contraindication links in the TxGNN knowledge graph, not from product label text): epilepsy, sudden cardiac arrest, heart conduction disease, thyrotoxicosis, hyperthyroidism and Graves disease.
- **Pharmacological interactions** (target-level data, no severity grading): cocaine acts on the 5-HT3A and 5-HT3AB receptors and on the dopamine transporter (DAT; rat data). These are pharmacological targets rather than clinically graded drug-drug interactions.
- **Harm signals from the retrieved literature:** cocaine-induced rhinitis, septal and palatal necrosis, mucosal burns of the upper aerodigestive tract, bronchospasm and hypersensitivity reactions. Its sympathomimetic cardiovascular toxicity (arrhythmia, hypertension, vasospasm) is a major barrier to any new use.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for cauda equina syndrome has no clinical trials, no supporting literature and no plausible mechanism. The evidence level is L5 (model prediction only). The broader profile of predicted indications shows more evidence of harm than benefit, and cocaine's cardiovascular and mucosal toxicity argue against repurposing.

**To proceed, the following is needed:**
- Mechanism of action data, with a credible rationale linking cocaine to the proposed condition
- Product-level warnings, contraindications and approved indication text from the SmPC/BNF
- Preclinical or clinical evidence of benefit in cauda equina syndrome, and a comparison with current standard care (surgical decompression)
- A formal benefit-risk assessment addressing cardiovascular toxicity, abuse liability and controlled-drug status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Goprelto (cocaine hydrochloride) prescribing information, LXO US Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0f897764-fe30-090a-e063-6294a90af106) |
| 2026-11-24 | Corrected: "Approved use: Not stated in the UK authorisation data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the UK authorisation data; the drug is described as a local anaesthetic for nasal, oral and laryngeal surgery &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 13 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

