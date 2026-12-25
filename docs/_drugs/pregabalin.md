---
layout: default
title: Pregabalin
parent: Model Prediction Only (L5)
nav_order: 516
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Pregabalin: predicted new indication Tendinitis (evidence level L5). Approved use: Anxiety disorder, fibromyalgia, myofascial pain syndrome…"
monitor_inn: "Pregabalin"
predicted_indications: ["tendinitis", "idiopathic granulomatous myositis", "myositis fibrosa", "inclusion body myositis", "migraine disorder", "migraine with brainstem aura"]
---

# Pregabalin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Pregabalin: From Anxiety Disorder, Fibromyalgia and Neuropathic Pain to Tendinitis
{: .text-alpha }

## One-Sentence Summary

Pregabalin is a gabapentinoid, originally used for anxiety disorder, fibromyalgia, myofascial pain syndrome and postherpetic neuralgia.
The TxGNN model predicts it may be effective for **tendinitis**, but there are **no clinical trials** and **no publications that test pregabalin as a treatment for tendon inflammation**. The prediction is supported by mechanistic plausibility only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Anxiety disorder, fibromyalgia, myofascial pain syndrome, postherpetic neuralgia (from the TxGNN knowledge graph, as no indication text is recorded in the UK BNF prescribing code data) |
| Predicted New Indication | Tendinitis |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 (mechanistic plausibility only; no tendinitis-specific studies) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (72 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 72 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-pregabalin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Anxiety disorder, fibromyalgia, myofascial pain syndrome, postherpetic neuralgia (from the TxGNN knowledge graph, as no indication text is recorded in the UK licence data)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-pregabalin-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pregabalin: "Pregabalin binds with high affinity to the alpha 2 ‑delta site (an auxiliary subunit of voltage‑gated calcium channels) in central nervous system tissues. Although the mechanism of action of pregabalin has not been fully elucidated, results with genetically modified mice and with compounds structurally related to pregabalin (such as gabapentin) suggest that binding to the alpha 2 ‑delta subunit may be involved in pregabalin’s anti‑nociceptive and antiseizure effects in animals." ([DailyMed: Lyrica Cr (pregabalin) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280bbd8-2af2-444a-bd96-e409337ca6dd), label version 2026-03-12; accessed 2026-11-19.) Pregabalin is generally understood to bind the alpha2-delta subunit of voltage-gated calcium channels. This reduces the release of excitatory neurotransmitters and may relieve neuropathic and nociceptive pain.

Its established uses are pain-dominant conditions (fibromyalgia, myofascial pain, postherpetic neuralgia). Tendinitis is a painful musculoskeletal condition, so a pain-pathway overlap is plausible. The high TxGNN score probably reflects this overlap rather than any tendinopathy-specific evidence.

The retrieved literature does not show that pregabalin treats tendon inflammation itself. It concerns postoperative pain after shoulder surgery, nerve impingement and a drug-associated disability syndrome. Any benefit would most likely be symptomatic pain relief, not disease modification.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for tendinitis.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34052386](https://pubmed.ncbi.nlm.nih.gov/34052386/) | 2022 | RCT | Arthroscopy | Compared perioperative oral pregabalin with interscalene brachial plexus block after arthroscopic rotator cuff repair, looking at postoperative pain, opioid use and satisfaction. The abstract reports the aim only, not results. This is surgical analgesia, not tendinitis treatment. |
| [32839073](https://pubmed.ncbi.nlm.nih.gov/32839073/) | 2021 | Retrospective cohort | J Orthop Sci | Assessed analgesic efficacy and opioid-sparing effect of pregabalin after rotator cuff repair. Earlier studies on opioid sparing have conflicting results. |
| [41017607](https://pubmed.ncbi.nlm.nih.gov/41017607/) | 2025 | Case report/Review | Praxis | Fluoroquinolone-associated disability after ciprofloxacin. Tendinopathy is a fluoroquinolone side effect; this is not about pregabalin treatment. |
| [40818536](https://pubmed.ncbi.nlm.nih.gov/40818536/) | 2025 | Editorial | Arthroscopy | Piriformis syndrome and its diagnosis and surgical release. No direct pregabalin evidence. |
| [37051935](https://pubmed.ncbi.nlm.nih.gov/37051935/) | 2023 | Case report | Pain Pract | Posterior femoral cutaneous nerve impingement after a marathon, with hamstring tendonitis as the cause. Not about pregabalin efficacy. |
| [39703364](https://pubmed.ncbi.nlm.nih.gov/39703364/) | 2024 | Preclinical (animal) | Adv Pharmacol Pharm Sci | Plant extract reduced vincristine-induced neuropathy in rats. Not about pregabalin or tendinitis. |

---

<!-- review:begin uk-lt-20261225-pregabalin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pregabalin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01713426](https://clinicaltrials.gov/study/NCT01713426) | A Study to Compare QUTENZA With Pregabalin for the Treatment of Peripheral Neuropathic Pain (PNP) After 8 Weeks of Treatment | Phase 4 | Completed | 568 | Site 332 Gartnavel General Hospital · Site 334 Seacroft Hospital · Site 336 Leicester Royal Infirmary and 3 more site(s) | 2012-07-11 – 2013-09-26 |
| [NCT00141427](https://clinicaltrials.gov/study/NCT00141427) | Pregabalin In Partial Seizures: An Open-Label, International, Multicenter Add-On Therapy Trial. | Phase 4 | Completed | 540 | Pfizer Investigational Site | 2004-11 – 2006-05 |
| [NCT00159666](https://clinicaltrials.gov/study/NCT00159666) | Study of Pregabalin Therapy for Pain Relief in Subjects With Post-Herpetic Neuralgia | Phase 4 | Completed | 255 | Pfizer Investigational Site | 2004-10 – 2006-06 |
| [NCT00292188](https://clinicaltrials.gov/study/NCT00292188) | P4 (Pregabalin for Peripheral Posttraumatic Pain) | Phase 4 | Completed | 255 | Pfizer Investigational Site | 2006-01 – 2008-05 |
| [NCT01480765](https://clinicaltrials.gov/study/NCT01480765) | Preventing Pain After Heart Surgery | Phase 4 | Completed | 150 | Pain and Ananesthesia Research Centre, Barts and The London NHS Trust | 2011-12-12 – 2013-03-07 |
| [NCT02612233](https://clinicaltrials.gov/study/NCT02612233) | Pain Management in Osteoarthritis Using the Centrally Acting Analgesics Duloxetine and Pregabalin | Phase 4 | Completed | 81 | Hotung Centre for Musculoskeletal Diseases | 2013-09 – 2016-07 |
| [NCT02187159](https://clinicaltrials.gov/study/NCT02187159) | Treatment of Pain Associated With Fibromyalgia | Phase 3 | Completed | 1270 | Reading · Penzance · Chesterfield and 17 more site(s) | 2014-11 – 2016-07-07 |
| [NCT01089556](https://clinicaltrials.gov/study/NCT01089556) | A Study in Painful Diabetic Neuropathy | Phase 3 | Completed | 811 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2010-03 – 2011-11 |
| [NCT00333866](https://clinicaltrials.gov/study/NCT00333866) | Randomized, Double-Blind, Placebo-Controlled Trial Of Pregabalin In Patients With Fibromyalgia. | Phase 3 | Completed | 747 | Pfizer Investigational Site | 2006-07 – 2007-11 |
| [NCT00806026](https://clinicaltrials.gov/study/NCT00806026) | Long Term Study Of Pregabalin In Idiopathic Restless Legs Syndrome Patients | Phase 3 | Completed | 731 | Pfizer Investigational Site | 2008-12 – 2011-05 |
| [NCT00280059](https://clinicaltrials.gov/study/NCT00280059) | Study Of The Safety And Efficacy Of Lyrica In The Treatment Of Newly Diagnosed Partial Epilepsy | Phase 3 | Completed | 660 | Pfizer Investigational Site | 2006-08 – 2010-04 |
| [NCT01463306](https://clinicaltrials.gov/study/NCT01463306) | A 12-Month Study To Evaluate The Safety And Tolerability Of Pregabalin As Add-On Therapy In Pediatric Subjects 1 Month To 16 Years Of Age With Partial… | Phase 3 | Completed | 605 | The Barberry National Centre for Mental Health · Salford Royal NHS Foundation Trust | 2012-02-21 – 2019-08-22 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 27 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-pregabalin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010AEAAADAD | Pregabalin 100mg capsules | Pregabalin |
| 0408010AEAAAUAU | Pregabalin 100mg tablets | Pregabalin |
| 0408010AEAAAEAE | Pregabalin 150mg capsules | Pregabalin |
| 0408010AEAAAYAY | Pregabalin 150mg tablets | Pregabalin |
| 0408010AEAAAJAJ | Pregabalin 150mg/5ml oral liquid | Pregabalin |
| 0408010AEAABBBB | Pregabalin 165mg modified-release tablets | Pregabalin |
| 0408010AEAAAFAF | Pregabalin 200mg capsules | Pregabalin |
| 0408010AEAAAVAV | Pregabalin 200mg tablets | Pregabalin |
| 0408010AEAAAKAK | Pregabalin 200mg/5ml oral liquid | Pregabalin |
| 0408010AEAAANAN | Pregabalin 20mg/ml oral solution sugar free | Pregabalin |
| 0408010AEAAAIAI | Pregabalin 225mg capsules | Pregabalin |
| 0408010AEAAAZAZ | Pregabalin 225mg tablets | Pregabalin |
| 0408010AEAAAAAA | Pregabalin 25mg capsules | Pregabalin |
| 0408010AEAAASAS | Pregabalin 25mg tablets | Pregabalin |
| 0408010AEAAAMAM | Pregabalin 25mg/5ml oral liquid | Pregabalin |
| 0408010AEAAAGAG | Pregabalin 300mg capsules | Pregabalin |
| 0408010AEAAAWAW | Pregabalin 300mg tablets | Pregabalin |
| 0408010AEAAARAR | Pregabalin 300mg/5ml oral suspension | Pregabalin |
| 0408010AEAABCBC | Pregabalin 330mg modified-release tablets | Pregabalin |
| 0408010AEAAABAB | Pregabalin 50mg capsules | Pregabalin |

Showing 20 of 72 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-pregabalin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Pregabalin the data hold 72 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 72 |
| Single ingredient or combination | Combination product | 44 |
| Single ingredient or combination | Single ingredient | 28 |
| BNF product | Pregabalin | 28 |
| BNF product | Lyrica | 9 |
| BNF product | Alzain | 8 |
| BNF product | Axalid | 8 |
| BNF product | Lecaent | 8 |
| BNF product | Rewisca | 8 |
| BNF product | 1 further value(s) | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 72 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-pregabalin-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from the TxGNN graph, not from label text, so they must be checked against the SmPC): anxiety disorder, neurotic disorder, dysthymic disorder, thrombocytopenia, angioedema (including acquired, hereditary, non-histaminic and RAAS-blocker-induced forms), myopathy and other muscle diseases, familial periodic paralysis, rhabdomyolysis, nodular fasciitis, impaired renal function and atrioventricular block.
- **Drug interactions**: The interaction database returned 100 records. Of the 20 reviewed, the main ones are:
  - **Major**: morphine and liposomal morphine.
  - **Moderate**: pioglitazone, rosiglitazone, troglitazone, difenoxin, diphenoxylate, dronabinol, nabilone, metoclopramide, opium and sibutramine.
  - Other entries are of unknown severity.
- **Reported adverse effects in the retrieved literature**: sexual dysfunction (mostly dose-related) and sedation.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The very high model score is a computational signal only. No trials or tendinitis-specific studies support it, and the retrieved literature addresses perioperative pain and unrelated conditions. The knowledge-graph contraindication signals (muscle disease, rhabdomyolysis) also warrant caution in a musculoskeletal setting.

**To proceed, the following is needed:**
- Controlled studies of pregabalin in tendinopathy or tendinitis, with pain and function outcomes
- Mechanism-of-action data and SmPC-based warnings and contraindications
- UK licence details (approved indications and formulations) for the UK products
- Review of the muscle-related contraindication signals and the major opioid interaction

<!-- review:begin uk-lic-20261124d-pregabalin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "UK licence details (approved indications and formulations) for the authorisation recorded" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-pregabalin-1 -->

**Note on other predictions:** In the same candidate list, **migraine disorder** has stronger support (evidence level L2). It has randomised trials in paediatric migraine prophylaxis against propranolol and sodium valproate, and a network meta-analysis. The only Phase 3 registration (NCT00447369) was withdrawn and provides no data. Migraine may merit a separate evaluation.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lyrica Cr (pregabalin) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280bbd8-2af2-444a-bd96-e409337ca6dd) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Anxiety disorder, fibromyalgia, myofascial pain syndrome, postherpetic neuralgia (from the TxGNN knowledge graph, as no indication text is recorded in the UK licence data) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "UK licence details (approved indications and formulations) for the authorisation recorded" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 72 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

