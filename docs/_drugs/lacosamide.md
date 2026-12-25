---
layout: default
title: Lacosamide
parent: Model Prediction Only (L5)
nav_order: 356
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Lacosamide"
predicted_indications: ["manic bipolar affective disorder", "Tourette syndrome", "trichotillomania", "nephrogenic syndrome of inappropriate antidiuresis", "migraine disorder", "insomnia (disease)", "migraine with brainstem aura", "myofascial pain syndrome", "obsessive-compulsive disorder", "papillary conjunctivitis"]
description: "Lacosamide: predicted new indication Manic bipolar affective disorder (evidence level L5). In the UK: 19 NHSBSA BNF presentation codes"
---

# Lacosamide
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

## Lacosamide: Manic bipolar affective disorder
{: .text-alpha }

## One-Sentence Summary

Lacosamide is an antiseizure medicine that acts on voltage-gated sodium channels.
The TxGNN model predicts it may be effective for **migraine disorder**, the highest-evidence candidate among the model's top ten predictions,
with **4 clinical trials** (including 3 Phase 3 trials) and **18 publications** currently linked to this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 (as assigned in the compiled data; see the caveats below) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (19 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 19 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lacosamide: "The precise mechanism by which Lacosamide oral solution exerts its antiepileptic effects in humans remains to be fully elucidated. In vitro electrophysiological studies have shown that lacosamide selectively enhances slow inactivation of voltage-gated sodium channels, resulting in stabilization of hyperexcitable neuronal membranes and inhibition of repetitive neuronal firing." ([DailyMed: Lacosamide Oral Solution (lacosamide) prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b10986e-0809-b6d1-e063-6394a90a5738), label version 2026-09-09; accessed 2026-11-19.) From the published literature, lacosamide enhances slow inactivation of voltage-gated sodium channels and may also interact with collapsin response mediator protein 2 (CRMP2). Preclinical work suggests this could inhibit release of calcitonin gene-related peptide (CGRP) in the trigeminal system, a key pathway in migraine.

Migraine and epilepsy share features of neuronal hyperexcitability. Lacosamide reduced cortical spreading depolarisation in mice (PMID 40670944), a model relevant to migraine aura. Other antiseizure drugs, such as topiramate and valproate, are established migraine preventives, which supports class-level plausibility.

Two caveats apply. First, the mechanistic link is plausible but not proven in humans. Second, the evidence level of L1 reflects the number of Phase 3 trials listed. Of these, one is a small pilot-style study with a biomarker focus, and another has unknown status. The published result details were not available here and must be verified before the level is relied upon.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05851781](https://clinicaltrials.gov/study/NCT05851781) | Phase 3 | Completed | 600 | Lacosamide versus propranolol in migraine; outcomes are reduction in monthly migraine days and ≥50% responder rate. Corresponds to the published RCT (PMID 41863672). |
| [NCT06243692](https://clinicaltrials.gov/study/NCT06243692) | Phase 3 | Unknown | 600 | Lacosamide versus topiramate in migraine; same outcomes. Completion and results are unverified. |
| [NCT05632133](https://clinicaltrials.gov/study/NCT05632133) | Phase 3 (labelled) | Completed | 200 | Randomised pilot of lacosamide 50 mg twice daily plus ibuprofen versus ibuprofen alone, assessing serum CGRP in episodic migraine. Biomarker focus, and the Phase 3 label appears inconsistent with a pilot design. |
| [NCT00440518](https://clinicaltrials.gov/study/NCT00440518) | Phase 2 | Completed | 218 | Double-blind, placebo-controlled trial of lacosamide 100 mg/day and 300 mg/day for up to 18 weeks to prevent migraine. The indication could not be confirmed from the available data, and no results were provided. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41863672](https://pubmed.ncbi.nlm.nih.gov/41863672/) | 2026 | RCT (double-blind) | Molecular Neurobiology | Lacosamide versus propranolol for preventing episodic migraine, including patients who cannot tolerate propranolol. Result details were not available here. |
| [38502425](https://pubmed.ncbi.nlm.nih.gov/38502425/) | 2024 | RCT | Acta Neurologica Belgica | Effect of lacosamide on serum CGRP in episodic migraine. Lacosamide is proposed to inhibit CGRP release via CRMP2. |
| [22779776](https://pubmed.ncbi.nlm.nih.gov/22779776/) | 2013 | Systematic review and meta-analysis | Epilepsia | Adverse event profile of lacosamide across randomised controlled trials. |
| [40670944](https://pubmed.ncbi.nlm.nih.gov/40670944/) | 2025 | Preclinical | J Headache Pain | Lacosamide effect on cortical spreading depolarisation in mice. |
| [27917413](https://pubmed.ncbi.nlm.nih.gov/27917413/) | 2016 | Preclinical | Pain Reports | (S)-Lacosamide in preclinical models of cephalic pain, exploring CRMP2 as a target for inhibiting CGRP release. |
| [22862686](https://pubmed.ncbi.nlm.nih.gov/22862686/) | 2012 | Review | Expert Opin Emerg Drugs | Emerging treatments for chronic and refractory chronic migraine. |
| [35696452](https://pubmed.ncbi.nlm.nih.gov/35696452/) | 2022 | Review | Brain | SCN1A gain-of-function disorders, including links to familial hemiplegic migraine type 3 (indirect mechanistic support). |

---

<!-- review:begin uk-lt-20261225-lacosamide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lacosamide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01243177](https://clinicaltrials.gov/study/NCT01243177) | Trial Comparing the Efficacy and Safety of Lacosamide (LCM) to Carbamazepine Controlled-Release (CBZ-CR); Initial Monotherapy in Epilepsy; Subjects Ag… | Phase 3 | Completed | 888 | 466 · 472 · 471 | 2011-04 – 2015-08 |
| [NCT00546351](https://clinicaltrials.gov/study/NCT00546351) | Study Evaluating Long-term Safety and Efficacy of Lacosamide in Subjects With Painful Distal Diabetic Neuropathy. | Phase 3 | Completed | 621 | 159 · 154 · 152 and 2 more site(s) | 2004-05 – 2011-01 |
| [NCT01465997](https://clinicaltrials.gov/study/NCT01465997) | Evaluating Long Term Safety of Lacosamide (LCM) to Carbamazepine Controlled-release (CBZ-CR); Initial Monotherapy in Epilepsy Subjects 16 Years and Ol… | Phase 3 | Completed | 551 | 472 · 471 | 2012-05 – 2017-01 |
| [NCT01964560](https://clinicaltrials.gov/study/NCT01964560) | A Clinical Study to Investigate the Efficacy and Safety of Lacosamide as an Add on Therapy in Children With Epilepsy With Partial-onset Seizures | Phase 3 | Completed | 540 | Ep0034 515 · Ep0034 511 | 2014-08-13 – 2022-04-13 |
| [NCT00520741](https://clinicaltrials.gov/study/NCT00520741) | Trial to Demonstrate the Efficacy and Safety of Conversion to Lacosamide Monotherapy for Partial-onset Seizures | Phase 3 | Completed | 426 | 360 · 364 · 369 and 4 more site(s) | 2007-08 – 2012-12 |
| [NCT01921205](https://clinicaltrials.gov/study/NCT01921205) | Study to Investigate Lacosamide as Add-on Therapy in Subjects ≥4 Years to <17 Years of Age With Partial Onset Seizures | Phase 3 | Completed | 404 | 514 · 515 · 511 | 2013-08-29 – 2017-01-24 |
| [NCT00515619](https://clinicaltrials.gov/study/NCT00515619) | Assess Safety and Efficacy of Lacosamide in Patients With Partial Seizures | Phase 3 | Completed | 376 | Cardiff · Dundee · Glasgow and 3 more site(s) | 2004-12 – 2010-08 |
| [NCT00530855](https://clinicaltrials.gov/study/NCT00530855) | Trial to Assess Long-term Lacosamide (LCM) Monotherapy Use and Safety of LCM Monotherapy and Adjunctive Therapy for Partial-onset Seizures | Phase 3 | Completed | 322 | 360 · 367 · 364 and 2 more site(s) | 2008-02 – 2014-12 |
| [NCT00552305](https://clinicaltrials.gov/study/NCT00552305) | To Determine Tolerability and Efficacy of Long-term Oral Lacosamide in Patients With Partial Seizures | Phase 2 | Completed | 370 | Bucks/London · Glasgow · Liverpool | 2001-08 – 2010-02 |
| [NCT00485472](https://clinicaltrials.gov/study/NCT00485472) | Trial to Assess Efficacy and Safety of Lacosamide in Subjects With Osteoarthritis of the Knee | Phase 2 | Terminated | 194 | Morriston · Newcastle · Oxford and 1 more site(s) | 2007-03 – 2008-01 |
| [NCT01986608](https://clinicaltrials.gov/study/NCT01986608) | Bioavailability/Bioequivalence Study Between Lacosamide Tablet and Solution for Infusion in Healthy Japanese Subjects | Phase 1 | Completed | 26 | 001 | 2013-11 – 2013-12 |
| [NCT02972125](https://clinicaltrials.gov/study/NCT02972125) | A Study to Demonstrate the Bioequivalence of Lacosamide Tablets and Dry Syrup in Healthy Male Japanese Subjects | Phase 1 | Completed | 24 | Ep0059 001 | 2016-11 – 2017-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 12 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-lacosamide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010AHAAABAB | Lacosamide 100mg tablets | Lacosamide |
| 0408010AHAAAGAG | Lacosamide 10mg/ml oral solution sugar free | Lacosamide |
| 0408010AHAAACAC | Lacosamide 150mg tablets | Lacosamide |
| 0408010AHAAAFAF | Lacosamide 15mg/ml oral solution sugar free | Lacosamide |
| 0408010AHAAADAD | Lacosamide 200mg tablets | Lacosamide |
| 0408010AHAAAEAE | Lacosamide 200mg/20ml solution for infusion vials | Lacosamide |
| 0408010AHAAAAAA | Lacosamide 50mg tablets | Lacosamide |
| 0408010AHBCABAB | Eplaid 100mg tablets | Lacosamide |
| 0408010AHBCACAC | Eplaid 150mg tablets | Lacosamide |
| 0408010AHBCADAD | Eplaid 200mg tablets | Lacosamide |
| 0408010AHBCAAAA | Eplaid 50mg tablets | Lacosamide |
| 0408010AHBBABAB | Vimpat 100mg tablets | Lacosamide |
| 0408010AHBBAGAG | Vimpat 10mg/ml syrup (Imported) | Lacosamide |
| 0408010AHBBAHAG | Vimpat 10mg/ml syrup (USB Pharma) | Lacosamide |
| 0408010AHBBACAC | Vimpat 150mg tablets | Lacosamide |
| 0408010AHBBAFAF | Vimpat 15mg/ml syrup | Lacosamide |
| 0408010AHBBADAD | Vimpat 200mg tablets | Lacosamide |
| 0408010AHBBAEAE | Vimpat 200mg/20ml solution for infusion vials | Lacosamide |
| 0408010AHBBAAAA | Vimpat 50mg tablets | Lacosamide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No approved indication text was available, so UK-specific indications should be confirmed in the SmPC and BNF.

<!-- review:begin uk-lic-20261106-lacosamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is recorded as valid. No approved indication text was available, so UK-specific indications should be confirmed in the SmPC and BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-lacosamide-1 -->

---

<!-- review:begin uk-lf-20261225-lacosamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Lacosamide the data hold 19 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 19 |
| Single ingredient or combination | Combination product | 12 |
| Single ingredient or combination | Single ingredient | 7 |
| BNF product | Vimpat | 8 |
| BNF product | Lacosamide | 7 |
| BNF product | Eplaid | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 19 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-lacosamide-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (derived from drug-disease links in the TxGNN knowledge graph, not from label text): multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, liver disease, gallbladder disease, atrial fibrillation, atrial flutter, coronary artery disease, myocardial ischaemia, atrioventricular block, sick sinus syndrome and familial sick sinus syndrome. The cardiac conduction items are particularly relevant to patient selection.
- **Drug interactions** (25 recorded; main ones listed):
  - Major: dolasetron, ceritinib, siponimod.
  - Moderate: clarithromycin, ethanol, cobicistat, chloroquine, hydroxychloroquine, mefloquine, lidocaine, ketoconazole, pasireotide, alectinib, brigatinib, crizotinib, fingolimod, idelalisib, imatinib, ozanimod, sunitinib.
- **Literature safety signal**: a case report describes lacosamide-precipitated neutropenia in a patient with bipolar disorder and epilepsy (PMID 30251375 is a separate study; the case is PMID 30275630). A systematic review (PMID 22779776) characterises the drug's adverse event profile.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Migraine is the best-supported of the model's predictions, with two completed Phase 3 trials against active comparators, a published double-blind RCT versus propranolol, and supportive preclinical data on spreading depolarisation and CGRP. However, no placebo-controlled Phase 3 evidence is available, and the detailed results have not been verified.

**To proceed, the following is needed:**
- Verify the results of NCT05851781 and PMID 41863672, including effect sizes and tolerability.
- Confirm the status and results of NCT06243692, and clarify the indication and outcomes of NCT00440518.
- Confirm that the Phase 3 label on NCT05632133 is accurate, given its pilot design.
- Obtain UK SmPC warnings, contraindications and approved indications, which were not available in the compiled data.
- Review the cardiac conduction and haematological (neutropenia) safety signals, and the interaction burden, for a migraine-prevention population.
- Obtain detailed mechanism-of-action data.
- Consider placebo-controlled evidence, since comparator-only designs do not establish superiority to placebo.

**Other predictions (for context):** The remaining top-ten predictions have weaker support. Bipolar disorder (manic) has limited observational evidence and a neutropenia safety flag (Research Question). Myofascial pain syndrome has one completed Phase 2 placebo-controlled trial in fibromyalgia without available results (Research Question). Migraine with brainstem aura has only indirect support (Research Question). Tourette syndrome, trichotillomania, nephrogenic syndrome of inappropriate antidiuresis, insomnia, obsessive-compulsive disorder and papillary conjunctivitis are model predictions without supporting clinical evidence (Hold). For Tourette syndrome, the literature raises a possible adverse signal of antiepileptic-induced tics.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is recorded as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism-of-action data were not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lacosamide Oral Solution (lacosamide) prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b10986e-0809-b6d1-e063-6394a90a5738) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 19 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

