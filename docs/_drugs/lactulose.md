---
layout: default
title: Lactulose
parent: Model Prediction Only (L5)
nav_order: 358
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
description: "Lactulose: predicted new indication Obstructive jaundice (evidence level L5). Approved use: Hepatic encephalopathy, hepatic coma, constipation"
monitor_inn: "Lactulose"
predicted_indications: ["acute urate nephropathy", "nephrolithiasis", "obstructive jaundice", "bile duct disease", "biliary tract disease", "hyperphosphatemia (disease)", "exercise-induced malignant hyperthermia", "bile duct neoplasm"]
---

# Lactulose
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

## Lactulose: From Hepatic Encephalopathy to Obstructive Jaundice
{: .text-alpha }

## One-Sentence Summary

Lactulose is a non-absorbable disaccharide, originally used to treat hepatic encephalopathy, hepatic coma and constipation.
The TxGNN model predicts it may be useful for **obstructive jaundice** (mainly to reduce complications such as endotoxaemia and postoperative renal dysfunction), with **no registered clinical trials** but **20 publications** retrieved, most of them small, older or preclinical studies.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hepatic encephalopathy, hepatic coma, constipation (the UK BNF presentation code records carry no indication text) |
| Predicted New Indication | Obstructive jaundice (top-ranked prediction, acute urate nephropathy, has no supporting evidence; see note below) |
| TxGNN Prediction Score | 0.9953 (obstructive jaundice); 0.9989 for the top-ranked acute urate nephropathy |
| Evidence Level | L5 (obstructive jaundice) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold (research question; no registered trials, evidence limited to small, older or preclinical studies) |

<!-- review:begin uk-lic-20261124c-lactulose-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Hepatic encephalopathy, hepatic coma, constipation (the UK licence record carries no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-lactulose-1 -->

**Note on selection:** The highest-scoring prediction, acute urate nephropathy (0.9989), has no trials or literature and no plausible mechanism (L5). This report therefore focuses on obstructive jaundice, the highest-ranked prediction with meaningful literature (L3). Other predictions are summarised at the end.

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for lactulose: "Lactulose causes a decrease in blood ammonia concentration and reduces the degree of portalsystemic encephalopathy. These actions are considered to be results of the following: Bacterial degradation of lactulose in the colon acidifies the colonic contents." ([DailyMed: Enulose (lactulose) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fa3aae7c-6f98-4fbb-85dc-32affe9874d5), label version 2024-12-18; accessed 2026-11-19.) Lactulose is widely understood to be a non-absorbable sugar that is fermented in the colon. This lowers colonic pH, reduces ammonia absorption and has an osmotic laxative effect. This is the basis of its use in hepatic encephalopathy and constipation.

In obstructive jaundice, bile no longer reaches the gut. This is associated with impaired intestinal barrier function, bacterial translocation and systemic endotoxaemia, which contribute to postoperative complications, especially renal dysfunction. Lactulose may reduce gut endotoxin load and bacterial overgrowth, which provides a plausible link. The retrieved literature describes this hypothesis, but it does not establish a clinical benefit. A 1997 review noted that a renoprotective effect "has not been shown conclusively" in clinical studies. A rat study (1989) found that lactulose did not prevent bile infarction or transaminase elevation.

The relationship between the original and new indications is therefore indirect. Both involve liver disease and gut-derived toxins, but the new use would be supportive perioperative care rather than disease modification.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Selected from the retrieved publications, prioritising human studies. Study types are as classified in the compiled data; several were not classified, and findings are based on titles and abstract excerpts only.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2032107](https://pubmed.ncbi.nlm.nih.gov/2032107/) | 1991 | Prospective randomised multicentre study | Br J Surg | 102 patients with obstructive jaundice randomised to preoperative lactulose (n=35), sodium deoxycholate (n=32) or no treatment, assessing postoperative renal dysfunction. Outcome not available in the data |
| [3768644](https://pubmed.ncbi.nlm.nih.gov/3768644/) | 1986 | Clinical/experimental study | Br J Surg | 24 surgical patients (12 lactulose, 12 controls); endotoxaemia was significantly reduced in the lactulose group |
| [12957136](https://pubmed.ncbi.nlm.nih.gov/12957136/) | 2003 | Mechanistic study (rabbit model) | J Surg Res | Evaluated lactulose for preventing bacterial translocation and endotoxaemia after bile duct ligation |
| [23297639](https://pubmed.ncbi.nlm.nih.gov/23297639/) | 2012 | Clinical study | Zh Mikrobiol Epidemiol Immunobiol | Bile duct decompression combined with lactulose; assessed intestinal microecology in obstructive jaundice |
| [15782993](https://pubmed.ncbi.nlm.nih.gov/15782993/) | 2005 | Review | Hepato-gastroenterology | Argues for adequate hydration and lactulose to prevent postoperative renal dysfunction in acute obstructive jaundice |
| [9145459](https://pubmed.ncbi.nlm.nih.gov/9145459/) | 1997 | Review/commentary | Scand J Gastroenterol Suppl | Renoprotective effect of lactulose not conclusively shown in clinical studies |
| [12598962](https://pubmed.ncbi.nlm.nih.gov/12598962/) | 2002 | Animal study | Pediatr Surg Int | Melatonin and lactulose tested on liver and kidney in rats with obstructive jaundice |
| [2614579](https://pubmed.ncbi.nlm.nih.gov/2614579/) | 1989 | Experimental study (rats) | J Pathol | Lactulose, polymyxin B and neomycin did not prevent bile infarction or transaminase rise |
| [8944448](https://pubmed.ncbi.nlm.nih.gov/8944448/) | 1996 | Clinical and experimental study | Br J Surg | Intestinal barrier dysfunction in obstructive jaundice, reversed by internal biliary drainage (not lactulose-specific) |
| [29428098](https://pubmed.ncbi.nlm.nih.gov/29428098/) | 2018 | Review | Hepatobiliary Pancreat Dis Int | Pathophysiology and perioperative management of obstructive jaundice |

---

<!-- review:begin uk-lt-20261225-lactulose-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lactulose as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03833999](https://clinicaltrials.gov/study/NCT03833999) | Mode of Action of Ondansetron, a 5-HT Receptor 3 Antagonist, in Lactulose Induced Diarrhoea | Phase 4 | Completed | 16 | University of Nottingham | 2018-10-16 – 2019-06-27 |
| [NCT00403858](https://clinicaltrials.gov/study/NCT00403858) | Movicol in Childhood Constipation (ProMotion Study) | Phase 2 | Completed | 60 | St Richard's Hospital, Royal West Sussex Hospital NHS Trust | 2000-10 – 2002-04 |
| [NCT00404040](https://clinicaltrials.gov/study/NCT00404040) | Movicol in Childhood Constipation (ProMotion Study) | Phase 2 | Completed | 60 | St Richard's Hospital, Royal West Sussex Hospital NHS Trust | 2000-10 – 2002-07 |
| [NCT04705662](https://clinicaltrials.gov/study/NCT04705662) | GI Effects of Iron in Healthy Volunteers | N/A | Completed | 48 | The Functional Gut Clinic | 2021-03-01 – 2022-06-30 |
| [NCT06543498](https://clinicaltrials.gov/study/NCT06543498) | The Effect of Dietary Supplementation on Intestinal Barrier Function in IBS-D | N/A | Completed | 32 | The Functional Gut Clinic | 2024-08-01 – 2025-01-13 |
| [NCT01295138](https://clinicaltrials.gov/study/NCT01295138) | Pilot Study of the Effect of Lactulose on Post Caesarean Section Constipation | N/A | Unknown | 30 | Forth Park Hospital | 2011-02 – 2012-07 |
| [NCT03242434](https://clinicaltrials.gov/study/NCT03242434) | Investigation of Thermal Injury on Intestinal Permeability in Both Thermal Injury and Healthy Participants | Phase 1 | Terminated | 18 | GSK Investigational Site | 2018-01-29 – 2018-03-26 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-lactulose-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0106040G0AAAGAG | Lactulose 10g/15ml oral solution 15ml sachets sugar free | Lactulose |
| 0106040G0AAAAAA | Lactulose 3.1-3.7g/5ml oral solution | Lactulose |
| 0106040G0BCAAAA | Duphalac 3.35g/5ml oral solution | Lactulose |
| 0106040G0BEAAAA | Lactugal 3.1-3.7g/5ml oral solution | Lactulose |
| 0106040G0BHAAAA | Lemlax 3.26g/5ml oral solution | Lactulose |
| 0106040G0BFAAAA | Regulose 3.1-3.7g/5ml syrup | Lactulose |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code (section 1.6.4, osmotic laxatives) is consistent with its use as a laxative. Please check the current SmPC and BNF for the licensed indications and NICE guidance.

<!-- review:begin uk-lic-20261106-lactulose-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation record is available. The BNF classification code (section 1.6.4, osmotic laxatives) is consistent with its use as a laxative." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-lactulose-1 -->

---

<!-- review:begin uk-lf-20261225-lactulose-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Lactulose the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Gastro-Intestinal System | 6 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Lactulose | 2 |
| BNF product | Duphalac | 1 |
| BNF product | Lactugal | 1 |
| BNF product | Lemlax | 1 |
| BNF product | Regulose | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-lactulose-1 -->

## Safety Considerations

**Contraindications (from the knowledge graph, not label text):** diabetes mellitus, diabetic ketoacidosis, appendicitis, galactosemia, glycogen storage disease, G6PD deficiency, cystinuria and glucose-galactose malabsorption. These should be verified against the SmPC.

**Drug interactions:** 100 interactions were identified, nearly all graded Moderate in the compiled data (a few Minor, e.g. sodium citrate). Examples include:
- Diuretics and electrolyte-affecting drugs: acetazolamide, hydrochlorothiazide, amiloride
- QT-prolonging or arrhythmia-related drugs: amiodarone, amisulpride, arsenic trioxide, lumefantrine, asenapine, anagrelide
- Corticosteroids and beta-agonists: hydrocortisone, triamcinolone, salbutamol
- Others: tramadol, abiraterone, apalutamide, apomorphine, alfuzosin, atomoxetine, propofol

A plausible shared concern is electrolyte disturbance (e.g. hypokalaemia) from diarrhoea, but the data do not state the mechanisms.

Please refer to the SmPC and BNF for full warnings. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The evidence for obstructive jaundice is limited to small, older clinical studies and animal experiments, with no registered trials. One review found no conclusive renoprotective effect, and one rat study found no benefit. The mechanistic hypothesis (reduced endotoxaemia) is reasonable but unproven.

<!-- review:begin uk-lic-20261106-lactulose-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The mechanistic hypothesis (reduced endotoxaemia) is reasonable but unproven, and the UK licence record carries no indication text." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-lactulose-2 -->

**To proceed, the following is needed:**
- Full-text review of the 1991 randomised multicentre study (PMID 2032107) and the 1986 study to confirm outcomes
- A systematic review of lactulose for preventing postoperative renal dysfunction in obstructive jaundice
- Mechanism of action data and UK licence indication wording
- Safety review against the SmPC, including electrolyte monitoring and the knowledge-graph contraindications (notably diabetes)
- If pursued, a modern, adequately powered randomised trial in the context of current biliary drainage practice

**Other predicted indications (for reference):**

| Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|
| Acute urate nephropathy | 0.9989 | L5 | No data; no plausible mechanism. Hold |
| Nephrolithiasis | 0.9978 | L5 | No data; computational only. Hold |
| Bile duct disease | 0.9947 | L4 | Mostly indirect or preclinical; overlaps with obstructive jaundice. Research question |
| Biliary tract disease | 0.9938 | L5 | Indirect (bile composition, SIBO, endotoxaemia). Research question |
| Hyperphosphatemia | 0.9937 | L5 | Only a review of constipation in CKD; no evidence of phosphate lowering. Hold |
| Exercise-induced malignant hyperthermia | 0.9914 | L5 | No data; no plausible mechanism. Hold |
| Bile duct neoplasm | 0.9912 | L5 | Indirect perioperative gut-barrier literature only. Research question |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation record is available" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "and the UK licence record carries no indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Enulose (lactulose) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fa3aae7c-6f98-4fbb-85dc-32affe9874d5) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Hepatic encephalopathy, hepatic coma, constipation (the UK licence record carries no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

