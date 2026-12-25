---
layout: default
title: Tropicamide
parent: Model Prediction Only (L5)
nav_order: 645
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Tropicamide"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome"]
description: "Tropicamide: predicted new indication Cauda equina syndrome (evidence level L5). In the UK: 10 NHSBSA BNF presentation codes"
---

# Tropicamide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Tropicamide: Cauda equina syndrome
{: .text-alpha }

## One-Sentence Summary

Tropicamide is a short-acting topical antimuscarinic originally used to produce cycloplegia and pupil dilation for eye examination.
The TxGNN model predicts it may be effective for **cauda equina syndrome**, but there are currently **no registered clinical trials and no publications** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9953 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (10 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 10 |
| Recommended Decision | Hold |

Two other predictions were also generated: obsolete neurogenic bladder (0.9913) and irritable bowel syndrome (0.9912). Neither has clinical trial or literature support.

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for tropicamide: "This anticholinergic preparation blocks the responses of the sphincter muscle of the iris and the ciliary muscle to cholinergic stimulation, dilating the pupil (mydriasis). The stronger preparation (1%) also paralyzes accommodation." ([DailyMed: Mydriacyl (tropicamide) prescribing information, Alcon Laboratories, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d4f4a2e-eb00-4c65-b3fa-baf5738d468d), label version 2023-02-15; accessed 2026-11-19.) Based on known pharmacology, tropicamide is a muscarinic receptor antagonist. Pharmacology records list activity at the M2, M3, M4 and M5 receptors. It is used as a short-acting mydriatic for examining the lens, vitreous humour and retina.

Cauda equina syndrome is caused by compression of the lumbosacral nerve roots and produces bladder, bowel and sensory dysfunction. In theory, anticholinergic action could reduce detrusor overactivity. However, the primary treatment is urgent surgical decompression, and no drug is expected to treat the underlying disease. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The mechanistic case is also weakened by the formulation. Topical ophthalmic tropicamide gives minimal systemic exposure, so it is unlikely to reach the effect on bladder or bowel that systemic antimuscarinics achieve.

For the two other predictions, a class-level rationale exists (antimuscarinics such as oxybutynin and tolterodine for neurogenic detrusor overactivity, and dicyclomine and hyoscyamine for IBS cramping). Established antimuscarinics already cover these needs. The neurogenic bladder term is also flagged as obsolete in the ontology and should be mapped to current terminology (for example, neurogenic detrusor overactivity) before further work.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1105000S0AAAAAA | Tropicamide 0.5% eye drops | Tropicamide |
| 1105000S0AAACAC | Tropicamide 0.5% eye drops 0.5ml unit dose preservative free | Tropicamide |
| 1105000S0AAABAB | Tropicamide 1% eye drops | Tropicamide |
| 1105000S0AAADAD | Tropicamide 1% eye drops 0.5ml unit dose preservative free | Tropicamide |
| 1105000S0BBAAAC | Minims tropicamide 0.5% eye drops 0.5ml unit dose | Tropicamide |
| 1105000S0BBABAD | Minims tropicamide 1% eye drops 0.5ml unit dose | Tropicamide |
| 1105000S0BCAAAA | Mydriacyl 0.5% eye drops | Tropicamide |
| 1105000S0BCABAB | Mydriacyl 1% eye drops | Tropicamide |
| 1105000T0BBAAAA | Mydriasert 5.4mg/0.28mg ophthalmic inserts | Phenylephrine hydrochloride and tropicamide |
| 1105000T0AAAAAA | Phenylephrine 5.4mg/Tropicamide 0.28mg ophthalmic inserts | Phenylephrine hydrochloride and tropicamide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register.

<!-- review:begin uk-lic-20261124d-tropicamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The licence number above is as it appears in the compiled data and is not in the standard MHRA "PL" format, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-tropicamide-1 -->

<!-- review:begin uk-lf-20261225-tropicamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tropicamide the data hold 10 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Eye | 10 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Tropicamide | 4 |
| BNF product | Minims tropicamide | 2 |
| BNF product | Mydriacyl | 2 |
| BNF product | Mydriasert | 1 |
| BNF product | Phenylephrine hydrochloride/tropicamide (Eye) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 10 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tropicamide-1 -->

## Safety Considerations

- **Disease-level cautions (from the knowledge graph, not label text):** The TxGNN knowledge graph links tropicamide with contraindication edges for the following conditions:
  - Eye: open-angle glaucoma, angle-closure (closed-angle) glaucoma, ocular hypertension
  - Cardiovascular: hypertension and hypertensive disorder, myocardial ischaemia, coronary artery disease, heart conduction disease, sudden cardiac arrest
  - Endocrine and metabolic: hyperthyroidism, Graves disease, thyrotoxicosis, diabetes mellitus, diabetic ketoacidosis

  These should be confirmed against the SmPC.
- **Drug Interactions:** 10 interactions were identified in the DDInter database, all with unclassified severity: atropine, potassium chloride, vancomycin, simvastatin, prednisolone, famotidine, warfarin, lidocaine, fluconazole and brimonidine. The anticholinergic adverse effects expected with systemic exposure (constipation, dry mouth, blurred vision) would be a concern if the drug were repurposed.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predictions rest solely on TxGNN scores (Evidence Level L5), with no trials or publications. Topical ophthalmic tropicamide has negligible systemic exposure, and existing antimuscarinics already address the plausible bladder and bowel targets.

**To proceed, the following is needed:**
- Mechanism of action data from DrugBank, and SmPC warnings and contraindications for the UK products (a blocking gap for safety screening)
- Confirmation of the UK product details, including dosage form and approved indication text
- Mapping of the obsolete neurogenic bladder term to current terminology
- Evidence of a feasible systemic or alternative route of administration
- A literature and trial search targeted at antimuscarinics in neurogenic bladder, IBS and cauda equina syndrome, to establish whether tropicamide adds anything over existing agents

<!-- review:begin uk-lic-20261124c-tropicamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data from DrugBank, and SmPC warnings and contraindications for the UK product (a blocking gap for safety screening)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-tropicamide-1 -->

<!-- review:begin uk-lic-20261124d-tropicamide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the licence record, including dosage form and approved indication text" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-tropicamide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mydriacyl (tropicamide) prescribing information, Alcon Laboratories, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d4f4a2e-eb00-4c65-b3fa-baf5738d468d) |
| 2026-11-24 | Corrected: "Mechanism of action data from DrugBank, and SmPC warnings and contraindications for the UK product (a blocking gap for safety screening)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The licence number above is as it appears in the compiled data and is not in the standard MHRA "PL" format, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the licence record, including dosage form and approved indication text" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 10 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

