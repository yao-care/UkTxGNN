---
layout: default
title: Maraviroc
parent: Model Prediction Only (L5)
nav_order: 383
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Maraviroc: predicted new indication Multiple endocrine neoplasia (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Maraviroc"
predicted_indications: ["multiple endocrine neoplasia", "acne (disease)", "primary cutaneous T-cell lymphoma", "pediatric systemic lupus erythematosus", "primary cutaneous T-cell non-Hodgkin lymphoma", "primary cutaneous B-cell lymphoma", "candidiasis", "complement component 4a deficiency", "cytomegalovirus infection", "HER2 positive breast carcinoma"]
---

# Maraviroc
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

## Maraviroc: From an Unspecified Original Indication to Multiple Endocrine Neoplasia
{: .text-alpha }

## One-Sentence Summary

Maraviroc is a CCR5 antagonist listed in the UK BNF prescribing codes as tablets and an oral solution, including 150 mg tablets; the data compiled for this report do not include its approved indication text.
The TxGNN model predicts it may be effective for **multiple endocrine neoplasia**, but there are **no clinical trials** and **no publications** supporting this prediction.
This is a model-only prediction and should be treated as hypothesis-generating.

<!-- review:begin uk-lic-20261124b-maraviroc-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Maraviroc is a CCR5 antagonist that is marketed in the UK as a 150 mg tablet;" Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-maraviroc-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Multiple endocrine neoplasia |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (10 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 10 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Maraviroc is a CCR5 antagonist. This description reflects general knowledge of the drug class rather than a supplied source. According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for maraviroc: "Maraviroc is an HIV-1 antiviral drug. […] Maraviroc is a member of a therapeutic class called CCR5 co-receptor antagonists. Maraviroc selectively binds to the human chemokine receptor CCR5 present on the cell membrane, preventing the interaction of HIV-1 gp120 and CCR5 necessary for CCR5-tropic HIV-1 to enter cells." ([DailyMed: Selzentry (maraviroc) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3c52dddd-0457-41cd-99e0-d30d4fd00ec5), label version 2023-11-10; accessed 2026-11-19.)

No established link exists between CCR5 blockade and the pathogenesis of multiple endocrine neoplasia (MEN). MEN is driven by alterations in genes such as MEN1, RET and CDKN1B. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It is not backed by any trial or publication. At present the prediction is not mechanistically supported.

### Other predictions reviewed

Other predicted indications with higher evidence levels are listed below for context. None has maraviroc-specific clinical data.

| Predicted Indication | TxGNN Score | Evidence Level | Comment |
|------|------|------|------|
| HER2 positive breast carcinoma | 0.9922 | L4 | Preclinical work shows autocrine CCL5 contributes to trastuzumab resistance through ERK activation, which gives mechanistic support for CCR5 blockade. This is the most biologically supported of the predictions, and it is classed as a research question. |
| Cytomegalovirus infection | 0.9923 | L5 | CMV encodes a chemokine receptor homologue (US28), so there is some plausibility. The linked paper is an observational study of immune markers in HIV, which gives only indirect context. |
| Primary cutaneous T-cell lymphoma | 0.9972 | L5 | Chemokine receptors are expressed on skin-homing T cells. The only linked paper is a review on ACKR1, not on maraviroc. |
| Other predictions (acne, paediatric SLE, cutaneous B-cell lymphoma, candidiasis, complement C4A deficiency) | 99.24–0.9976 | L5 | Prediction only, with no supporting maraviroc data. |

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for multiple endocrine neoplasia.

---

<!-- review:begin uk-lt-20261225-maraviroc-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Maraviroc as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01384682](https://clinicaltrials.gov/study/NCT01384682) | Maraviroc Switch Collaborative Study | Phase 4 | Completed | 399 | St. Mary's Hospital, Imperial College · St. Thomas's Hospital · Western General Hospital and 2 more site(s) | 2011-08 – 2015-12 |
| [NCT04965662](https://clinicaltrials.gov/study/NCT04965662) | The Role of Home Packs of HIV PEPSE in High Risk Individuals | Phase 4 | Completed | 139 | Guy's & St. Thomas' NHS Foundation Trust | 2018-01-01 – 2021-03-16 |
| [NCT01327547](https://clinicaltrials.gov/study/NCT01327547) | A Study Of Maraviroc In HIV Co-Infected Subjects With Hepatitis C And/Or Hepatitis B | Phase 4 | Completed | 138 | Harrison Wing Research Office, Guys and St. Thomas NHS Foundation Trust · St Stephen's AIDS Trust | 2011-05-18 – 2015-03-24 |
| [NCT01637259](https://clinicaltrials.gov/study/NCT01637259) | MARCH Renal Substudy | Phase 4 | Completed | 76 | Western General Hospital · Brighton & Sussex University NHS Trust | 2012-06 – 2015-12 |
| [NCT01049204](https://clinicaltrials.gov/study/NCT01049204) | Impact of Maraviroc on the Immune Function in HIV-1 Infected Subjects Receiving Immunisation With Novel Antigens | Phase 4 | Terminated | 48 | St Stephen's Centre | 2009-07 – 2011-06 |
| [NCT01680536](https://clinicaltrials.gov/study/NCT01680536) | A Study to Assess Cerebrospinal Fluid INflammatory Markers After Addition of Maraviroc to MONotherapy Darunavir/Ritonavir - The CINAMMON Study | Phase 4 | Completed | 19 | St Stephen's AIDS Trust | 2012-11 – 2016-02 |
| [NCT00981773](https://clinicaltrials.gov/study/NCT00981773) | The St. Marys and The Mater Switch Study | Phase 4 | Terminated | 18 | Imperial College Healthcare NHS Trust | 2009-09 – 2013-03 |
| [NCT01190293](https://clinicaltrials.gov/study/NCT01190293) | PK Switch Efavirenz to Maraviroc in Patients Initially Suppressed on an Efavirenz-containing Regimen | Phase 4 | Completed | 12 | St Stephen's Centre | 2010-01 – 2012-03 |
| [NCT00426660](https://clinicaltrials.gov/study/NCT00426660) | Expanded Access Program for Maraviroc At Multiple Centers | Phase 3 | Completed | 1047 | Brighton and Sussex University Hospitals NHS Trust, The Elton John Centre · North Manchester General Hospital · Regional Infectious Diseases Unit and 4 more site(s) | 2007-02 – 2010-06 |
| [NCT00098293](https://clinicaltrials.gov/study/NCT00098293) | Trial of Maraviroc (UK-427,857) in Combination With Zidovudine/Lamivudine Versus Efavirenz in Combination With Zidovudine/Lamivudine | Phase 3 | Completed | 916 | Pfizer Investigational Site | 2004-11 – 2012-12 |
| [NCT01345630](https://clinicaltrials.gov/study/NCT01345630) | Comparative Trial Of Maraviroc Versus Emtricitabine/Tenofovir Both With Darunavir/Ritonavir In Antiretroviral-Naive Patients Infected With CCR5 Tropic… | Phase 3 | Terminated | 813 | Dept of Sexual Health & HIV Medicine · HIV Research Department, Elton John Centre · Regional Infectious Diseases Unit and 6 more site(s) | 2011-09 – 2014-01 |
| [NCT00098722](https://clinicaltrials.gov/study/NCT00098722) | Trial of Maraviroc (UK-427,857) in Combination With Optimized Background Therapy Versus Optimized Background Therapy Alone for the Treatment of HIV-1… | Phase 2/3 | Completed | 474 | Pfizer Investigational Site | 2004-12 – 2011-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 19 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-maraviroc-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010ADAAAAAA | Maraviroc 150mg tablets | Maraviroc |
| 0503010ADAAACAC | Maraviroc 20mg/ml oral solution sugar free | Maraviroc |
| 0503010ADAAAEAE | Maraviroc 25mg tablets | Maraviroc |
| 0503010ADAAABAB | Maraviroc 300mg tablets | Maraviroc |
| 0503010ADAAADAD | Maraviroc 75mg tablets | Maraviroc |
| 0503010ADBBAAAA | Celsentri 150mg tablets | Maraviroc |
| 0503010ADBBACAC | Celsentri 20mg/ml oral solution | Maraviroc |
| 0503010ADBBAEAE | Celsentri 25mg tablets | Maraviroc |
| 0503010ADBBABAB | Celsentri 300mg tablets | Maraviroc |
| 0503010ADBBADAD | Celsentri 75mg tablets | Maraviroc |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed number is a BNF classification code, not a PL number, so the authorisation number should be confirmed against the MHRA register.

<!-- review:begin uk-lic-20261106-maraviroc-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is one valid single-ingredient product. The listed number is a BNF classification code, not a PL number, so the authorisation number should be confirmed against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-maraviroc-1 -->

---

<!-- review:begin uk-lf-20261225-maraviroc-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Maraviroc the data hold 10 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 10 |
| Single ingredient or combination | Single ingredient | 5 |
| Single ingredient or combination | Combination product | 5 |
| BNF product | Maraviroc | 5 |
| BNF product | Celsentri | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 10 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-maraviroc-1 -->

## Safety Considerations

**Contraindications from the knowledge graph.** These are drug–disease contraindication edges from the TxGNN knowledge graph (PrimeKG), not label text, and they should be verified against the SmPC. The conditions listed include:
- Liver and biliary disease: liver disease, drug-induced liver injury, gallbladder disease, chronic hepatitis B virus infection, hepatitis C virus infection
- Kidney disease: kidney disease, chronic kidney disease, chronic renal failure syndrome, end-stage renal failure
- Cardiovascular disease: coronary artery disease, myocardial infarction, myocardial ischaemia, coronary thrombosis
- Orthostatic conditions: orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy
- Other: hemoglobinopathy, pyoureter, infectious disease

**Drug interactions.** The interaction query returned 93 interactions. Examples from the first 20 records reviewed:
- **Major:** clarithromycin
- **Moderate:** aprepitant, dexamethasone, cimetidine, eliglustat, naltrexone, mannitol, clotrimazole, miconazole, papaverine, rolapitant, troglitazone, cobicistat, deferasirox, diazoxide, phentolamine, promethazine, amyl nitrite, epoprostenol, fostamatinib

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for multiple endocrine neoplasia rests on a TxGNN model (deep learning) score alone, which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials, no literature and no plausible mechanistic link. Label-level safety data and the approved indication are also missing.

**To proceed, the following is needed:**
- The approved indication text, full SmPC warnings and contraindications for the UK products
- Mechanism of action data to support any mechanistic analysis
- Preclinical evidence linking CCR5 blockade to MEN biology
- Consideration of HER2-positive breast carcinoma as a better-supported research question, starting with preclinical validation of CCL5/CCR5 inhibition in trastuzumab resistance

<!-- review:begin uk-lic-20261124c-maraviroc-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The approved indication text, full SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-maraviroc-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is one valid single-ingredient product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism of action data are not available in the data compiled for this report, so this description reflects general knowledge of the drug class rather than a supplied source" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Selzentry (maraviroc) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3c52dddd-0457-41cd-99e0-d30d4fd00ec5) |
| 2026-11-24 | Corrected: "Maraviroc is a CCR5 antagonist that is marketed in the UK as a 150 mg tablet;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The approved indication text, full SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 10 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

