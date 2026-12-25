---
layout: default
title: Cefuroxime
parent: Model Prediction Only (L5)
nav_order: 144
evidence_level: L5
indication_count: 8
monitor_inn: "cefuroxime"
predicted_indications: ["hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia", "Peptostreptococcus infectious disease", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy"]
last_modified_at: 2026-11-20
description: "Cefuroxime: predicted new indication hyperamylasemia (evidence level L5). In the UK: 19 NHSBSA BNF presentation codes"
---

# Cefuroxime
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

## Cefuroxime: second-generation cephalosporin (beta-lactam antibiotic) → hyperamylasemia
{: .text-alpha }

## One-Sentence Summary

Cefuroxime is a second-generation cephalosporin antibiotic that inhibits bacterial cell wall synthesis. The TxGNN model predicts it may be relevant to **hyperamylasemia**, with a score of 0.9976. There are **no clinical trials** and **no publications** supporting this prediction, so it should be regarded as a model output only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | hyperamylasemia |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (19 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 19 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for cefuroxime: "Cefuroxime is a bactericidal agent that acts by inhibition of bacterial cell wall synthesis. Cefuroxime has activity in the presence of some beta-lactamases, both penicillinases and cephalosporinases, of Gram-negative and Gram-positive bacteria." ([DailyMed: cefuroxime sodium prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a145288-733a-4966-b7ae-dc96eb103d8c), label version 2025-03-27; accessed 2026-11-19.) Cefuroxime is a beta-lactam antibiotic that acts by inhibiting bacterial cell wall synthesis, and it has no known effect on serum amylase.

No plausible mechanistic link between cefuroxime and hyperamylasemia has been identified. Hyperamylasemia is a laboratory finding that can arise from a range of causes (for example pancreatic or salivary gland conditions), and an antibacterial agent has no recognised action on it. The high TxGNN score therefore appears to be an artefact of the model's pattern-based prediction rather than a pharmacologically grounded signal. No similarity analysis between the drug's existing uses and this condition is available.

<!-- review:begin uk-lt-20261225-cefuroxime-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Cefuroxime as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04161599](https://clinicaltrials.gov/study/NCT04161599) | Preoperative Oral Antibiotics With vs Without Mechanical Bowel Preparation to Reduce Surgical Site Infections Following Colonic Resection: an Internat… | Phase 4 | Unknown | 968 | Royal Marsden Hospital, Imperial College of London | 2022-03-01 – 2024-07 |
| [NCT05609240](https://clinicaltrials.gov/study/NCT05609240) | Colo-Pro_2: Bolus-continuous Infusion Cefuroxime Prophylaxis for the Prevention of Infections After Colorectal Surgery | Phase 2 | Unknown | 180 | TheUniversity of Birmingham · Leeds Teaching Hospitals · Aneurin Bevan University Health Board | 2023-05-10 – 2025-05-01 |
| [NCT02445859](https://clinicaltrials.gov/study/NCT02445859) | Continuous Antibiotic Prophylaxis in Colorectal Surgery | Phase 2 | Completed | 90 | Leeds Teaching Hospitals NHS Trust | 2015-08 – 2017-05 |
| [NCT00136344](https://clinicaltrials.gov/study/NCT00136344) | Study of Antibiotic Prophylaxis for Endophthalmitis Following Cataract Surgery | N/A | Completed | 35000 | Axminster Hospital · West of England Eye Unit, Royal Devon & Exeter Hospital (Wonford) · Ipswich Hospital and 5 more site(s) | 2003-09 – 2006-05 |
| [NCT00355602](https://clinicaltrials.gov/study/NCT00355602) | Antibiotics for the Treatment of Ulcerative Colitis | N/A | Completed | 40 | Ninewells Hospital and Medical School | 2006-07 – 2008-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-cefuroxime-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501021J0AAACAC | Cefuroxime 1.5g powder for solution for injection vials | Cefuroxime sodium |
| 0501021K0AAADAD | Cefuroxime 125mg granules for oral suspension sachets | Cefuroxime axetil |
| 0501021K0AAAAAA | Cefuroxime 125mg tablets | Cefuroxime axetil |
| 0501021K0AAACAC | Cefuroxime 125mg/5ml oral suspension | Cefuroxime axetil |
| 0501021J0AAAAAA | Cefuroxime 250mg powder for solution for injection vials | Cefuroxime sodium |
| 0501021K0AAABAB | Cefuroxime 250mg tablets | Cefuroxime axetil |
| 1103010T0AAAAAA | Cefuroxime 5% eye drops | Cefuroxime sodium |
| 1103010T0AAACAC | Cefuroxime 5% eye drops preservative free | Cefuroxime sodium |
| 0501021J0AAABAB | Cefuroxime 750mg powder for solution for injection vials | Cefuroxime sodium |
| 0501021J0BCACAC | Britacef 1.5g powder for solution for injection vials | Cefuroxime sodium |
| 0501021J0BCAAAA | Britacef 250mg powder for solution for injection vials | Cefuroxime sodium |
| 0501021J0BCABAB | Britacef 750mg powder for solution for injection vials | Cefuroxime sodium |
| 0501021J0BBACAC | Zinacef 1.5g powder for solution for injection vials | Cefuroxime sodium |
| 0501021J0BBAAAA | Zinacef 250mg powder for solution for injection vials | Cefuroxime sodium |
| 0501021J0BBABAB | Zinacef 750mg powder for solution for injection vials | Cefuroxime sodium |
| 0501021K0BBAAAA | Zinnat 125mg tablets | Cefuroxime axetil |
| 0501021K0BBACAC | Zinnat 125mg/5ml oral suspension | Cefuroxime axetil |
| 0501021K0BBABAB | Zinnat 250mg tablets | Cefuroxime axetil |
| 0501021K0BBADAD | Zinnat Suspension 125mg granules sachets | Cefuroxime axetil |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The data compiled for this report do not include indication text or dosage form for these records.

<!-- review:begin uk-lic-20261106-cefuroxime-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are single-ingredient products and both are currently valid. The data compiled for this report do not include indication text or dosage form for these records." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-cefuroxime-1 -->

<!-- review:begin uk-lf-20261225-cefuroxime-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Cefuroxime the data hold 19 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 17 |
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Combination product | 10 |
| Single ingredient or combination | Single ingredient | 9 |
| BNF product | Cefuroxime axetil | 4 |
| BNF product | Zinnat | 4 |
| BNF product | Cefuroxime sod (Parent) | 3 |
| BNF product | Britacef | 3 |
| BNF product | Zinacef | 3 |
| BNF product | Cefuroxime sod (Eye) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 19 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-cefuroxime-1 -->

## Safety Considerations

- **Drug Interactions**: 143 potential interactions were identified in the data compiled for this report. Those listed are all of moderate severity and include:
  - Acid-suppressing agents: famotidine, ranitidine, cimetidine, nizatidine, and the proton pump inhibitors omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole and rabeprazole
  - Antacids: aluminium hydroxide, calcium carbonate, magaldrate, magnesium carbonate, magnesium hydroxide and magnesium oxide
  - Aminoglycosides: kanamycin and neomycin
  - Balsalazide

Please refer to the SmPC and BNF for full safety information, including warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on the model score, with no clinical trials, no supporting literature and no plausible mechanistic link between a beta-lactam antibiotic and hyperamylasemia. The evidence level is L5.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis linking cefuroxime to the pathophysiology of hyperamylasemia
- Detailed mechanism of action data for cefuroxime
- Any preclinical or clinical studies directly addressing this condition
- Warnings and contraindications from the SmPC and BNF, which are not available in the data compiled for this report

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are single-ingredient products and both are currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: cefuroxime sodium prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a145288-733a-4966-b7ae-dc96eb103d8c) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 19 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

