---
layout: default
title: Daptomycin
parent: Model Prediction Only (L5)
nav_order: 207
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Daptomycin: predicted new indication Osteoarthritis (evidence level L5). Approved use: Not recorded in the data compiled for this report"
monitor_inn: "Daptomycin"
predicted_indications: ["osteoarthritis", "rheumatoid arthritis", "gout", "pseudoachondroplasia", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachyolmia-amelogenesis imperfecta syndrome"]
---

# Daptomycin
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

## Daptomycin: From Gram-Positive Infections to Osteoarthritis
{: .text-alpha }

## One-Sentence Summary

Daptomycin is an intravenous cyclic lipopeptide antibiotic. The data compiled for this report do not record an approved indication text for the UK products.
The TxGNN model predicts it may be effective for **osteoarthritis** (score 0.9986), but there are **no registered clinical trials**, and the **10 publications** retrieved mostly concern bone and joint *infections* rather than osteoarthritis itself. This is a model prediction with weak supporting evidence.

<!-- review:begin uk-lic-20261124c-daptomycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report do not record an approved indication text for the UK authorisation." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-daptomycin-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report |
| Predicted New Indication | Osteoarthritis |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for daptomycin: "Daptomycin is an antibacterial drug. […] Daptomycin binds to bacterial cell membranes and causes a rapid depolarization of membrane potential. This loss of membrane potential causes inhibition of DNA, RNA, and protein synthesis, which results in bacterial cell death." ([DailyMed: Dapzura Rt (daptomycin) prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb1283e1-35b8-425c-b338-d9ac0c7161f8), label version 2022-01-25; accessed 2026-11-19.) Daptomycin is generally known as a cyclic lipopeptide antibiotic active against Gram-positive bacteria, but its original indication text was not captured for this report.

For osteoarthritis, the mechanistic case is weak. The retrieved literature describes daptomycin treating Gram-positive osteoarticular and prosthetic joint infections (for example *Staphylococcus*), which is antibacterial use and not treatment of degenerative osteoarthritis. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence of a disease-modifying effect.

**Other predictions of note:**
- **Rheumatoid arthritis** (score 0.9984, evidence level L4): a 2025 preclinical study (PMID 39571268) reports that daptomycin reduced collagen-induced arthritis in mice by suppressing inflammatory cytokines and NF-κB signalling. A follow-up study of daptomycin-derived lipopeptides (PMID 40923559) supports this idea. No human data exist, so this is the more scientifically interesting research question, though still preclinical.
- **Osteoarthritis susceptibility, gout and rare skeletal dysplasias** (pseudoachondroplasia, Hunter-Thompson acromesomelic dysplasia, brachyolmia and others) have no credible therapeutic link. The gout report describes daptomycin-induced rhabdomyolysis followed by gouty arthritis, which is an adverse event signal and not evidence of benefit.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Publications retrieved for osteoarthritis (up to 10 shown). Most address joint infection and not osteoarthritis.

<!-- review:begin uk-lic-20261106-daptomycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is recorded as valid; none are cancelled." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-daptomycin-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23519823](https://pubmed.ncbi.nlm.nih.gov/23519823/) | 2013 | Cohort | International Orthopaedics | Safety and efficacy of high-dose daptomycin plus rifampicin in Gram-positive osteoarticular infections |
| [17999973](https://pubmed.ncbi.nlm.nih.gov/17999973/) | 2008 | Cohort | J Antimicrob Chemother | Daptomycin versus standard therapy for osteoarticular infections with *S. aureus* bacteraemia |
| [22511636](https://pubmed.ncbi.nlm.nih.gov/22511636/) | 2012 | Cohort | J Antimicrob Chemother | Clinical experience in knee and hip periprosthetic joint infections |
| [26235888](https://pubmed.ncbi.nlm.nih.gov/26235888/) | 2015 | Cohort | Int J Antimicrob Agents | High-dose daptomycin (>6 mg/kg) for complicated bone, joint and implant-associated Gram-positive infections |
| [21477701](https://pubmed.ncbi.nlm.nih.gov/21477701/) | 2010 | Cohort | Medicina Clínica | EU-CORE registry data on routine daptomycin use in Spain |
| [23312602](https://pubmed.ncbi.nlm.nih.gov/23312602/) | 2013 | Survey/Review | Int J Antimicrob Agents | Survey of current prosthetic joint infection management practices |
| [25650692](https://pubmed.ncbi.nlm.nih.gov/25650692/) | 2015 | Cohort | Surgical Infections | Ten-year microbiological profile of staphylococci in osteoarticular infections |
| [22854340](https://pubmed.ncbi.nlm.nih.gov/22854340/) | 2012 | In vitro | J Antibiotics | Antibiotic susceptibility of staphylococci from prosthetic joint infections |
| [32206362](https://pubmed.ncbi.nlm.nih.gov/32206362/) | 2020 | Case report | Case Reports in Orthopedics | Chronic *Corynebacterium striatum* septic arthritis in a patient referred for knee arthroplasty |
| [41853106](https://pubmed.ncbi.nlm.nih.gov/41853106/) | 2026 | Case report | ASM Case Reports | Septic arthritis due to *Corynebacterium propinquum* in a native joint |

---

<!-- review:begin uk-lt-20261225-daptomycin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Daptomycin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01792804](https://clinicaltrials.gov/study/NCT01792804) | Staphylococcus Aureus Bacteremia Antibiotic Treatment Options | Phase 3 | Completed | 215 | Nottingham | 2013-12 – 2020-03-26 |
| [NCT00428844](https://clinicaltrials.gov/study/NCT00428844) | Study of Daptomycin in Subjects Undergoing Surgery for Osteomyelitis Associated With an Infected Prosthetic Caused by Staphylococci | Phase 2 | Completed | 75 | Nuffield Orthopaedics Centre, Bone Infection Unit · The Royal Infirmary of Edinburgh at Little France · Brownlee Centre - Gartnavel General Hospital | 2007-06-26 – 2010-06-23 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-daptomycin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501070Y0AAAAAA | Daptomycin 350mg powder for solution for infusion vials | Daptomycin |
| 0501070Y0AAABAB | Daptomycin 500mg powder for solution for infusion vials | Daptomycin |
| 0501070Y0BBAAAA | Cubicin 350mg pdr for concentrate for inf vials | Daptomycin |
| 0501070Y0BBABAB | Cubicin 500mg pdr for concentrate for inf vials | Daptomycin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-daptomycin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Daptomycin the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Daptomycin | 2 |
| BNF product | Cubicin | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-daptomycin-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph** (these come from the TxGNN knowledge graph, not from product label text): myopathy, muscular disease, skeletal muscle disease, familial periodic paralysis, diarrhoeal disease, *Clostridium difficile* colitis, perinatal necrotising enterocolitis, eosinophilic pneumonia, pulmonary eosinophilia, peripheral neuropathy and peripheral nervous system disease. The muscle-related signal is consistent with the rhabdomyolysis case report retrieved for gout.
- **Drug Interactions** (12 recorded):
  - *Moderate:* picosulfuric acid, rosuvastatin, simvastatin, iobenguane (I-131), ibuprofen, diclofenac, celecoxib, ethinylestradiol, ciclosporin, mycophenolic acid
  - *Minor:* dicoumarol, warfarin
  - Concurrent statin use deserves particular attention given the muscle toxicity signal.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The osteoarthritis prediction rests on model output alone, with no trials and no literature showing benefit in degenerative osteoarthritis; the retrieved papers concern infection. A knowledge-graph muscle toxicity signal adds a safety concern for a chronic, non-infectious condition.

**To proceed, the following is needed:**
- Mechanistic and preclinical evidence of benefit in osteoarthritis specifically (none currently exists)
- Confirmation of the approved indication, dosage form and SmPC safety data for the UK products
- Mechanism of action data
- If pursuing a research question, rheumatoid arthritis is the more plausible direction: first replicate the 2025 collagen-induced arthritis findings and assess whether intravenous antibiotic dosing and muscle toxicity are acceptable for a chronic inflammatory condition

<!-- review:begin uk-lic-20261124c-daptomycin-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the approved indication, dosage form and SmPC safety data for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-daptomycin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is recorded as valid; none are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dapzura Rt (daptomycin) prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb1283e1-35b8-425c-b338-d9ac0c7161f8) |
| 2026-11-24 | Corrected: "The data compiled for this report do not record an approved indication text for the UK authorisation." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the approved indication, dosage form and SmPC safety data for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

