---
layout: default
title: Vancomycin
parent: Model Prediction Only (L5)
nav_order: 652
drugbank_id: DB00512
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Vancomycin: predicted new indication Diffuse scleroderma (evidence level L5). Approved use: Clostridium difficile colitis (also staphylococcal infections…"
monitor_inn: "Vancomycin"
predicted_indications: ["diffuse scleroderma", "paratyphoid fever", "salmonellosis", "congenital analbuminemia", "hyperamylasemia", "polyclonal hyperviscosity syndrome", "typhoid fever", "blood group incompatibility", "streptococcal pneumonia", "premalignant hematological system disease"]
---

# Vancomycin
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

## Vancomycin: From Clostridium difficile Colitis to Diffuse Scleroderma
{: .text-alpha }

## One-Sentence Summary

Vancomycin is a glycopeptide antibiotic, originally used for Gram-positive infections such as *Clostridium difficile* colitis, staphylococcal infections and endocarditis.
The TxGNN model predicts it may be effective for **diffuse scleroderma**, but there are **no clinical trials** and only **1 publication** (an unrelated case report), so the prediction is most likely a TxGNN model (deep learning) artefact.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Clostridium difficile colitis (also staphylococcal infections, endocarditis, bacterial arthritis and staphylococcal pneumonia) |
| Predicted New Indication | Diffuse scleroderma |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

*Note: the data compiled for this report contain no approved indication text for the UK products. The original indications above come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.*

<!-- review:begin uk-lic-20261124c-vancomycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "*Note: the data compiled for this report contain no approved indication text for the UK product." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-vancomycin-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for vancomycin: "Vancomycin is an antibacterial drug. […] The bactericidal action of vancomycin results primarily from inhibition of cell-wall biosynthesis. In addition, vancomycin alters bacterial-cell-membrane permeability and RNA synthesis." ([DailyMed: Tyzavan (vancomycin) prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=72e9c5e2-07cc-4a8b-ba64-b2e7619ea560), label version 2026-08-19; accessed 2026-11-19.) Based on established pharmacology, vancomycin inhibits bacterial cell wall synthesis by binding the D-Ala-D-Ala termini of peptidoglycan precursors in Gram-positive bacteria. Its efficacy in its original infectious indications is well established.

Diffuse scleroderma, by contrast, is an autoimmune fibrotic disease. There is no plausible mechanistic link between a cell wall synthesis inhibitor and the pathology of scleroderma. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

For context, the other top-ranked predictions are also weak. Paratyphoid fever, salmonellosis and typhoid fever involve Gram-negative organisms that are intrinsically resistant to vancomycin. The one biologically plausible prediction is streptococcal pneumonia (rank 9, Gram-positive). However, this is an extension of existing antibacterial use rather than true repurposing, and beta-lactams remain first-line.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31541072](https://pubmed.ncbi.nlm.nih.gov/31541072/) | 2019 | Case report | The American Journal of Case Reports | A man with diffuse exfoliative rash, sepsis and eosinophilia, evaluated for erythroderma. It does not address scleroderma treatment and offers no support for the prediction. |

---

<!-- review:begin uk-lt-20261225-vancomycin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Vancomycin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00084266](https://clinicaltrials.gov/study/NCT00084266) | Nosocomial Pneumonia With Suspected Or Proven Methicillin-Resistant Staphylococcus Aureus (MRSA) | Phase 4 | Completed | 1225 | Pfizer Investigational Site | 2004-10 – 2010-03 |
| [NCT00087490](https://clinicaltrials.gov/study/NCT00087490) | Skin Structure Infections With Suspected or Proven Methicillin-Resistant Staphylococcus Aureus (MRSA) | Phase 4 | Completed | 1077 | Pfizer Investigational Site | 2004-10 – 2007-07 |
| [NCT02254967](https://clinicaltrials.gov/study/NCT02254967) | A Phase IIIB/IV Study to Compare the Efficacy of Vancomycin Therapy to Extended Duration of Fidaxomicin Therapy in the Clinical Cure of Clostridium Di… | Phase 4 | Completed | 364 | Site GB44003 · Site GB44006 · Site GB44008 and 3 more site(s) | 2014-11-06 – 2016-05-05 |
| [NCT00003805](https://clinicaltrials.gov/study/NCT00003805) | Prevention of Infection in Patients With Hematologic Cancer and Persistent Fever Caused by a Low White Blood Cell Count | Phase 3 | Completed | 859 | Royal Marsden Hospital | 1997-11 |
| [NCT00423657](https://clinicaltrials.gov/study/NCT00423657) | Comparative Study of Ceftaroline vs. Vancomycin Plus Aztreonam in Adult Subjects With Complicated Skin Infections | Phase 3 | Completed | 680 | Investigational Site | 2007-03 – 2007-12 |
| [NCT00468728](https://clinicaltrials.gov/study/NCT00468728) | PAR-101/OPT-80 Versus Vancomycin for the Treatment of Clostridium Difficile-Associated Diarrhea (CDAD) | Phase 3 | Completed | 535 | Great Yarmouth · Derriford · Barnsley and 10 more site(s) | 2006-10-04 – 2009-12-11 |
| [NCT01792804](https://clinicaltrials.gov/study/NCT01792804) | Staphylococcus Aureus Bacteremia Antibiotic Treatment Options | Phase 3 | Completed | 215 | Nottingham | 2013-12 – 2020-03-26 |
| [NCT02790996](https://clinicaltrials.gov/study/NCT02790996) | Neonatal Vancomycin Trial | Phase 2 | Terminated | 242 | St Mary's Hospital | 2017-02-27 – 2020-04-01 |
| [NCT05370885](https://clinicaltrials.gov/study/NCT05370885) | VE202 in Patients With Mild-to-Moderate Ulcerative Colitis | Phase 2 | Terminated | 114 | UHB NHSFT Queen Elizabeth Hospital · Barts Health NHS TrustThe Royal London Hospital · King's College Hospital and 1 more site(s) | 2023-05-08 – 2025-08-29 |
| [NCT01222702](https://clinicaltrials.gov/study/NCT01222702) | Efficacy, Safety and Tolerability of Cadazolid in Subjects With Clostridium Difficile Associated Diarrhea (CDAD) | Phase 2 | Completed | 84 | Clinical Investigative Site 6801 · Clinical Investigative Site 6804 | 2011-01-25 – 2012-11-12 |
| [NCT00428844](https://clinicaltrials.gov/study/NCT00428844) | Study of Daptomycin in Subjects Undergoing Surgery for Osteomyelitis Associated With an Infected Prosthetic Caused by Staphylococci | Phase 2 | Completed | 75 | Nuffield Orthopaedics Centre, Bone Infection Unit · The Royal Infirmary of Edinburgh at Little France · Brownlee Centre - Gartnavel General Hospital | 2007-06-26 – 2010-06-23 |
| [NCT06126731](https://clinicaltrials.gov/study/NCT06126731) | Combination Study of Antibiotics With Enzalutamide (PROMIZE) | Phase 1/2 | Recruiting | 39 | The Royal Marsden NHS Foundation Trust | 2023-11-02 – 2027-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 16 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-vancomycin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1103010Z0AAADAD | Vancomycin 1.4% eye drops | Vancomycin hydrochloride |
| 0501070U0AAAAAA | Vancomycin 125mg capsules | Vancomycin hydrochloride |
| 0501070U0AAALAL | Vancomycin 125mg/5ml oral liquid | Vancomycin hydrochloride |
| 0501070U0AAAFAF | Vancomycin 1g powder for solution for infusion vials | Vancomycin hydrochloride |
| 0501070U0AAABAB | Vancomycin 250mg capsules | Vancomycin hydrochloride |
| 0501070U0AAAKAK | Vancomycin 250mg/5ml oral liquid | Vancomycin hydrochloride |
| 1103010Z0AAAAAA | Vancomycin 5% eye drops | Vancomycin hydrochloride |
| 0501070U0AAACAC | Vancomycin 500mg powder for solution for infusion vials | Vancomycin hydrochloride |
| 0501070U0AAAHAH | Vancomycin 50mg/5ml oral solution | Vancomycin hydrochloride |
| 0501070U0AAAMAM | Vancomycin 62.5mg/5ml oral solution | Vancomycin hydrochloride |
| 0501070U0BBAEAF | Vancocin 1g powder for solution for infusion vials | Vancomycin hydrochloride |
| 0501070U0BBADAC | Vancocin 500mg powder for solution for infusion vials | Vancomycin hydrochloride |
| 0501070U0BBAAAA | Vancocin Matrigel 125mg capsules | Vancomycin hydrochloride |
| 0501070U0BBABAB | Vancocin Matrigel 250mg capsules | Vancomycin hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

BNF classification: the code prefix 0501070 corresponds to the BNF section on other antibacterials (glycopeptide antibacterials).

---

<!-- review:begin uk-lf-20261225-vancomycin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Vancomycin the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 12 |
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Single ingredient | 10 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Vancomycin hydrochloride (Systemic) | 8 |
| BNF product | Vancocin | 4 |
| BNF product | Vancomycin hydrochloride (Eye) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-vancomycin-1 -->

## Safety Considerations

- **Conditions associated with contraindication (from knowledge graph, not label text):** kidney disease, pyoureter, neutropenia, agranulocytosis, hearing disorder and auditory system disease.
- **Drug Interactions:** 100 interactions were identified. Those listed here include:
  - **Major:** human immunoglobulin G (intravenous), human botulinum neurotoxin A/B immune globulin, and live cholera vaccine (*Vibrio cholerae* CVD 103-HgR).
  - **Moderate (examples):** other nephrotoxic or ototoxic agents (amikacin, amphotericin B, capreomycin, carboplatin, bacitracin), NSAIDs (ibuprofen, ketorolac, diclofenac, celecoxib), cholestyramine, metformin and mesalazine.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model score alone (L5). There is no mechanistic rationale, no clinical trials and no relevant literature for diffuse scleroderma. Using vancomycin for this condition would expose patients to potential nephrotoxicity and ototoxicity without any supporting evidence of benefit.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis linking vancomycin to scleroderma pathophysiology, supported by preclinical data
- Confirmed mechanism of action data and UK SmPC warnings and contraindications
- Any relevant clinical or observational data on vancomycin in scleroderma
- If an antibacterial extension is of interest, streptococcal pneumonia (rank 9) is the only prediction with a plausible mechanism and would merit a separate evaluation

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tyzavan (vancomycin) prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=72e9c5e2-07cc-4a8b-ba64-b2e7619ea560) |
| 2026-11-24 | Corrected: "*Note: the data compiled for this report contain no approved indication text for the UK product." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

