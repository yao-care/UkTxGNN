---
layout: default
title: Amikacin
parent: Model Prediction Only (L5)
nav_order: 48
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Amikacin: predicted new indication Paratyphoid fever (evidence level L5). Approved use: Bacterial pneumonia, Pseudomonas aeruginosa infection…"
monitor_inn: "Amikacin"
predicted_indications: ["paratyphoid fever", "diffuse scleroderma", "punctate epithelial keratoconjunctivitis", "typhoid fever", "epiglottitis", "salmonellosis", "congenital analbuminemia", "polyclonal hyperviscosity syndrome", "hyperamylasemia", "meningococcemia"]
---

# Amikacin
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

## Amikacin: From Bacterial Pneumonia to Paratyphoid Fever
{: .text-alpha }

## One-Sentence Summary

Amikacin is an aminoglycoside antibiotic, originally used for serious Gram-negative bacterial infections such as bacterial pneumonia, *Pseudomonas aeruginosa* infection and bacterial meningitis.
The TxGNN model predicts it may be effective for **paratyphoid fever**, but there are **no registered clinical trials** and only **8 publications** (mostly surveillance, antibiogram and case-report data) supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Bacterial pneumonia, *Pseudomonas aeruginosa* infection, bacterial meningitis and other Gram-negative infections (the UK BNF presentation code records compiled for this report contain no indication text) |
| Predicted New Indication | Paratyphoid fever |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-amikacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Bacterial pneumonia, *Pseudomonas aeruginosa* infection, bacterial meningitis and other Gram-negative infections (the UK authorisation record compiled for this report contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-amikacin-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for amikacin: "Amikacin, an aminoglycoside, binds to the prokaryotic ribosome, inhibiting protein synthesis in susceptible bacteria. It is bactericidal in vitro against Gram-positive and Gram-negative bacteria." ([DailyMed: amikacin sulfate prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f260ff2a-76a0-4672-9516-91c344b67890), label version 2026-07-27; accessed 2026-11-19.) Based on known information, amikacin is an aminoglycoside that inhibits bacterial protein synthesis by binding the 30S ribosomal subunit. It has proven activity against many Gram-negative organisms, and *Salmonella enterica* (the cause of paratyphoid fever) is susceptible to it in vitro. This makes the prediction biologically plausible.

However, the plausibility is limited. Aminoglycosides penetrate cells poorly, and *Salmonella* is an intracellular pathogen, so clinical efficacy in enteric fever is doubtful. Guideline-preferred agents (azithromycin, third-generation cephalosporins, and carbapenems for extensively drug-resistant strains) are used instead. The very high TxGNN score appears to reflect Gram-negative antibacterial class similarity rather than independent clinical support.

Other predictions for this drug (typhoid fever, salmonellosis, meningococcemia, epiglottitis) are similar in nature, with indirect or in vitro support only. Several others (diffuse scleroderma, hyperamylasemia, polyclonal hyperviscosity syndrome, congenital analbuminemia, punctate epithelial keratoconjunctivitis) have no plausible mechanistic link; their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18383953](https://pubmed.ncbi.nlm.nih.gov/18383953/) | 2007 | Prospective cohort | J Indian Med Assoc | 145 blood-culture-positive children with enteric fever; clinical profile and antibiotic sensitivity of *S. typhi* and *S. paratyphi* |
| [10505326](https://pubmed.ncbi.nlm.nih.gov/10505326/) | 1999 | Case report | Pediatr Hematol Oncol | Child with leukaemia and acalculous cholecystitis due to *S. paratyphi* B, treated successfully with cefepime, amikacin and granulocyte support |
| [2516600](https://pubmed.ncbi.nlm.nih.gov/2516600/) | 1989 | Clinical report | Mikrobiyol Bul | 48 patients with paratyphi B infection resistant to classical treatment; antibiotic therapy and antibiogram results |
| [27407999](https://pubmed.ncbi.nlm.nih.gov/27407999/) | 2007 | Observational (antibiogram) | Med J Armed Forces India | In vitro susceptibility of typhi and paratyphi A isolates in northern India; re-emergence of chloramphenicol sensitivity |
| [8354556](https://pubmed.ncbi.nlm.nih.gov/8354556/) | 1993 | Surveillance | Indian J Pathol Microbiol | Multidrug-resistant *S. typhi* strains were sensitive to aminoglycosides, including amikacin, and ciprofloxacin |
| [14596347](https://pubmed.ncbi.nlm.nih.gov/14596347/) | 2003 | Surveillance | New Microbiol | Occurrence of *S. typhi* and *S. paratyphi* in Jordan, 1988–2000 |
| [30724049](https://pubmed.ncbi.nlm.nih.gov/30724049/) | 2018 | Observational | Pak J Biol Sci | Isolation and identification of *S. paratyphi* from enteric fever patients in Quetta |
| [26905550](https://pubmed.ncbi.nlm.nih.gov/26905550/) | 2014 | Observational (antibiogram) | JNMA J Nepal Med Assoc | Blood culture isolates and antibiograms in a teaching hospital |

Closely related typhoid fever literature includes an in vitro study showing *S. typhi* susceptibility to amikacin and gentamicin ([PMID 19554971](https://pubmed.ncbi.nlm.nih.gov/19554971/)). A small comparative study ([PMID 2598731](https://pubmed.ncbi.nlm.nih.gov/2598731/)) reported a clinical effective rate of 36.4% with amikacin (11 patients) versus 100% with ofloxacin (64 patients). No randomised trials were identified.

---

<!-- review:begin uk-lt-20261225-amikacin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Amikacin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01315678](https://clinicaltrials.gov/study/NCT01315678) | Study to Evaluate Arikayce™ in CF Patients With Chronic Pseudomonas Aeruginosa Infections | Phase 3 | Completed | 302 | Birmingham · Glasgow · Leeds and 4 more site(s) | 2012-02-29 – 2013-09-18 |
| [NCT04310930](https://clinicaltrials.gov/study/NCT04310930) | Finding the Optimal Regimen for Mycobacterium Abscessus Treatment | Phase 2/3 | Recruiting | 300 | Belfast City Hospital · Birmingham Children's Hospital · Birmingham Heartlands Hospital and 14 more site(s) | 2020-03-02 – 2030-06-30 |
| [NCT01316276](https://clinicaltrials.gov/study/NCT01316276) | Extension Study of Liposomal Amikacin for Inhalation in Cystic Fibrosis (CF) Patients With Chronic Pseudomonas Aeruginosa (Pa) Infection | Phase 3 | Completed | 206 | Leeds · London · Nottingham and 1 more site(s) | 2012-10-05 – 2015-07-16 |
| [NCT02489955](https://clinicaltrials.gov/study/NCT02489955) | Antibiotic Nephrotoxicity in Adult Patients With Cystic Fibrosis | N/A | Unknown | – | Leeds Teaching Hospitals NHS Trust | 2015-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-amikacin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501040C0AAADAD | Amikacin 100mg/2ml solution for injection vials | Amikacin |
| 0501040C0AAAAAA | Amikacin 500mg/2ml solution for injection vials | Amikacin |
| 0501040C0BBACAD | Amikin 100mg/2ml solution for injection vials | Amikacin |
| 0501040C0BBAAAA | Amikin 500mg/2ml solution for injection vials | Amikacin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Within the BNF, amikacin falls under aminoglycoside antibacterials (BNF section 5.1.4).

<!-- review:begin uk-lic-20261106-amikacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report records one valid single-ingredient authorisation and no cancelled authorisations. Within the BNF, amikacin falls under aminoglycoside antibacterials (BNF section 5.1.4)." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amikacin-1 -->

---

<!-- review:begin uk-lf-20261225-amikacin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Amikacin the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Amikacin (Parenteral) | 2 |
| BNF product | Amikin | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-amikacin-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text)**: kidney disease, pyoureter, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disease, central nervous system origin vertigo, myasthenia gravis (including adult-onset), neuromuscular junction disease, parkinsonian disorders and Parkinson disease. These are consistent with the known nephrotoxic, ototoxic and neuromuscular-blocking risks of aminoglycosides.
- **Drug Interactions**: 100 interactions were identified. Those graded **Major** are:
  - Magnesium sulfate
  - Mannitol

  Moderate interactions include other aminoglycosides (kanamycin, neomycin), amphotericin B formulations, proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, pantoprazole, rabeprazole, dexlansoprazole), aminosalicylates (mesalazine, balsalazide, olsalazine), acetylsalicylic acid and exenatide.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted indication has no clinical trials, and the literature is limited to surveillance, in vitro and case-level data. The one small comparative report showed poor clinical response with amikacin. Poor intracellular penetration and well-established alternatives make repurposing unlikely to add value, apart from possibly rare multidrug-resistant cases.

**To proceed, the following is needed:**
- Prospective clinical data on amikacin for paratyphoid or enteric fever, especially in multidrug- or extensively drug-resistant cases
- Mechanism of action data and intracellular activity data against *Salmonella*
- The approved indication text and full safety information from the SmPC, so that safety screening can proceed
- A renal, auditory and neuromuscular safety monitoring plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report records one valid single-ingredient authorisation and no cancelled authorisations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: amikacin sulfate prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f260ff2a-76a0-4672-9516-91c344b67890) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Bacterial pneumonia, *Pseudomonas aeruginosa* infection, bacterial meningitis and other Gram-negative infections (the UK authorisation record compiled for this report contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

