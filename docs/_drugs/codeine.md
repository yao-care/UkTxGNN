---
layout: default
title: Codeine
parent: Model Prediction Only (L5)
nav_order: 189
evidence_level: L5
indication_count: 3
monitor_inn: "codeine"
predicted_indications: ["nasal cavity disease", "trigeminal autonomic cephalalgia", "allergic urticaria"]
last_modified_at: 2026-11-24
description: "Codeine: predicted new indication nasal cavity disease (evidence level L5). In the UK: 91 NHSBSA BNF presentation codes"
---

# Codeine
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

## Codeine: Opioid analgesic → nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Codeine is an opioid analgesic and antitussive listed in the UK BNF prescribing codes in many single-ingredient and combination products, including combination tablets with ibuprofen.
The TxGNN model predicts it may be relevant to **nasal cavity disease**, but there are **no registered clinical trials** and only **1 publication** (a case report describing harm rather than benefit).
Evidence is limited to the model prediction.

<!-- review:begin uk-lic-20261124b-codeine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Codeine is an opioid analgesic and antitussive that is currently marketed in the UK as a combination tablet with ibuprofen." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-codeine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | nasal cavity disease |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (91 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 91 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for codeine: "Codeine sulfate is an opioid agonist relatively selective for the mu-opioid receptor, but with a much weaker affinity than morphine. The analgesic properties of codeine have been speculated to come from its conversion to morphine, although the exact mechanism of analgesic action remains unknown." ([DailyMed: codeine sulfate prescribing information, Lannett Company, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5819bdf7-300e-45b8-8f3a-447b53656293), label version 2026-01-16; accessed 2026-11-19.) Codeine is a well-known opioid with antitussive and mild analgesic effects, and it is commonly used for symptom relief in upper respiratory conditions.

The high model score likely reflects shared links to nasal and upper airway conditions in the data used to train the model. However, there is no plausible mechanism by which codeine would treat structural or inflammatory disease of the nasal cavity. The only publication retrieved describes a nasal stone (rhinolith) formed around a hardened mixture of codeine and opium that had been lodged in the nose. That is a complication linked to the drug, not a therapeutic benefit. The prediction should therefore be treated as a statistical signal rather than a credible treatment hypothesis.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17315836](https://pubmed.ncbi.nlm.nih.gov/17315836/) | 2007 | Case report | Ear, Nose & Throat Journal | A 21-year-old man had a unilateral rhinolith formed around an impacted foreign body, which proved to be a hardened mixture of codeine and opium. It was removed under local anaesthesia. No therapeutic effect was reported. |

---

<!-- review:begin uk-lt-20261225-codeine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Codeine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00784810](https://clinicaltrials.gov/study/NCT00784810) | A Study to Compare Oxycodone/Naloxone Prolonged Release Against Codeine/Paracetamol in the Treatment of Moderate to Severe Chronic Low Back Pain or Pa… | Phase 4 | Completed | 247 | Coventry | 2009-02 – 2011-06 |
| [NCT00324038](https://clinicaltrials.gov/study/NCT00324038) | Buprenorphine in the Treatment of Osteoarthritis (OA) in the Elderly | Phase 4 | Completed | 219 | Napp Pharmaceuticals Ltd | 2006-03 – 2007-12 |
| [NCT00386269](https://clinicaltrials.gov/study/NCT00386269) | Double Blind Randomized Study Into the Efficacy of Codeine Phosphate Analgesia After Cleft Palate Repair in Infants | Phase 4 | Completed | 44 | Great Ormond Street Hospital, Anaesthetics | 2004-01 – 2007-09 |
| [NCT04332536](https://clinicaltrials.gov/study/NCT04332536) | Limitations of Aerobic Capacity in Chronic Heart Failure | N/A | Completed | 91 | Leeds Teaching Hospitals NHS Trust | 2019-12-01 – 2024-10-18 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-codeine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0407020C0AAALAL | Codeine 10mg suppositories | Codeine phosphate |
| 0407020C0AAAYAY | Codeine 10mg/5ml oral liquid | Codeine phosphate |
| 0407020C0AAAQAQ | Codeine 15mg suppositories | Codeine phosphate |
| 0407020C0AAADAD | Codeine 15mg tablets | Codeine phosphate |
| 0309010C0AAAAAA | Codeine 15mg/5ml linctus | Codeine phosphate |
| 0309010C0AAADAD | Codeine 15mg/5ml linctus sugar free | Codeine phosphate |
| 0407020C0AABCBC | Codeine 1mg suppositories | Codeine phosphate |
| 0407020C0AABBBB | Codeine 20mg suppositories | Codeine phosphate |
| 0407020C0AAABAB | Codeine 25mg/5ml oral solution | Codeine phosphate |
| 0407020C0AAASAS | Codeine 30mg suppositories | Codeine phosphate |
| 0407020C0AAAEAE | Codeine 30mg tablets | Codeine phosphate |
| 0407020C0AAAHAH | Codeine 30mg/1ml solution for injection ampoules | Codeine phosphate |
| 0407020C0AAAPAP | Codeine 30mg/5ml oral solution | Codeine phosphate |
| 0309010C0AAACAC | Codeine 3mg/5ml linctus paediatric | Codeine phosphate |
| 0309010C0AAAEAE | Codeine 3mg/5ml linctus paediatric sugar free | Codeine phosphate |
| 0407020C0AAANAN | Codeine 50mg/5ml oral solution | Codeine phosphate |
| 0407020C0AAAKAK | Codeine 5mg suppositories | Codeine phosphate |
| 0407020C0AAAXAX | Codeine 5mg/5ml oral liquid | Codeine phosphate |
| 0407020C0AABABA | Codeine 6.75mg/5ml oral solution | Codeine phosphate |
| 0407020C0AAAFAF | Codeine 60mg tablets | Codeine phosphate |

Showing 20 of 91 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-codeine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Codeine the data hold 91 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 71 |
| BNF chapter | Respiratory System | 10 |
| BNF chapter | Musculoskeletal and Joint Diseases | 8 |
| BNF chapter | Gastro-Intestinal System | 2 |
| Single ingredient or combination | Combination product | 67 |
| Single ingredient or combination | Single ingredient | 24 |
| BNF product | Codeine phosphate (Analgesic) | 20 |
| BNF product | Co-codamol | 17 |
| BNF product | Kapake | 6 |
| BNF product | Codeine phosphate (Cough) | 4 |
| BNF product | Codipar | 3 |
| BNF product | Solpadol | 3 |
| BNF product | 31 further value(s) | 38 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 91 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-codeine-1 -->

## Safety Considerations

- **Drug Interactions**: 449 interactions were identified in the data compiled for this report. Major-level interactions include **alvimopan** and **bupropion**. Moderate-level interactions include atropine, cimetidine, dexamethasone, glycopyrronium, granisetron, hyoscyamine, loperamide, dicyclomine, dronabinol and fenfluramine.

For full warnings, contraindications and dosing, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a very high model score alone. The single publication describes a complication from foreign-body opioid material in the nose, not a treatment effect, and there are no trials. No credible mechanism supports codeine for nasal cavity disease.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible biological rationale for nasal cavity disease
- Any clinical or preclinical study that directly tests codeine in nasal cavity disease
- Label-based warnings and contraindications from the SmPC and BNF
- A defined target condition within nasal cavity disease, so that benefit can be weighed against opioid risks (dependence, respiratory depression)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: codeine sulfate prescribing information, Lannett Company, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5819bdf7-300e-45b8-8f3a-447b53656293) |
| 2026-11-24 | Corrected: "Codeine is an opioid analgesic and antitussive that is currently marketed in the UK as a combination tablet with ibuprofen." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 91 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

