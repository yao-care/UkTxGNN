---
layout: default
title: Sulpiride
parent: Model Prediction Only (L5)
nav_order: 586
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Sulpiride: predicted new indication Retinal dystrophy with or without extraocular anomalies (evidence level L5). Approved use: Schizophrenia"
monitor_inn: "Sulpiride"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "hydranencephaly (disease)", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "myopia X-linked", "congenital disorder of glycosylation with defective fucosylation", "myopia 26, X-linked, female-limited", "syndromic myopia", "atypical glycine encephalopathy"]
---

# Sulpiride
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

## Sulpiride: From Schizophrenia to retinal dystrophy with or without extraocular anomalies
{: .text-alpha }

## One-Sentence Summary

Sulpiride is a selective dopamine D2/D3 receptor antagonist, originally used to treat schizophrenia.
The TxGNN model predicts it may be effective for **retinal dystrophy with or without extraocular anomalies**,
but the only supporting evidence is **2 preclinical publications** in rat models and **no registered clinical trials**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Schizophrenia |
| Predicted New Indication | Retinal dystrophy with or without extraocular anomalies |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Sulpiride selectively blocks the D2 and D3 dopamine receptors and has low affinity for the D4 receptor. It also binds several carbonic anhydrase isoforms (CA1, CA7 and CA12) in pharmacology data, though the significance of this is unclear. Its antipsychotic effect is attributed to D2 blockade.

Dopamine is an important signalling molecule in the retina, and D2-like receptors modulate the activity of retinal neurons. In animal models of retinitis pigmentosa, the retinal dopaminergic system appears to be dysfunctional. In the P23H rat model, D2 antagonists including sulpiride appeared to improve the visual responses of retinal ganglion cells. This gives a plausible but indirect link to retinal signalling.

This link has limits. The studies measured electrical light responses in animal retinas. They did not show any effect on disease progression, retinal cell survival or vision in people with inherited retinal dystrophy. The relationship between schizophrenia and retinal dystrophy is purely pharmacological (a shared receptor target), not a shared disease process. ChEMBL (EMBL-EBI) records the mechanism of action of sulpiride as: Dopamine D2 receptor antagonist ([ChEMBL CHEMBL26 (sulpiride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL26), CC BY-SA 3.0; accessed 2026-11-19.)

Eight other lower-ranked predictions (hydranencephaly, polymicrogyria, Charcot-Marie-Tooth disease type 1G, several myopia subtypes, a glycosylation disorder and atypical glycine encephalopathy) have only model scores of about 0.9990 and no trials or literature. Most have no identifiable mechanistic rationale. They were not evaluated further here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [27788033](https://pubmed.ncbi.nlm.nih.gov/27788033/) | 2016 | Preclinical (rat electrophysiology) | J Ocul Pharmacol Ther | In the P23H rat model of retinitis pigmentosa, sulpiride and eticlopride appeared to improve retinal ganglion cell light responses. The study tested whether the antipsychotics haloperidol and clozapine, which also block D2 receptors, have similar effects. |
| [26717015](https://pubmed.ncbi.nlm.nih.gov/26717015/) | 2015 | Preclinical (rat electrophysiology) | PLoS One | Examined the effects of D2-like receptor antagonists on light responses of retinal ganglion cells in wild-type and P23H rat retinas, in a model where the retinal dopaminergic system appears dysfunctional. |

Both publications are animal studies. No human studies were identified.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0402010U0AAAPAP | Sulpiride 100mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAZAZ | Sulpiride 10mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAUAU | Sulpiride 150mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAHAH | Sulpiride 200mg tablets | Sulpiride |
| 0402010U0AAANAN | Sulpiride 200mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAEAE | Sulpiride 200mg/5ml oral solution sugar free | Sulpiride |
| 0402010U0AAAVAV | Sulpiride 250mg/5ml oral liquid | Sulpiride |
| 0402010U0AAATAT | Sulpiride 25mg/5ml oral liquid | Sulpiride |
| 0402010U0AAARAR | Sulpiride 300mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAQAQ | Sulpiride 400mg tablets | Sulpiride |
| 0402010U0AAASAS | Sulpiride 400mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAYAY | Sulpiride 500mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAMAM | Sulpiride 50mg/5ml oral liquid | Sulpiride |
| 0402010U0AAAWAW | Sulpiride 70mg/5ml oral liquid | Sulpiride |
| 0402010U0BBAAAH | Dolmatil 200mg tablets | Sulpiride |
| 0402010U0BBABAQ | Dolmatil 400mg tablets | Sulpiride |
| 0402010U0BCAAAH | Sulpitil 200mg tablets | Sulpiride |
| 0402010U0BFAAAE | Sulpor 200mg/5ml oral solution | Sulpiride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF chemical code (0402010) places sulpiride among the antipsychotic drugs.

<!-- review:begin uk-lic-20261106-sulpiride-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report list one valid single-ingredient product. This identifier appears to be a BNF-style product code rather than a standard MHRA product licence (PL) number, so the licence details should be checked against the MHRA register. The BNF chemical code (0402010) places sulpiride among the antipsychotic drugs." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sulpiride-1 -->

<!-- review:begin uk-lf-20261225-sulpiride-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sulpiride the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 18 |
| Single ingredient or combination | Single ingredient | 14 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Sulpiride | 14 |
| BNF product | Dolmatil | 2 |
| BNF product | Sulpitil | 1 |
| BNF product | Sulpor | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sulpiride-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction data compiled for this report list pharmacological targets rather than interacting drugs: D2 and D3 dopamine receptors (primary targets) and carbonic anhydrase 1, 7 and 12. No drug-drug interaction severity levels were available.

For warnings, contraindications and interaction details, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but support is limited to two animal electrophysiology studies with an indirect mechanistic link. There are no clinical trials or human data, and no evidence of benefit on disease progression or vision.

**To proceed, the following is needed:**
- Confirmation of whether sulpiride has any effect on retinal structure or function beyond acute light responses in animal models
- Replication in additional models, including relevant genetic forms of retinal dystrophy
- Detailed mechanism of action data and clarification of the role of D2 antagonism in retinal degeneration
- Review of the SmPC for safety, including a risk-benefit assessment for long-term use in a non-psychiatric population
- Verification of the UK product details (licence number, dosage form and approved indication)

<!-- review:begin uk-lic-20261124c-sulpiride-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK licence details (licence number, dosage form and approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sulpiride-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report list one valid single-ingredient product. This identifier appears to be a BNF-style product code rather th" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data were not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL26 (sulpiride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL26) |
| 2026-11-24 | Corrected: "Verification of the UK licence details (licence number, dosage form and approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

