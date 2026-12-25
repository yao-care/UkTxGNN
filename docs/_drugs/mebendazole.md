---
layout: default
title: Mebendazole
parent: Model Prediction Only (L5)
nav_order: 385
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
monitor_inn: "Mebendazole"
predicted_indications: ["acne (disease)"]
description: "Mebendazole: predicted new indication Acne (disease) (evidence level L5). In the UK: 8 NHSBSA BNF presentation codes"
---

# Mebendazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Mebendazole: Acne (disease)
{: .text-alpha }

## One-Sentence Summary

Mebendazole is an anthelmintic (worm-killing) medicine, originally used for threadworm (enterobiasis), roundworm (ascaridiasis) and whipworm (trichuriasis) infections.
The TxGNN model predicts it may be effective for **acne**, but **no clinical trials** and only **1 publication** were found, and that publication is unrelated to acne. The prediction is computational only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acne (disease) |
| TxGNN Prediction Score | 0.9920 |
| Evidence Level | L5 (model prediction only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for mebendazole: "Mebendazole, a benzimidazole, is an anthelmintic. […] Mebendazole interferes with cellular tubulin formation in the helminth and causes ultrastructural degenerative changes in its intestine. As a result, its glucose uptake and the digestive and reproductive functions are disrupted, leading to immobilization, inhibition of egg production and death of the helminth." ([DailyMed: Vermox (mebendazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a720c424-517a-461b-8e13-6c37caf8aa3f), label version 2021-10-05; accessed 2026-11-19.) Mebendazole is a benzimidazole anthelmintic. It is generally understood to bind parasite beta-tubulin, which blocks microtubule formation and glucose uptake in the worm.

This mechanism explains its activity against intestinal worms, but it does not obviously apply to acne. Acne involves excess sebum production, *Cutibacterium acnes* colonisation and inflammation of the hair follicle. No credible mechanistic link between tubulin inhibition and these processes has been established.

The high TxGNN score (0.9920) should therefore be read as a computational signal, not clinical support. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [7072899](https://pubmed.ncbi.nlm.nih.gov/7072899/) | 1982 | Case report | Am J Trop Med Hyg | Describes a patient in Venezuela with proliferative sparganosis (a tapeworm larval infection) who had acne-like skin lesions. It does not study acne or mebendazole as an acne treatment, so it is **off-topic** |

---

<!-- review:begin uk-lt-20261225-mebendazole-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Mebendazole as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03757403](https://clinicaltrials.gov/study/NCT03757403) | RDD1609 as a Treatment for Idiopathic Pruritus Ani | Phase 2 | Withdrawn | 0 | The Atherstone Surgery · University Hospitals Bristol NHS Foundation Trust- Location Bristol Royal Infirmary · Kings Medical Centre and 1 more site(s) | 2020-05-01 – 2020-12-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-mebendazole-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0505010D0AAADAD | Mebendazole 100mg chewable tablets sugar free | Mebendazole |
| 0505010D0AAAAAA | Mebendazole 100mg/5ml oral suspension | Mebendazole |
| 0505010D0BEAAAD | Boots Threadworm Treatment 100mg chewable tablets | Mebendazole |
| 0505010D0BCAAAD | Ovex 100mg chewable tablets | Mebendazole |
| 0505010D0BCABAA | Ovex 100mg/5ml oral suspension | Mebendazole |
| 0505010D0BDAAAD | Pripsen Mebendazole 100mg chewable tablets | Mebendazole |
| 0505010D0BBAAAD | Vermox 100mg chewable tablets | Mebendazole |
| 0505010D0BBABAA | Vermox 100mg/5ml oral suspension | Mebendazole |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above resembles a BNF-style classification code (BNF chapter 5, infections) rather than a standard PL number. Please check the MHRA register for the official authorisation details and approved indications.

---

<!-- review:begin uk-lf-20261225-mebendazole-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Mebendazole the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Mebendazole | 2 |
| BNF product | Ovex | 2 |
| BNF product | Vermox | 2 |
| BNF product | Boots Threadworm Treatment | 1 |
| BNF product | Pripsen (Mebendazole) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-mebendazole-1 -->

## Safety Considerations

- **Contraindications (knowledge-graph links, not label text):** liver disease and gallbladder disease.
- **Drug Interactions (10 recorded, from DDInter):**
  - **Moderate:** metronidazole, phenobarbital, carbamazepine, phenytoin, fosphenytoin, primidone, ritonavir, iodide I-131, iodide I-123.
  - **Minor:** cimetidine.
  - Several of these are anticonvulsants, which may lower mebendazole exposure through enzyme induction.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The acne prediction rests only on a model score. There are no registered trials, the single retrieved publication is off-topic, and no plausible mechanism links mebendazole to acne pathology.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis, supported by laboratory or preclinical data
- Any clinical or observational data on mebendazole in acne
- Formal mechanism of action data and full SmPC safety information

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vermox (mebendazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a720c424-517a-461b-8e13-6c37caf8aa3f) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

