---
layout: default
title: Aprepitant
parent: Model Prediction Only (L5)
nav_order: 69
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Aprepitant: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Not stated in the UK BNF prescribing code data compiled for this report (aprepitant i…"
monitor_inn: "Aprepitant"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis", "hypertrichosis (disease)", "pulmonary hypertension", "leprosy", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "kyphoscoliotic heart disease", "syndrome with a Dandy-Walker malformation as major feature", "subarachnoid hemorrhage (disease)", "isolated genetic hair shaft abnormality"]
---

# Aprepitant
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

## Aprepitant: From Chemotherapy-Related Nausea and Vomiting to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Aprepitant is a substance P/NK1 receptor antagonist. The data compiled for this report do not list an approved indication for the UK products, so the original use is inferred from the drug class (antiemetic).
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**, but there are **0 clinical trials** and **0 relevant publications** supporting this prediction, so it rests on computation alone.

<!-- review:begin uk-lic-20261124c-aprepitant-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report do not list an approved indication for the UK licence, so the original use is inferred from the drug class (antiemetic)." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-aprepitant-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF prescribing code data compiled for this report (aprepitant is an NK1 antagonist antiemetic) |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (11 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 11 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-aprepitant-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the licence data compiled for this report (aprepitant is an NK1 antagonist antiemetic)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-aprepitant-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for aprepitant: "Aprepitant is a selective high-affinity antagonist of human substance P/neurokinin 1 (NK 1 ) receptors. Aprepitant has little or no affinity for serotonin (5-HT 3 ), dopamine, and corticosteroid receptors. Aprepitant has been shown in animal models to inhibit emesis induced by cytotoxic chemotherapeutic agents, such as cisplatin, via central actions." ([DailyMed: Cinvanti (aprepitant) prescribing information, Heron Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4c218d3a-a508-4abc-9ed8-a6e8e191d1b4), label version 2026-04-01; accessed 2026-11-19.) Aprepitant is known as a substance P/NK1 receptor antagonist. NK1 signalling has been loosely linked to vasopressin regulation and renal water handling, which is the only basis for the prediction.

Nephrogenic SIAD, however, is caused by gain-of-function variants in the vasopressin V2 receptor (AVPR2). These act downstream of vasopressin release, so blocking NK1 is not expected to correct the primary defect. The very high TxGNN score is a computational output, not evidence of efficacy. The prediction should be regarded as weak biologically.

Other top-ranked predictions (for example hypertrichosis, pulmonary hypertension, leprosy and subarachnoid haemorrhage) are likewise unsupported by trial or literature data. Only subarachnoid haemorrhage and pulmonary hypertension have a plausible, preclinical-level hypothesis (NK1 signalling in blood-brain barrier disruption and pulmonary vascular tone, respectively).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the predicted indication.

<!-- review:begin uk-lt-20261225-aprepitant-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Aprepitant as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04054193](https://clinicaltrials.gov/study/NCT04054193) | Safety of a Three-Day Fosaprepitant Regimen for the Prevention of Chemotherapy-Induced Nausea and Vomiting in Pediatric Participants (MK-0517-045) | Phase 4 | Completed | 103 | Leeds Teaching Hospitals NHS Trust ( Site 1002) · Alder Hey Childrens NHS Foundation Trust Hospital ( Site 1003) · Royal Manchester Children's Hospital ( Site 1005) | 2019-09-09 – 2021-02-11 |
| [NCT03889366](https://clinicaltrials.gov/study/NCT03889366) | Relative Bioavailability of NXP001 Compared to Emend® in Healthy Volunteers | Phase 1 | Completed | 12 | Quotient Sciences Limited | 2019-03-20 – 2019-04-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-aprepitant-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0406000ADAAABAB | Aprepitant 125mg capsules | Aprepitant |
| 0406000ADAAACAC | Aprepitant 125mg capsules and Aprepitant 80mg capsules | Aprepitant |
| 0406000ADAAAGAG | Aprepitant 125mg oral powder sachets | Aprepitant |
| 0406000ADAAAEAE | Aprepitant 25mg/5ml oral suspension | Aprepitant |
| 0406000ADAAAFAF | Aprepitant 30mg/5ml oral suspension | Aprepitant |
| 0406000ADAAADAD | Aprepitant 40mg/5ml oral suspension | Aprepitant |
| 0406000ADAAAAAA | Aprepitant 80mg capsules | Aprepitant |
| 0406000ADBBACAC | Emend 125mg and 80mg capsules | Aprepitant |
| 0406000ADBBABAB | Emend 125mg capsules | Aprepitant |
| 0406000ADBBADAG | Emend 125mg oral powder sachets | Aprepitant |
| 0406000ADBBAAAA | Emend 80mg capsules | Aprepitant |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF chemical code above is the only identifier available. Dosage form detail, manufacturer and approved indication text are not recorded.

<!-- review:begin uk-lf-20261225-aprepitant-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Aprepitant the data hold 11 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 11 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Aprepitant | 7 |
| BNF product | Emend | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 11 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-aprepitant-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signal**: liver failure (from drug-disease contraindication edges in the TxGNN knowledge graph, not from label text; check against the SmPC).
- **Drug Interactions**: 100 interactions were identified. Examples from the interactions reviewed:
  - **Major**: fentanyl, alfentanil, acalabrutinib
  - **Moderate**: paclitaxel, abemaciclib, nifedipine, ibuprofen, lidocaine, dihydrocodeine, rabeprazole, levonorgestrel, hydrocortisone, albendazole, fluvoxamine, fosamprenavir, fosphenytoin, fostamatinib, gefitinib, abametapir (topical)
  - **Minor**: dolutegravir

Label warnings and contraindications were not available. Please refer to the SmPC and BNF, and report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a computational score only. There are no trials or relevant publications, and the known biology of nephrogenic SIAD (a downstream V2 receptor defect) argues against NK1 antagonism being effective.

**To proceed, the following is needed:**
- Mechanism of action data and a credible mechanistic case that addresses the AVPR2 gain-of-function defect
- Preclinical or case-level evidence of aprepitant effect on urine concentration or water handling
- Label warnings and contraindications from the SmPC and BNF, plus confirmation of the licensed indication
- If any alternative prediction is pursued, subarachnoid haemorrhage and pulmonary hypertension have the more plausible preclinical rationale, though neither has supporting clinical evidence yet

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cinvanti (aprepitant) prescribing information, Heron Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4c218d3a-a508-4abc-9ed8-a6e8e191d1b4) |
| 2026-11-24 | Corrected: "The data compiled for this report do not list an approved indication for the UK licence, so the original use is inferred from the drug class (antiemetic)." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the licence data compiled for this report (aprepitant is an NK1 antagonist antiemetic) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the licence data compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 11 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

