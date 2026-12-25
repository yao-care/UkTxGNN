---
layout: default
title: Memantine
parent: Model Prediction Only (L5)
nav_order: 391
drugbank_id: DB01043
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-25
description: "Memantine: predicted new indication Migraine disorder (evidence level L5). Approved use: Not stated in the data compiled for this report"
monitor_inn: "Memantine"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "kyphoscoliotic heart disease", "migraine with brainstem aura"]
---

# Memantine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Memantine: From Dementia Treatment to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Memantine is an NMDA receptor antagonist listed in the UK BNF prescribing codes in oral solution and tablet forms. The data compiled for this report do not record an approved indication for it.
The TxGNN model's most clinically supported prediction is **migraine disorder** (second-ranked overall; the top-ranked prediction, pulmonary hypertension, has no supporting studies), with **1 completed Phase 3 trial** and **19 publications**, including a meta-analysis of RCTs. The evidence base is small and of limited quality, so this should be treated as provisional.

<!-- review:begin uk-lic-20261125-memantine-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Memantine is an NMDA receptor antagonist marketed in the UK in oral solution and tablet forms." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-memantine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report |
| Predicted New Indication | Migraine disorder (rank 2; selected because rank 1, pulmonary hypertension, has no supporting evidence) |
| TxGNN Prediction Score | 0.9952 |
| Evidence Level | L5 (provisional; based on one small Phase 3 trial) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (28 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 28 |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for memantine: "Persistent activation of central nervous system N-methyl-D-aspartate (NMDA) receptors by the excitatory amino acid glutamate has been hypothesized to contribute to the symptomatology of Alzheimer’s disease. Memantine is postulated to exert its therapeutic effect through its action as a low to moderate affinity uncompetitive (open-channel) NMDA receptor antagonist which binds preferentially to the NMDA receptor-operated cation channels." ([DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e), label version 2026-11-11; accessed 2026-11-19.) Memantine is, however, a known non-competitive NMDA receptor antagonist, and the retrieved literature is consistent with that.

Glutamate and NMDA receptor signalling are implicated in migraine. This includes cortical spreading depression, central sensitisation and trigeminovascular activation. Blocking the NMDA receptor is therefore a plausible route to migraine prophylaxis. Reviews of glutamate receptors as migraine targets and of NMDA antagonists (memantine and ketamine) as anti-migraine agents support this reasoning.

The other predictions are weaker. Pulmonary hypertension and kyphoscoliotic heart disease have high scores but no supporting trials or relevant studies. Migraine with brainstem aura rests only on indirect extrapolation from general migraine data. Of the predictions retrieved, migraine disorder has by far the strongest support.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04698525](https://clinicaltrials.gov/study/NCT04698525) | Phase 3 | Completed | 33 | Memantine compared with sodium valproate for prophylaxis of episodic migraine. Directly relevant, but the small sample and active-comparator design limit conclusions about efficacy over placebo. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33961371](https://pubmed.ncbi.nlm.nih.gov/33961371/) | 2021 | Meta-analysis of RCTs | Clin Neuropharmacol | Examines memantine versus placebo in migraine patients; the efficacy of memantine for migraine is described as controversial. |
| [26638119](https://pubmed.ncbi.nlm.nih.gov/26638119/) | 2016 | RCT | Headache | Double-blind, placebo-controlled study of memantine for prophylaxis of migraine without aura. |
| [40978493](https://pubmed.ncbi.nlm.nih.gov/40978493/) | 2025 | Network meta-analysis | Front Pharmacol | Compares the efficacy and safety of oral preventive medications for migraine in adults aged 18-65. |
| [34352118](https://pubmed.ncbi.nlm.nih.gov/34352118/) | 2021 | Systematic review | Headache | Assesses the efficacy and safety of memantine for prophylaxis of episodic migraine. |
| [36869904](https://pubmed.ncbi.nlm.nih.gov/36869904/) | 2023 | Review | Naunyn Schmiedebergs Arch Pharmacol | Presents memantine and ketamine as potential anti-migraine agents; some evidence of benefit. |
| [25159002](https://pubmed.ncbi.nlm.nih.gov/25159002/) | 2014 | Review | Ann Pharmacother | Reviews data on the efficacy and safety of memantine for preventing primary headache disorders. |
| [34510445](https://pubmed.ncbi.nlm.nih.gov/34510445/) | 2021 | Commentary | Headache | "Big promise but little evidence": highlights the limited evidence base for memantine in migraine. |
| [17901918](https://pubmed.ncbi.nlm.nih.gov/17901918/) | 2007 | Retrospective study | J Headache Pain | Retrospective study of 60 patients given memantine as migraine preventive therapy. |
| [29508147](https://pubmed.ncbi.nlm.nih.gov/29508147/) | 2018 | Review | Neurotherapeutics | Glutamate and its receptors as therapeutic targets in migraine. |
| [39467289](https://pubmed.ncbi.nlm.nih.gov/39467289/) | 2024 | Clinical practice guideline | Ann Intern Med | 2023 US VA/DoD guideline on the management of headache, covering migraine treatment and prevention. |

<!-- review:begin uk-lt-20261225-memantine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Memantine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00866060](https://clinicaltrials.gov/study/NCT00866060) | Donepezil and Memantine in Moderate to Severe Alzheimer's Disease | Phase 4 | Unknown | 800 | Institute of Psychiatry | 2008-02 – 2013-06 |
| [NCT00371059](https://clinicaltrials.gov/study/NCT00371059) | Memantine for Agitation in Dementia | Phase 4 | Completed | 153 | Oxleas Nhs Foundation Trust · Kent and Medway NHS and Social Care Partnership Trust | 2007-09 – 2009-09 |
| [NCT04302870](https://clinicaltrials.gov/study/NCT04302870) | Motor Neurone Disease - Systematic Multi-Arm Adaptive Randomised Trial | Phase 2/3 | Recruiting | 1150 | Southern Health and Social Care Trust, Craigavon Area Hospital · Aberdeen Royal Infirmary · University Hospitals of Birmingham NHS Foundation Trust and 19 more site(s) | 2020-02-27 – 2030-12 |
| [NCT01677754](https://clinicaltrials.gov/study/NCT01677754) | A Study of RO4602522 in Participants With Moderate Severity Alzheimer Disease on Background Alzheimer Disease Therapy | Phase 2 | Completed | 542 | Cognitive Treatment & Research Unit · Ninewells Hospital · Glasgow Memory Clinic and 5 more site(s) | 2012-10-24 – 2015-06-12 |
| [NCT01261741](https://clinicaltrials.gov/study/NCT01261741) | Investigation of Memantine in the Treatment of Memory, Concentration or Attention Problems | Phase 2 | Completed | 299 | Royal United Hospital · Community Pharmacology Services (CPS) · Moorgreen Hospital | 2010-11 – 2011-09 |
| [NCT00630500](https://clinicaltrials.gov/study/NCT00630500) | Efficacy and Safety of Memantine for Parkinson's Disease Dementia (PDD) and Dementia With Lewy Bodies (DLB) | Phase 2 | Completed | 75 | Mental Health Unit · King's COllege London | 2006-02 – 2009-03 |
| [NCT00240760](https://clinicaltrials.gov/study/NCT00240760) | Memantine and Down's Syndrome | N/A | Unknown | 180 | Monyhull Hall Road · Northgate Hospital | 2005-10 |
| [NCT03468543](https://clinicaltrials.gov/study/NCT03468543) | Study Determining Gastric-Retentive and Modified Release Properties of Prototype Capsules in Healthy Subjects | Early Phase 1 | Terminated | 3 | Quotient Sciences (formerly Quotient Clinical) | 2017-07-26 – 2017-09-18 |
| [NCT02001584](https://clinicaltrials.gov/study/NCT02001584) | A Study to Examine the, Safety, Tolerability and Pharmacokinetics Co-Administered Baclofen and Memantine in Obese and Lean, Otherwise Healthy Adults | Phase 1 | Completed | – | Quintiles Drug Research Unit at Guy's Hospital | 2014-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-memantine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0411000G0AAAFAF | Memantine 10mg orodispersible tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAHAH | Memantine 10mg soluble tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAAAA | Memantine 10mg tablets | Memantine hydrochloride |
| 0411000G0AAABAB | Memantine 10mg/ml oral solution sugar free | Memantine hydrochloride |
| 0411000G0AAAGAG | Memantine 20mg orodispersible tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAIAI | Memantine 20mg soluble tablets sugar free | Memantine hydrochloride |
| 0411000G0AAADAD | Memantine 20mg tablets | Memantine hydrochloride |
| 0411000G0AAAKAK | Memantine 5mg orodispersible tablets sugar free | Memantine hydrochloride |
| 0411000G0AAAJAJ | Memantine 5mg/10mg/15mg/20mg orodispersible initiation pack | Memantine hydrochloride |
| 0411000G0AAAEAE | Memantine 5mg/10mg/15mg/20mg tabs treatment initiation pack | Memantine hydrochloride |
| 0411000G0BGAAAH | Alzhok 10mg soluble tablets | Memantine hydrochloride |
| 0411000G0BGABAI | Alzhok 20mg soluble tablets | Memantine hydrochloride |
| 0411000G0BGACA0 | Alzhok soluble tablets treatment initiation pack | Memantine hydrochloride |
| 0411000G0BBAAAA | Ebixa 10mg tablets | Memantine hydrochloride |
| 0411000G0BBACAD | Ebixa 20mg tablets | Memantine hydrochloride |
| 0411000G0BBABAB | Ebixa 5mg/0.5ml pump actuation oral solution | Memantine hydrochloride |
| 0411000G0BBADAE | Ebixa tablets treatment initiation pack | Memantine hydrochloride |
| 0411000G0BDAAAA | Marixino 10mg tablets | Memantine hydrochloride |
| 0411000G0BDABAD | Marixino 20mg tablets | Memantine hydrochloride |
| 0411000G0BHAAAF | Mentino 10mg orodispersible tablets | Memantine hydrochloride |

Showing 20 of 28 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The data compiled for this report do not include approved indication text, so please check the BNF and SmPC for the licensed indication and any NICE-appraised use. Migraine prophylaxis would be off-label use.

<!-- review:begin uk-lic-20261106-memantine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid single-ingredient products. The data compiled for this report do not include approved indication text, so please check the BNF and SmPC for the licensed indication and any NICE-appraised use." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-memantine-1 -->

<!-- review:begin uk-lf-20261225-memantine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Memantine the data hold 28 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 28 |
| Single ingredient or combination | Combination product | 18 |
| Single ingredient or combination | Single ingredient | 10 |
| BNF product | Memantine hydrochloride (Dementia) | 10 |
| BNF product | Ebixa | 4 |
| BNF product | Valios | 4 |
| BNF product | Alzhok | 3 |
| BNF product | Nemdatine | 3 |
| BNF product | Marixino | 2 |
| BNF product | 1 further value(s) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 28 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-memantine-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (drug-disease links, not label text): liver disease, gallbladder disease and impaired renal function.
- **Drug Interactions**: 100 interactions were recorded. Those listed in the data include:
  - **Moderate**: anticholinergic or antimuscarinic agents (hyoscyamine, atropine, glycopyrronium, clidinium, dicyclomine, methscopolamine, propantheline, scopolamine, trospium, mepenzolate).
  - **Minor**: ranitidine, metformin, cimetidine, potassium citrate.
  - **Unknown severity**: glimepiride, doxycycline, lansoprazole, loperamide, famotidine, acetylsalicylic acid.
- **Monitoring in a migraine setting**: the data suggest watching for dizziness, headache and somnolence, and checking renal function and concomitant medicines.

Label warnings and contraindications are not available in the data compiled for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Migraine disorder is the only prediction with a completed Phase 3 trial and meta-analytic evidence. However, the trial is small (n=33) and compared memantine with an active drug rather than placebo. The literature itself describes the evidence as limited, so the L1 grade is provisional. The other predictions (pulmonary hypertension, kyphoscoliotic heart disease, migraine with brainstem aura) are not supported by direct evidence and should be held or treated as research questions.

**To proceed, the following is needed:**
- Larger, adequately powered, placebo-controlled RCTs in migraine prophylaxis
- Critical appraisal of the existing meta-analysis (PMID 33961371) and the Phase 3 trial results
- Confirmation of the licensed indications and labelled warnings from the SmPC and BNF
- Mechanism of action data to be added to the record
- A medicines-review and renal function check plan, given the large number of recorded interactions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e) |
| 2026-11-25 | Corrected: "Memantine is an NMDA receptor antagonist marketed in the UK in oral solution and tablet forms." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 28 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

