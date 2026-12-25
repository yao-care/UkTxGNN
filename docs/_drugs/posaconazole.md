---
layout: default
title: Posaconazole
parent: Model Prediction Only (L5)
nav_order: 507
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Posaconazole: predicted new indication Pneumocystosis (evidence level L5). Approved use: Fungal infections (e.g. aspergillosis, candidiasis, oral candidiasis…"
monitor_inn: "Posaconazole"
predicted_indications: ["pneumocystosis"]
---

# Posaconazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Posaconazole: From Invasive Fungal Infections to Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Posaconazole is an azole antifungal originally used to treat and prevent a range of fungal infections, including aspergillosis and candidiasis.
The TxGNN model predicts it may be effective for **pneumocystosis**, but only **1 clinical trial** (which tests a different drug) and **5 publications** (none of which test posaconazole for this condition) are linked to this prediction.
The mechanistic reasoning argues against the prediction, so it should be treated as a likely model artefact.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Fungal infections (e.g. aspergillosis, candidiasis, oral candidiasis, histoplasmosis, fusariosis, mycetoma). The UK BNF presentation code records compiled for this report have no indication text. |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-posaconazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Fungal infections (e.g. aspergillosis, candidiasis, oral candidiasis, histoplasmosis, fusariosis, mycetoma). The UK authorisation record compiled for this report has no indication text." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-posaconazole-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for posaconazole: "Posaconazole is an azole antifungal agent. […] Posaconazole blocks the synthesis of ergosterol, a key component of the fungal cell membrane, through the inhibition of cytochrome P-450 dependent enzyme lanosterol 14α-demethylase responsible for the conversion of lanosterol to ergosterol in the fungal cell membrane. This results in an accumulation of methylated sterol precursors and a depletion of ergosterol within the cell membrane thus weakening the structure and function of the fungal cell membrane." ([DailyMed: Noxafil (posaconazole) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b073b082-7b57-4423-8c06-4fd4263d6f84), label version 2026-02-13; accessed 2026-11-19.) Posaconazole is a triazole antifungal. This class inhibits fungal CYP51 (lanosterol 14-alpha-demethylase), which blocks ergosterol synthesis in the fungal cell membrane.

Its efficacy in invasive fungal infections is established, which is probably why the model links it to pneumocystosis. However, *Pneumocystis jirovecii* has little or no ergosterol and uses cholesterol-type sterols in its membrane, so an azole is not expected to work. The high score most likely reflects a general antifungal class association rather than a true mechanistic fit. Standard therapy is trimethoprim-sulfamethoxazole.

Other predictions in the list are weaker still. Vulvovaginal candidiasis is mechanistically plausible but is an extension within the already approved antifungal indication family.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04368559](https://clinicaltrials.gov/study/NCT04368559) | Phase 3 | Completed | 602 | ReSPECT study: intravenous rezafungin versus the standard antimicrobial regimen to prevent invasive fungal disease after allogeneic blood and marrow transplantation. It tests rezafungin, not posaconazole, so it is not direct evidence for this prediction. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26901377](https://pubmed.ncbi.nlm.nih.gov/26901377/) | 2016 | Review | Swiss Med Wkly | Overview of invasive candidiasis, aspergillosis, cryptococcosis and *Pneumocystis* pneumonia. Notes that mould-active posaconazole prophylaxis reduced invasive fungal disease in high-risk haemato-oncology patients. |
| [41232547](https://pubmed.ncbi.nlm.nih.gov/41232547/) | 2026 | Guideline | Lancet Infect Dis | British Society for Medical Mycology 2025 update on diagnosing serious fungal diseases. Diagnostic guidance, not treatment evidence for posaconazole. |
| [41362140](https://pubmed.ncbi.nlm.nih.gov/41362140/) | 2025 | Guideline | Zhonghua Jie He He Hu Xi Za Zhi | Chinese guidelines for diagnosing and managing invasive pulmonary fungal disease. |
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Review | Clin Pharmacokinet | Penetration of antifungal and other anti-infective agents into pulmonary epithelial lining fluid. |
| [35596686](https://pubmed.ncbi.nlm.nih.gov/35596686/) | 2022 | Cohort | Transpl Infect Dis | Infectious complications of acute graft-versus-host disease after liver transplantation. |

None of these publications reports posaconazole as a treatment for pneumocystosis.

---

<!-- review:begin uk-lt-20261225-posaconazole-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Posaconazole as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02875743](https://clinicaltrials.gov/study/NCT02875743) | King's Invasive Aspergillosis Study II | Phase 4 | Completed | 120 | King's College Hospital NHS Foundation Trust | 2016-12-07 – 2019-10-31 |
| [NCT04368559](https://clinicaltrials.gov/study/NCT04368559) | Study of Rezafungin Compared to Standard Antimicrobial Regimen for Prevention of Invasive Fungal Diseases in Adults Undergoing Allogeneic Blood and Ma… | Phase 3 | Completed | 602 | Addenbrookes Hospital · University Hospital of Wales · Kings College Hospital NHS Foundation Trust and 2 more site(s) | 2020-05-11 – 2026-01-29 |
| [NCT04966234](https://clinicaltrials.gov/study/NCT04966234) | A New Posaconazole Dosing Regimen for Paediatric Patients With Cystic Fibrosis and Aspergillus Infection | Phase 2/3 | Unknown | 135 | Birmingham Women's and Children's NHS Foundation Trust · University Hospital Nottingham (Queens Medical Centre) · Sheffield Childrens NHS Foundation Trust and 2 more site(s) | 2021-04-22 – 2023-11 |
| [NCT04771130](https://clinicaltrials.gov/study/NCT04771130) | A Study of BGB-11417 in Participants With Myeloid Malignancies | Phase 1/2 | Recruiting | 260 | Edinburgh Cancer Centre · The Christie Hospital | 2021-05-24 – 2028-08-31 |
| [NCT07155226](https://clinicaltrials.gov/study/NCT07155226) | Study of AZD3632 Monotherapy or in Combination With Anticancer Agents in Participants With Advanced Haematologic Malignancies With KMT2Ar, NPM1m, or O… | Phase 1/2 | Recruiting | 85 | Research Site | 2026-01-09 – 2029-02-15 |
| [NCT07723703](https://clinicaltrials.gov/study/NCT07723703) | Phase 1 Open-label Study of AMX-883 Alone in Participants With AML and High-risk MDS and in Combination in Participants With AML | Phase 1 | Recruiting | 54 | The Christie NHS Foundation Trust - Christie Hospital · University College London Hospitals NHS Foundation Trust - University College Hospital | 2026-09-16 – 2029-04-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-posaconazole-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0502010A0AAABAB | Posaconazole 100mg gastro-resistant tablets | Posaconazole |
| 0502010A0AAACAC | Posaconazole 300mg/16.7ml solution for infusion vials | Posaconazole |
| 0502010A0AAAAAA | Posaconazole 40mg/ml oral suspension | Posaconazole |
| 0502010A0BBABAB | Noxafil 100mg gastro-resistant tablets | Posaconazole |
| 0502010A0BBADAD | Noxafil 300mg/10ml gastro-resistant pdr and solvent for susp | Posaconazole |
| 0502010A0BBACAC | Noxafil 300mg/16.7ml concentrate for inf vials | Posaconazole |
| 0502010A0BBAAAA | Noxafil 40mg/ml oral suspension | Posaconazole |
| 0502010A0AAADAD | Posaconazole 300mg/10ml gast res pdr and solvent for susp SF | Posaconazole |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The code listed appears to be a BNF section/product code (BNF section 5.2.1, triazole antifungals) rather than an MHRA PL number. No NICE-appraised indication data were available.

---

<!-- review:begin uk-lf-20261225-posaconazole-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Posaconazole the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Posaconazole | 4 |
| BNF product | Noxafil | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-posaconazole-1 -->

## Safety Considerations

- **Drug Interactions:** 100 interacting drugs were identified. Those listed with a **Major** level include:
  - Loperamide
  - Triamcinolone
  - Budesonide

  **Moderate** interactions include:
  - Acid suppressants (famotidine, ranitidine, cimetidine, omeprazole, rabeprazole)
  - Corticosteroids (hydrocortisone, dexamethasone, betamethasone)
  - Aprepitant
  - Clarithromycin
  - Saxagliptin
  - Several bowel preparations (bisacodyl, picosulfuric acid, polyethylene glycol)
- **Pregnancy:** Animal studies raise teratogenicity concerns, so caution is warranted in any developmental or congenital indication.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The pneumocystosis prediction is not supported by trial or literature evidence for posaconazole, and the mechanism argues against it because *Pneumocystis* lacks the ergosterol target. The only linked trial tests a different drug. The model score is most likely a class-association artefact.

**To proceed, the following is needed:**
- Mechanism of action data and a mechanistic case for activity against *Pneumocystis*
- Preclinical or in vitro evidence of posaconazole activity in pneumocystosis, compared with trimethoprim-sulfamethoxazole
- Full MHRA authorisation details (PL number, approved indications, SmPC warnings and contraindications)
- A fuller review of drug-interaction management, particularly with corticosteroids and QT-prolonging drugs
- If a lower-risk repurposing direction is wanted, vulvovaginal candidiasis in fluconazole-resistant or non-albicans infection could be studied as a research question, although current evidence is limited to in vitro and animal data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Noxafil (posaconazole) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b073b082-7b57-4423-8c06-4fd4263d6f84) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Fungal infections (e.g. aspergillosis, candidiasis, oral candidiasis, histoplasmosis, fusariosis, mycetoma). The UK authorisation record compiled for this report has no indication text. &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

