---
layout: default
title: Trihexyphenidyl
parent: Model Prediction Only (L5)
nav_order: 642
drugbank_id: DB00376
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Trihexyphenidyl"
predicted_indications: ["attention deficit-hyperactivity disorder", "faciodigitogenital syndrome", "attention deficit hyperactivity disorder, inattentive type", "Rasmussen subacute encephalitis", "PLA2G6-associated neurodegeneration", "congenital disorder of glycosylation with defective fucosylation", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "retinal dystrophy with or without extraocular anomalies", "myelitis", "Charcot-Marie-Tooth disease, demyelinating, type 1G"]
description: "Trihexyphenidyl: predicted new indication Attention deficit-hyperactivity disorder (evidence level L5). In the UK: 14 NHSBSA BNF presentation codes"
---

# Trihexyphenidyl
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

## Trihexyphenidyl: Attention deficit-hyperactivity disorder
{: .text-alpha }

## One-Sentence Summary

Trihexyphenidyl is a central anticholinergic (muscarinic antagonist) originally used to treat Parkinson disease and related parkinsonian and dystonic movement disorders.
The TxGNN model predicts it may be effective for **attention deficit-hyperactivity disorder (ADHD)**, but there are **no registered clinical trials** and only **1 loosely related publication** (a cohort study on tics with dystonia, not ADHD treatment), so this is a computational prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Attention deficit-hyperactivity disorder |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for trihexyphenidyl: "Trihexyphenidyl Hydrochloride is the substituted piperidine salt, 3-(1-piperidyl)- 1-phenylcyclohexyl-1-propanol hydrochloride, which exerts a direct inhibitory effect upon the parasympathetic nervous system. It also has a relaxing effect on smooth musculature; exerted both directly upon the muscle tissue itself and indirectly through an inhibitory effect upon the parasympathetic nervous system." ([DailyMed: trihexyphenidyl hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b60ef86c-b8b6-4530-baaf-d4671ce961af), label version 2026-07-23; accessed 2026-11-19.) Based on known pharmacology, trihexyphenidyl is a centrally acting muscarinic (M1-preferring) antagonist. It is thought to restore the balance between cholinergic and dopaminergic signalling in the striatum, which underlies its benefit in parkinsonism and dystonia.

ADHD is associated with dysregulation of both dopaminergic and cholinergic signalling, so a mechanistic link is conceivable. However, this rationale is speculative. The only retrieved paper describes tics associated with dystonia, a related movement phenotype, and does not test trihexyphenidyl in ADHD.

There is also a plausible counter-argument: anticholinergic drugs can cause memory impairment and confusion, which may worsen attention in people with ADHD. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21506147](https://pubmed.ncbi.nlm.nih.gov/21506147/) | 2011 | Cohort | Movement Disorders | Clinical series describing patients with primary tic disorder and persistent dystonia; it characterises the syndrome and does not evaluate ADHD treatment |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0409020C0AAAPAP | Trihexyphenidyl 10mg/5ml oral solution | Trihexyphenidyl hydrochloride |
| 0409020C0AAAQAQ | Trihexyphenidyl 10mg/5ml oral suspension | Trihexyphenidyl hydrochloride |
| 0409020C0AAAIAI | Trihexyphenidyl 1mg/5ml oral liquid | Trihexyphenidyl hydrochloride |
| 0409020C0AAADAD | Trihexyphenidyl 2mg tablets | Trihexyphenidyl hydrochloride |
| 0409020C0AAASAS | Trihexyphenidyl 2mg/5ml oral solution | Trihexyphenidyl hydrochloride |
| 0409020C0AAALAL | Trihexyphenidyl 2mg/5ml oral suspension | Trihexyphenidyl hydrochloride |
| 0409020C0AAAJAJ | Trihexyphenidyl 500micrograms/5ml oral liquid | Trihexyphenidyl hydrochloride |
| 0409020C0AAAEAE | Trihexyphenidyl 5mg tablets | Trihexyphenidyl hydrochloride |
| 0409020C0AAACAC | Trihexyphenidyl 5mg/5ml oral solution | Trihexyphenidyl hydrochloride |
| 0409020C0AAAKAK | Trihexyphenidyl 5mg/5ml oral suspension | Trihexyphenidyl hydrochloride |
| 0409020C0AAARAR | Trihexyphenidyl 8mg/5ml oral solution | Trihexyphenidyl hydrochloride |
| 0409020C0BEAAAD | Agitane 2mg tablets | Trihexyphenidyl hydrochloride |
| 0409020C0BEABAE | Agitane 5mg tablets | Trihexyphenidyl hydrochloride |
| 0409020C0BCAAAC | Broflex 5mg/5ml syrup | Trihexyphenidyl hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register. Please consult the BNF (antimuscarinic drugs used in parkinsonism) and the current SmPC for licensed indications.

<!-- review:begin uk-lic-20261124d-trihexyphenidyl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The marketing authorisation number above is as recorded in the compiled data and does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-trihexyphenidyl-1 -->

---

<!-- review:begin uk-lf-20261225-trihexyphenidyl-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Trihexyphenidyl the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 14 |
| Single ingredient or combination | Single ingredient | 11 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Trihexyphenidyl hydrochloride | 11 |
| BNF product | Agitane | 2 |
| BNF product | Broflex | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-trihexyphenidyl-1 -->

## Safety Considerations

**Contraindications flagged in the knowledge graph** (derived from drug-disease relationships, not from product label text, and to be confirmed against the SmPC):
- **Eye:** open-angle glaucoma, angle-closure (closed-angle) glaucoma
- **Gastrointestinal:** paralytic ileus, achalasia and megaesophagus, hiatus hernia, ulcerative colitis and inflammatory bowel disease, *Clostridium difficile* colitis, necrotizing enterocolitis, gastric ulcer
- **Genitourinary:** benign prostatic hyperplasia, kidney disease
- **Cardiovascular and respiratory:** hypertension, hypotension, coronary artery disease, heart conduction disease, sudden cardiac arrest, chronic obstructive pulmonary disease
- **Neuromuscular:** myasthenia gravis and other neuromuscular junction disease
- **Other:** liver disease, gallbladder disease

**Drug interactions:** 100 interactions were identified. The two **Major** interactions in the data reviewed are with **potassium chloride** and **potassium citrate** (relevant to gastrointestinal injury with reduced gut motility). Many **Moderate** interactions involve other anticholinergic or gut-slowing agents, including hyoscyamine, atropine, glycopyrronium, dicyclomine, scopolamine, trospium, propantheline, loperamide, morphine, and metoclopramide. Additive anticholinergic effects are the main concern.

**Relevant to the predicted indication:** anticholinergic cognitive effects (memory impairment, confusion) may worsen attention.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a TxGNN model (deep learning) score alone. There are no clinical trials and no direct literature for ADHD, and the anticholinergic cognitive effects could be counterproductive in this population.

**To proceed, the following is needed:**
- Retrieval of the full MHRA SmPC and BNF safety data (warnings and contraindications), as the label-based safety data are currently missing
- Detailed mechanism of action data
- Preclinical or clinical evidence that muscarinic antagonism improves ADHD symptoms without worsening cognition
- Verification of the UK product details (number, dosage form, licensed indication)
- Note: among the other predictions, **PLA2G6-associated neurodegeneration** (L4, "Research Question") has the most plausible symptomatic link, given its overlap with parkinsonism and dystonia. It is supported only by a single case report, so any benefit would be symptomatic rather than disease-modifying.

<!-- review:begin uk-lic-20261124c-trihexyphenidyl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK marketing authorisation details (number, dosage form, licensed indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-trihexyphenidyl-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: trihexyphenidyl hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b60ef86c-b8b6-4530-baaf-d4671ce961af) |
| 2026-11-24 | Corrected: "Verification of the UK marketing authorisation details (number, dosage form, licensed indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The marketing authorisation number above is as recorded in the compiled data and does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

