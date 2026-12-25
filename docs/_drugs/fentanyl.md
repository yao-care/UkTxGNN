---
layout: default
title: Fentanyl
parent: Model Prediction Only (L5)
nav_order: 285
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Fentanyl: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Fentanyl"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis", "Tourette syndrome"]
---

# Fentanyl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Fentanyl: From Opioid Analgesia to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Fentanyl is a potent mu-opioid receptor agonist, listed in the UK BNF prescribing codes in several forms, including transdermal patches.
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**, but there are currently **no clinical trials and no publications** supporting this direction, so the prediction rests on the model alone.

<!-- review:begin uk-lic-20261124b-fentanyl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Fentanyl is a potent mu-opioid receptor agonist, available in the UK as a transdermal patch." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-fentanyl-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9946 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (168 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 168 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fentanyl: "Fentanyl Citrate Injection is an opioid agonist, whose principal actions of therapeutic value are analgesia and sedation." ([DailyMed: fentanyl citrate prescribing information, Phlow Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58dcd3f7-e3d8-4929-a186-8f680a51ff11), label version 2026-10-23; accessed 2026-11-19.) Fentanyl is generally known as a mu-opioid receptor agonist, but the approved indication for the listed product is not recorded here.

NSIAD is caused by gain-of-function mutations in the vasopressin V2 receptor (AVPR2), which cause water retention even when vasopressin is undetectable. Opioids can influence vasopressin release centrally, and SIADH-like effects have been reported with opioids. However, this would not correct a receptor-level, vasopressin-independent defect.

**No established mechanistic link was identified.** The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (for example, those involving water-balance or vasopressin-related pathways), not biological evidence. Fentanyl may in fact worsen water retention or hyponatraemia, which is a safety concern rather than a benefit.

A second prediction, **Tourette syndrome** (score 0.9905), was also generated. Its rationale is weak and speculative. The endogenous opioid system modulates striatal dopamine, but there is no clinical evidence for fentanyl in tic suppression. Its abuse liability, respiratory depression, tolerance and dependence make it unsuitable for a chronic neurodevelopmental condition. It is also evidence level L5 with a recommendation of Hold.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-fentanyl-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fentanyl as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00996177](https://clinicaltrials.gov/study/NCT00996177) | A Study to Compare Patient-controlled Pain Medications Delivered Either Through the Skin or Intravenously | Phase 4 | Completed | 657 | Edinburgh · London · N/a N/a and 1 more site(s) | 2004-06 – 2005-04 |
| [NCT00842829](https://clinicaltrials.gov/study/NCT00842829) | Study of Breakthrough Cancer Pain: Assessment of Fentanyl Buccal Tablets Titration and Treatment in Opioid-Tolerant Patients | Phase 4 | Terminated | 330 | Investigational Site | 2009-01 – 2011-05 |
| [NCT00766506](https://clinicaltrials.gov/study/NCT00766506) | An Efficacy and Safety Study to Compare Fentanyl Ionsys and Routine Care With Intravenous (IV) Morphine Patient-controlled Analgesia (PCA) in Particip… | Phase 4 | Terminated | 108 | Belfast · Cardiff · Edinburgh and 4 more site(s) | 2008-05 – 2008-09 |
| [NCT02116842](https://clinicaltrials.gov/study/NCT02116842) | Minimum Effective Dose (MED) & Epidural Bupivacaine | Phase 4 | Unknown | 100 | Leeds Teaching Hospitals NHS Trust | 2012-12 – 2014-05 |
| [NCT00771199](https://clinicaltrials.gov/study/NCT00771199) | An Efficacy and Safety Study of Low-dose Transdermal Therapeutic System (TTS)-Fentanyl D-Trans in Taiwan Participants With Cancer Pain | Phase 4 | Completed | 14 | Janssen-Cilag Ltd. | 2008-10-01 – 2008-11-26 |
| [NCT00589823](https://clinicaltrials.gov/study/NCT00589823) | Efficacy and Safety Study of Nasalfent for Treatment of Breakthrough Cancer Pain in Patients Taking Regular Opioids | Phase 3 | Completed | 135 | Prof Fallon | 2007-06 – 2009-03 |
| [NCT07900685](https://clinicaltrials.gov/study/NCT07900685) | A Comparison of Pulsed Field Ablation (PFA) vs Cryoablation for Atrial Fibrillation Under Deep Sedation | N/A | Recruiting | 60 | Eastbourne DGH | 2026-10-19 – 2028-10-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-fentanyl-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0407020A0AAANAN | Fentanyl 1.2mg lozenges | Fentanyl |
| 0407020A0AAAPAP | Fentanyl 1.6mg lozenges | Fentanyl |
| 0407020A0AABCBC | Fentanyl 100microgram buccal tablets sugar free | Fentanyl |
| 0407020A0AAAWAW | Fentanyl 100microgram sublingual tablets sugar free | Fentanyl |
| 1501043F0AAAAAA | Fentanyl 100micrograms/2ml solution for injection ampoules | Fentanyl citrate |
| 0407020A0AABJBJ | Fentanyl 100micrograms/dose nasal spray | Fentanyl |
| 0407020A0AABXBX | Fentanyl 133microgram sublingual tablets sugar free | Fentanyl |
| 0407020A0AABTBT | Fentanyl 200microgram buccal films sugar free | Fentanyl |
| 0407020A0AABDBD | Fentanyl 200microgram buccal tablets sugar free | Fentanyl |
| 0407020A0AAAIAI | Fentanyl 200microgram lozenges | Fentanyl |
| 0407020A0AAAXAX | Fentanyl 200microgram sublingual tablets sugar free | Fentanyl |
| 0407020A0AABLBL | Fentanyl 200micrograms/dose nasal spray | Fentanyl |
| 0407020A0AABZBZ | Fentanyl 267microgram sublingual tablets sugar free | Fentanyl |
| 0407020A0AAAYAY | Fentanyl 300microgram sublingual tablets sugar free | Fentanyl |
| 0407020A0AABUBU | Fentanyl 400microgram buccal films sugar free | Fentanyl |
| 0407020A0AABEBE | Fentanyl 400microgram buccal tablets sugar free | Fentanyl |
| 0407020A0AAAJAJ | Fentanyl 400microgram lozenges | Fentanyl |
| 0407020A0AAAZAZ | Fentanyl 400microgram sublingual tablets sugar free | Fentanyl |
| 0407020A0AABPBP | Fentanyl 400micrograms/dose nasal spray | Fentanyl |
| 1501043F0AAABAB | Fentanyl 500micrograms/10ml solution for injection ampoules | Fentanyl citrate |

Showing 20 of 168 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The product code above is the BNF-style identifier recorded for this product. It is not a PL number.

<!-- review:begin uk-lic-20261106-fentanyl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "It is not a PL number. Only one authorisation (single-ingredient, valid) is recorded." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-fentanyl-1 -->

<!-- review:begin uk-lf-20261225-fentanyl-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Fentanyl the data hold 168 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 159 |
| BNF chapter | Anaesthesia | 9 |
| Single ingredient or combination | Combination product | 138 |
| Single ingredient or combination | Single ingredient | 30 |
| BNF product | Fentanyl | 34 |
| BNF product | Opiodur | 15 |
| BNF product | Durogesic | 9 |
| BNF product | Abstral | 6 |
| BNF product | Actiq | 6 |
| BNF product | Cynril | 6 |
| BNF product | 22 further value(s) | 92 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 168 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-fentanyl-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (drug-disease contraindication links from the TxGNN knowledge graph, not from label text). Those most relevant to this report include:
  - Respiratory and airway: chronic obstructive pulmonary disease, asthma (intrinsic and allergic)
  - Cardiovascular: hypertension, hypotensive disorder, orthostatic hypotension, long QT syndrome, torsades de pointes
  - Hepatic, renal and gastrointestinal: liver failure, liver disease, kidney disease, pancreatitis, gallbladder disease, inflammatory bowel disease
  - Neurological and psychiatric: multiple system atrophy, basal ganglia disease, anxiety disorder, substance abuse/dependence
  - Other: benign prostatic hyperplasia, potassium deficiency disease
- **Drug interactions**: 100 interactions were identified (DDInter). Examples:
  - *Major*: alvimopan, aprepitant, bupropion, clarithromycin, clotrimazole, dexamethasone, dolasetron, fenfluramine, granisetron, lorcaserin
  - *Moderate*: atropine, cimetidine, clidinium, dicyclomine, dronabinol, eluxadoline, glycopyrronium, hyoscyamine
- **Concern specific to the predicted indication**: fentanyl may worsen water retention or hyponatraemia.

Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model score (L5), with no clinical trials or publications. The proposed mechanism is not plausible for a receptor-level defect, and fentanyl's safety profile (including possible worsening of hyponatraemia) argues against pursuing this indication.

**To proceed, the following is needed:**
- Original approved indication and SmPC-based warnings and contraindications for the UK products
- Mechanism of action data
- Evidence of a plausible mechanistic link to AVPR2-mediated water retention (preclinical or mechanistic studies)
- Safety assessment of effects on sodium and water balance
- Review of the Tourette syndrome prediction only if supporting clinical evidence emerges

<!-- review:begin uk-lic-20261124c-fentanyl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original approved indication and SmPC-based warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-fentanyl-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation (single-ingredient, valid) is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fentanyl citrate prescribing information, Phlow Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58dcd3f7-e3d8-4929-a186-8f680a51ff11) |
| 2026-11-24 | Corrected: "Fentanyl is a potent mu-opioid receptor agonist, available in the UK as a transdermal patch." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Original approved indication and SmPC-based warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 168 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

