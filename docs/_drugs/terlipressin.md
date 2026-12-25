---
layout: default
title: Terlipressin
parent: Model Prediction Only (L5)
nav_order: 608
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-25
monitor_inn: "Terlipressin"
predicted_indications: ["open-angle glaucoma", "primary hereditary glaucoma", "pulmonary hypertension", "kyphoscoliotic heart disease", "esotropia", "glaucoma 1, open angle", "headache disorder"]
description: "Terlipressin: predicted new indication Open-angle glaucoma (evidence level L5). In the UK: 5 NHSBSA BNF presentation codes"
---

# Terlipressin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Terlipressin: Open-angle glaucoma
{: .text-alpha }

## One-Sentence Summary

Terlipressin is a vasopressin analogue (V1 receptor agonist) listed in the UK BNF prescribing codes as an injection. The data compiled for this report do not state its original licensed indication.
The TxGNN model predicts it may be effective for **pulmonary hypertension**, supported by **no registered clinical trials** and **20 publications**, which are mostly small physiological studies, case reports and off-topic papers.

<!-- review:begin uk-lic-20261125-terlipressin-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Terlipressin is a vasopressin analogue (V1 receptor agonist) listed in the BNF and marketed in the UK as an injection." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-terlipressin-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Open-angle glaucoma |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold (research question only) |

**Note on the top-ranked predictions:** The highest-scoring predictions were open-angle glaucoma (0.9978) and primary hereditary glaucoma (0.9977). Both have no trials or literature and no plausible mechanism, so they are not pursued here. Pulmonary hypertension is the highest-ranked prediction with any supporting literature, so it is the focus of this report. The other predictions (kyphoscoliotic heart disease, esotropia, headache disorder, hyperthyroidism, trigeminal autonomic cephalalgia and the remaining glaucoma entries) are model outputs only and are all rated Hold at evidence level L5.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for terlipressin: "Terlipressin is a synthetic vasopressin analogue with twice the selectivity for vasopressin V 1 receptors versus V 2 receptors. Terlipressin acts as both a prodrug for lysine-vasopressin, as well as having pharmacologic activity on its own." ([DailyMed: Terlivaz (terlipressin) prescribing information, Keenova Hospital Products Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3a35b86c-f451-4fac-8499-43019e4da354), label version 2026-10-23; accessed 2026-11-19.) Terlipressin is known to be a vasopressin V1 receptor agonist and a splanchnic vasoconstrictor. It is widely used in cirrhosis-related complications such as variceal bleeding and hepatorenal syndrome.

The link to pulmonary hypertension is plausible but limited. Small haemodynamic studies in cirrhosis with portopulmonary or pulmonary hypertension (PMID 22893473 and 21733953, both 2012) report that terlipressin lowered pulmonary vascular resistance and pulmonary pressures, while systemic pressure rose. This suggests terlipressin acts differently on the pulmonary and systemic circulations. Case reports describe rescue use in neonates with persistent pulmonary hypertension and refractory shock.

This evidence is small, physiological and confined to specific populations. Many of the retrieved papers concern portal hypertension, which is a different disease despite the shared keyword. Safety is also a concern: terlipressin carries a risk of ischaemic and respiratory adverse events and can lower cardiac output (PMID 31841026).

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Of the 20 retrieved publications, the most relevant to pulmonary hypertension are shown below. Papers on portal hypertension, hepatorenal syndrome or other unrelated topics are excluded.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22893473](https://pubmed.ncbi.nlm.nih.gov/22893473/) | 2012 | Cohort (7 patients) | Hepatobiliary & Pancreatic Diseases International | First 2 mg dose in cirrhotic patients with pulmonary hypertension and variceal bleeding or hepatorenal syndrome decreased pulmonary vascular resistance |
| [21733953](https://pubmed.ncbi.nlm.nih.gov/21733953/) | 2012 | Cohort | Angiology | Echo study showing differential effects on pulmonary and systemic haemodynamics in cirrhosis with pulmonary hypertension |
| [18280605](https://pubmed.ncbi.nlm.nih.gov/18280605/) | 2008 | Case report | Journal of Hepatology | Significant reduction in pulmonary arterial pressure after 1 week of terlipressin in portopulmonary hypertension |
| [15259082](https://pubmed.ncbi.nlm.nih.gov/15259082/) | 2004 | Echocardiographic study | World Journal of Gastroenterology | Effect of terlipressin on systolic pulmonary artery pressure in cirrhosis |
| [30971593](https://pubmed.ncbi.nlm.nih.gov/30971593/) | 2019 | Clinical study | Annals of Cardiac Anaesthesia | Terlipressin versus norepinephrine to counter milrinone-induced hypotension in cardiac surgery patients with pulmonary hypertension |
| [32999121](https://pubmed.ncbi.nlm.nih.gov/32999121/) | 2020 | Case report | Indian Pediatrics | Rescue treatment in persistent pulmonary hypertension and refractory shock in a preterm infant |
| [21292065](https://pubmed.ncbi.nlm.nih.gov/21292065/) | 2011 | Case report | Journal of Pediatric Surgery | Rescue therapy for refractory pulmonary hypertension in a neonate with congenital diaphragmatic hernia |
| [19624374](https://pubmed.ncbi.nlm.nih.gov/19624374/) | 2009 | Case series/report | Paediatric Anaesthesia | Role of terlipressin in severe pulmonary hypertension in congenital diaphragmatic hernia |
| [23128058](https://pubmed.ncbi.nlm.nih.gov/23128058/) | 2012 | Case report | Journal of Perinatology | Echocardiographic assessment of terlipressin effects on pulmonary artery pressure in a septic cooled infant |
| [34179513](https://pubmed.ncbi.nlm.nih.gov/34179513/) | 2021 | Systematic review protocol | BMJ Paediatrics Open | Planned review of vasopressin and terlipressin in preterm neonates, including pulmonary hypertension |

---

<!-- review:begin uk-lt-20261225-terlipressin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Terlipressin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01640964](https://clinicaltrials.gov/study/NCT01640964) | An Exploratory Haemodynamic Study in Patients With Compensated Cirrhosis and Portal Hypertension | Phase 2 | Completed | 47 | Novartis Investigative Site | 2013-04 – 2014-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-terlipressin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0605020T0AAAAAA | Terlipressin 1mg inj vials | Terlipressin |
| 0605020T0AAABAB | Terlipressin 1mg/5ml solution for injection vials | Terlipressin |
| 0605020T0BBAAAA | Glypressin 1mg inj vials | Terlipressin |
| 0605020T0BCAAAA | Variquel 1mg inj vials | Terlipressin |
| 0605020T0BCABAB | Variquel 1mg/5ml solution for injection vials | Terlipressin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Each entry carries a BNF classification code rather than a standard PL number, and the indication text is blank.

<!-- review:begin uk-lic-20261124-terlipressin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one entry is available. It carries a BNF classification code rather than a standard PL number, and the indication text is blank." Removed: it described the table above as a single record or a single product, but the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more than one BNF presentation code for this drug, and the table above is generated from that list. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124-terlipressin-1 -->

---

<!-- review:begin uk-lf-20261225-terlipressin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Terlipressin the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 5 |
| Single ingredient or combination | Combination product | 3 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Terlipressin | 2 |
| BNF product | Variquel | 2 |
| BNF product | Glypressin | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-terlipressin-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

The literature compiled for this report raises the following points:
- Terlipressin can lower cardiac output (PMID 31841026).
- Ischaemic and respiratory adverse events, including respiratory failure, are recognised risks. This is particularly relevant in a respiratory or pulmonary vascular disease population.

No drug interaction data were found.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
The pulmonary hypertension signal is biologically plausible, but it rests on small haemodynamic studies, case reports and neonatal rescue use, with no registered trials. The safety profile (respiratory and ischaemic events, reduced cardiac output) is a significant concern. The other nine predictions have no supporting evidence and should not be pursued.

**To proceed, the following is needed:**
- Mechanism of action data and the licensed indication from the SmPC
- Complete safety data (warnings, contraindications, interactions) from the SmPC and BNF
- A systematic review of terlipressin in pulmonary hypertension, separated by subgroup (portopulmonary, neonatal, perioperative)
- A controlled haemodynamic study with defined safety endpoints (cardiac output, respiratory events, ischaemia) before any clinical trial
- Confirmation of route and formulation suitability for the proposed setting

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Terlivaz (terlipressin) prescribing information, Keenova Hospital Products Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3a35b86c-f451-4fac-8499-43019e4da354) |
| 2026-11-24 | Removed: "Only one entry is available." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Terlipressin is a vasopressin analogue (V1 receptor agonist) listed in the BNF and marketed in the UK as an injection." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

