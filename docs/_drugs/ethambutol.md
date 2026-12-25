---
layout: default
title: Ethambutol
parent: Model Prediction Only (L5)
nav_order: 260
drugbank_id: DB00330
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Ethambutol"
predicted_indications: ["epiglottitis", "laryngitis", "meningococcal infection", "peritonitis", "infectious otitis media"]
description: "Ethambutol: predicted new indication Epiglottitis (evidence level L5). In the UK: 19 NHSBSA BNF presentation codes"
---

# Ethambutol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Ethambutol: Epiglottitis
{: .text-alpha }

## One-Sentence Summary

Ethambutol is an anti-mycobacterial drug originally used to treat pulmonary tuberculosis.
The TxGNN model predicts it may be effective for **epiglottitis**, but there are **no registered clinical trials** and only **1 publication** (a case series on laryngeal tuberculosis) supporting this direction. The prediction most likely reflects tuberculous involvement of the epiglottis rather than a genuinely new indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Epiglottitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (19 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 19 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of ethambutol as: Arabinosyltransferase A inhibitor ([ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361), CC BY-SA 3.0; accessed 2026-12-01.) Based on known pharmacology, ethambutol is an anti-mycobacterial agent that inhibits arabinosyl transferase (embCAB), disrupting arabinogalactan synthesis in the mycobacterial cell wall. Its efficacy in pulmonary tuberculosis is well established.

The only supporting literature concerns laryngeal tuberculosis, in which the epiglottis can be affected. Ethambutol is used there as one component of standard multi-drug anti-tuberculous regimens. Any benefit would therefore be limited to tuberculous involvement of the epiglottis, which is essentially the existing indication at a different anatomical site.

The prediction should not be read as support for typical bacterial epiglottitis (for example, *Haemophilus influenzae*), against which ethambutol has no expected activity. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2806495](https://pubmed.ncbi.nlm.nih.gov/2806495/) | 1989 | Case series | European Respiratory Journal | 41 cases of laryngeal tuberculosis (1975–1985); the epiglottis was the second most frequently affected site. All patients had current or earlier pulmonary TB. Treatment was with standard anti-TB drugs including isoniazid, rifampicin and ethambutol. |

<!-- review:begin uk-lt-20261225-ethambutol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ethambutol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00367913](https://clinicaltrials.gov/study/NCT00367913) | Clarithromycin v Ciprofloxacin Added to Rifampicin + Ethambutol, for Opportunist Mycobacterial Pulmonary Disease | Phase 4 | Completed | 400 | Llandough Hospital | 1995-03 – 2004-09 |
| [NCT04677569](https://clinicaltrials.gov/study/NCT04677569) | Study to Evaluate ALIS (Amikacin Liposome Inhalation Suspension) in Participants With Nontuberculous Mycobacterial Lung Infection Caused by Mycobacter… | Phase 3 | Completed | 425 | GBR009 · GBR012 · GBR013 and 8 more site(s) | 2021-04-01 – 2026-01-15 |
| [NCT04310930](https://clinicaltrials.gov/study/NCT04310930) | Finding the Optimal Regimen for Mycobacterium Abscessus Treatment | Phase 2/3 | Recruiting | 300 | Belfast City Hospital · Birmingham Children's Hospital · Birmingham Heartlands Hospital and 14 more site(s) | 2020-03-02 – 2030-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ethambutol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501090H0AAABAB | Ethambutol 100mg tablets | Ethambutol hydrochloride |
| 0501090H0AABDBD | Ethambutol 100mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABFBF | Ethambutol 125mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABCBC | Ethambutol 150mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABHBH | Ethambutol 150mg/5ml oral suspension | Ethambutol hydrochloride |
| 0501090H0AAAVAV | Ethambutol 200mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABABA | Ethambutol 250mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AAAWAW | Ethambutol 25mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAAZAZ | Ethambutol 300mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AAAYAY | Ethambutol 350mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAATAT | Ethambutol 375mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAACAC | Ethambutol 400mg tablets | Ethambutol hydrochloride |
| 0501090H0AAASAS | Ethambutol 400mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABBBB | Ethambutol 450mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAARAR | Ethambutol 500mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABGBG | Ethambutol 50mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAAXAX | Ethambutol 600mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABEBE | Ethambutol 700mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABIBI | Ethambutol 700mg/5ml oral suspension | Ethambutol hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Approved indication text and dosage form were not available in the compiled data. Please check the current SmPC and BNF entry for ethambutol for the licensed indications.

<!-- review:begin uk-lic-20261106-ethambutol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is recorded, and its status is valid. Approved indication text and dosage form were not available in the compiled data." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ethambutol-1 -->

<!-- review:begin uk-lf-20261225-ethambutol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ethambutol the data hold 19 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 19 |
| Single ingredient or combination | Single ingredient | 19 |
| BNF product | Ethambutol hydrochloride | 19 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 19 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ethambutol-1 -->

## Safety Considerations

**Contraindications and conditions flagged in the knowledge graph** (these come from drug–disease relationships in the TxGNN knowledge graph, not from product label text, and should be checked against the SmPC):
- Kidney disease
- Pyoureter
- Gout
- Diabetic retinopathy
- Diabetic cataract
- Optic neuritis

**Drug Interactions:** 100 interactions were identified. The main ones listed are:
- **Moderate:** metronidazole, picosulfuric acid, naltrexone, rosuvastatin, simvastatin, tinidazole, aluminium hydroxide
- **Unknown severity:** clotrimazole, pantoprazole, morphine, omeprazole, lansoprazole, vancomycin, prednisone, nystatin, hydrocortisone, potassium chloride, sulfasalazine, prednisolone, ranitidine

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only supporting evidence is a single case series on laryngeal tuberculosis, where ethambutol is part of standard anti-TB therapy. This is not a new repurposing opportunity. There is no evidence for non-tuberculous epiglottitis, and ethambutol would not be expected to work against the usual bacterial causes.

**To proceed, the following is needed:**
- Detailed mechanism of action data
- Warnings and contraindications from the current SmPC and BNF (the safety review cannot proceed without these)
- Approved indication and dosage form for the UK products
- Clinical evidence that ethambutol adds value in epiglottitis beyond its existing anti-tuberculosis use, which is unlikely given the biology

<!-- review:begin uk-lic-20261124c-ethambutol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ethambutol-1 -->

**Other predictions reviewed (all Hold):**
- **Laryngitis** (score 0.9971, L4): the evidence is limited to case reports of laryngeal TB and non-tuberculous mycobacterial infection, with several off-topic papers. This is the existing anti-TB indication at another site.
- **Meningococcal infection** (0.9963, L5): no evidence. *Neisseria meningitidis* lacks the ethambutol target, so this is likely a TxGNN model (deep learning) artefact.
- **Peritonitis** (0.9920, L4): the literature relates to tuberculous peritonitis, where ethambutol is part of standard combination therapy. There is no support for non-tuberculous peritonitis.
- **Infectious otitis media** (0.9906, L5): no evidence, and the common causative bacteria are not ethambutol targets.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is recorded, and its status is valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved indication and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 19 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

