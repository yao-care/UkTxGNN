---
layout: default
title: Entecavir
parent: Model Prediction Only (L5)
nav_order: 252
evidence_level: L5
indication_count: 9
monitor_inn: "Entecavir"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "hepatitis C virus infection", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "hepatitis, viral, animal", "hepatitis E virus infection", "hepatitis A virus infection"]
last_modified_at: 2026-11-20
description: "Entecavir: predicted new indication chronic hepatitis C virus infection (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Entecavir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Entecavir: guanosine nucleoside analogue (HBV polymerase inhibitor) → chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Entecavir is an oral guanosine nucleoside analogue that inhibits hepatitis B virus (HBV) polymerase. The TxGNN model predicts it may be relevant to **chronic hepatitis C virus infection**. The available evidence, **2 clinical trials** and **20 publications**, concerns patients co-infected with HBV and HCV and does not show that entecavir treats HCV itself.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Entecavir inhibits HBV polymerase. According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for entecavir: "Entecavir is an antiviral drug against hepatitis B virus. […] Entecavir, a deoxyguanosine nucleoside analogue with activity against HBV reverse transcriptase (rt), is efficiently phosphorylated to the active triphosphate form, which has an intracellular half-life of 15 hours. By competing with the natural substrate deoxyguanosine triphosphate, entecavir triphosphate functionally inhibits all three activities of the HBV reverse transcriptase: base priming, reverse transcription of the negative strand from the pregenomic messenger RNA, and synthesis of the positive strand of HBV DNA." ([DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20), label version 2019-11-06; accessed 2026-11-20.)

There is no known direct activity against HCV. HCV is an RNA virus whose replication depends on a different polymerase (NS5B). The only plausible link is indirect. In patients infected with both HBV and HCV, entecavir suppresses HBV replication, including HBV reactivation that can occur when direct-acting antivirals (DAAs) clear HCV. This is management of the co-infecting HBV, not treatment of HCV. The model's high score therefore probably reflects the two infections occurring together and being studied together, not a demonstrated anti-HCV effect.

Because no cited study tests entecavir as a treatment for HCV itself, the evidence level is capped at L5, although the co-infection literature is relevant clinical context.

<!-- review:begin uk-lic-20261106-entecavir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient record is present." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-entecavir-1 -->

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02555943](https://clinicaltrials.gov/study/NCT02555943) | Phase 2/3 | Completed | 23 | Prospective study of HBV reactivation during DAA treatment in HCV/HBV co-infected patients. It tests DAAs, not entecavir, so it does not show an entecavir effect on HCV. |
| [NCT04405011](https://clinicaltrials.gov/study/NCT04405011) | Not applicable | Unknown | 60 | Open-label randomised study of prophylactic nucleos(t)ide analogue, with 12-week versus 24-week courses, to prevent HBV reactivation in HCV/HBV co-infected patients on DAAs. It supports HBV prophylaxis, not anti-HCV activity. Small and of unknown status. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34864158](https://pubmed.ncbi.nlm.nih.gov/34864158/) | 2022 | RCT | Clin Gastroenterol Hepatol | Randomised trial of entecavir to prevent HBV reactivation during DAA treatment of HCV/HBV dual infection. The outcome is HBV, not HCV. |
| [36146665](https://pubmed.ncbi.nlm.nih.gov/36146665/) | 2022 | Cohort | Viruses | 66 anti-HCV-positive patients with chronic hepatitis B on nucleos(t)ide analogue therapy, studied for HCV reactivation and viral load changes. |
| [24773464](https://pubmed.ncbi.nlm.nih.gov/24773464/) | 2014 | Review | Expert Opin Pharmacother | Advances in treating HBV/HCV co-infection, a group at high risk of cirrhosis and hepatocellular carcinoma. |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antiviral drugs for hepatitis B and C, including entecavir, and their effects on kidney function. |
| [16937041](https://pubmed.ncbi.nlm.nih.gov/16937041/) | 2006 | Review | Wien Med Wochenschr | Current treatment and future prospects for chronic hepatitis B and C. |
| [35108715](https://pubmed.ncbi.nlm.nih.gov/35108715/) | 2022 | Not classified | Dig Dis | Incidence and course of HBV reactivation in HBsAg- and/or anti-HBc-positive patients treated with DAAs for HCV. |
| [28230928](https://pubmed.ncbi.nlm.nih.gov/28230928/) | 2017 | Not classified | J Gastroenterol Hepatol | Risk of HBV reactivation during DAA therapy in patients with chronic hepatitis C and HBV infection. |
| [24868325](https://pubmed.ncbi.nlm.nih.gov/24868325/) | 2014 | Not classified | World J Hepatol | Management of hepatitis B and C around liver and kidney transplantation. Entecavir and tenofovir are described as high-barrier agents for HBV. |
| [32173307](https://pubmed.ncbi.nlm.nih.gov/32173307/) | 2020 | Not classified | Clin Res Hepatol Gastroenterol | Current and future management of hepatitis B and C in children. |

<!-- review:begin uk-lt-20261225-entecavir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Entecavir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00065507](https://clinicaltrials.gov/study/NCT00065507) | Comparison of Entecavir to Adefovir in Chronic Hepatitis B Virus (HBV) Patients With Hepatic Decompensation | Phase 3 | Completed | 195 | Local Institution | 2003-08 – 2013-05 |
| [NCT01079806](https://clinicaltrials.gov/study/NCT01079806) | A Phase III Study of the Safety and Efficacy of Entecavir in Pediatric Patients With Chronic Hepatitis B Virus Infection | Phase 3 | Completed | 180 | Local Institution | 2010-06-30 – 2018-03-31 |
| [NCT02263079](https://clinicaltrials.gov/study/NCT02263079) | A Study of Pegylated Interferon Alfa-2A in Combination With Lamivudine or Entecavir Compared With Untreated Control Group in Children With Hepatitis B… | Phase 3 | Completed | 62 | Birmingham Children'S Hopsital; Liver Unit · Leeds Teaching Hospitals NHS Trust · Kings College Hospital NHS Foundation Trust and 1 more site(s) | 2014-06-16 – 2020-01-29 |
| [NCT04129554](https://clinicaltrials.gov/study/NCT04129554) | A Study of JNJ 73763989+JNJ 56136379+Nucleos(t)Ide Analog (NA) Regimen Compared to NA Alone in e Antigen Negative Virologically Suppressed Participant… | Phase 2 | Completed | 130 | Queen Elizabeth Hospital · North Manchester General Hospital · Glasgow Royal Infirmary and 3 more site(s) | 2019-11-06 – 2022-06-09 |
| [NCT04398134](https://clinicaltrials.gov/study/NCT04398134) | A Study of ABI-H2158-containing Regimens in Participants With Chronic Hepatitis B Virus Infection | Phase 2 | Terminated | 88 | King's College Hospital | 2020-08-28 – 2021-12-28 |
| [NCT00423891](https://clinicaltrials.gov/study/NCT00423891) | A Study of Entecavir in Pediatric Patients With Chronic Hepatitis B Virus (HBV)-Infection | Phase 1/2 | Completed | 64 | Local Institution | 2007-06-30 – 2017-09-04 |
| [NCT04535544](https://clinicaltrials.gov/study/NCT04535544) | A Study of JNJ-73763989 + Nucleos(t)Ide Analog in Participants Co-Infected With Hepatitis B and Hepatitis D Virus | Phase 2 | Completed | 52 | Kings College Hospital | 2020-09-17 – 2025-03-05 |
| [NCT03109730](https://clinicaltrials.gov/study/NCT03109730) | Phase 1b/2a Study of ABI-H0731 in Patients With Chronic Hepatitis B | Phase 1/2 | Completed | 38 | King's College Hospital · Royal Free Hospital NHS Foundation Trust · Royal London Hospital | 2017-06-15 – 2018-06-12 |
| [NCT05275023](https://clinicaltrials.gov/study/NCT05275023) | An Efficacy and Safety Study of a Combination of JNJ-73763989, Nucleos(t)Ide Analogs (NA), and a Programmed Cell Death Protein Receptor-1 (PD-1) Inhib… | Phase 2 | Completed | 37 | Glasgow Royal Infirmary · Kings College Hospital · Imperial College London and Imperial College Healthcare NHS Trust | 2022-06-30 – 2024-05-31 |
| [NCT04585789](https://clinicaltrials.gov/study/NCT04585789) | A Study to Assess Intrahepatic and Peripheral Changes of Immunologic and Virologic Markers in Chronic Hepatitis B Virus Infection | Phase 2 | Completed | 24 | Grahame Hayton Unit · Kings College Hospital | 2021-03-11 – 2024-01-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-entecavir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503031B0AAABAB | Entecavir 1mg tablets | Entecavir |
| 0503031B0AAAAAA | Entecavir 500microgram tablets | Entecavir |
| 0503031B0AAACAC | Entecavir 50micrograms/ml oral solution sugar free | Entecavir |
| 0503031B0BBACAC | Baraclude 0.05mg/ml oral solution | Entecavir |
| 0503031B0BBAAAA | Baraclude 0.5mg tablets | Entecavir |
| 0503031B0BBABAB | Baraclude 1mg tablets | Entecavir |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-entecavir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Entecavir the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Entecavir | 3 |
| BNF product | Baraclude | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-entecavir-1 -->

## Safety Considerations

**Drug Interactions**: 44 interactions were recorded. The 20 listed in the data compiled for this report are all graded Moderate. Main examples:
- Acid suppressants: famotidine, ranitidine, cimetidine
- Antidiabetic: metformin
- Nephrotoxic or aminoglycoside-type antimicrobials: amphotericin B (including lipid and liposomal forms), kanamycin, neomycin, vancomycin, polymyxin B
- Other antibiotics: amoxicillin, levofloxacin
- Aminosalicylates: mesalazine, balsalazide, olsalazine, sulfasalazine
- Other: orlistat

Please refer to the SmPC and BNF for full safety information, including warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- Entecavir has no known direct activity against HCV.
- The two registered trials and the literature concern HBV reactivation prophylaxis in co-infected patients, not HCV treatment.
- HCV is now treated with direct-acting antivirals, so there is little rationale for entecavir as an HCV therapy.

**To proceed, the following is needed:**
- Preclinical evidence of anti-HCV activity (for example replicon or cell-culture data)
- Clinical data in which HCV outcomes, such as sustained virological response, are measured with entecavir
- Detailed mechanism of action data
- If the aim is co-infection management, the question should be framed as HBV prophylaxis during DAA therapy, not as a new HCV indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient record is present" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism of action data is not otherwise available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

