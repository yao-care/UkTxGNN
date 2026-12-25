---
layout: default
title: Adefovir Dipivoxil
parent: Model Prediction Only (L5)
nav_order: 27
evidence_level: L5
indication_count: 9
monitor_inn: "Adefovir dipivoxil"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "hepatitis C virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection"]
last_modified_at: 2026-11-25
description: "Adefovir Dipivoxil: predicted new indication chronic hepatitis C virus infection (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Adefovir Dipivoxil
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

## Adefovir dipivoxil: nucleotide analogue reverse transcriptase/polymerase inhibitor → chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Adefovir dipivoxil is an oral nucleotide analogue antiviral that is listed in the UK BNF prescribing codes. The TxGNN model predicts it may be useful for **chronic hepatitis C virus infection**, but the data compiled for this report contain **no clinical trials** and **no publications** that directly study adefovir in this disease. The prediction is supported by model score alone.

<!-- review:begin uk-lic-20261125-adefovir_dipivoxil-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Adefovir dipivoxil is an oral nucleotide analogue antiviral that is marketed in the UK." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-adefovir_dipivoxil-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for adefovir dipivoxil: "Adefovir is an antiviral drug. […] Adefovir is an acyclic nucleotide analog of adenosine monophosphate which is phosphorylated to the active metabolite adefovir diphosphate by cellular kinases. Adefovir diphosphate inhibits HBV DNA polymerase (reverse transcriptase) by competing with the natural substrate deoxyadenosine triphosphate and by causing DNA chain termination after its incorporation into viral DNA." ([DailyMed: adefovir dipivoxil prescribing information, Apotex Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=08e07fae-3191-b6a3-c894-d3a8cc53923f), label version 2025-07-22; accessed 2026-11-19.) Adefovir dipivoxil is a prodrug of adefovir, an acyclic nucleotide phosphonate that inhibits viral DNA polymerase/reverse transcriptase. This is its established mechanism against hepatitis B virus (HBV) and retroviruses.

Hepatitis C virus (HCV) is an RNA virus that replicates through the NS5B RNA-dependent RNA polymerase, a different enzyme. No mechanistic link between adefovir and HCV has been established. The retrieved publications are general viral hepatitis reviews and HBV-focused papers, not studies of adefovir activity against HCV. The high score probably reflects closeness of viral hepatitis nodes in the model's network rather than pharmacology, so the prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered for chronic hepatitis C virus infection.

## Literature Evidence

The publications retrieved are mainly general reviews of viral hepatitis treatment. None reports adefovir activity in HCV infection. The most relevant are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15588803](https://pubmed.ncbi.nlm.nih.gov/15588803/) | 2004 | Review | Best Pract Res Clin Gastroenterol | Overview of chronic viral hepatitis treatment; adefovir discussed in the hepatitis B context |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antiviral drugs for hepatitis B and C and their effects on kidney function |
| [16699274](https://pubmed.ncbi.nlm.nih.gov/16699274/) | 2006 | Not classified | Dig Dis | Established and emerging viral hepatitis therapies; adefovir listed as licensed for hepatitis B only |
| [18221137](https://pubmed.ncbi.nlm.nih.gov/18221137/) | 2006 | Not classified | Recent Pat Anti-Infect Drug Discov | Pegylated interferons for chronic hepatitis B; adefovir among approved HBV drugs |
| [16107195](https://pubmed.ncbi.nlm.nih.gov/16107195/) | 2005 | Not classified | Expert Rev Anti Infect Ther | Peginterferon alfa-2a for hepatitis B; adefovir monotherapy described as unsatisfactory |
| [15918324](https://pubmed.ncbi.nlm.nih.gov/15918324/) | 2004 | Not classified | Lijec Vjesn | Treatment and prevention of viral hepatitis |
| [22370225](https://pubmed.ncbi.nlm.nih.gov/22370225/) | 2012 | Guideline/Consensus | Orv Hetil | Hungarian consensus guideline for hepatitis B, C and D |
| [19149648](https://pubmed.ncbi.nlm.nih.gov/19149648/) | 2009 | Not classified | Med Chem | Bicyclol for chronic hepatitis B and C; not related to adefovir |
| [24797262](https://pubmed.ncbi.nlm.nih.gov/24797262/) | 2014 | Not classified | Viral Immunol | Cytokine profiles and HBeAg seroconversion after stopping antiviral therapy in hepatitis B |
| [31572002](https://pubmed.ncbi.nlm.nih.gov/31572002/) | 2019 | Not classified | Cancer Manag Res | Nucleos(t)ide analogue therapy and survival in HBV-related small hepatocellular carcinoma |

<!-- review:begin uk-lt-20261225-adefovir_dipivoxil-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Adefovir Dipivoxil as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00645294](https://clinicaltrials.gov/study/NCT00645294) | Open Label Study of Pharmacokinetics and Safety of Dose of Adefovir Dipivoxil in Children and Adolescents With HBV | Phase 1/2 | Completed | 47 | King's College Hospital · University of Birmingham | 2003-02 – 2003-08 |
| [NCT00002426](https://clinicaltrials.gov/study/NCT00002426) | A Study on the Safety and Effectiveness of Adefovir Dipivoxil in Combination With Anti-HIV Therapy (HAART) in HIV-Positive Patients | N/A | Completed | 390 | Chelsea and Westminster Hosp · King's College Hospital · Royal Free Hosp and 1 more site(s) | – |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-adefovir_dipivoxil-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503031A0AAAAAA | Adefovir 10mg tablets | Adefovir dipivoxil |
| 0503031A0BBAAAA | Hepsera 10mg tablets | Adefovir dipivoxil |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code appears to be embedded in the record number (section 5.3.3.2, chronic hepatitis B antivirals), but the indication text is not recorded.

<!-- review:begin uk-lic-20261106-adefovir_dipivoxil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The local data show one valid single-ingredient authorisation. The BNF classification code appears to be embedded in the record number (section 5.3.3.2, chronic hepatitis B antivirals), but the indication text is not recorded." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-adefovir_dipivoxil-1 -->

<!-- review:begin uk-lf-20261225-adefovir_dipivoxil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Adefovir Dipivoxil the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Adefovir dipivoxil | 1 |
| BNF product | Hepsera | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-adefovir_dipivoxil-1 -->

## Safety Considerations

- **Contraindications and warnings (label text):** Not available in the data compiled for this report. Please refer to the SmPC and BNF.
- **Drug Interactions:** 25 potential interactions were identified, none with a graded severity. Examples include pantoprazole, omeprazole, lansoprazole, rabeprazole, ranitidine, famotidine, morphine, warfarin, heparin, ibuprofen, prednisolone, kanamycin and potassium chloride. Review each combination against the SmPC and BNF.
- **Other cautions:** Renal toxicity is a recognised dose-limiting effect of adefovir, and the literature describes kidney injury during long-term therapy. Lactic acidosis and liver disease (fatty liver, steatohepatitis) are also relevant concerns for this drug class. Monitor renal function.

Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no trials or publications of adefovir in chronic hepatitis C, and there is no plausible mechanism, since HCV is an RNA virus not targeted by this DNA polymerase inhibitor. Direct-acting antivirals already exist for HCV.

**To proceed, the following is needed:**
- Laboratory evidence of anti-HCV activity (for example replicon assays)
- A defensible mechanistic rationale for activity against NS5B or other HCV targets
- Mechanism of action data and label safety information (warnings, contraindications) for the UK products
- A benefit-risk assessment that addresses nephrotoxicity against current HCV standard of care

<!-- review:begin uk-lic-20261124c-adefovir_dipivoxil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data and label safety information (warnings, contraindications) for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-adefovir_dipivoxil-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The local data show one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: adefovir dipivoxil prescribing information, Apotex Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=08e07fae-3191-b6a3-c894-d3a8cc53923f) |
| 2026-11-24 | Corrected: "Mechanism of action data and label safety information (warnings, contraindications) for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Adefovir dipivoxil is an oral nucleotide analogue antiviral that is marketed in the UK." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

