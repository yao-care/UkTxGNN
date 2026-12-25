---
layout: default
title: Etravirine
parent: Model Prediction Only (L5)
nav_order: 269
evidence_level: L5
indication_count: 8
monitor_inn: "Etravirine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "fibroma of prostate", "Brenner tumor", "benign reproductive system neoplasm", "benign prostate phyllodes tumor", "obsolete familial combined hyperlipidemia"]
last_modified_at: 2026-11-24
description: "Etravirine: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: HIV infectious disease and AIDS"
---

# Etravirine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Etravirine: From HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Etravirine is a non-nucleoside reverse transcriptase inhibitor (NNRTI), originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome**, but there are currently **no clinical trials** and **no publications** that directly study this condition, so the prediction rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease and AIDS (relation recorded in the knowledge graph; the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-etravirine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / HIV infectious disease and AIDS (relation recorded in the knowledge graph; the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-etravirine-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for etravirine: "Etravirine is an antiretroviral drug. […] Etravirine is an NNRTI of HIV-1. Etravirine binds directly to reverse transcriptase (RT) and blocks the RNA-dependent and DNA-dependent DNA polymerase activities by causing a disruption of the enzyme's catalytic site. Etravirine does not inhibit the human DNA polymerases α, β, and γ." ([DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d), label version 2023-08-15; accessed 2026-11-19.) Based on known pharmacology, etravirine is an NNRTI that inhibits HIV-1 reverse transcriptase, and its use in HIV infection is recorded in the knowledge graph.

Feline immunodeficiency virus (FIV) is a lentivirus, which is why a model that relies on network similarity to HIV and AIDS would rank it highly. However, the reverse transcriptase of FIV differs structurally from that of HIV-1, and NNRTIs are generally poorly active against it. The high score therefore most likely reflects similarity to the original HIV indication rather than demonstrated activity. This should be regarded as a weak, unconfirmed hypothesis. Feline AIDS is also a veterinary condition, so human prescribing guidance does not directly apply.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for feline acquired immunodeficiency syndrome.

For context, the second-ranked prediction (simian immunodeficiency virus infection) has one linked paper, which is an in vitro study of nanoparticle-based antiretroviral combinations against HIV. It does not study this predicted disease and is not evidence for it:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26529558](https://pubmed.ncbi.nlm.nih.gov/26529558/) | 2015 | Preclinical (in vitro) | Molecular Pharmaceutics | Nanocarrier-delivered antiretroviral combinations assessed for synergistic inhibition of cell-free and cell-to-cell HIV transmission |

<!-- review:begin uk-lt-20261225-etravirine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Etravirine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01118871](https://clinicaltrials.gov/study/NCT01118871) | The First Failure Study | Phase 4 | Terminated | 3 | St. Mary's Hospital | 2010-05 – 2013-05 |
| [NCT00792324](https://clinicaltrials.gov/study/NCT00792324) | Pilot Study Switching Individuals Receiving EFV With Continuing Central Nervous System Toxicity to TMC125 | Phase 3 | Completed | 24 | Chelsea and Westminster Hospital | 2008-06 – 2009-08 |
| [NCT00903682](https://clinicaltrials.gov/study/NCT00903682) | A Clinical Trial Comparing the Tolerability of Etravirine to Efavirenz in Combination With 2 Nucleoside/Nucleotide Reverse Transcriptase Inhibitors in… | Phase 2 | Completed | 157 | Brighton · London | 2009-06 – 2011-01 |
| [NCT01254656](https://clinicaltrials.gov/study/NCT01254656) | A Long Term Safety Study Of Lersivirine For The Treatment Of HIV-1 Infection In Subjects Who Have Completed Treatment With Lersivirine In Studies A527… | Phase 2 | Terminated | 108 | Pfizer Investigational Site | 2011-02 – 2013-04 |
| [NCT00823979](https://clinicaltrials.gov/study/NCT00823979) | A Phase 2B Multicenter, Randomized, Comparative Trial Of UK-453,061 Versus Etravirine In Combination With Darunavir/Ritonavir And A Nucleos(t)Ide Reve… | Phase 2 | Terminated | 105 | Brighton and Sussex University Hospitals NHS Trust · North Manchester General Hospital · Royal Infirmary GUM Clinic and 2 more site(s) | 2009-03-25 – 2012-10-18 |
| [NCT00665847](https://clinicaltrials.gov/study/NCT00665847) | TMC125-TiDP35-C213: Safety and Antiviral Activity of Etravirine (TMC125) in Treatment-Experienced, HIV Infected Children and Adolescents | Phase 2 | Completed | 103 | Birmingham | 2008-11 – 2011-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-etravirine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010AFAAAAAA | Etravirine 100mg tablets | Etravirine |
| 0503010AFAAABAB | Etravirine 200mg tablets | Etravirine |
| 0503010AFAAACAC | Etravirine 25mg tablets | Etravirine |
| 0503010AFBBAAAA | Intelence 100mg tablets | Etravirine |
| 0503010AFBBABAB | Intelence 200mg tablets | Etravirine |
| 0503010AFBBACAC | Intelence 25mg tablets | Etravirine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown appears to be a BNF-style classification code rather than a PL number. The indication text is absent, so no approved indication can be confirmed from these data.

<!-- review:begin uk-lic-20261106-etravirine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The record is a single-ingredient product and is listed as valid. The indication text is absent, so no approved indication can be confirmed from these data." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-etravirine-1 -->

<!-- review:begin uk-lf-20261225-etravirine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Etravirine the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Etravirine | 3 |
| BNF product | Intelence | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-etravirine-1 -->

## Safety Considerations

- **Knowledge-graph contraindication relations** (not label text): chronic hepatitis C virus infection, hepatitis C virus infection, chronic hepatitis B virus infection, peripheral nervous system disease, and peripheral neuropathy. These should be checked against the SmPC.
- **Drug Interactions**: 100 interactions were identified in the interaction database. Most of those listed are of moderate severity, including:
  - Proton pump inhibitors and H2 blockers: omeprazole, rabeprazole, cimetidine (minor for ranitidine)
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone
  - Antidiabetic agents: pioglitazone, saxagliptin, linagliptin, glimepiride, chlorpropamide
  - Others: clarithromycin, metronidazole, aprepitant, eliglustat, naloxegol, naldemedine, dronabinol

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no trials or publications on feline acquired immunodeficiency syndrome, and known differences between FIV and HIV-1 reverse transcriptase make activity unlikely. The high score appears to reflect similarity to the original HIV indication. Other predictions for this drug (simian immunodeficiency virus infection, benign tumours, a rare neurodevelopmental disorder, obsolete familial combined hyperlipidaemia) are also unsupported by any direct evidence.

**To proceed, the following is needed:**
- Direct in vitro or in vivo data on etravirine activity against FIV reverse transcriptase
- Mechanism of action data and SmPC warnings and contraindications for the UK products
- Confirmation of the licensed indication text, dosage form and PL number
- A veterinary regulatory and pharmacological assessment, since the target condition is not a human disease

<!-- review:begin uk-lic-20261124c-etravirine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data and SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-etravirine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record is a single-ingredient product and is listed as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; HIV infectious disease and AIDS (relation recorded in the knowledge graph; the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Mechanism of action data and SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

