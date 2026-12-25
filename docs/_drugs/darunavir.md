---
layout: default
title: Darunavir
parent: Model Prediction Only (L5)
nav_order: 208
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Darunavir: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Darunavir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
---

# Darunavir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Darunavir: From HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Darunavir is an HIV protease inhibitor, originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome**, but there are currently **no clinical trials** and **no publications** supporting this prediction.
The evidence is model-based only, and the recommendation is to hold.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the UK BNF presentation code records contain no approved indication text) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-darunavir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / HIV infectious disease; AIDS (the marketing authorisation record contains no approved indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-darunavir-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for darunavir: "Darunavir is an HIV-1 antiviral drug. […] Darunavir is an inhibitor of the HIV-1 protease. It selectively inhibits the cleavage of HIV-1 encoded Gag-Pol polyproteins in infected cells, thereby preventing the formation of mature virus particles." ([DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f), label version 2025-08-29; accessed 2026-11-19.) Based on known information, darunavir belongs to the HIV-1 protease inhibitor class. Its efficacy in HIV infection is established, and the feline disease is caused by a related lentivirus (feline immunodeficiency virus, FIV).

That relationship gives the prediction some plausibility, but the link is weak. FIV protease differs structurally from HIV-1 protease in substrate specificity and inhibitor sensitivity, and HIV-1 protease inhibitors are known to have reduced activity against it. The very high TxGNN score most likely reflects the similarity between the disease classes (HIV/AIDS and feline AIDS) rather than demonstrated target engagement.

This is also a veterinary condition rather than a human one, so it is of limited direct relevance to UK human-medicine repurposing.

Other predictions in the data compiled for this report do not look stronger:
- **Simian immunodeficiency virus infection** (L4): four preclinical macaque studies were found (2011–2016). They appear to examine combination antiretroviral regimens, and it is unclear whether darunavir was a component. They are best viewed as HIV animal-model work, not as a new human indication.
- **Neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter** (L5): no plausible mechanistic link; likely a TxGNN model (deep learning) artefact.
- **Obsolete familial combined hyperlipidaemia** (L5): protease inhibitors are associated with adverse lipid effects, so the association may reflect a side-effect relationship rather than a therapeutic one. The disease term is also obsolete.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for the top predicted indication.

For the second-ranked prediction (simian immunodeficiency virus infection), the following preclinical studies were identified. None is a human study, and none was confirmed to test darunavir specifically.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25033210](https://pubmed.ncbi.nlm.nih.gov/25033210/) | 2014 | Preclinical (non-human primate) | PLoS One | Suppressive combination antiretroviral therapy plus the histone deacetylase inhibitor SAHA in SIV-infected Chinese rhesus macaques, studying the viral reservoir |
| [26150024](https://pubmed.ncbi.nlm.nih.gov/26150024/) | 2016 | Preclinical (non-human primate) | AIDS Res Hum Retroviruses | Comparison of two coformulated injectable antiretroviral regimens in SIV-infected rhesus macaques |
| [22737073](https://pubmed.ncbi.nlm.nih.gov/22737073/) | 2012 | Preclinical (non-human primate) | PLoS Pathog | Highly intensified multidrug ART induced long-term viral suppression and restricted the viral reservoir in a simian AIDS model |
| [21505294](https://pubmed.ncbi.nlm.nih.gov/21505294/) | 2011 | Preclinical (non-human primate) | AIDS | Auranofin restricted the viral reservoir in the monkey AIDS model and contained viral load after ART suspension |

---

<!-- review:begin uk-lt-20261225-darunavir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Darunavir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01736761](https://clinicaltrials.gov/study/NCT01736761) | A Phase IV, Open-label Single-arm Study Investigating the Pharmacokinetics and Pharmacodynamics of the Antiretroviral Combination of Rilpivirine and R… | Phase 4 | Completed | 36 | St Stephen's AIDS Trust | 2012-12 – 2015-03 |
| [NCT00531557](https://clinicaltrials.gov/study/NCT00531557) | Double Protease Inhibitor to Darunavir Switch Study | Phase 4 | Completed | 12 | St Stephens Centre, Chelsea & Westminster Hospital | 2007-09 – 2008-11 |
| [NCT00765154](https://clinicaltrials.gov/study/NCT00765154) | NNRTI/PI Toxicity Switch to Darunavir Study | Phase 4 | Terminated | 12 | Chelsea and Westminster Hospital | 2008-10 – 2010-07 |
| [NCT01118871](https://clinicaltrials.gov/study/NCT01118871) | The First Failure Study | Phase 4 | Terminated | 3 | St. Mary's Hospital | 2010-05 – 2013-05 |
| [NCT01345630](https://clinicaltrials.gov/study/NCT01345630) | Comparative Trial Of Maraviroc Versus Emtricitabine/Tenofovir Both With Darunavir/Ritonavir In Antiretroviral-Naive Patients Infected With CCR5 Tropic… | Phase 3 | Terminated | 813 | Dept of Sexual Health & HIV Medicine · HIV Research Department, Elton John Centre · Regional Infectious Diseases Unit and 6 more site(s) | 2011-09 – 2014-01 |
| [NCT01066962](https://clinicaltrials.gov/study/NCT01066962) | Study of Darunavir/r + Tenofovir/Emtricitabine vs. Darunavir/r + Raltegravir in HIV-infected Antiretroviral naïve Subjects | Phase 3 | Completed | 800 | Royal Bournemouth Hospital · Southmead Hospital · Western General Hospital and 5 more site(s) | 2010-08 – 2013-10 |
| [NCT02431247](https://clinicaltrials.gov/study/NCT02431247) | A Study to Evaluate Efficacy and Safety of Darunavir/Cobicistat/Emtricitabine/Tenofovir Alafenamide (D/C/F/TAF) Fixed Dose Combination (FDC) Versus a… | Phase 3 | Completed | 725 | Brighton · Bristol · London | 2015-07-06 – 2020-09-30 |
| [NCT00524368](https://clinicaltrials.gov/study/NCT00524368) | A Study to Compare Effectiveness and Safety of Darunavir/Ritonavir (DRV/Rtv) 800mg/100mg Once Daily Versus DRV/Rtv 600mg/100mg Twice Daily in Early Tr… | Phase 3 | Completed | 590 | London | 2007-10 – 2011-10 |
| [NCT01448707](https://clinicaltrials.gov/study/NCT01448707) | A Clinical Trial Comparing the Efficacy of Darunavir/Ritonavir Monotherapy Versus a Triple Combination Therapy Containing Darunavir/Ritonavir and 2 Nu… | Phase 3 | Completed | 274 | Brighton · London · Manchester | 2012-03-15 – 2015-03-18 |
| [NCT00458302](https://clinicaltrials.gov/study/NCT00458302) | Treatment Simplification by Darunavir/Ritonavir 800/100 mg Once a Day Versus a Triple Combination Therapy With Darunavir/Ritonavir | Phase 3 | Completed | 256 | London | 2007-06 – 2011-01 |
| [NCT01138605](https://clinicaltrials.gov/study/NCT01138605) | TMC114-TiDP29-C232 - Study Providing Continued Access to Treatment With Darunavir (DRV)/Ritonavir (Rtv) for Children Coming From Any of the Three Ongo… | Phase 2 | Completed | 46 | Birmingham | 2010-10-13 – 2017-11-23 |
| [NCT00915655](https://clinicaltrials.gov/study/NCT00915655) | A Study to Evaluate Antiviral Activity of Darunavir + Ritonavir in HIV-1 Infected Adolescents | Phase 2 | Completed | 12 | Birmingham · Bristol · Stoke-on-Trent | 2009-07 – 2011-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 16 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-darunavir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010ACAAAFAF | Darunavir 100mg/ml oral suspension sugar free | Darunavir |
| 0503010ACAAAEAE | Darunavir 150mg tablets | Darunavir |
| 0503010ACAAAAAA | Darunavir 300mg tablets | Darunavir |
| 0503010ACAAABAB | Darunavir 400mg tablets | Darunavir |
| 0503010ACAAACAC | Darunavir 600mg tablets | Darunavir |
| 0503010ACAAADAD | Darunavir 75mg tablets | Darunavir |
| 0503010ACAAAGAG | Darunavir 800mg tablets | Darunavir |
| 0503010AKAAAAAA | Darunavir 800mg / Cobicistat 150mg tablets | Darunavir/cobicistat |
| 0503010BEAAAAAA | Darunavir 800mg/Cobicistat/Emtr/Tenofovir alafenamide tab | Darunavir/Cobicistat/Emtricitabine/Tenofovir alafenamide |
| 0503010ACBBAFAF | Prezista 100mg/ml oral suspension | Darunavir |
| 0503010ACBBAEAE | Prezista 150mg tablets | Darunavir |
| 0503010ACBBAAAA | Prezista 300mg tablets | Darunavir |
| 0503010ACBBABAB | Prezista 400mg tablets | Darunavir |
| 0503010ACBBACAC | Prezista 600mg tablets | Darunavir |
| 0503010ACBBADAD | Prezista 75mg tablets | Darunavir |
| 0503010ACBBAGAG | Prezista 800mg tablets | Darunavir |
| 0503010AKBBAAAA | Rezolsta 800mg/150mg tablets | Darunavir/cobicistat |
| 0503010BEBBAAAA | Symtuza 800mg/150mg/200mg/10mg tablets | Darunavir/Cobicistat/Emtricitabine/Tenofovir alafenamide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Darunavir is classified in BNF chapter 5 (infections), under HIV protease inhibitors (section 5.3.1).

---

<!-- review:begin uk-lf-20261225-darunavir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Darunavir the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 18 |
| Single ingredient or combination | Combination product | 11 |
| Single ingredient or combination | Single ingredient | 7 |
| BNF product | Darunavir | 7 |
| BNF product | Prezista | 7 |
| BNF product | Darunavir/cobicistat | 1 |
| BNF product | Darunavir/Cobicistat/Emtricitabine/Tenofovir alafenamide | 1 |
| BNF product | Rezolsta | 1 |
| BNF product | Symtuza | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-darunavir-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** liver failure, liver disease, cirrhosis, chronic hepatitis B and C infection, gallbladder disease, hyperglycaemia, diabetes mellitus, diabetic ketoacidosis, hypertriglyceridaemia, and haemophilia.
- **Drug interactions:** 100 interactions were identified. Examples include:
  - **Major:** cisapride.
  - **Moderate:** antidiabetic agents (acarbose, metformin, pioglitazone, alogliptin, saxagliptin, canagliflozin, dapagliflozin, chlorpropamide, acetohexamide, albiglutide), corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), aprepitant and clarithromycin.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model score alone, with no clinical trials or publications. FIV protease is known to respond poorly to HIV-1 protease inhibitors, and the condition is veterinary rather than human. The simian model evidence is indirect and does not isolate darunavir.

**To proceed, the following is needed:**
- Mechanism of action data for darunavir
- In vitro data on darunavir activity against FIV protease and FIV replication
- Confirmation of whether darunavir was used in any of the identified macaque studies
- Approved indication text and PL number for the UK products
- Warnings and contraindications from the SmPC
- A decision on whether a veterinary indication falls within the scope of this repurposing programme

<!-- review:begin uk-lic-20261124c-darunavir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and PL number for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-darunavir-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f) |
| 2026-11-24 | Corrected: "Approved indication text and PL number for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; HIV infectious disease; AIDS (the marketing authorisation record contains no approved indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

