---
layout: default
title: Rifaximin
parent: Model Prediction Only (L5)
nav_order: 542
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Rifaximin"
predicted_indications: ["oral candidiasis", "commissural lip fistula", "osteoradionecrosis of the mandible", "burning mouth syndrome", "oral leukoedema", "candidiasis"]
description: "Rifaximin: predicted new indication Oral candidiasis (evidence level L5). In the UK: 8 NHSBSA BNF presentation codes"
---

# Rifaximin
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

## Rifaximin: Oral candidiasis
{: .text-alpha }

## One-Sentence Summary

Rifaximin is a gut-restricted oral antibiotic, originally used to treat hepatic encephalopathy (hepatic coma).
The TxGNN model predicts it may be effective for **oral candidiasis**, but there are **no registered clinical trials** and only **1 publication**, which points towards possible harm rather than benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Oral candidiasis |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for rifaximin: "Rifaximin is an antibacterial drug. […] Rifaximin is a semi-synthetic derivative of rifampin and acts by binding to the beta-subunit of bacterial DNA-dependent RNA polymerase blocking one of the steps in transcription. This results in inhibition of bacterial protein synthesis and consequently inhibits the growth of bacteria." ([DailyMed: Xifaxan (rifaximin) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7afafa63-3236-4212-9589-045db6b01c0b), label version 2025-08-27; accessed 2026-11-19.) Based on known information, rifaximin is a non-absorbed oral antibacterial that acts within the gut. Its efficacy in hepatic encephalopathy relates to reducing gut bacterial load.

On the available evidence, the prediction is **not mechanistically supported**. Rifaximin has no antifungal activity, and oral candidiasis is a fungal infection. The one relevant publication (PMID 34180023) reports that rifaximin use favoured micafungin-resistant *Candida* infections in allogeneic stem cell transplant recipients. This suggests a possible harm signal, such as gut microbiota disruption promoting fungal overgrowth. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other top-ranked predictions (commissural lip fistula, osteoradionecrosis of the mandible, oral leukoedema, burning mouth syndrome) also lack clinical or mechanistic support. The broader candidiasis prediction (score 0.9915) likewise has only indirect, observational literature pointing in the opposite direction.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34180023](https://pubmed.ncbi.nlm.nih.gov/34180023/) | 2021 | Cohort | Annals of Hematology | In allogeneic stem cell transplant recipients, rifaximin prophylaxis (used to reduce gut bacterial infections and GvHD) was associated with micafungin-resistant *Candida* infections. |

<!-- review:begin uk-lt-20261225-rifaximin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Rifaximin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01670149](https://clinicaltrials.gov/study/NCT01670149) | Rifaximin for Preventing Relapse of Clostridium Associated Diarrhoea | Phase 4 | Completed | 151 | Nottingham Clinical Trials Unit (NCTU), Queen's Medical Centre | 2012-12 – 2016-07 |
| [NCT02019784](https://clinicaltrials.gov/study/NCT02019784) | Randomised Controlled Trial of Mechanistic Effects of Rifaximin in Cirrhosis and Chronic Hepatic Encephalopathy | Phase 4 | Completed | 38 | King's College Hospital NHS Foundation Trust | 2015-01 – 2016-10 |
| [NCT01355575](https://clinicaltrials.gov/study/NCT01355575) | Rifaximin in Fatty Liver Disease | Phase 4 | Terminated | 15 | Liver Unit, St Mary's Hospital, Imperial College London | 2011-05 – 2012-09 |
| [NCT01543178](https://clinicaltrials.gov/study/NCT01543178) | Irritable Bowel Syndrome With Diarrhea (IBS-D) Rifaximin Re-Treatment Study | Phase 3 | Completed | 2583 | Manchester | 2012-02 – 2014-06 |
| [NCT05297448](https://clinicaltrials.gov/study/NCT05297448) | Evaluation of Rifaximin SSD for Delaying Encephalopathy Decompensation in Patients With Cirrhosis | Phase 3 | Completed | 517 | Bausch Site 941 · Bausch Site 947 · Bausch Site 946 and 2 more site(s) | 2022-08-03 – 2026-02-24 |
| [NCT03780673](https://clinicaltrials.gov/study/NCT03780673) | Efficacy of the Combination of Simvastatin Plus Rifaximin in Patients With Decompensated Cirrhosis to Prevent ACLF Development | Phase 2/3 | Completed | 254 | Royal Free Hospital | 2019-01-03 – 2022-12-01 |
| [NCT03469050](https://clinicaltrials.gov/study/NCT03469050) | Rifaximin Delayed Release for the Prevention of Recurrent Acute Diverticulitis and Diverticular Complications. | Phase 2/3 | Terminated | 193 | Yeovil District Hospital NHS Trust Department of Surgery | 2018-07-02 – 2020-12-22 |
| [NCT03150459](https://clinicaltrials.gov/study/NCT03150459) | Simvastatin Plus Rifaximin in Decompensated Cirrhosis | Phase 2 | Completed | 44 | Royal Free Hospital | 2017-07-26 – 2018-03-12 |
| [NCT02836353](https://clinicaltrials.gov/study/NCT02836353) | Metabolic Consequences of Gastrointestinal Surgery | N/A | Terminated | 81 | Cambridge University Hospitals NHS Foundation Trust | 2017-01 – 2019-03-11 |
| [NCT00355602](https://clinicaltrials.gov/study/NCT00355602) | Antibiotics for the Treatment of Ulcerative Colitis | N/A | Completed | 40 | Ninewells Hospital and Medical School | 2006-07 – 2008-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-rifaximin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501070X0AAACAC | Rifaximin 100mg/5ml oral suspension | Rifaximin |
| 0501070X0AAAAAA | Rifaximin 200mg tablets | Rifaximin |
| 0501070X0AAABAB | Rifaximin 550mg tablets | Rifaximin |
| 0501070X0BBABAC | Normix 100mg/5ml granules for oral suspension | Rifaximin |
| 0501070X0BBAAAA | Normix 200mg tablets | Rifaximin |
| 0501070X0BEAAAB | Targaxan 550mg tablets | Rifaximin |
| 0501070X0BDAAAB | Xifaxan 550mg tablets | Rifaximin |
| 0501070X0BCAAAA | Xifaxanta 200mg tablets | Rifaximin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-rifaximin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Rifaximin the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Rifaximin | 3 |
| BNF product | Normix | 2 |
| BNF product | Targaxan | 1 |
| BNF product | Xifaxan | 1 |
| BNF product | Xifaxanta | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-rifaximin-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): *Clostridium difficile* colitis; perinatal necrotising enterocolitis.
- **Drug Interactions**: 69 interactions were identified. Most are of moderate severity. One is major: live cholera vaccine (*Vibrio cholerae* CVD 103-HgR). Examples of moderate interactions include warfarin, ciclosporin, tolvaptan, cabozantinib, daclatasvir, ledipasvir, apalutamide and darolutamide.
- **Fungal infection signal**: the available literature suggests rifaximin exposure may be associated with resistant *Candida* infections in vulnerable patients. This should be treated as a safety concern.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no clinical trials, rifaximin has no antifungal activity, and the only directly relevant publication suggests a possible harm signal rather than benefit.

**To proceed, the following is needed:**
- Mechanism of action data and a credible biological rationale for an antifungal or anti-candidal effect
- Prospective or well-controlled studies, if any link between rifaximin, gut-oral axis effects and oral candidiasis is to be explored
- Review of the safety signal for resistant *Candida* infection in immunocompromised patients
- Complete UK authorisation details (PL number, dosage form, approved indication) and SmPC warnings and contraindications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xifaxan (rifaximin) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7afafa63-3236-4212-9589-045db6b01c0b) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

