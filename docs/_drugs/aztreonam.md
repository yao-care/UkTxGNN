---
layout: default
title: Aztreonam
parent: Model Prediction Only (L5)
nav_order: 90
evidence_level: L5
indication_count: 10
monitor_inn: "Aztreonam"
predicted_indications: ["hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia", "gonococcal urethritis", "Ureaplasma urethritis", "blood group incompatibility", "premalignant hematological system disease", "epiglottitis", "monoclonal gammopathy", "xanthogranulomatous pyelonephritis"]
last_modified_at: 2026-11-24
description: "Aztreonam: predicted new indication Hyperamylasemia (evidence level L5). Approved use: Urinary tract infection, Pseudomonas aeruginosa infection…"
---

# Aztreonam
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

## Aztreonam: From Gram-Negative Infections to Hyperamylasemia
{: .text-alpha }

## One-Sentence Summary

Aztreonam is a monobactam antibiotic, recorded in the knowledge graph for gram-negative infections such as urinary tract infection, Pseudomonas aeruginosa infection, peritonitis and Escherichia coli infection.
The TxGNN model's top-ranked prediction is **hyperamylasemia**, but **no clinical trials and no publications** support it, and no plausible mechanistic link has been identified.
The better-supported (though still limited) candidate in this list is **gonococcal urethritis**, with 6 publications (one 2020 single-arm open-label trial and several 1980s studies).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection, Pseudomonas aeruginosa infection, peritonitis, rhinoscleroma, Escherichia coli infection, endometritis (relations recorded in the knowledge graph; no approved indication text is available in the UK BNF presentation code records) |
| Predicted New Indication | Hyperamylasemia |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-aztreonam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Urinary tract infection, Pseudomonas aeruginosa infection, peritonitis, rhinoscleroma, Escherichia coli infection, endometritis (relations recorded in the knowledge graph; no approved indication text is available in the UK licence record)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-aztreonam-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for aztreonam: "Aztreonam is a bactericidal agent that acts by inhibition of bacterial cell wall synthesis. Aztreonam has activity in the presence of some beta-lactamases, both penicillinases and cephalosporinases, of Gram-negative and Gram-positive bacteria." ([DailyMed: aztreonam prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d4500795-3b07-4a7d-b432-73cafbb3dbc6), label version 2024-06-03; accessed 2026-11-19.) From general knowledge, aztreonam is a monobactam that inhibits bacterial penicillin-binding protein 3 (PBP3) and acts against gram-negative bacteria.

For hyperamylasemia, there is no plausible link. Amylase elevation is not an infective process that a cell-wall-targeting antibacterial would be expected to correct. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The second and third predictions (polyclonal hyperviscosity syndrome and congenital analbuminemia) are similarly implausible, as aztreonam has no action on immunoglobulin or albumin biology.

Among the other predictions, **gonococcal urethritis** is biologically plausible, since aztreonam has in vitro activity against *Neisseria gonorrhoeae*. However, this is a close extension of its existing antibacterial spectrum rather than a novel repurposing, and aztreonam-resistant gonococci have been reported.

## Clinical Trial Evidence

Currently no related clinical trials registered for hyperamylasemia (and none for any of the other top-10 predicted indications).

## Literature Evidence

Currently no related literature available for hyperamylasemia.

For context, the literature retrieved for the most evidence-supported alternative prediction, gonococcal urethritis, is below. These do not support the lead prediction.

<!-- review:begin uk-lic-20261106-aztreonam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is listed. The record does not include approved indication text, so no approved indications can be stated from it." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-aztreonam-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33077658](https://pubmed.ncbi.nlm.nih.gov/33077658/) | 2020 | Single-arm open-label trial | Antimicrob Agents Chemother | Single intramuscular 2 g aztreonam dose tested for *N. gonorrhoeae*, motivated by ceftriaxone-resistance concerns |
| [3157346](https://pubmed.ncbi.nlm.nih.gov/3157346/) | 1985 | Clinical study | Antimicrob Agents Chemother | Aztreonam 1 g IM vs spectinomycin 2 g IM: no failures with either drug in uncomplicated gonorrhoea |
| [3095216](https://pubmed.ncbi.nlm.nih.gov/3095216/) | 1986 | Clinical study | Genitourin Med | Single 1 g IM dose cleared infection in 61 men and 26 women at all sites except one pharyngeal infection |
| [6225808](https://pubmed.ncbi.nlm.nih.gov/6225808/) | 1983 | In vitro / effectiveness study | J Infect Dis | Activity against penicillin-resistant gonococci |
| [3937450](https://pubmed.ncbi.nlm.nih.gov/3937450/) | 1985 | Epidemiologic and therapeutic study | Hinyokika Kiyo | Single-dose aztreonam therapy for gonorrhoeal infections |
| [11406757](https://pubmed.ncbi.nlm.nih.gov/11406757/) | 2001 | Resistance surveillance | J Infect Chemother | Emergence of cephem- and aztreonam-highly-resistant non-β-lactamase-producing gonococci |

<!-- review:begin uk-lt-20261225-aztreonam-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Aztreonam as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03696290](https://clinicaltrials.gov/study/NCT03696290) | Value of Inhaled Treatment With Aztreonam Lysine in Bronchiectasis | Phase 4 | Terminated | 34 | Torbay Hospital · Royal Papworth hospital NHS Foundation Trust · Cardiff & Vale University Local Health Board and 11 more site(s) | 2019-10-19 – 2025-03-04 |
| [NCT02894684](https://clinicaltrials.gov/study/NCT02894684) | Aztreonam for Inhalation Solution (AZLI) for the Treatment of Exacerbations of Cystic Fibrosis | Phase 4 | Completed | 16 | Liverpool Heart & Chest Hospital NHS Trust | 2017-01 – 2019-09 |
| [NCT00423657](https://clinicaltrials.gov/study/NCT00423657) | Comparative Study of Ceftaroline vs. Vancomycin Plus Aztreonam in Adult Subjects With Complicated Skin Infections | Phase 3 | Completed | 680 | Investigational Site | 2007-03 – 2007-12 |
| [NCT00757237](https://clinicaltrials.gov/study/NCT00757237) | Aztreonam for Inhalation Solution vs Tobramycin Inhalation Solution in Patients With Cystic Fibrosis & Pseudomonas Aeruginosa | Phase 3 | Completed | 274 | Sheffield · Belfast · Cambridge and 5 more site(s) | 2008-08 – 2010-11 |
| [NCT01689207](https://clinicaltrials.gov/study/NCT01689207) | To Investigate the Safety and Tolerability of Aztreonam-Avibactam (ATM-AVI) | Phase 1 | Completed | 222 | Research Site | 2012-09 – 2014-12 |
| [NCT03376529](https://clinicaltrials.gov/study/NCT03376529) | Phase 1 Study to Evaluate DDI, PK, Safety, Tolerability of SPR741 | Phase 1 | Completed | 27 | Simbec Research, Ltd. | 2017-11-10 – 2017-12-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-aztreonam-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501023A0AAABAB | Aztreonam 1g powder for solution for injection vials | Aztreonam |
| 0501023A0AAAAAA | Aztreonam 2g powder for solution for injection vials | Aztreonam |
| 0501023A0AAACAC | Aztreonam 500mg powder for solution for injection vials | Aztreonam |
| 0501023A0BBABAB | Azactam 1g powder for solution for injection vials | Aztreonam |
| 0501023A0BBAAAA | Azactam 2g powder for solution for injection vials | Aztreonam |
| 0501023A0BBACAC | Azactam 500mg powder for solution for injection vials | Aztreonam |
| 0501023A0AAAFAF | Aztreonam 75mg neb soln vials with device | Aztreonam |
| 0501023A0BCAAAF | Cayston 75mg neb soln vials with Altera Nebuliser Handset | Aztreonam |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-aztreonam-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Aztreonam the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Aztreonam | 4 |
| BNF product | Azactam | 3 |
| BNF product | Cayston | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-aztreonam-1 -->

## Safety Considerations

- **Relations recorded in the knowledge graph (not label text)**: contraindication relations are recorded for kidney disease, pyoureter, liver disease, gallbladder disease, *Clostridium difficile* colitis, perinatal necrotizing enterocolitis and bronchial disease. These should be verified against the SmPC.
- **Drug Interactions**: 27 interactions were identified in total. Those graded Moderate are picosulfuric acid, dicoumarol and warfarin (monitor anticoagulant effect). Others, graded Unknown, include vancomycin, amikacin, metronidazole, amphotericin B, tacrolimus, heparin, aciclovir, fluconazole, morphine, ondansetron and several proton pump inhibitors (omeprazole, pantoprazole, lansoprazole).

Please refer to the SmPC and BNF for authoritative warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- Hyperamylasemia has no supporting trials or publications and no plausible mechanism, so the evidence level is L5 (model prediction only). The same applies to the other highest-scoring predictions.

**To proceed, the following is needed:**
- Mechanism of action data and UK label text (warnings, contraindications, approved indications) for the listed product
- If a repurposing question is pursued, refocus on gonococcal urethritis, which would need modern comparative trial data, resistance surveillance and a review against current UK gonorrhoea guidance
- For hyperamylasemia, a clear biological hypothesis before any further investigation

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is listed. The record does not include approved indication text, so no approved indications can be " | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: aztreonam prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d4500795-3b07-4a7d-b432-73cafbb3dbc6) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Urinary tract infection, Pseudomonas aeruginosa infection, peritonitis, rhinoscleroma, Escherichia coli infection, endometritis (relations recorded in the knowledge graph; no approved indication text is available in the UK licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

