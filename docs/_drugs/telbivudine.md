---
layout: default
title: Telbivudine
parent: Model Prediction Only (L5)
nav_order: 598
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "Telbivudine"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "hepatitis C virus infection", "disorder of phenylalanine metabolism", "disorder of tyrosine metabolism", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "tetrahydrobiopterin-responsive hyperphenylalaninemia/phenylketonuria"]
description: "Telbivudine: predicted new indication Chronic hepatitis C virus infection (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Telbivudine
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

## Telbivudine: Chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Telbivudine is a nucleoside analogue antiviral originally used to treat chronic hepatitis B virus (HBV) infection.
The TxGNN model predicts it may be effective for **chronic hepatitis C virus (HCV) infection**, but there are **no registered clinical trials** and **6 publications**, all general hepatitis reviews or HBV-focused studies. None of them shows anti-HCV activity.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of telbivudine as: DNA polymerase/reverse transcriptase inhibitor ([ChEMBL CHEMBL374731 (telbivudine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL374731), CC BY-SA 3.0; accessed 2026-11-19.) The published literature describes telbivudine as an L-nucleoside analogue of thymidine. It is phosphorylated to its active triphosphate form and inhibits HBV DNA polymerase, terminating viral DNA chain elongation. Its efficacy in chronic hepatitis B is established.

The link to hepatitis C is weak. HCV is an RNA virus that replicates through the NS5B RNA-dependent RNA polymerase, which is a different target class from HBV DNA polymerase. No direct mechanistic link has been established. The high TxGNN score most likely reflects the shared hepatitis and antiviral context in the literature, because HBV and HCV are often discussed together. It probably does not reflect real anti-HCV activity.

Telbivudine's approved HBV use also appears separately in the model output as a lower-ranked prediction. That is the drug's established indication, not a repurposing opportunity.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25233195](https://pubmed.ncbi.nlm.nih.gov/25233195/) | 2014 | Review | J Perinatol | Reviews HBV and HCV in pregnancy and efforts to reduce mother-to-child transmission. It does not test telbivudine in HCV. |
| [16937041](https://pubmed.ncbi.nlm.nih.gov/16937041/) | 2006 | Review | Wien Med Wochenschr | Overview of current and future treatment of chronic hepatitis B and C. The HBV section covers peginterferon and lamivudine. |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Describes the effects of hepatitis B and C antiviral drugs, including telbivudine, on kidney function. Telbivudine is discussed as an HBV agent. |
| [18340426](https://pubmed.ncbi.nlm.nih.gov/18340426/) | 2008 | Review | Internist (Berl) | German guideline update on antiviral therapy for hepatitis B and C. Telbivudine is listed among HBV monotherapy options. |
| [21999649](https://pubmed.ncbi.nlm.nih.gov/21999649/) | 2011 | Review | Paediatr Drugs | Medical management of chronic liver disease in children, focusing on potentially curable conditions. |
| [23697556](https://pubmed.ncbi.nlm.nih.gov/23697556/) | 2013 | Cohort | J Interferon Cytokine Res | Studied serum IL-37 levels and HBeAg seroconversion in 40 HBeAg-positive chronic hepatitis B patients on telbivudine. The study population had HBV, not HCV. |

---

<!-- review:begin uk-lt-20261225-telbivudine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Telbivudine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00142298](https://clinicaltrials.gov/study/NCT00142298) | Telbivudine in Adults Previously Treated in Idenix-Sponsored Telbivudine Studies | Phase 3 | Completed | 1869 | Novartis Investigational Site | 2005-03 – 2009-11 |
| [NCT00132652](https://clinicaltrials.gov/study/NCT00132652) | Switching Therapy From Lamivudine to Telbivudine Versus Continued Lamivudine in Adults With Chronic Hepatitis B | Phase 3 | Completed | 240 | London | 2005-02 – 2006-12 |
| [NCT00076336](https://clinicaltrials.gov/study/NCT00076336) | Telbivudine Versus Lamivudine in Adults With Decompensated Chronic Hepatitis B and Evidence of Cirrhosis | Phase 3 | Completed | 232 | London | 2003-12 |
| [NCT00057265](https://clinicaltrials.gov/study/NCT00057265) | A Randomized, Double Blind Trial of LdT (Telbivudine) Versus Lamivudine in Adults With Compensated Chronic Hepatitis B | Phase 3 | Completed | – | London | 2003-02 |
| [NCT00907894](https://clinicaltrials.gov/study/NCT00907894) | Pharmacokinetics and Safety of Single-Dose Telbivudine in Children and Adolescents With Chronic Hepatitis B | Phase 1 | Completed | 22 | Novartis Investigator Site | 2009-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-telbivudine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503031C0AAAAAA | Telbivudine 600mg tablets | Telbivudine |
| 0503031C0BBAAAA | Sebivo 600mg tablets | Telbivudine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No indication text, manufacturer or NICE-appraised indication is available. The NICE single technology appraisal of telbivudine for chronic hepatitis B (PMID 19846025) concerned HBV, not HCV.

<!-- review:begin uk-lic-20261106-telbivudine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The compiled data list one valid single-ingredient authorisation. No indication text, manufacturer or NICE-appraised indication is available." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-telbivudine-1 -->

---

<!-- review:begin uk-lf-20261225-telbivudine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Telbivudine the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Telbivudine | 1 |
| BNF product | Sebivo | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-telbivudine-1 -->

## Safety Considerations

- **Disease associations from the knowledge graph (not label text):** Contraindication-type links were found for kidney disease, myopathy and other muscle diseases (including myositis and dermatomyositis), peripheral neuropathy and other peripheral nervous system disease, familial periodic paralysis, lactic acidosis, fatty liver disease and non-alcoholic steatohepatitis, and pyoureter. Reviews of nucleoside analogues describe myopathy, neuropathy and lactic acidosis as class adverse effects. These links should be confirmed against the SmPC.
- **Drug interactions:** 96 interactions were identified. All 20 listed in the compiled data are rated Moderate. The main groups are:
  - corticosteroids (hydrocortisone, dexamethasone, prednisone, betamethasone, budesonide, triamcinolone)
  - amphotericin B formulations
  - aminoglycosides and glycopeptides (kanamycin, neomycin, vancomycin)
  - statins (simvastatin, rosuvastatin)
  - aminosalicylates (mesalazine, sulfasalazine, balsalazide, olsalazine)
  - metronidazole and orlistat

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no clinical trials for HCV, and the retrieved literature does not show anti-HCV activity. Telbivudine targets HBV DNA polymerase, whereas HCV depends on NS5B RNA polymerase, so there is no credible mechanistic link. Current HCV treatment relies on direct-acting antivirals, so the prediction appears to be a TxGNN model (deep learning) artefact.

**To proceed, the following is needed:**
- In vitro evidence of anti-HCV activity (for example, replicon assays)
- A plausible mechanism for telbivudine acting on HCV
- Detailed mechanism of action data for telbivudine
- SmPC-based warnings and contraindications to replace the TxGNN model (deep learning) associations, which may reflect similarities the model learned between related diseases, not biological evidence
- Comparison against current direct-acting antiviral regimens to establish any unmet need

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The compiled data list one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL374731 (telbivudine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL374731) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

