---
layout: default
title: Tenofovir
parent: Model Prediction Only (L5)
nav_order: 603
evidence_level: L5
indication_count: 3
last_modified_at: 2026-12-01
description: "Tenofovir: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: Chronic hepatitis B virus infection"
monitor_inn: "tenofovir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Tenofovir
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

## Tenofovir: From Chronic Hepatitis B and HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Tenofovir is a nucleotide reverse transcriptase inhibitor, originally used to treat chronic hepatitis B virus infection, HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome (feline AIDS, caused by feline immunodeficiency virus)**,
but the supporting evidence is limited to **2 animal studies** and **no clinical trials**. The predicted "indication" is a veterinary disease, so its relevance to human drug repurposing is low.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis B virus infection; HIV infection; AIDS (the marketing authorisation indication text is not available in the data compiled for this report) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 on the strict rules above (no clinical trials; animal studies only). The source data labels this L3, but the supporting studies are preclinical animal studies rather than observational studies or systematic reviews. |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (43 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 43 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for tenofovir: "Tenofovir alafenamide is an antiviral drug against the hepatitis B virus. […] Tenofovir alafenamide is a phosphonamidate prodrug of tenofovir (2'-deoxyadenosine monophosphate analog). Tenofovir alafenamide as a lipophilic cell-permeant compound enters primary hepatocytes by passive diffusion and by the hepatic uptake transporters OATP1B1 and OATP1B3." ([DailyMed: Vemlidy (tenofovir alafenamide) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=72e6b33c-0351-4070-9172-eeaa186c01d2), label version 2025-07-14; accessed 2026-12-01.) Based on known pharmacology, tenofovir is a nucleotide analogue that terminates viral DNA chain elongation by inhibiting reverse transcriptase. Its efficacy in HIV and hepatitis B is established.

Feline immunodeficiency virus (FIV) is a lentivirus that causes progressive immune dysfunction in cats, similar to HIV in humans. Its reverse transcriptase is homologous to that of HIV-1, so the mechanism is biologically plausible.

Two caveats apply. First, the predicted indication is a non-human disease, so the prediction adds little to human repurposing. Second, the other high-scoring predictions are not more useful: simian immunodeficiency virus infection in macaques largely confirms the already-established antiretroviral and PrEP use, and a rare neurodevelopmental disorder (score 0.9996) has no identifiable mechanistic link, no trials and no literature.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37112803](https://pubmed.ncbi.nlm.nih.gov/37112803/) | 2023 | Animal study | Viruses | Combination antiretroviral therapy (dolutegravir, tenofovir, emtricitabine) evaluated for pharmacokinetics and clinical outcomes in FIV-infected domestic cats |
| [24782459](https://pubmed.ncbi.nlm.nih.gov/24782459/) | 2015 | Animal study | Journal of Feline Medicine and Surgery | Treatment of naturally FIV-infected cats with PMPA (tenofovir); the authors note that human antiviral drugs used in cats have previously caused serious adverse effects |

For context, the related prediction of simian immunodeficiency virus infection is supported by many macaque studies (for example [27465645](https://pubmed.ncbi.nlm.nih.gov/27465645/) and [22072766](https://pubmed.ncbi.nlm.nih.gov/22072766/)) showing protection against SHIV acquisition. These are preclinical and confirm the known antiretroviral mechanism rather than a new human use.

<!-- review:begin uk-lt-20261225-tenofovir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tenofovir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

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

<!-- review:end uk-lt-20261225-tenofovir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503031D0AAAAAA | Tenofovir alafenamide 25mg tablets | Tenofovir alafenamide |
| 0503010H0AAACAC | Tenofovir disoproxil 123mg tablets | Tenofovir disoproxil |
| 0503010H0AAADAD | Tenofovir disoproxil 163mg tablets | Tenofovir disoproxil |
| 0503010H0AAAEAE | Tenofovir disoproxil 204mg tablets | Tenofovir disoproxil |
| 0503010H0AAAAAA | Tenofovir disoproxil 245mg tablets | Tenofovir disoproxil |
| 0503010H0AAABAB | Tenofovir disoproxil 33mg/g granules | Tenofovir disoproxil |
| 0503010ANBBAAAA | Atripla 600mg/200mg/245mg tablets | Efavirenz/emtricitabine/tenofovir disoproxil |
| 0503010AQAAABAB | Bictegravir 30mg /Emtr 120mg /Tenofovir alafenamide 15mg tab | Bictegravir/emtricitabine/tenofovir alafenamide |
| 0503010AQAAAAAA | Bictegravir 50mg /Emtr 200mg /Tenofovir alafenamide 25mg tab | Bictegravir/emtricitabine/tenofovir alafenamide |
| 0503010AQBBABAB | Biktarvy 30mg/120mg/15mg tablets | Bictegravir/emtricitabine/tenofovir alafenamide |
| 0503010AQBBAAAA | Biktarvy 50mg/200mg/25mg tablets | Bictegravir/emtricitabine/tenofovir alafenamide |
| 0503010BEAAAAAA | Darunavir 800mg/Cobicistat/Emtr/Tenofovir alafenamide tab | Darunavir/Cobicistat/Emtricitabine/Tenofovir alafenamide |
| 0503010ASBBAAAA | Delstrigo 100mg/300mg/245mg tablets | Doravirine/lamivudine/tenofovir disoproxil |
| 0503010AMBBAAAA | Descovy 200mg/10mg tablets | Emtricitabine and tenofovir alafenamide |
| 0503010AMBBABAB | Descovy 200mg/25mg tablets | Emtricitabine and tenofovir alafenamide |
| 0503010ASAAAAAA | Doravirine 100mg/Lamivudine 300mg/Tenofovir disoproxil 245mg | Doravirine/lamivudine/tenofovir disoproxil |
| 0503010ANAAAAAA | Efavirenz 600mg / Emtr 200mg /Tenofovir disoproxil 245mg tab | Efavirenz/emtricitabine/tenofovir disoproxil |
| 0503010BAAAABAB | Elvitegravir 150mg/Cobicistat/Emtr/Tenofovir alafenamide tab | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir alafenamide |
| 0503010BDAAAAAA | Elvitegravir 150mg/Cobicistat/Emtr/Tenofovir disoproxil tab | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir disoproxil |
| 0503010BAAAAAAA | Elvitegravir 90mg/Cobicistat/Emtr/Tenofovir alafenamide tab | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir alafenamide |

Showing 20 of 43 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers shown are those in the data compiled for this report and appear to be BNF-style codes rather than MHRA "PL" numbers, so they should be verified against the MHRA register.

<!-- review:begin uk-lic-20261106-tenofovir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid single-ingredient entries. The identifiers shown are those in the data compiled for this report and appear to be BNF-style codes rather than MHRA "PL" numbers, so they should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tenofovir-1 -->

<!-- review:begin uk-lf-20261225-tenofovir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tenofovir the data hold 43 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 43 |
| Single ingredient or combination | Combination product | 37 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Tenofovir disoproxil | 5 |
| BNF product | Viread | 5 |
| BNF product | Bictegravir/emtricitabine/tenofovir alafenamide | 2 |
| BNF product | Biktarvy | 2 |
| BNF product | Descovy | 2 |
| BNF product | Elvitegravir/Cobicistat/Emtricitabine/Tenofovir alafenamide | 2 |
| BNF product | 22 further value(s) | 25 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 43 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tenofovir-1 -->

## Safety Considerations

- **Contraindications and warnings (TxGNN model associations, not label text):** The TxGNN model (deep learning) links tenofovir to conditions including liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, lactic acidosis, kidney disease, Fanconi renotubular syndrome, hypophosphatemia, osteomalacia, rickets, long QT syndrome, torsades de pointes, and hepatitis C virus infection. These associations come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. They must be checked against the SmPC.
- **Resistance consideration:** Tenofovir-selected SIV variants were unevenly distributed across anatomical sites in macaques (PMID 14963139), which is relevant to resistance.
- **Drug interactions:** No interaction data was found.

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted indication is a veterinary disease supported only by two animal studies, with no human clinical trials. The prediction has little relevance to human repurposing, and tenofovir is already established for HIV and hepatitis B.

**To proceed, the following is needed:**
- Confirmation of whether a veterinary development question is in scope, since this is outside human repurposing
- Mechanism of action data (currently unavailable)
- SmPC warnings and contraindications for the UK-authorised products, plus the approved indication text and dosage forms
- Interaction data
- If a human question is of interest, a review of the other predicted indications with a clearer human disease link

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid single-ingredient entries" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vemlidy (tenofovir alafenamide) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=72e6b33c-0351-4070-9172-eeaa186c01d2) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 43 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

