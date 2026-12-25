---
layout: default
title: Lamivudine
parent: Model Prediction Only (L5)
nav_order: 359
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Lamivudine: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: Chronic hepatitis B virus infection"
monitor_inn: "Lamivudine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia", "chronic hepatitis C virus infection"]
---

# Lamivudine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Lamivudine: From Chronic Hepatitis B and HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Lamivudine is a nucleoside reverse transcriptase inhibitor originally used to treat chronic hepatitis B and HIV infection.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome (FIV infection in cats)**, with **no registered clinical trials** and **3 veterinary publications**.
This is an animal disease, so the prediction has limited relevance to human drug repurposing.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis B virus infection; HIV infection; AIDS (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 (observational veterinary data only; no human trials) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (25 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 25 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-lamivudine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Chronic hepatitis B virus infection; HIV infection; AIDS (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-lamivudine-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for lamivudine: "Lamivudine is an antiretroviral agent. […] Lamivudine is a synthetic nucleoside analogue. Intracellularly, lamivudine is phosphorylated to its active 5′-triphosphate metabolite, lamivudine triphosphate (3TC-TP). The principal mode of action of 3TC-TP is inhibition of HIV-1 reverse transcriptase (RT) via DNA chain termination after incorporation of the nucleotide analogue." ([DailyMed: Epivir (lamivudine) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89226149-47fa-4f7d-bb1f-1aa7034486b8), label version 2024-08-15; accessed 2026-11-19.) Based on known information, lamivudine is a nucleoside reverse transcriptase inhibitor (NRTI). Its efficacy in HIV and hepatitis B is established, and mechanistically it may be applicable to other lentiviruses that rely on a similar reverse transcriptase.

Feline immunodeficiency virus (FIV) is a lentivirus that causes an AIDS-like illness in cats. Its reverse transcriptase is related to that of HIV-1, so an NRTI effect is biologically plausible. Some reverse transcriptase inhibitors active against HIV are also active against FIV.

However, the supporting studies are veterinary and indirect to human use. Only titles and partial abstracts were available, so the study designs could not be fully verified. The prediction is therefore best treated as a research question rather than a human repurposing opportunity.

Other predictions in the data were weaker:
- **Simian immunodeficiency virus infection** (evidence level L4, Hold): supported only by macaque and in vitro studies. Lamivudine is already approved for HIV in humans, so this is not a distinct human indication.
- **Chronic hepatitis C virus infection** (L4, Hold): likely a false-positive signal from literature that mentions HBV and HCV together. Lamivudine has no recognised activity against HCV.
- **Two further predictions** (a neurodevelopmental disorder and an obsolete hyperlipidaemia term): model prediction only, with no supporting data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22816032](https://pubmed.ncbi.nlm.nih.gov/22816032/) | 2012 | Cohort (veterinary) | Viruses | Compared zidovudine alone and with interferon-α, lamivudine or valproic acid in naturally FIV-infected cats over one year, assessing clinical status, viral load and CD4+/CD8+ ratios |
| [25855689](https://pubmed.ncbi.nlm.nih.gov/25855689/) | 2016 | Cohort (veterinary) | Journal of Feline Medicine and Surgery | Long-term (5–6 years) antiretroviral therapy follow-up in FIV-infected cats, starting with zidovudine |
| [11684314](https://pubmed.ncbi.nlm.nih.gov/11684314/) | 2002 | Preclinical | Antiviral Research | Combined zidovudine, lamivudine and abacavir suppressed in vitro FIV replication; FIV is a recognised animal model for HIV |

<!-- review:begin uk-lt-20261225-lamivudine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lamivudine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00549198](https://clinicaltrials.gov/study/NCT00549198) | KIVEXA Vs TRUVADA, Both Administered With Efavirenz, In ART-Naive Subjects | Phase 4 | Completed | 392 | GSK Investigational Site | 2007-06 – 2009-12 |
| [NCT02246998](https://clinicaltrials.gov/study/NCT02246998) | Renal Effect of Stribild or Other Tenofovir DF-containing Regimens Compared to Ritonavir-boosted Atazanavir Plus Abacavir/Lamivudine in Antiretroviral… | Phase 4 | Completed | 72 | Birmingham · Bournemouth · Brighton and 7 more site(s) | 2014-12-15 – 2016-02-17 |
| [NCT00122226](https://clinicaltrials.gov/study/NCT00122226) | MEDICLAS Study (Metabolic Effects of Different Classes of AntiretroviralS) | Phase 4 | Unknown | 50 | Royal Free Hospital | 2003-01 – 2008-07 |
| [NCT03205566](https://clinicaltrials.gov/study/NCT03205566) | Time to Protection and Adherence Requirements of Raltegravir With or Without Lamivudine in Protection From HIV Infection | Phase 4 | Completed | 38 | Harrison Wing, Guy's Hospital | 2017-09-19 – 2018-09-24 |
| [NCT00098293](https://clinicaltrials.gov/study/NCT00098293) | Trial of Maraviroc (UK-427,857) in Combination With Zidovudine/Lamivudine Versus Efavirenz in Combination With Zidovudine/Lamivudine | Phase 3 | Completed | 916 | Pfizer Investigational Site | 2004-11 – 2012-12 |
| [NCT01263015](https://clinicaltrials.gov/study/NCT01263015) | A Trial Comparing GSK1349572 50mg Plus Abacavir/Lamivudine Once Daily to Atripla (Also Called The SINGLE Trial) | Phase 3 | Completed | 844 | GSK Investigational Site | 2011-02-01 – 2015-12-03 |
| [NCT00002378](https://clinicaltrials.gov/study/NCT00002378) | A Comparison of Three Anti-HIV Drug Combinations Containing Saquinavir Soft Gelatin Capsules Used in HIV-1 Infected Patients | Phase 3 | Completed | 825 | Royal Liverpool Univ Hosp | – |
| [NCT03446573](https://clinicaltrials.gov/study/NCT03446573) | Switch Study to Evaluate Dolutegravir Plus Lamivudine in Virologically Suppressed Human Immunodeficiency Virus Type 1 Positive Adults (TANGO) | Phase 3 | Completed | 743 | GSK Investigational Site | 2018-01-18 – 2022-05-03 |
| [NCT02831764](https://clinicaltrials.gov/study/NCT02831764) | An Efficacy, Safety, and Tolerability Study Comparing Dolutegravir (DTG) Plus Lamivudine (3TC) With Dolutegravir Plus Tenofovir/Emtricitabine in Treat… | Phase 3 | Completed | 722 | GSK Investigational Site | 2016-07-18 – 2022-06-29 |
| [NCT02831673](https://clinicaltrials.gov/study/NCT02831673) | An Efficacy, Safety, and Tolerability Study Comparing Dolutegravir Plus Lamivudine With Dolutegravir Plus Tenofovir/Emtricitabine in Treatment naïve H… | Phase 3 | Completed | 719 | GSK Investigational Site | 2016-07-21 – 2022-08-15 |
| [NCT00004583](https://clinicaltrials.gov/study/NCT00004583) | A Phase III Study Comparing Two Different Anti-HIV Drug Combinations in HIV-Positive Patients Without Previous Anti-HIV Drug Therapy | Phase 3 | Completed | 660 | Brighton Gen Hosp · Imperial College School of Medicine · Royal Free Hosp | 1999-03 |
| [NCT02607930](https://clinicaltrials.gov/study/NCT02607930) | Study to Evaluate the Safety and Efficacy of Bictegravir/Emtricitabine/Tenofovir Alafenamide Versus Abacavir/Dolutegravir/Lamivudine in Human Immunode… | Phase 3 | Completed | 631 | University Hospitals Birmingham NHS Foundation Trust · Brighton and Sussex University Hospitals NHS Trust · Barts Health NHS Trust, Royal London Hospital, Ambrose King Centre and 5 more site(s) | 2015-11-13 – 2021-07-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 36 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-lamivudine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010Q0AAADAD | Lamivudine 100mg tablets | Lamivudine |
| 0503010Q0AAAAAA | Lamivudine 150mg tablets | Lamivudine |
| 0503010Q0AAACAC | Lamivudine 25mg/5ml oral solution | Lamivudine |
| 0503010Q0AAAEAE | Lamivudine 300mg tablets | Lamivudine |
| 0503010Q0AAABAB | Lamivudine 50mg/5ml oral solution | Lamivudine |
| 0503010F0AAAAAA | Abacavir 300mg / Lamivudine 150mg / Zidovudine 300mg tablets | Abacavir/lamivudine/zidovudine |
| 0503010Z0AAAAAA | Abacavir 600mg / Lamivudine 300mg tablets | Abacavir and lamivudine |
| 0503010A0BBAAAA | Combivir 150mg/300mg tablets | Lamivudine and zidovudine |
| 0503010ASBBAAAA | Delstrigo 100mg/300mg/245mg tablets | Doravirine/lamivudine/tenofovir disoproxil |
| 0503010AZAAABAB | Dolutegravir 50mg / Abacavir 600mg / Lamivudine 300mg tab | Dolutegravir/Abacavir/Lamivudine |
| 0503010AUAAAAAA | Dolutegravir 50mg / Lamivudine 300mg tablets | Dolutegravir/lamivudine |
| 0503010AZAAAAAA | Dolutegravir 5mg/Abacavir 60mg/Lamivudine 30mg disp tab SF | Dolutegravir/Abacavir/Lamivudine |
| 0503010ASAAAAAA | Doravirine 100mg/Lamivudine 300mg/Tenofovir disoproxil 245mg | Doravirine/lamivudine/tenofovir disoproxil |
| 0503010AUBBAAAA | Dovato 50mg/300mg tablets | Dolutegravir/lamivudine |
| 0503010Q0BBAAAA | Epivir 150mg tablets | Lamivudine |
| 0503010Q0BBACAE | Epivir 300mg tablets | Lamivudine |
| 0503010Q0BBABAB | Epivir 50mg/5ml oral solution | Lamivudine |
| 0503010Z0BBAAAA | Kivexa 600mg/300mg tablets | Abacavir and lamivudine |
| 0503010AVAAAAAA | Lamivudine 300mg / Tenofovir disoproxil 245mg tablets | Lamivudine/tenofovir disoproxil |
| 0503010AZBBABAB | Triumeq 50mg/600mg/300mg tablets | Dolutegravir/Abacavir/Lamivudine |

Showing 20 of 25 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-lamivudine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Lamivudine the data hold 25 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 25 |
| Single ingredient or combination | Combination product | 20 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Lamivudine | 5 |
| BNF product | Epivir | 3 |
| BNF product | Dolutegravir/Abacavir/Lamivudine | 2 |
| BNF product | Triumeq | 2 |
| BNF product | Zeffix | 2 |
| BNF product | Abacavir/lamivudine/zidovudine | 1 |
| BNF product | 10 further value(s) | 10 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 25 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-lamivudine-1 -->

## Cytotoxicity

Lamivudine is an antiviral, not an antineoplastic drug, so this section does not apply.

## Safety Considerations

**Conditions linked to lamivudine in the knowledge graph** (these are graph associations, not label text, and should be checked against the SmPC):
- Liver: liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis
- Kidney: kidney disease
- Pancreas and gallbladder: pancreatitis, gallbladder disease
- Muscle: myopathy, muscular disease, skeletal muscle disease, myositis, dermatomyositis, familial periodic paralysis
- Blood: neutropenia, agranulocytosis, anaemia, macrocytic anaemia
- Metabolic: lactic acidosis, hypertriglyceridaemia, obesity disorders
- Other: pyoureter

**Drug interactions:** 100 potential interactions were recorded. The ones graded Moderate are:
- Lactitol
- Mannitol
- Naltrexone
- Orlistat
- Sorbitol

Many others have an unknown severity grade, including metformin, cimetidine, omeprazole, pantoprazole, lansoprazole, morphine, vancomycin, amphotericin B, and rosiglitazone.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted indication is an animal disease, supported only by veterinary cohort and in vitro data, with no clinical trials. It therefore does not represent a human repurposing opportunity. Lamivudine is already established for HIV and hepatitis B.

**To proceed, the following is needed:**
- A decision on whether a veterinary development pathway is of interest, as this falls outside human repurposing
- Detailed mechanism of action data
- Full-text review of the veterinary studies to verify design and outcomes
- Approved indication text and licence details for the UK products, plus SmPC warnings and contraindications
- Review of higher-priority human-relevant predictions, if any are identified

<!-- review:begin uk-lic-20261124c-lamivudine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and licence details for the UK product, plus SmPC warnings and contraindications" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-lamivudine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Epivir (lamivudine) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89226149-47fa-4f7d-bb1f-1aa7034486b8) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Chronic hepatitis B virus infection; HIV infection; AIDS (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved indication text and licence details for the UK product, plus SmPC warnings and contraindications" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 25 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

