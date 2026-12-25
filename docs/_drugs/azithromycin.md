---
layout: default
title: Azithromycin
parent: Model Prediction Only (L5)
nav_order: 89
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Azithromycin: predicted new indication Hyperamylasemia (evidence level L5). Approved use: Streptococcal infection, bacterial pneumonia…"
monitor_inn: "Azithromycin"
predicted_indications: ["hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia", "punctate epithelial keratoconjunctivitis", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "septicemic plague", "congenital hematological disorder"]
---

# Azithromycin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Azithromycin: From Bacterial Infections to Hyperamylasemia
{: .text-alpha }

## One-Sentence Summary

Azithromycin is a macrolide antibiotic, originally used to treat bacterial infections such as streptococcal and staphylococcal infections, bacterial pneumonia and conjunctivitis.
The TxGNN model predicts it may be effective for **hyperamylasemia**, but **no clinical trials and no publications** support this prediction, so it should be treated as a model signal only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Streptococcal infection, bacterial pneumonia, staphylococcal infection and others (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Hyperamylasemia |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (11 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 11 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-azithromycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Streptococcal infection, bacterial pneumonia, staphylococcal infection and others (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-azithromycin-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for azithromycin: "Azithromycin is a macrolide antibacterial drug. […] Azithromycin acts by binding to the 23S rRNA of the 50S ribosomal subunit of susceptible microorganisms inhibiting bacterial protein synthesis and impeding the assembly of the 50S ribosomal subunit." ([DailyMed: Zithromax (azithromycin dihydrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8d24bacb-feff-4c6a-b8df-625e1435387a), label version 2026-09-09; accessed 2026-11-19.) Based on known information, azithromycin is a macrolide antibiotic, its efficacy in bacterial infections is established, but there is no identifiable mechanistic link to hyperamylasemia.

Hyperamylasemia is a laboratory finding with many causes (pancreatic, salivary and renal), not a disease that an antibacterial would be expected to treat. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other predictions in the list have more plausible, though still indirect, rationales. These are not the primary prediction but are worth noting:

- **Punctate epithelial keratoconjunctivitis (score 0.9978):** conjunctivitis is already an original indication, and azithromycin has anti-inflammatory effects on the ocular surface. The only supplied paper is a case report on microsporidial keratoconjunctivitis that does not test azithromycin.
- **Monoclonal gammopathy (score 0.9961):** one in vitro study shows macrolides block autophagy flux and sensitise myeloma cells to bortezomib. This is preclinical only.
- **Sickle cell disease and other congenital haematological disorders (score 0.9940):** azithromycin's anti-inflammatory effects could plausibly reduce acute chest syndrome. Two trials testing this were withdrawn with no participants enrolled.
- **Septicaemic plague (score 0.9952):** an in vitro study found azithromycin had poor activity against *Yersinia pestis* strains, and effective standard treatments already exist.

## Clinical Trial Evidence

Currently no related clinical trials registered for hyperamylasemia.

## Literature Evidence

Currently no related literature available for hyperamylasemia.

<!-- review:begin uk-lt-20261225-azithromycin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Azithromycin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02047981](https://clinicaltrials.gov/study/NCT02047981) | Mortality Reduction After Oral Azithromycin: Mortality Study | Phase 4 | Completed | 190238 | London School of Hygiene & Tropical Medicine | 2014-12 – 2018-09 |
| [NCT02048007](https://clinicaltrials.gov/study/NCT02048007) | Mortality Reduction After Oral Azithromycin: Morbidity Study | Phase 4 | Completed | 72000 | London School of Hygiene & Tropical Medicine | 2014-11 – 2020-08-27 |
| [NCT05772013](https://clinicaltrials.gov/study/NCT05772013) | Optimising Azithromycin Prevention Treatment in COPD to Reduce Exacerbations | Phase 4 | Recruiting | 1311 | Cambridge University Hospital NHS Trust, Addenbrookes Hospital | 2024-03-05 – 2028-11 |
| [NCT01444469](https://clinicaltrials.gov/study/NCT01444469) | AZithromycin Against pLacebo in Exacerbations of Asthma | Phase 4 | Completed | 199 | Barnsley Hospital NHS Foundation · Countess of Chester Hospital NHS Foundation Trust · Surrey & Sussex Healthcare NHS Trust and 11 more site(s) | 2011-09 – 2014-06 |
| [NCT00792922](https://clinicaltrials.gov/study/NCT00792922) | Partnership for Rapid Elimination of Trachoma | Phase 4 | Completed | 128 | London School of Hygiene and Tropical Medicine | 2008-05 – 2014-06 |
| [NCT04381936](https://clinicaltrials.gov/study/NCT04381936) | Randomised Evaluation of COVID-19 Therapy | Phase 3 | Recruiting | 70000 | Nuffield Department of Population Health, University of Oxford | 2020-03-19 – 2038-09-30 |
| [NCT04010539](https://clinicaltrials.gov/study/NCT04010539) | A Study Evaluating Efficacy and Safety of Gepotidacin Compared With Ceftriaxone Plus Azithromycin in the Treatment of Uncomplicated Urogenital Gonorrh… | Phase 3 | Completed | 628 | GSK Investigational Site | 2019-10-21 – 2023-10-10 |
| [NCT00644293](https://clinicaltrials.gov/study/NCT00644293) | A Multicenter, Randomized, Double-Blind, Double-Dummy Comparative Trial of Azithromycin Sustained Release Versus 3-Day Azithromycin for the Treatment… | Phase 3 | Completed | 598 | Pfizer Investigational Site | 2003-01 – 2004-04 |
| [NCT02344628](https://clinicaltrials.gov/study/NCT02344628) | Comparison of Two Different Doses of Azithromycin for Treatment of Yaws | Phase 3 | Completed | 583 | London School of Hygiene and Tropical Medicine | 2015-06 – 2016-12 |
| [NCT00644449](https://clinicaltrials.gov/study/NCT00644449) | A Multicenter, Randomized, Double-Blind, Double-Dummy Trial of Azithromycin SR Compared With Levofloxacin for the Treatment of Acute Symptoms of Chron… | Phase 3 | Completed | 551 | Pfizer Investigational Site | 2003-01 – 2004-03 |
| [NCT04677569](https://clinicaltrials.gov/study/NCT04677569) | Study to Evaluate ALIS (Amikacin Liposome Inhalation Suspension) in Participants With Nontuberculous Mycobacterial Lung Infection Caused by Mycobacter… | Phase 3 | Completed | 425 | GBR009 · GBR012 · GBR013 and 8 more site(s) | 2021-04-01 – 2026-01-15 |
| [NCT04310930](https://clinicaltrials.gov/study/NCT04310930) | Finding the Optimal Regimen for Mycobacterium Abscessus Treatment | Phase 2/3 | Recruiting | 300 | Belfast City Hospital · Birmingham Children's Hospital · Birmingham Heartlands Hospital and 14 more site(s) | 2020-03-02 – 2030-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 27 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-azithromycin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1103010AIAAAAAA | Azithromycin 15mg/g eye dps 0.25g ud preservative free | Azithromycin |
| 0501050A0AAABAB | Azithromycin 200mg/5ml oral suspension | Azithromycin |
| 0501050A0AAAHAH | Azithromycin 200mg/5ml oral suspension sugar free | Azithromycin |
| 0501050A0AAAAAA | Azithromycin 250mg capsules | Azithromycin |
| 0501050A0AAAGAG | Azithromycin 250mg tablets | Azithromycin |
| 0501050A0AAADAD | Azithromycin 500mg tablets | Azithromycin |
| 1103010AIBBAAAA | Azyter 15mg/g eye drops 0.25g unit dose | Azithromycin |
| 0501050A0BCAAAD | Clamelle 500mg tablets | Azithromycin |
| 0501050A0BBABAB | Zithromax 200mg/5ml oral suspension | Azithromycin |
| 0501050A0BBAAAA | Zithromax 250mg capsules | Azithromycin |
| 0501050A0BBADAD | Zithromax 500mg tablets | Azithromycin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification for this product is not stated in the compiled data. Please verify the licence details and approved indications against the MHRA record and the current SmPC.

<!-- review:begin uk-lf-20261225-azithromycin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Azithromycin the data hold 11 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 9 |
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Single ingredient | 6 |
| Single ingredient or combination | Combination product | 5 |
| BNF product | Azithromycin | 5 |
| BNF product | Zithromax | 3 |
| BNF product | Azithromycin (Eye) | 1 |
| BNF product | Azyter | 1 |
| BNF product | Clamelle | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 11 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-azithromycin-1 -->

## Safety Considerations

The compiled data contain no label-based warnings or contraindications. The following come from the knowledge graph and drug interaction databases.

- **Knowledge-graph contraindication signals (not label text):** long QT syndrome (including familial), torsades de pointes, liver disease, gallbladder disease, *Clostridium difficile* colitis, perinatal necrotising enterocolitis, myasthenia gravis (including adult-onset), neuromuscular junction disease, and hearing or auditory system disorders.
- **Drug interactions:** 100 interactions were identified, of which 20 were listed in the compiled data. The most clinically important are the two **Major** interactions:
  - Cisapride
  - Dolasetron

  Both are most likely related to QT prolongation. Moderate interactions include clarithromycin, levofloxacin, granisetron, famotidine, loperamide, balsalazide, aluminium hydroxide and magnesium-containing antacids, and several laxatives (bisacodyl, castor oil, glycerin, lactitol and lactulose). Minor interactions include amoxicillin and metronidazole.

Please refer to the SmPC and BNF for complete safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, hyperamylasemia, has no supporting trials or literature and no plausible mechanism, so it is best regarded as a TxGNN model (deep learning) artefact (Evidence Level L5). Of the other predictions, sickle cell disease complications (acute chest syndrome prophylaxis) and ocular surface inflammation are the most biologically plausible research questions, but neither has usable clinical data.

**To proceed, the following is needed:**
- Mechanism of action data for azithromycin
- Label-based warnings and contraindications from the SmPC (the current data are incomplete)
- Licence details, including dosage form and approved indication text, from the MHRA record
- For hyperamylasemia: any clinical rationale and supporting data; otherwise deprioritise it
- For sickle cell disease and acute chest syndrome: a new, adequately powered trial, since both registered trials were withdrawn without enrolment
- For ocular surface disease: direct clinical studies of azithromycin in punctate epithelial keratoconjunctivitis
- A QT-risk assessment and a review of interacting drugs for any future study population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zithromax (azithromycin dihydrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8d24bacb-feff-4c6a-b8df-625e1435387a) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Streptococcal infection, bacterial pneumonia, staphylococcal infection and others (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 11 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

