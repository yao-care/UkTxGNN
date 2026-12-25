---
layout: default
title: Abacavir
parent: Model Prediction Only (L5)
nav_order: 11
evidence_level: L5
indication_count: 3
monitor_inn: "ABACAVIR"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
last_modified_at: 2026-11-24
description: "Abacavir: predicted new indication Simian immunodeficiency virus infection (evidence level L5). Approved use: HIV infectious disease and AIDS"
---

# Abacavir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Abacavir: From HIV Infection to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Abacavir is a nucleoside reverse transcriptase inhibitor, originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus infection**, a non-human primate disease.
Support is weak: **0 clinical trials** and **1 publication** (an in vitro susceptibility study) are currently available.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease and AIDS (relations recorded in the knowledge graph; the UK BNF presentation code records have no indication text) |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-abacavir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / HIV infectious disease and AIDS (relations recorded in the knowledge graph; the UK licence record has no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-abacavir-1 -->

The evidence level is L5. The only publication is an in vitro study of HIV-2, SIV and SHIV susceptibility to anti-HIV-1 compounds. It does not directly study SIV infection as a treatment indication for abacavir in a way that supports a higher level.

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of abacavir as: Human immunodeficiency virus type 1 reverse transcriptase inhibitor ([ChEMBL CHEMBL4303288 (abacavir sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4303288), CC BY-SA 3.0; accessed 2026-12-01.) Abacavir is generally understood to be a nucleoside reverse transcriptase inhibitor (NRTI). It is phosphorylated intracellularly to carbovir triphosphate, which terminates viral DNA chain elongation.

SIV is a lentivirus closely related to HIV and also relies on reverse transcriptase. Inhibition of this enzyme is therefore mechanistically plausible. However, SIV infects non-human primates and is not a human clinical indication. Its main value is as a preclinical model of HIV, so the prediction offers little repurposing value for patients.

Two other predictions were also returned:
- **Feline acquired immunodeficiency syndrome** (score 0.9979): a 2002 animal study of zidovudine, lamivudine and abacavir combined suppressed feline immunodeficiency virus (FIV) replication in vitro. The effect of abacavir alone cannot be isolated, and this is not a human indication.
- **A rare neurodevelopmental disorder with ataxic gait, absent speech and decreased cortical white matter** (score 0.9978): no trials, no literature and no evident mechanistic link. The high score is likely a TxGNN model (deep learning) artefact and should not be read as evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro susceptibility study | Antiviral Therapy | Evaluated 16 approved drugs and one experimental drug against HIV-2, SIV and SHIV strains, to guide treatment and post-exposure prophylaxis. Indirect evidence only. |

For the second predicted indication (feline AIDS), one further study is available: [11684314](https://pubmed.ncbi.nlm.nih.gov/11684314/) (2002, *Antiviral Research*), an animal study of combined zidovudine, lamivudine and abacavir against FIV replication in vitro.

<!-- review:begin uk-lt-20261225-abacavir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Abacavir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00340080](https://clinicaltrials.gov/study/NCT00340080) | Clinical Utility Of Genetic Screening For HLA-B*5701, On Susceptibility To Abacavir Hypersensitivity | Phase 4 | Completed | 1806 | GSK Investigational Site | 2006-04 |
| [NCT00549198](https://clinicaltrials.gov/study/NCT00549198) | KIVEXA Vs TRUVADA, Both Administered With Efavirenz, In ART-Naive Subjects | Phase 4 | Completed | 392 | GSK Investigational Site | 2007-06 – 2009-12 |
| [NCT01263015](https://clinicaltrials.gov/study/NCT01263015) | A Trial Comparing GSK1349572 50mg Plus Abacavir/Lamivudine Once Daily to Atripla (Also Called The SINGLE Trial) | Phase 3 | Completed | 844 | GSK Investigational Site | 2011-02-01 – 2015-12-03 |
| [NCT01910402](https://clinicaltrials.gov/study/NCT01910402) | A Study to Determine Safety and Efficacy of Dolutegravir/Abacavir/Lamivudine (DTG/ABC/3TC) in Human Immunodeficiency Virus (HIV)-1 Infected Antiretrov… | Phase 3 | Completed | 499 | GSK Investigational Site | 2013-08-22 – 2022-08-18 |
| [NCT05193994](https://clinicaltrials.gov/study/NCT05193994) | Triumeq in Amyotrophic Lateral Sclerosis | Phase 3 | Terminated | 419 | University of Edinburgh, Anne Rowling Regenerative Nuerology Clinic · The Walton Centre · University College London Hospital and 7 more site(s) | 2022-02-24 – 2025-06-30 |
| [NCT00044577](https://clinicaltrials.gov/study/NCT00044577) | New Tablet Containing Two FDA Approved Anti-HIV Drugs For Antiretroviral Therapy Experienced HIV-1 Infected Subjects | Phase 3 | Completed | 166 | GSK Investigational Site | 2002-07-16 – 2004-05-25 |
| [NCT00647946](https://clinicaltrials.gov/study/NCT00647946) | Study to Evaluate Changes in Limb Fat When Switching From a Thymidine Analogue | Phase 2 | Completed | 100 | Gilead Sciences | 2003-02 – 2006-02 |
| [NCT04731103](https://clinicaltrials.gov/study/NCT04731103) | Inhibition of Reverse Transcription in Aicardi-Goutières Syndrome | Phase 2 | Completed | 13 | Yanick Crow | 2022-08-24 – 2024-03-11 |
| [NCT00915655](https://clinicaltrials.gov/study/NCT00915655) | A Study to Evaluate Antiviral Activity of Darunavir + Ritonavir in HIV-1 Infected Adolescents | Phase 2 | Completed | 12 | Birmingham · Bristol · Stoke-on-Trent | 2009-07 – 2011-03 |
| [NCT00320307](https://clinicaltrials.gov/study/NCT00320307) | Comparison of Abacavir Following Once-Daily And Twice-Daily Administration In HIV Infected Subjects | Phase 1 | Completed | 30 | GSK Investigational Site | 2005-09 |
| [NCT00765271](https://clinicaltrials.gov/study/NCT00765271) | Abacavir Pharmacokinetic Study in the Absence/Presence of Darunavir/Ritonavir or Raltegravir in HIV-infected Subjects | Phase 1 | Completed | 29 | Chelsea and Westminster Hospital | 2008-05 – 2008-10 |
| [NCT01973439](https://clinicaltrials.gov/study/NCT01973439) | PENTA15: Pharmacokinetic Study of Once Versus Twice Daily Abacavir in HIV-1 Infected Children Aged 3 to <36 Months | Phase 1 | Completed | 23 | Birmingham Heartlands Hospital · Evelina Children's Hospital · St. Mary's Hospital | 2006-07 – 2009-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 12 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-abacavir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010E0AAABAB | Abacavir 20mg/ml oral solution sugar free | Abacavir |
| 0503010E0AAAAAA | Abacavir 300mg tablets | Abacavir |
| 0503010F0AAAAAA | Abacavir 300mg / Lamivudine 150mg / Zidovudine 300mg tablets | Abacavir/lamivudine/zidovudine |
| 0503010Z0AAAAAA | Abacavir 600mg / Lamivudine 300mg tablets | Abacavir and lamivudine |
| 0503010AZAAABAB | Dolutegravir 50mg / Abacavir 600mg / Lamivudine 300mg tab | Dolutegravir/Abacavir/Lamivudine |
| 0503010AZAAAAAA | Dolutegravir 5mg/Abacavir 60mg/Lamivudine 30mg disp tab SF | Dolutegravir/Abacavir/Lamivudine |
| 0503010Z0BBAAAA | Kivexa 600mg/300mg tablets | Abacavir and lamivudine |
| 0503010AZBBABAB | Triumeq 50mg/600mg/300mg tablets | Dolutegravir/Abacavir/Lamivudine |
| 0503010AZBBAAAA | Triumeq 5mg/60mg/30mg dispersible tablets | Dolutegravir/Abacavir/Lamivudine |
| 0503010F0BBAAAA | Trizivir 300mg/150mg/300mg tablets | Abacavir/lamivudine/zidovudine |
| 0503010E0BBABAB | Ziagen 20mg/ml oral solution | Abacavir |
| 0503010E0BBAAAA | Ziagen 300mg tablets | Abacavir |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier appears to be a BNF-style code rather than an MHRA PL number, so the authorisation details should be checked against MHRA records.

<!-- review:begin uk-lic-20261106-abacavir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product with valid status. The identifier appears to be a BNF-style code rather than an MHRA PL number, so the authorisation details should be checked against MHRA records." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-abacavir-1 -->

<!-- review:begin uk-lf-20261225-abacavir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Abacavir the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 12 |
| Single ingredient or combination | Combination product | 10 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Abacavir | 2 |
| BNF product | Dolutegravir/Abacavir/Lamivudine | 2 |
| BNF product | Triumeq | 2 |
| BNF product | Ziagen | 2 |
| BNF product | Abacavir/lamivudine/zidovudine | 1 |
| BNF product | Abacavir/lamivudine | 1 |
| BNF product | 2 further value(s) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-abacavir-1 -->

## Safety Considerations

**Contraindications recorded in the knowledge graph** (drug-disease relations, not label text): liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, kidney disease, pancreatitis, gallbladder disease, lactic acidosis, neutropenia, agranulocytosis, anaemia (including macrocytic anaemia), hypertriglyceridaemia, obesity disorders, myopathy and other muscle diseases (including myositis and dermatomyositis), familial periodic paralysis, and pyoureter.

**Drug Interactions:** 93 interactions are recorded. The main ones with a rated severity are:
- Naltrexone (Moderate)
- Orlistat (Moderate)

Most of the remaining listed interactions (for example metformin, omeprazole, morphine, prednisone and vancomycin) have no severity rating.

Abacavir is also known for HLA-B*57:01-associated hypersensitivity. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted indications are animal lentivirus infections, supported only by indirect in vitro or animal data and no clinical trials. They do not represent a meaningful human repurposing opportunity.

**To proceed, the following is needed:**
- Mechanism of action data confirmed from DrugBank
- Licence indication text and dosage form for the UK products
- Label warnings and contraindications from the SmPC
- A clear human-relevant rationale before any further evaluation, as the current predictions concern non-human species or lack any supporting evidence

<!-- review:begin uk-lic-20261124c-abacavir-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and dosage form for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-abacavir-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient product with valid status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-12-01; earlier version kept in the record) | [ChEMBL CHEMBL4303288 (abacavir sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4303288) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; HIV infectious disease and AIDS (relations recorded in the knowledge graph; the UK licence record has no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licence indication text and dosage form for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

