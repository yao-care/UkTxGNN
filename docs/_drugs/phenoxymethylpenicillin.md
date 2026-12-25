---
layout: default
title: Phenoxymethylpenicillin
parent: Model Prediction Only (L5)
nav_order: 492
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
monitor_inn: "Phenoxymethylpenicillin"
predicted_indications: ["epiglottitis", "laryngitis"]
description: "Phenoxymethylpenicillin: predicted new indication Epiglottitis (evidence level L5). In the UK: 8 NHSBSA BNF presentation codes"
---

# Phenoxymethylpenicillin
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

## Phenoxymethylpenicillin: Epiglottitis
{: .text-alpha }

## One-Sentence Summary

Phenoxymethylpenicillin (penicillin V) is an oral, narrow-spectrum beta-lactam antibiotic, originally used for streptococcal infections, pharyngitis, otitis media and related respiratory and skin infections.
The TxGNN model predicts it may be effective for **epiglottitis**, but there are currently **no clinical trials** and **no publications** supporting this direction, so the prediction rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Epiglottitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for phenoxymethylpenicillin: "Penicillin V exerts a bactericidal action against penicillin-sensitive microorganisms during the stage of active multiplication. It acts through the inhibition of biosynthesis of cell-wall mucopeptide. It is not active against the penicillinase-producing bacteria, which include many strains of staphylococci." ([DailyMed: penicillin v potassium prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ceddc406-4a17-471f-917e-63b4b03779ea), label version 2026-11-12; accessed 2026-11-19.) Based on known information, phenoxymethylpenicillin is a beta-lactam antibiotic that inhibits bacterial cell wall synthesis. Its efficacy in streptococcal and upper respiratory tract infections is established, and mechanistically it may be applicable to bacterial infections of the supraglottic region.

Epiglottitis is a bacterial infection of the supraglottis. Historically it was caused mainly by *Haemophilus influenzae* type b, and also by *Streptococcus pneumoniae*, group A streptococci and *Staphylococcus aureus*. For the streptococcal and other penicillin-susceptible pathogens, there is a plausible antibacterial rationale. The high TxGNN score is probably driven by the drug's antibacterial class and its existing respiratory and streptococcal indications.

There are important limitations:
- Phenoxymethylpenicillin is oral and narrow-spectrum, and it is not active against beta-lactamase-producing *H. influenzae*.
- Epiglottitis is an airway emergency. It is usually managed with airway protection and intravenous broad-spectrum antibiotics such as third-generation cephalosporins, so oral penicillin V is not a suitable primary therapy.
- The 0.9990 score is a computational prediction only and is not clinical evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for epiglottitis.

*For context, the second-ranked prediction, laryngitis (TxGNN score 0.9985, evidence level L4), has one related publication. It is indirect evidence only and is not about phenoxymethylpenicillin as a treatment:*

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1632252](https://pubmed.ncbi.nlm.nih.gov/1632252/) | 1992 | Clinical study (design to be verified) | Acta Oto-Laryngologica. Supplementum | In 106 adults with acute laryngitis, erythromycin reduced nasopharyngeal *B. catarrhalis* isolation compared with placebo. The abstract notes that phenoxymethylpenicillin had no effect on the clinical course in earlier work. |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501011P0AAATAT | Phenoxymethylpenicillin 0.3% eye drops | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0AAADAD | Phenoxymethylpenicillin 125mg/5ml oral solution | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0AAARAR | Phenoxymethylpenicillin 125mg/5ml oral solution sugar free | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0AAAJAJ | Phenoxymethylpenicillin 250mg tablets | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0AAAFAF | Phenoxymethylpenicillin 250mg/5ml oral solution | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0AAASAS | Phenoxymethylpenicillin 250mg/5ml oral solution sugar free | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0AAAUAU | Phenoxymethylpenicillin 500mg tablets | Phenoxymethylpenicillin (Penicillin V) |
| 0501011P0BNADAJ | Tenkicin 250mg tablets | Phenoxymethylpenicillin (Penicillin V) |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classifies the product under section 5.1 (antibacterial drugs, penicillins). Epiglottitis is not a listed indication in the data compiled for this report.

---

<!-- review:begin uk-lf-20261225-phenoxymethylpenicillin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Phenoxymethylpenicillin the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Phenoxymethylpenicillin (Penicillin V) | 7 |
| BNF product | Tenkicin | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-phenoxymethylpenicillin-1 -->

## Safety Considerations

**Contraindications suggested by the knowledge graph** (these come from graph edges, not label text, and should be checked against the SmPC):
- Kidney disease
- Pyoureter
- *Clostridium difficile* colitis
- Perinatal necrotizing enterocolitis
- Infectious mononucleosis
- Chronic Epstein-Barr virus infection syndrome

**Drug Interactions:** 32 interactions were identified, and the main ones are:
- **Moderate:** doxycycline, minocycline, tetracycline, neomycin, warfarin, dicoumarol, balsalazide, picosulfuric acid, iodide I-123, iodide I-131
- **Minor:** clarithromycin
- **Unknown severity:** omeprazole, lansoprazole, simvastatin, prednisolone, dexamethasone, aspirin, clopidogrel, heparin, ibuprofen

Warnings and contraindications from the product label are not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or literature (L5). Phenoxymethylpenicillin is also clinically unsuitable as primary therapy for epiglottitis, because it is oral, has a narrow spectrum, and does not cover beta-lactamase-producing *H. influenzae*. In an airway emergency, standard intravenous treatment should not be delayed.

**To proceed, the following is needed:**
- Label warnings and contraindications from the SmPC and BNF, because safety screening cannot proceed without them
- Mechanism of action data (for example from DrugBank)
- Microbiological and epidemiological evidence of penicillin-susceptible epiglottitis, and a defined role for an oral step-down or prophylactic use
- Any published clinical evidence for penicillin V in epiglottitis
- A decision on whether the laryngitis prediction is worth pursuing, noting that its only retrieved publication does not support penicillin V

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: penicillin v potassium prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ceddc406-4a17-471f-917e-63b4b03779ea) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

