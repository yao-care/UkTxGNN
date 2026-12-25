---
layout: default
title: Thioridazine
parent: Model Prediction Only (L5)
nav_order: 613
evidence_level: L5
indication_count: 10
monitor_inn: "Thioridazine"
predicted_indications: ["manic bipolar affective disorder", "Tourette syndrome", "trichotillomania", "nephrogenic syndrome of inappropriate antidiuresis", "major affective disorder", "bipolar disorder", "obsessive-compulsive disorder", "attention deficit-hyperactivity disorder", "schizoid personality disorder", "paranoid personality disorder"]
last_modified_at: 2026-11-24
description: "Thioridazine: predicted new indication Manic bipolar affective disorder (evidence level L5). Approved use: Not available"
---

# Thioridazine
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

## Thioridazine: From Its Recorded Antipsychotic Use to Manic Bipolar Affective Disorder
{: .text-alpha }

## One-Sentence Summary

Thioridazine is a phenothiazine antipsychotic. The data compiled for this report contain no approved-indication text for it in the UK.
The TxGNN model predicts it may be effective for **manic bipolar affective disorder**, but there are **no registered clinical trials** and only **class-level or historical publications** for this disease, so the evidence is essentially model-driven.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-thioridazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not available (the single licence record contains no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-thioridazine-1 -->

*Note on evidence level:* the publications retrieved are mostly class-level antipsychotic reviews, interaction reports and safety papers. The only thioridazine-specific items are a single-patient observation of a woman with schizoaffective disorder on thioridazine maintenance (1993), a 1964 French report of thioridazine combined with a barbiturate and electroconvulsive therapy for manic reactions, and a 1980 study of pimozide in mania that compares it with thioridazine. None is a controlled study of thioridazine in this disease, so the level is capped at L5.

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for thioridazine: "The basic pharmacological activity of thioridazine is similar to that of other phenothiazines, but is associated with minimal extrapyramidal stimulation. However, thioridazine has been shown to prolong the QTc interval in a dose dependent fashion." ([DailyMed: thioridazine hydrochloride prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56b3f4c2-52af-4947-b225-6808ae9f26f5), label version 2026-08-12; accessed 2026-11-19.) Based on general pharmacology, thioridazine is a phenothiazine antipsychotic. The class acts largely through dopamine D2 receptor blockade, which is also the basis for the antimanic effect of antipsychotics as a group.

A 1980 study in manic patients reported that pimozide, a dopamine blocker, produced clinical improvement similar in size and time course to that seen with chlorpromazine and thioridazine. This is indirect support only, since the study was not designed to test thioridazine itself.

Against this, thioridazine carries a well-known risk of QT prolongation and serious arrhythmia. The prediction is therefore mechanistically plausible but not backed by thioridazine-specific controlled evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for manic bipolar affective disorder.

*For the broader category of bipolar disorder, one registered study was found, but it does not evaluate thioridazine efficacy:*

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02582736](https://clinicaltrials.gov/study/NCT02582736) | N/A | Completed | 725,489 | Retrospective cohort study in Canada and the UK on atypical antipsychotics and hospitalisation for hyperglycaemic emergencies; a metabolic safety study, not an efficacy study of thioridazine |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17017818](https://pubmed.ncbi.nlm.nih.gov/17017818/) | 2006 | Review | J Clin Psychiatry | Efficacy of typical and atypical antipsychotics for anxiety symptoms, including in bipolar disorder |
| [6155678](https://pubmed.ncbi.nlm.nih.gov/6155678/) | 1980 | Clinical study | Psychopharmacology | Pimozide improved mania to a degree similar to chlorpromazine and thioridazine |
| [8448267](https://pubmed.ncbi.nlm.nih.gov/8448267/) | 1993 | Cohort (single patient) | Biol Psychiatry | Timing of manic episodes in one woman with schizoaffective disorder maintained on thioridazine |
| [14252012](https://pubmed.ncbi.nlm.nih.gov/14252012/) | 1964 | Clinical observation | Ann Med Psychol | Thioridazine with a barbiturate and electroshock for psychomotor excitation and manic reactions |
| [40926568](https://pubmed.ncbi.nlm.nih.gov/40926568/) | 2026 | Review | J Appl Toxicol | Phenothiazine derivatives and apoptosis; notes use in mania in bipolar disorder |
| [38560725](https://pubmed.ncbi.nlm.nih.gov/38560725/) | 2024 | In vitro | Biol Psychiatry Glob Open Sci | Bipolar-associated CACNA1C variant linked to a cardiac arrhythmia phenotype |
| [11910256](https://pubmed.ncbi.nlm.nih.gov/11910256/) | 2002 | Pharmacokinetic study | J Clin Psychopharmacol | Safety and pharmacokinetics of quetiapine given with thioridazine, haloperidol or risperidone |
| [3945208](https://pubmed.ncbi.nlm.nih.gov/3945208/) | 1986 | Case report | Med J Aust | Encephalopathy with lithium and thioridazine in combination |
| [106047](https://pubmed.ncbi.nlm.nih.gov/106047/) | 1979 | Case series | J Clin Psychiatry | Severe neurotoxicity in four patients given lithium with thioridazine |
| [27249081](https://pubmed.ncbi.nlm.nih.gov/27249081/) | 2016 | Cohort | J Clin Psychiatry | Comparative seizure risk with first- and second-generation antipsychotics in schizophrenia and mood disorders |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0402010W0AAAHAH | Thioridazine 100mg tablets | Thioridazine |
| 0402010W0AAABAB | Thioridazine 100mg/5ml oral suspension | Thioridazine |
| 0402010W0AAAEAE | Thioridazine 10mg tablets | Thioridazine |
| 0402010W0AAAFAF | Thioridazine 25mg tablets | Thioridazine |
| 0402010W0AAACAC | Thioridazine 25mg/5ml oral solution | Thioridazine |
| 0402010W0AAAAAA | Thioridazine 25mg/5ml oral suspension | Thioridazine |
| 0402010W0AAAGAG | Thioridazine 50mg tablets | Thioridazine |
| 0402010W0AAAYAY | Thioridazine 50mg/5ml oral suspension | Thioridazine |
| 0402010W0BBADAH | Melleril 100mg tablets | Thioridazine |
| 0402010W0BBAFAB | Melleril 100mg/5ml oral suspension | Thioridazine |
| 0402010W0BBAAAE | Melleril 10mg tablets | Thioridazine |
| 0402010W0BBABAF | Melleril 25mg tablets | Thioridazine |
| 0402010W0BBAEAA | Melleril 25mg/5ml oral suspension | Thioridazine |
| 0402010W0BBAGAC | Melleril 25mg/5ml syrup | Thioridazine |
| 0402010W0BBACAG | Melleril 50mg tablets | Thioridazine |
| 0402010W0BCABAH | Rideril 100mg tablets | Thioridazine |
| 0402010W0BCAAAF | Rideril 25mg tablets | Thioridazine |
| 0402010W0BCACAG | Rideril 50mg tablets | Thioridazine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

It carries no indication text, so no approved indication can be stated from these data. Please check the current SmPC and BNF.

<!-- review:begin uk-lic-20261106-thioridazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only licence record (a single-ingredient product with valid status). It carries no indication text, so no approved indication can be stated from these data." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-thioridazine-1 -->

---

<!-- review:begin uk-lf-20261225-thioridazine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Thioridazine the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 18 |
| Single ingredient or combination | Combination product | 10 |
| Single ingredient or combination | Single ingredient | 8 |
| BNF product | Thioridazine | 8 |
| BNF product | Melleril | 7 |
| BNF product | Rideril | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-thioridazine-1 -->

## Safety Considerations

- **Relations recorded in the knowledge graph (not label text):** the knowledge graph links thioridazine to the following conditions as contraindication relations: multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, long QT syndrome, familial long QT syndrome, epilepsy, haematological disease, potassium deficiency, neuroleptic malignant syndrome, Alzheimer disease, tardive dyskinesia and lingual-facial-buccal dyskinesia. These have not been checked against the product label.
- **Drug Interactions:** 100 interactions were found in total; 20 are listed in the data compiled. Major-level interactions include **bupropion, morphine and lorcaserin**. Moderate-level interactions include acarbose, famotidine, epinephrine, hydrocortisone, metformin, pioglitazone, amphotericin B, atropine, hyoscyamine, loperamide and glycopyrronium.
- **Reports in the literature:** severe toxicity when combined with lithium (encephalopathy, seizures) or amitriptyline, and ventricular arrhythmias associated with thioridazine therapy.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Other Predicted Indications (for context)

| Predicted Indication | TxGNN Score | Evidence Level | Note |
|------|------|------|------|
| Tourette syndrome | 0.9997 | L5 | Only a 1964 case-type report and a 1986 report of neuroleptic-induced tics |
| Trichotillomania | 0.9997 | L5 | No trials or literature |
| Nephrogenic syndrome of inappropriate antidiuresis | 0.9984 | L5 | No plausible mechanistic link; likely a TxGNN model (deep learning) artefact |
| Major affective disorder | 0.9974 | L5 | A 1984 multicentre trial in elderly non-psychotic patients (thioridazine vs diazepam vs placebo) and a 1984 desipramine combination study |
| Bipolar disorder | 0.9969 | L5 | Only an unrelated safety cohort and historical reports |
| Obsessive-compulsive disorder | 0.9962 | L5 | Only older general comparisons; no OCD-specific evidence |
| ADHD | 0.9955 | L4 | Two small 1991 double-blind studies with methylphenidate in children with low IQ |
| Schizoid / paranoid personality disorder | 0.9954 | L5 | Only a 1989 open-label study in borderline personality disorder (indirect) |

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high and D2 blockade gives a plausible class-level rationale. However, no trial or controlled study of thioridazine in manic bipolar affective disorder was found. Its QT-prolongation and arrhythmia risks and its serious interactions (including with lithium, a standard mania treatment) are major concerns.

<!-- review:begin uk-lic-20261106-thioridazine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Its QT-prolongation and arrhythmia risks and its serious interactions (including with lithium, a standard mania treatment) are major concerns, and the licence record carries no indication text." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-thioridazine-2 -->

**To proceed, the following is needed:**
- Mechanism of action data for thioridazine
- Licence and SmPC text (indications, warnings, contraindications) for the UK products
- Controlled clinical evidence in mania, compared against established treatments
- A cardiac safety and ECG monitoring plan, and a review of co-prescribing with lithium
- Confirmation of whether better-supported alternatives already cover this use

<!-- review:begin uk-lic-20261124c-thioridazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence and SmPC text (indications, warnings, contraindications) for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-thioridazine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is the only licence record (a single-ingredient product with valid status)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "and the licence record carries no indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: thioridazine hydrochloride prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56b3f4c2-52af-4947-b225-6808ae9f26f5) |
| 2026-11-24 | Corrected: "Licence and SmPC text (indications, warnings, contraindications) for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not available (the single licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

