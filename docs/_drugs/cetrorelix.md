---
layout: default
title: Cetrorelix
parent: Model Prediction Only (L5)
nav_order: 151
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Cetrorelix: predicted new indication hypertrichosis (disease) (evidence level L5). Approved use: Inhibition of premature LH surges in women undergoing controlled ovar…"
monitor_inn: "Cetrorelix"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "persistent fetal circulation syndrome", "familial isolated trichomegaly", "familial male-limited precocious puberty", "aromatase excess syndrome", "centra precocious puberty 1"]
---

# Cetrorelix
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

## Cetrorelix: From Controlled Ovarian Stimulation (Fertility Treatment) to hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Cetrorelix is a GnRH receptor antagonist used to inhibit premature LH surges in women undergoing controlled ovarian stimulation as part of fertility treatment.
The TxGNN model predicts it may be effective for **hypertrichosis**, but there are **no clinical trials** and **no publications** in the data compiled for this report, so the prediction rests on the model alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Inhibition of premature LH surges in women undergoing controlled ovarian stimulation (the UK BNF presentation code records contain no indication text; this is taken from the pharmacology data) |
| Predicted New Indication | Hypertrichosis |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-cetrorelix-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Inhibition of premature LH surges in women undergoing controlled ovarian stimulation (the UK licence record contains no indication text; this is taken from the pharmacology data)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-cetrorelix-1 -->

---

## Why is This Prediction Reasonable?

Cetrorelix is a peptide antagonist of the GnRH receptor (GnRH1 receptor, encoded by *GNRHR*). By blocking this receptor it suppresses LH and FSH release and, downstream, sex steroid production. According to the Clinical Pharmacology section of the US FDA-approved prescribing information for cetrorelix: "GnRH induces the production and release of luteinizing hormone (LH) and follicle stimulating hormone (FSH) from the gonadotrophic cells of the anterior pituitary. Due to a positive estradiol (E2) feedback at midcycle, GnRH liberation is enhanced resulting in an LH-surge." ([DailyMed: Cetrotide (cetrorelix acetate) prescribing information, EMD Serono, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=aca7768e-28a7-4027-b1d8-e66247665f79), label version 2025-09-22; accessed 2026-11-20.)

The link to the predicted indication is weak. Hypertrichosis is not a classic androgen-driven condition (unlike hirsutism), so suppressing sex steroids has no clear reason to help. The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. There is no supporting clinical or literature data, so it should be read as a hypothesis-generating signal rather than evidence of benefit.

**Other predictions reviewed.** The model produced ten predictions in total. Most are even less plausible, including Ambras syndrome, malformation syndromes, Dandy-Walker malformation, hair shaft abnormalities, persistent fetal circulation syndrome, familial trichomegaly and aromatase excess syndrome. These are genetic, structural or developmental conditions, or involve non-gonadal pathways, and no mechanism for GnRH antagonism has been identified. Two predictions are flagged as research questions because they involve the hypothalamic-pituitary-gonadal axis:

- **Central precocious puberty:** GnRH receptor blockade is mechanistically well aligned, and this is the strongest candidate. However, the standard of care is GnRH agonists, and no trial or literature data were available for cetrorelix in this population. Its short-acting dosing and the lack of a depot formulation limit practicality.
- **Familial male-limited precocious puberty:** This is caused by activating *LHCGR* mutations, which drive testosterone secretion independently of gonadotropins. A GnRH antagonist acts upstream and would not block this, so efficacy is doubtful, apart from a theoretical role in secondary central puberty activation.

---

<!-- review:begin uk-lt-20261225-cetrorelix-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Cetrorelix as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03763786](https://clinicaltrials.gov/study/NCT03763786) | Frozen Embryo Transfer With GnRH-antagonist Trial | Phase 4 | Unknown | 300 | Oxford Fertility | 2018-12-13 – 2021-01 |
| [NCT00746031](https://clinicaltrials.gov/study/NCT00746031) | Novel MRI Strategies as a Non-invasive Biomarker in Women With Uterine Fibroids | Phase 4 | Completed | 30 | University of Edinburgh/ Royal Infirmary of Edinburgh | 2008-12 – 2010-09 |
| [NCT00663858](https://clinicaltrials.gov/study/NCT00663858) | Cetrorelix Pamoate in Patients With Symptomatic Benign Prostatic Hypertrophy (BPH) | Phase 3 | Completed | 420 | Leighton Hospital, Clinical Trials Dept., Michael Heal Unit · Bristol Royal Infirmary, Urology Research Unit · Leicester General Hospital, Urology Section and 1 more site(s) | 2008-03 – 2010-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-cetrorelix-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0607020D0AAAAAA | Cetrorelix 250microgram inj vials | Cetrorelix |
| 0607020D0AAABAB | Cetrorelix 3mg inj vials | Cetrorelix |
| 0607020D0BBAAAA | Cetrotide 250microgram inj vials | Cetrorelix |
| 0607020D0BBABAB | Cetrotide 3mg inj vials | Cetrorelix |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above is the BNF-style product code from the data compiled for this report, not a PL number.

<!-- review:begin uk-lic-20261106-cetrorelix-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The identifier above is the BNF-style product code from the data compiled for this report, not a PL number. The record has no dosage form or indication text, so the licensed indication should be confirmed against the current SmPC." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-cetrorelix-1 -->

---

<!-- review:begin uk-lf-20261225-cetrorelix-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Cetrorelix the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Cetrorelix | 2 |
| BNF product | Cetrotide | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-cetrorelix-1 -->

## Safety Considerations

- **Drug Interactions:** The interaction search completed, but returned only a pharmacology record (target: GnRH1 receptor), not a drug-drug interaction. No clinically graded interactions were identified.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Use in neonates (relevant to the persistent fetal circulation prediction) would raise additional safety concerns, and there are no data to support it.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted indication has a high model score but no trials, no literature and only a speculative mechanistic link, so the evidence level is L5. Safety data are also incomplete.

**To proceed, the following is needed:**
- Mechanism of action data confirmed from a primary source (e.g. DrugBank)
- Warnings and contraindications from the current SmPC and BNF
- The full UK product details (PL number, dosage form, indication text)
- A systematic literature and trial search for hypertrichosis, and separately for central precocious puberty, which is the most plausible of the ten predictions and could be reviewed as a research question
- Comparison with existing standard-of-care options in any indication that is pursued

<!-- review:begin uk-lic-20261124c-cetrorelix-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The full UK licence details (PL number, dosage form, indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-cetrorelix-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record has no dosage form or indication text, so the licensed indication should be confirmed against the current SmPC" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism of action data are not otherwise available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cetrotide (cetrorelix acetate) prescribing information, EMD Serono, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=aca7768e-28a7-4027-b1d8-e66247665f79) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Inhibition of premature LH surges in women undergoing controlled ovarian stimulation (the UK licence record contains no indication text; this is taken from the pharmacology data) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The full UK licence details (PL number, dosage form, indication text)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

