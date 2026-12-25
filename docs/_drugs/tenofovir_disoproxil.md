---
layout: default
title: Tenofovir Disoproxil
parent: Moderate Evidence (L3-L4)
nav_order: 604
evidence_level: L4
indication_count: 4
last_modified_at: 2026-11-24
description: "Tenofovir Disoproxil: predicted new indication Simian immunodeficiency virus infection (evidence level L4). Approved use: Chronic hepatitis B virus infection"
monitor_inn: "Tenofovir disoproxil"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
---

# Tenofovir Disoproxil
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **4** 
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

## Tenofovir Disoproxil: From Chronic Hepatitis B and HIV Infection to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Tenofovir disoproxil is a nucleotide reverse transcriptase inhibitor originally used to treat chronic hepatitis B virus infection and HIV infection (including AIDS).
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**, but this is an animal model of the existing HIV indication rather than a genuinely new human indication.
There are **no registered clinical trials** and **18 publications** (almost all preclinical macaque studies, plus a few reviews).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis B virus infection; HIV infection; AIDS (the UK BNF presentation code records hold no indication text) |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L4 (preclinical only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (25 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 25 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-tenofovir_disoproxil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Chronic hepatitis B virus infection; HIV infection; AIDS (the UK authorisation record holds no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-tenofovir_disoproxil-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for tenofovir disoproxil: "Tenofovir disoproxil fumarate is an antiviral drug. […] Tenofovir disoproxil fumarate is an acyclic nucleoside phosphonate diester analog of adenosine monophosphate. Tenofovir disoproxil fumarate requires initial diester hydrolysis for conversion to tenofovir and subsequent phosphorylations by cellular enzymes to form tenofovir diphosphate (TFV-DP), an obligate chain terminator." ([DailyMed: Viread (tenofovir disoproxil fumarate) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=33fd6418-fbdc-42ca-a50d-ce2a476a5418), label version 2025-02-18; accessed 2026-11-19.) Based on known information, tenofovir disoproxil is a prodrug of tenofovir, a nucleotide analogue that inhibits viral reverse transcriptase. Its efficacy in HIV-1 and chronic hepatitis B is established, and mechanistically it may be applicable to closely related lentiviruses.

SIV and the chimeric SHIV viruses are close relatives of HIV with reverse transcriptases that tenofovir is expected to inhibit. This is why macaque studies of tenofovir have been widely used to test pre-exposure prophylaxis (PrEP), mother-to-child transmission prevention and antiretroviral regimens.

SIV infection is not a human clinical condition. The prediction therefore mainly confirms the drug's known antiviral activity and its value as a translational model. It does not point to a new treatment option for patients.

The other predictions are weaker still:
- **Feline acquired immunodeficiency syndrome:** a single veterinary study of combination antiretroviral therapy. It is not relevant to human repurposing.
- **Neurodevelopmental disorder with ataxic gait, absent speech and decreased cortical white matter** (score 0.9995): no evidence and no plausible mechanistic link.
- **Familial combined hyperlipidaemia** (score 0.9960): no evidence, and the disease term is marked obsolete in the ontology, so it should be remapped before any further review.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Of the 18 publications, none is a randomised trial. The most relevant are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16960777](https://pubmed.ncbi.nlm.nih.gov/16960777/) | 2006 | Animal study | J Infect Dis | Weekly tenofovir disoproxil fumarate (TDF) gave partial protection against repeated intrarectal SHIV challenges in macaques |
| [26743846](https://pubmed.ncbi.nlm.nih.gov/26743846/) | 2016 | Animal study | J Infect Dis | Emtricitabine/TDF prevented vaginal SHIV infection in macaques co-infected with *Chlamydia trachomatis* and *Trichomonas vaginalis* |
| [23633402](https://pubmed.ncbi.nlm.nih.gov/23633402/) | 2013 | Animal study | J Infect Dis | Oral emtricitabine/TDF was tested against a tenofovir-resistant SHIV carrying the K65R mutation in macaques |
| [24043812](https://pubmed.ncbi.nlm.nih.gov/24043812/) | 2013 | Animal study | PNAS | A TDF-eluting intravaginal ring completely protected macaques from repeated vaginal SHIV challenges |
| [27275923](https://pubmed.ncbi.nlm.nih.gov/27275923/) | 2016 | Animal study | PLoS One | A pod-intravaginal ring delivering TDF and emtricitabine protected macaques from multiple SHIV exposures |
| [16810108](https://pubmed.ncbi.nlm.nih.gov/16810108/) | 2006 | Animal study | J Acquir Immune Defic Syndr | Oral TDF and topical GS-7340 were evaluated in infant macaques against repeated oral SIV challenges |
| [12404171](https://pubmed.ncbi.nlm.nih.gov/12404171/) | 2002 | Animal study | J Infect Dis | Low-dose topical (oral) TDF was tested for protecting infant macaques from SIV exposures |
| [24914761](https://pubmed.ncbi.nlm.nih.gov/24914761/) | 2014 | Animal study | AIDS Res Hum Retroviruses | A virus-like particle vaccine combined with partially protective oral PrEP prevented SHIV infection in macaques |
| [20497048](https://pubmed.ncbi.nlm.nih.gov/20497048/) | 2010 | Animal study | J Infect Dis | In SIV-infected macaques, HAART reduced central nervous system viral replication and inflammation, but viral DNA persisted |
| [14557287](https://pubmed.ncbi.nlm.nih.gov/14557287/) | 2003 | Review | Clin Microbiol Rev | Review of the clinical potential of cidofovir, adefovir and tenofovir against DNA virus and retrovirus infections |

Further publications include reviews of PrEP (PMID 20874040, 22964889), a pharmacokinetic study of TDF in HIV-infected pregnant women and their infants (PMID 21896911) and several other macaque studies.

---

<!-- review:begin uk-lt-20261225-tenofovir_disoproxil-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tenofovir Disoproxil as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02065986](https://clinicaltrials.gov/study/NCT02065986) | Pre-exposure Option for Reducing HIV in the UK.(PROUD) | Phase 4 | Completed | 544 | MRC Clinical Trials Unit | 2012-10 – 2016-10 |
| [NCT00549198](https://clinicaltrials.gov/study/NCT00549198) | KIVEXA Vs TRUVADA, Both Administered With Efavirenz, In ART-Naive Subjects | Phase 4 | Completed | 392 | GSK Investigational Site | 2007-06 – 2009-12 |
| [NCT01332227](https://clinicaltrials.gov/study/NCT01332227) | Atazanavir/Ritonavir, Once Daily + Raltegravir, Twice Daily, Switch Study in HIV-1-Infected Patients | Phase 4 | Completed | 132 | Local Institution | 2011-10 – 2014-02 |
| [NCT02351908](https://clinicaltrials.gov/study/NCT02351908) | Renal Integrase Study | Phase 4 | Completed | 60 | SSAT Clinical Research Facility | 2015-03 – 2017-04 |
| [NCT00384904](https://clinicaltrials.gov/study/NCT00384904) | Drug Interaction Study of Famotidine and Atazanavir With Ritonavir in HIV-Infected Patients | Phase 4 | Completed | 40 | Local Institution | 2006-12 – 2007-12 |
| [NCT02285374](https://clinicaltrials.gov/study/NCT02285374) | Efavirenz to Dolutegravir Switch in Patients With CNS Toxicity | Phase 4 | Unknown | 40 | Chelsea and Westminster Hospital | 2014-11 – 2015-12 |
| [NCT02479880](https://clinicaltrials.gov/study/NCT02479880) | Utilization and Efficacy of Tenofovir DF in Adolescents With Chronic Hepatitis B Virus Infection | Phase 4 | Terminated | 30 | Birmingham Children's Hospital NHS Trust | 2015-07-03 – 2018-04-11 |
| [NCT01232127](https://clinicaltrials.gov/study/NCT01232127) | Effects of Famotidine on the Pharmacokinetics of Atazanavir When Coadministered to Participants With HIV Infection | Phase 4 | Completed | 25 | Local Institution | 2011-02 – 2011-06 |
| [NCT01335620](https://clinicaltrials.gov/study/NCT01335620) | The Safety, Pharmacokinetic Profile and Efficacy of Raltegravir in HIV-infected Patients at Least 60 Years of Age | Phase 4 | Completed | 19 | Chelsea & Westminster Hospital NHS Trust · Imperial College Healthcare NHS Trust | 2011-04 – 2012-12 |
| [NCT00648817](https://clinicaltrials.gov/study/NCT00648817) | Metabolic Impact Assessment of Tenofovir Disoproxil Fumarate on Non-HIV-1 Infected Healthy Adult Male Volunteers | Phase 4 | Completed | 8 | Chelsea and Westminster Hospital | 2006-07 – 2007-12 |
| [NCT01345630](https://clinicaltrials.gov/study/NCT01345630) | Comparative Trial Of Maraviroc Versus Emtricitabine/Tenofovir Both With Darunavir/Ritonavir In Antiretroviral-Naive Patients Infected With CCR5 Tropic… | Phase 3 | Terminated | 813 | Dept of Sexual Health & HIV Medicine · HIV Research Department, Elton John Centre · Regional Infectious Diseases Unit and 6 more site(s) | 2011-09 – 2014-01 |
| [NCT01066962](https://clinicaltrials.gov/study/NCT01066962) | Study of Darunavir/r + Tenofovir/Emtricitabine vs. Darunavir/r + Raltegravir in HIV-infected Antiretroviral naïve Subjects | Phase 3 | Completed | 800 | Royal Bournemouth Hospital · Southmead Hospital · Western General Hospital and 5 more site(s) | 2010-08 – 2013-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 39 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-tenofovir_disoproxil-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010H0AAACAC | Tenofovir disoproxil 123mg tablets | Tenofovir disoproxil |
| 0503010H0AAADAD | Tenofovir disoproxil 163mg tablets | Tenofovir disoproxil |
| 0503010H0AAAEAE | Tenofovir disoproxil 204mg tablets | Tenofovir disoproxil |
| 0503010H0AAAAAA | Tenofovir disoproxil 245mg tablets | Tenofovir disoproxil |
| 0503010H0AAABAB | Tenofovir disoproxil 33mg/g granules | Tenofovir disoproxil |
| 0503010ANBBAAAA | Atripla 600mg/200mg/245mg tablets | Efavirenz/emtricitabine/tenofovir disoproxil |
| 0503010ASBBAAAA | Delstrigo 100mg/300mg/245mg tablets | Doravirine/lamivudine/tenofovir disoproxil |
| 0503010ASAAAAAA | Doravirine 100mg/Lamivudine 300mg/Tenofovir disoproxil 245mg | Doravirine/lamivudine/tenofovir disoproxil |
| 0503010ANAAAAAA | Efavirenz 600mg / Emtr 200mg /Tenofovir disoproxil 245mg tab | Efavirenz/emtricitabine/tenofovir disoproxil |
| 0503010BDAAAAAA | Elvitegravir 150mg/Cobicistat/Emtr/Tenofovir disoproxil tab | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir disoproxil |
| 0503010BBAAAAAA | Emtr 200mg/Rilpivirine 25mg/Tenofovir disoproxil 245mg tab | Emtricitabine/Rilpivirine/Tenofovir disoproxil |
| 0503010AAAAAAAA | Emtricitabine 200mg / Tenofovir disoproxil 245mg tablets | Emtricitabine and tenofovir disoproxil |
| 0503010BBBBAAAA | Eviplera 200mg/25mg/245mg tablets | Emtricitabine/Rilpivirine/Tenofovir disoproxil |
| 0503010AYAAAAAA | Generic National 30 day HIV post exposure prophylaxis pack | Raltegravir/Emtricitabine/Tenofovir disoproxil |
| 0503010AABCAAAA | Ictastan 200mg/245mg tablets | Emtricitabine and tenofovir disoproxil |
| 0503010AVAAAAAA | Lamivudine 300mg / Tenofovir disoproxil 245mg tablets | Lamivudine/tenofovir disoproxil |
| 0503010AYBBAAAA | National 30 day HIV post exposure prophylaxis pack | Raltegravir/Emtricitabine/Tenofovir disoproxil |
| 0503010BDBBAAAA | Stribild 150mg/150mg/200mg/245mg tablets | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir disoproxil |
| 0503010BDBBABAA | Stribild 150mg/150mg/200mg/245mg tablets (Imported USA) | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir disoproxil |
| 0503010AABBAAAA | Truvada 200mg/245mg tablets | Emtricitabine and tenofovir disoproxil |

Showing 20 of 25 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier appears to be a BNF-style product code rather than an MHRA "PL" number, so it should be checked against the MHRA register. Dosage form, manufacturer and approved indication text are not recorded, and NICE appraisal information is not available here.

<!-- review:begin uk-lic-20261106-tenofovir_disoproxil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report show one valid single-ingredient authorisation. The identifier appears to be a BNF-style product code rather than an MHRA "PL" number, so it should be checked against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tenofovir_disoproxil-1 -->

---

<!-- review:begin uk-lf-20261225-tenofovir_disoproxil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tenofovir Disoproxil the data hold 25 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 25 |
| Single ingredient or combination | Combination product | 20 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Tenofovir disoproxil | 5 |
| BNF product | Viread | 5 |
| BNF product | Stribild | 2 |
| BNF product | Atripla | 1 |
| BNF product | Delstrigo | 1 |
| BNF product | Doravirine/lamivudine/tenofovir disoproxil | 1 |
| BNF product | 10 further value(s) | 10 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 25 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tenofovir_disoproxil-1 -->

## Safety Considerations

Safety information from product labelling and drug interaction records was not available for this report. The only data are drug–disease contraindication links from the TxGNN knowledge graph. These are model-derived associations, not label text, and should be verified against the SmPC. They include:

- **Renal and hepatic:** kidney disease, liver disease, liver failure, Fanconi renotubular syndrome, lactic acidosis, fatty liver disease, non-alcoholic steatohepatitis
- **Bone and mineral:** hypophosphataemia, osteomalacia, rickets
- **Cardiac:** long QT syndrome, torsades de pointes
- **Other:** chronic hepatitis C virus infection, hypertriglyceridaemia, obesity, epilepsy, and several psychiatric disorders

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only supported prediction (SIV infection) rests entirely on preclinical macaque studies and is a model of the already-approved HIV indication, not a new human use. The remaining predictions have no evidence or are of doubtful validity.

**To proceed, the following is needed:**
- Reframing the SIV result as supporting evidence for the existing HIV indication rather than a new indication
- Remapping the obsolete hyperlipidaemia term and reviewing the other low-evidence predictions
- Mechanism of action data and label-based safety data (warnings, contraindications, interactions) from the SmPC and BNF
- Verification of the UK product records (MHRA PL number, dosage form, approved indication)

<!-- review:begin uk-lic-20261124c-tenofovir_disoproxil-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK authorisation record (MHRA PL number, dosage form, approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-tenofovir_disoproxil-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report show one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Viread (tenofovir disoproxil fumarate) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=33fd6418-fbdc-42ca-a50d-ce2a476a5418) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Chronic hepatitis B virus infection; HIV infection; AIDS (the UK authorisation record holds no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Verification of the UK authorisation record (MHRA PL number, dosage form, approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 25 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

