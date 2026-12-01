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

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

