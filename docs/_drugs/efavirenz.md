---
layout: default
title: Efavirenz
parent: Model Prediction Only (L5)
nav_order: 245
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Efavirenz: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Efavirenz"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Efavirenz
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

## Efavirenz: From HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Efavirenz is a non-nucleoside reverse transcriptase inhibitor (NNRTI), originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome**, a veterinary indication,
but there are **no registered clinical trials** and only **1 in vitro/structural publication** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-efavirenz-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / HIV infectious disease; AIDS (the UK authorisation record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-efavirenz-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for efavirenz: "Efavirenz is an antiviral drug. […] Efavirenz is an NNRTI of HIV-1. Efavirenz activity is mediated predominantly by noncompetitive inhibition of HIV-1 reverse transcriptase. HIV-2 reverse transcriptase and human cellular DNA polymerases α,β, γ, and δ are not inhibited by efavirenz." ([DailyMed: efavirenz prescribing information, Macleods Pharmaceuticals Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13ca3456-e5bf-4bb1-af95-b1378658a358), label version 2024-06-28; accessed 2026-11-19.) Based on known information, efavirenz is an HIV-1 NNRTI. Its efficacy in HIV infection is established, and it works by binding directly to the viral reverse transcriptase enzyme.

Feline immunodeficiency virus (FIV) is a related lentivirus that causes an AIDS-like syndrome in cats. This relationship is the likely reason for the very high TxGNN score. However, FIV reverse transcriptase differs structurally from HIV-1 reverse transcriptase, and NNRTIs are generally expected to have weak or no activity against it. The single available study (2023) compared NNRTIs, including efavirenz, against feline and human immunodeficiency viruses at the biochemical and structural level. Only its title and introductory text were available, so it is not possible to confirm whether efavirenz was active against FIV.

The score reflects similarity to the known HIV indication and is not independent clinical support. This is also a veterinary indication, so it falls outside the scope of human drug repurposing.

For completeness, the data also include two other predictions:
- **Simian immunodeficiency virus infection** (score 0.9980, L4, Hold). Wild-type SIV is intrinsically resistant to NNRTIs. The animal studies use RT-SHIV, a chimeric virus carrying HIV-1 reverse transcriptase, in macaques. They show efavirenz-containing regimens suppress viral load in this model, which reflects the HIV-1 target rather than a distinct SIV indication.
- **Neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter** (score 0.9977, L5, Hold). There is no clinical trial or literature support and no established mechanistic link.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38031646](https://pubmed.ncbi.nlm.nih.gov/38031646/) | 2023 | Biochemical/structural in vitro study | Journal of Veterinary Science | Compared nevirapine, efavirenz and rilpivirine against feline and human immunodeficiency virus reverse transcriptase to assess the potential of NNRTIs for treating FIV infection. No effective treatment currently exists for infected cats. Efavirenz-specific results could not be confirmed from the available text. |

<!-- review:begin uk-lt-20261225-efavirenz-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Efavirenz as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00549198](https://clinicaltrials.gov/study/NCT00549198) | KIVEXA Vs TRUVADA, Both Administered With Efavirenz, In ART-Naive Subjects | Phase 4 | Completed | 392 | GSK Investigational Site | 2007-06 – 2009-12 |
| [NCT00615810](https://clinicaltrials.gov/study/NCT00615810) | ROCKET I - Randomized Open Label Switch for Cholesterol Elevation on Kivexa Evaluation Trial | Phase 4 | Completed | 159 | Gilead Sciences | 2008-03 – 2010-01 |
| [NCT02285374](https://clinicaltrials.gov/study/NCT02285374) | Efavirenz to Dolutegravir Switch in Patients With CNS Toxicity | Phase 4 | Unknown | 40 | Chelsea and Westminster Hospital | 2014-11 – 2015-12 |
| [NCT00098293](https://clinicaltrials.gov/study/NCT00098293) | Trial of Maraviroc (UK-427,857) in Combination With Zidovudine/Lamivudine Versus Efavirenz in Combination With Zidovudine/Lamivudine | Phase 3 | Completed | 916 | Pfizer Investigational Site | 2004-11 – 2012-12 |
| [NCT00540449](https://clinicaltrials.gov/study/NCT00540449) | TMC278-TiDP6-C209: A Clinical Trial in Treatment Naive HIV-1 Patients Comparing TMC278 to Efavirenz in Combination With Tenofovir + Emtricitabine. | Phase 3 | Completed | 694 | Birmingham · Brighton · London | 2008-05 – 2011-12 |
| [NCT00543725](https://clinicaltrials.gov/study/NCT00543725) | TMC278-TiDP6-C215: A Clinical Trial in Treatment Naive HIV-subjects Patients Comparing TMC278 to Efavirenz in Combination With 2 Nucleoside/Nucleotide… | Phase 3 | Completed | 680 | London · Manchester | 2008-06 – 2012-02 |
| [NCT01641016](https://clinicaltrials.gov/study/NCT01641016) | BREATHER (PENTA 16) Short-Cycle Therapy (SCT) (5 Days on/2 Days Off) in Young People With Chronic HIV-infection | Phase 2/3 | Unknown | 160 | Birmingham Heartlands Hospital · University Hospital Bristol · Leeds General Infirmary and 7 more site(s) | 2011-04 – 2016-06 |
| [NCT01271894](https://clinicaltrials.gov/study/NCT01271894) | The Intensive Pharmacokinetics Sub-study of Encore1 (ENCORE1-PK) | Phase 3 | Completed | 40 | Chelsea and Westminister Hospital | 2011-09 – 2013-05 |
| [NCT01451333](https://clinicaltrials.gov/study/NCT01451333) | The Efavirenz (EFV) Central Nervous System Exposure Sub-study of Encore1 | Phase 3 | Completed | 32 | Imperial College, St. Mary's Hospital · Chelsea and Westminster Hospital | 2011-09 – 2013-02 |
| [NCT00792324](https://clinicaltrials.gov/study/NCT00792324) | Pilot Study Switching Individuals Receiving EFV With Continuing Central Nervous System Toxicity to TMC125 | Phase 3 | Completed | 24 | Chelsea and Westminster Hospital | 2008-06 – 2009-08 |
| [NCT00013897](https://clinicaltrials.gov/study/NCT00013897) | A Comparison of BMS-232632 With Efavirenz, Each in Combination With Zidovudine-Lamivudine | Phase 3 | Completed | – | King's College Hosp · Saint James Hosp · Royal Free Hosp | 2001-02 – 2003-04 |
| [NCT00110305](https://clinicaltrials.gov/study/NCT00110305) | A Study of TMC278 in Human Immunodeficiency Virus Type 1 Infected Patients, Who Are Not Treated With Antiretroviral Medicines | Phase 2 | Completed | 368 | London · Manchester | 2005-06 – 2011-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 19 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-efavirenz-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010D0AAABAB | Efavirenz 100mg capsules | Efavirenz |
| 0503010D0AAAAAA | Efavirenz 200mg capsules | Efavirenz |
| 0503010D0AAAEAE | Efavirenz 30mg/ml oral solution sugar free | Efavirenz |
| 0503010D0AAACAC | Efavirenz 50mg capsules | Efavirenz |
| 0503010D0AAADAD | Efavirenz 600mg tablets | Efavirenz |
| 0503010ANBBAAAA | Atripla 600mg/200mg/245mg tablets | Efavirenz/emtricitabine/tenofovir disoproxil |
| 0503010ANAAAAAA | Efavirenz 600mg / Emtr 200mg /Tenofovir disoproxil 245mg tab | Efavirenz/emtricitabine/tenofovir disoproxil |
| 0503010D0BBABAB | Sustiva 100mg capsules | Efavirenz |
| 0503010D0BBAAAA | Sustiva 200mg capsules | Efavirenz |
| 0503010D0BBAEAE | Sustiva 30mg/ml oral solution | Efavirenz |
| 0503010D0BBACAC | Sustiva 50mg capsules | Efavirenz |
| 0503010D0BBADAD | Sustiva 600mg tablets | Efavirenz |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code (section 5.3.1, HIV infection) corresponds to antiviral treatment of HIV. A formal MHRA marketing authorisation (PL) number was not provided.

<!-- review:begin uk-lic-20261106-efavirenz-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The record is a single-ingredient product with valid status. The BNF classification code (section 5.3.1, HIV infection) corresponds to antiviral treatment of HIV." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-efavirenz-1 -->

<!-- review:begin uk-lf-20261225-efavirenz-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Efavirenz the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 12 |
| Single ingredient or combination | Combination product | 7 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Efavirenz | 5 |
| BNF product | Sustiva | 5 |
| BNF product | Atripla | 1 |
| BNF product | Efavirenz/emtricitabine/tenofovir disoproxil | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-efavirenz-1 -->

## Cytotoxicity

Efavirenz is not an antineoplastic drug, so this section does not apply.

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text):** The TxGNN knowledge graph links efavirenz with the following conditions. These should be checked against the SmPC:
  - Liver: liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, chronic hepatitis B and C virus infection
  - Neurological and psychiatric: epilepsy, anxiety disorder, neurotic disorder, dysthymic disorder, delusional disorder, paranoid schizophrenia
  - Renal and metabolic: kidney disease, Fanconi renotubular syndrome, lactic acidosis, hypertriglyceridemia, hypophosphatemia, osteomalacia, rickets, obesity disorders
  - Other: gallbladder disease, pyoureter
- **Drug Interactions:** 100 interactions were recorded. Those listed below are examples from the first 20 entries retrieved (sample, not a complete list).
  - **Major:** dolasetron
  - **Moderate:** acarbose, famotidine, rabeprazole, bupropion, aprepitant, clarithromycin, loperamide, pioglitazone, saxagliptin, minocycline, dronabinol, and corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone)

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The evidence is limited to a single in vitro/structural study with no clinical trials, and efavirenz is not expected to inhibit FIV reverse transcriptase effectively. The very high TxGNN score reflects similarity to the existing HIV indication rather than independent support. The proposed indication is also veterinary, outside the scope of human drug repurposing.

**To proceed, the following is needed:**
- Full text of the 2023 biochemical study to confirm efavirenz-specific activity against FIV reverse transcriptase
- In vivo data in cats, if a veterinary pathway is being considered (this would be a separate regulatory route from human medicines)
- Mechanism of action data (for example, from DrugBank)
- Authorised indication text and the MHRA marketing authorisation number for the UK products
- Full SmPC warnings and contraindications to complete the safety review

<!-- review:begin uk-lic-20261124c-efavirenz-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Authorised indication text and the MHRA marketing authorisation number for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-efavirenz-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record is a single-ingredient product with valid status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: efavirenz prescribing information, Macleods Pharmaceuticals Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13ca3456-e5bf-4bb1-af95-b1378658a358) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; HIV infectious disease; AIDS (the UK authorisation record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Authorised indication text and the MHRA marketing authorisation number for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

