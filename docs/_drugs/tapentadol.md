---
layout: default
title: Tapentadol
parent: Model Prediction Only (L5)
nav_order: 593
drugbank_id: DB06204
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-25
description: "Tapentadol: predicted new indication Migraine disorder (evidence level L5). Approved use: Not available in the compiled data"
monitor_inn: "Tapentadol"
predicted_indications: ["migraine disorder", "migraine with brainstem aura"]
---

# Tapentadol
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

## Tapentadol: From Pain Management to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Tapentadol is an opioid analgesic that is listed in the UK BNF prescribing codes, although the data compiled for this report do not include an approved indication text.
The TxGNN model predicts it may be effective for **migraine disorder**, but this is a model prediction only, with **no clinical trials** and **no directly relevant publications** supporting it.

<!-- review:begin uk-lic-20261125-tapentadol-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Tapentadol is an opioid analgesic that is currently marketed in the UK, although the data compiled for this report do not include an approved indication text." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-tapentadol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (50 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 50 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tapentadol: "Tapentadol is a centrally-acting synthetic analgesic. The exact mechanism of action is unknown. Although the clinical relevance is unclear, preclinical studies have shown that tapentadol is a mu-opioid receptor (MOR) agonist and a norepinephrine reuptake inhibitor (NRI)." ([DailyMed: Nucynta (tapentadol hydrochloride) prescribing information, Collegium Pharmaceutical, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80938c30-9fe3-4c7d-9d9c-5476638cfb2d), label version 2025-12-30; accessed 2026-11-19.) Based on general pharmacological knowledge, tapentadol combines mu-opioid receptor agonism with noradrenaline reuptake inhibition. In theory, this dual action could modulate central pain pathways that are also relevant to migraine.

The TxGNN score is very high (0.9967), but it reflects a TxGNN model (deep learning) prediction only. The mechanistic link is speculative. Opioids are generally discouraged for migraine because of the risk of medication-overuse headache, chronification and dependence.

A related prediction was also returned: migraine with brainstem aura (score 0.9957). It probably reflects propagation from the parent migraine node.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publications directly test tapentadol in migraine.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29760569](https://pubmed.ncbi.nlm.nih.gov/29760569/) | 2018 | Cohort | Drug, Healthcare and Patient Safety | Opioids are not recommended for routine migraine treatment because the risks of medication-overuse headache and dependence outweigh the benefits. Examines concomitant opioid use with triptans or serotonergic antidepressants, following a safety warning about serotonin syndrome. |
| [33689517](https://pubmed.ncbi.nlm.nih.gov/33689517/) | 2021 | Review | Expert Opinion on Pharmacotherapy | Reviews NSAIDs and paracetamol as non-opioid alternatives to opioids for acute pain, amid concerns about opioid overdose. |

Neither paper provides efficacy evidence for tapentadol in migraine. The 2018 study raises a safety signal rather than support for efficacy.

<!-- review:begin uk-lt-20261225-tapentadol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tapentadol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00486811](https://clinicaltrials.gov/study/NCT00486811) | A Study to Evaluate the Efficacy and Safety of CG5503 Prolonged Release (PR) in Subjects With Moderate to Severe Chronic Pain Due to Osteoarthritis of… | Phase 3 | Completed | 990 | Site 044012 · Site 044004 · Site 044009 and 11 more site(s) | 2007-06 – 2008-07 |
| [NCT00364533](https://clinicaltrials.gov/study/NCT00364533) | A Study to Evaluate the Effectiveness and Safety of Tapentadol(CG5503) in the Treatment of Acute Pain After Hip Replacement Surgery Compared With Oxyc… | Phase 3 | Terminated | 367 | Aberdeen · Birmingham · Edinburgh and 5 more site(s) | 2006-10 – 2007-12 |
| [NCT00983073](https://clinicaltrials.gov/study/NCT00983073) | Evaluation of Effectiveness and Tolerability of Tapentadol Hydrochloride in Subjects With Severe Pain Due to Osteoarthritis Taking Either WHO Step I o… | Phase 3 | Completed | 224 | Site 3 · Site 9 · Site 06 and 3 more site(s) | 2009-09 – 2010-09 |
| [NCT02081391](https://clinicaltrials.gov/study/NCT02081391) | A Study to Look at Tapentadol Oral Solution in Children and Adolescents in Pain | Phase 3 | Completed | 216 | GB003 · GB001 | 2015-02-19 – 2019-03-14 |
| [NCT00983385](https://clinicaltrials.gov/study/NCT00983385) | Evaluation of Effectiveness and Tolerability of Tapentadol Hydrochloride in Subjects With Severe Chronic Low Back Pain Taking Either WHO Step I or Ste… | Phase 3 | Completed | 208 | Site 7 · Site 2 · Site 8 and 5 more site(s) | 2009-09-30 – 2010-07-06 |
| [NCT00982280](https://clinicaltrials.gov/study/NCT00982280) | Evaluation of Effectiveness and Tolerability of Tapentadol Hydrochloride in Subjects With Severe Pain Due to Osteoarthritis Taking WHO Step III Analge… | Phase 3 | Terminated | 82 | Site 3 · Site 6 · Site 1 and 4 more site(s) | 2009-09 – 2010-08 |
| [NCT02151682](https://clinicaltrials.gov/study/NCT02151682) | A Study to Look at Tapentadol Tablets in Children and Adolescents in Pain | Phase 2/3 | Completed | 73 | GB005 · GB003 · GB006 | 2015-04-29 – 2018-10-15 |
| [NCT01725087](https://clinicaltrials.gov/study/NCT01725087) | Efficacy and Safety of GRT6005 in Patients With Chronic Low Back Pain. | Phase 2 | Completed | 1089 | GB002 · GB005 · GB003 and 1 more site(s) | 2012-11 – 2014-07 |
| [NCT02221674](https://clinicaltrials.gov/study/NCT02221674) | Use of Tapentadol Oral Solution for Pain After Surgery in Children From Newborn to Less Than 2 Years Old | Phase 2 | Terminated | 40 | GB001 | 2014-11-05 – 2016-11-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-tapentadol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0407020AGAAAKAK | Tapentadol 100mg modified-release capsules | Tapentadol |
| 0407020AGAAADAD | Tapentadol 100mg modified-release tablets | Tapentadol |
| 0407020AGAAAPAP | Tapentadol 100mg tablets | Tapentadol |
| 0407020AGAAALAL | Tapentadol 150mg modified-release capsules | Tapentadol |
| 0407020AGAAAEAE | Tapentadol 150mg modified-release tablets | Tapentadol |
| 0407020AGAAAMAM | Tapentadol 200mg modified-release capsules | Tapentadol |
| 0407020AGAAAFAF | Tapentadol 200mg modified-release tablets | Tapentadol |
| 0407020AGAAAHAH | Tapentadol 20mg/ml oral solution sugar free | Tapentadol |
| 0407020AGAAANAN | Tapentadol 250mg modified-release capsules | Tapentadol |
| 0407020AGAAAGAG | Tapentadol 250mg modified-release tablets | Tapentadol |
| 0407020AGAAAIAI | Tapentadol 25mg modified-release tablets | Tapentadol |
| 0407020AGAAAJAJ | Tapentadol 50mg modified-release capsules | Tapentadol |
| 0407020AGAAACAC | Tapentadol 50mg modified-release tablets | Tapentadol |
| 0407020AGAAAAAA | Tapentadol 50mg tablets | Tapentadol |
| 0407020AGAAABAB | Tapentadol 75mg tablets | Tapentadol |
| 0407020AGBCACAD | Ationdo SR 100mg tablets | Tapentadol |
| 0407020AGBCADAE | Ationdo SR 150mg tablets | Tapentadol |
| 0407020AGBCAEAF | Ationdo SR 200mg tablets | Tapentadol |
| 0407020AGBCAFAG | Ationdo SR 250mg tablets | Tapentadol |
| 0407020AGBCAAAI | Ationdo SR 25mg tablets | Tapentadol |

Showing 20 of 50 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The number shown is a BNF-style product code rather than a standard PL number. Please check the MHRA record and the BNF (opioid analgesics section) for the authorised indications and formulations.

<!-- review:begin uk-lf-20261225-tapentadol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tapentadol the data hold 50 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 50 |
| Single ingredient or combination | Combination product | 35 |
| Single ingredient or combination | Single ingredient | 15 |
| BNF product | Tapentadol | 15 |
| BNF product | Palexia | 8 |
| BNF product | Ationdo | 6 |
| BNF product | Tadomon | 6 |
| BNF product | Lupaxis | 5 |
| BNF product | Tapimio | 5 |
| BNF product | 1 further value(s) | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 50 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tapentadol-1 -->

## Safety Considerations

**Drug Interactions**

The interaction check returned 100 interacting drugs in total. Examples of those flagged as **Major**:
- Bupropion
- Morphine
- Lorcaserin
- Diethylpropion
- Phentermine
- Dolasetron
- Palonosetron

Examples flagged as **Moderate** include epinephrine, atropine, hyoscyamine, glycopyrronium, dicyclomine, trospium, naloxone, nabilone, dronabinol and eluxadoline.

**Migraine-specific consideration:** The literature highlights a risk of serotonin syndrome when opioids are used with triptans or serotonergic antidepressants (SSRIs/SNRIs). Tapentadol's noradrenaline reuptake inhibition makes this relevant to any migraine use.

Please also refer to the SmPC and BNF for warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score is not backed by any clinical trials or directly relevant literature (Evidence Level L5). Opioids are generally discouraged in migraine because of medication-overuse headache and dependence, and there is a potential serotonin-syndrome interaction with commonly used migraine treatments.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to assess the link to migraine pathophysiology
- The approved indications and formulations from the SmPC or MHRA record
- Warnings and contraindications from the SmPC and BNF, so that safety screening can proceed
- Preclinical or clinical studies of tapentadol in migraine, including assessment of medication-overuse headache risk
- Comparison against existing guideline-recommended migraine treatments, such as NICE-recommended options, to establish whether a role exists

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available from the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nucynta (tapentadol hydrochloride) prescribing information, Collegium Pharmaceutical, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80938c30-9fe3-4c7d-9d9c-5476638cfb2d) |
| 2026-11-25 | Corrected: "Tapentadol is an opioid analgesic that is currently marketed in the UK, although the data compiled for this report do not include an approved indication text." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 50 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

