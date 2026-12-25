---
layout: default
title: Piperacillin
parent: Model Prediction Only (L5)
nav_order: 500
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-25
description: "Piperacillin: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: Not available in the data compiled for this report (piperacillin is a…"
monitor_inn: "piperacillin"
predicted_indications: ["rheumatoid arthritis", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachydactyly-syndactyly syndrome", "sclerosing cholangitis", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "brain small vessel disease 1 with or without ocular anomalies", "diabetic nephropathy", "WHIM syndrome"]
---

# Piperacillin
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

## Piperacillin: From Bacterial Infection to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Piperacillin is a beta-lactam antibiotic, listed in the UK BNF prescribing codes as an injectable (including the piperacillin/tazobactam combination product Tazocin).
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but **no clinical trials** and only **15 publications** (almost all case reports in which piperacillin treated an infection in patients who happened to have RA) were found.
There is no credible evidence that piperacillin treats rheumatoid arthritis, and the prediction should be regarded as a computational artefact.

<!-- review:begin uk-lic-20261125-piperacillin-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Piperacillin is a beta-lactam antibiotic, marketed in the UK as an injectable (including the piperacillin/tazobactam combination product Tazocin)." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-piperacillin-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (piperacillin is an antibacterial for bacterial infections) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of piperacillin as: Bacterial penicillin-binding protein inhibitor ([ChEMBL CHEMBL1200820 (piperacillin sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200820), CC BY-SA 3.0; accessed 2026-12-01.) Piperacillin is, however, a well-established beta-lactam antibiotic that inhibits bacterial cell wall synthesis.

This mechanism has no known anti-inflammatory or immunomodulatory action relevant to rheumatoid arthritis, an autoimmune disease. The high score (0.9994) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The retrieved literature supports this view. The papers describe RA patients who developed infections or treatment complications (for example, methotrexate-induced pancytopenia or infections under immunosuppression), where piperacillin was used to treat the infection. This reflects co-occurrence in patients, not an effect on RA itself.

Other predictions in the list (for example colobomatous microphthalmia-rhizomelic dysplasia syndrome, brachydactyly-syndactyly syndrome, diabetic nephropathy and WHIM syndrome) also lack any mechanistic rationale or clinical evidence. Sclerosing cholangitis has only a speculative link through gut microbiome modulation by antibiotics, with no supporting studies.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

None of the publications tests piperacillin as a treatment for RA. The most relevant are listed below (all are case reports or cohort studies; no RCTs were found).

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37599303](https://pubmed.ncbi.nlm.nih.gov/37599303/) | 2023 | Case report | Orthopadie (Heidelberg) | Prosthetic knee joint infection with *Haemophilus influenzae* in an RA patient; piperacillin/tazobactam used for pneumonia |
| [22605835](https://pubmed.ncbi.nlm.nih.gov/22605835/) | 2012 | Case report | BMJ Case Reports | Purulent pericarditis in an RA patient on etanercept; empirical piperacillin-tazobactam started |
| [41268563](https://pubmed.ncbi.nlm.nih.gov/41268563/) | 2025 | Case report | Frontiers in Immunology | Severe atypical bullous erysipelas caused by *E. coli* in an immunosuppressed patient with long-standing RA |
| [41257433](https://pubmed.ncbi.nlm.nih.gov/41257433/) | 2026 | Cohort | British Journal of Clinical Pharmacology | Predictive model for eosinophilia in patients treated with ampicillin/sulbactam or piperacillin/tazobactam |
| [33987340](https://pubmed.ncbi.nlm.nih.gov/33987340/) | 2021 | Cohort | Annals of Translational Medicine | Prevalence and clinical features of antibiotic-associated drug-induced liver injury |
| [38343452](https://pubmed.ncbi.nlm.nih.gov/38343452/) | 2024 | Case report | Proceedings (Baylor Univ. Med. Center) | Low-dose methotrexate toxicity with pancytopenia in an RA patient; leucovorin rescue |
| [34178513](https://pubmed.ncbi.nlm.nih.gov/34178513/) | 2021 | Case report | Cureus | Pancytopenia from low-dose methotrexate in RA |
| [36945293](https://pubmed.ncbi.nlm.nih.gov/36945293/) | 2023 | Case report | Cureus | Recurrent pleural effusions in an RA patient in remission for nine years |
| [40119266](https://pubmed.ncbi.nlm.nih.gov/40119266/) | 2025 | Case report/Review | BMC Infectious Diseases | Septic shock caused by drug-resistant *Edwardsiella tarda* |
| [1921823](https://pubmed.ncbi.nlm.nih.gov/1921823/) | 1991 | Case report | Medical Journal of Australia | Pancytopenia after accidental methotrexate overdose in RA |

---

<!-- review:begin uk-lt-20261225-piperacillin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Piperacillin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Basildon Hospital · Basingstoke and North Hampshire Hospital · Royal United Hospital, Bath and 150 more site(s) | 2016-04-11 – 2029-02 |
| [NCT00003805](https://clinicaltrials.gov/study/NCT00003805) | Prevention of Infection in Patients With Hematologic Cancer and Persistent Fever Caused by a Low White Blood Cell Count | Phase 3 | Completed | 859 | Royal Marsden Hospital | 1997-11 |
| [NCT00402727](https://clinicaltrials.gov/study/NCT00402727) | Comparison of Sequential IV/PO Moxifloxacin With IV Piperacillin/Tazobactam Followed by PO Amoxicillin/Clavulanic Acid in Patients With a Complicated… | Phase 3 | Completed | 813 | London · Winchester · Inverness and 6 more site(s) | 2006-09 – 2008-06 |
| [NCT03376529](https://clinicaltrials.gov/study/NCT03376529) | Phase 1 Study to Evaluate DDI, PK, Safety, Tolerability of SPR741 | Phase 1 | Completed | 27 | Simbec Research, Ltd. | 2017-11-10 – 2017-12-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-piperacillin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501014S0AAAAAA | Piperacillin 2g / Tazobactam 250mg inf vials | Piperacillin sodium/tazobactam sodium |
| 0501014S0AAABAB | Piperacillin 4g / Tazobactam 500mg inf vials | Piperacillin sodium/tazobactam sodium |
| 0501014S0AAACAC | Piperacillin 4g / Tazobactam 500mg inj vials | Piperacillin sodium/tazobactam sodium |
| 0501014S0BBAAAA | Tazocin 2g/0.25g powder for solution for infusion vials | Piperacillin sodium/tazobactam sodium |
| 0501014S0BBACAC | Tazocin 4.5g inj intravenous infusion pack | Piperacillin sodium/tazobactam sodium |
| 0501014S0BBABAB | Tazocin 4g/0.5g powder for solution for infusion vials | Piperacillin sodium/tazobactam sodium |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers shown are BNF-style codes (BNF section 5.1.1.4, antipseudomonal penicillins), not PL numbers, so the licence details should be verified against the MHRA register and the SmPC.

<!-- review:begin uk-lic-20261106-piperacillin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid single-ingredient entries. The identifiers shown are BNF-style codes (BNF section 5.1.1.4, antipseudomonal penicillins), not PL numbers, so the licence details should be verified against the MHRA register and the SmPC." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-piperacillin-1 -->

---

<!-- review:begin uk-lf-20261225-piperacillin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Piperacillin the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 6 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Piperacillin/tazobactam | 3 |
| BNF product | Tazocin | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-piperacillin-1 -->

## Safety Considerations

- **Drug Interactions**: 81 potential interactions were identified. The main ones by severity are:
  - **Major**: vancomycin
  - **Moderate**: doxycycline, tetracycline, minocycline, kanamycin, streptomycin, picosulfuric acid
  - **Minor**: clarithromycin
  - Several others (for example pantoprazole, morphine, prednisolone, prednisone, simvastatin, potassium chloride) have unclassified severity.

No warning or contraindication data were available in the data compiled for this report. Please refer to the SmPC and BNF for full safety information, including renal dose adjustment. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (evidence level L5). There are no trials, the literature reflects antibiotic use for infections in RA patients rather than any benefit for RA, and there is no plausible mechanistic link between a bacterial cell wall inhibitor and an autoimmune joint disease.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis for an effect on RA, supported by preclinical data
- Mechanism of action data and licensed indication text for the UK products
- Warnings and contraindications from the SmPC and BNF
- Evidence from controlled studies, none of which currently exist

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid single-ingredient entries" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Piperacillin is a beta-lactam antibiotic, marketed in the UK as an injectable (including the piperacillin/tazobactam combination product Tazocin)." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200820 (piperacillin sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200820) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

