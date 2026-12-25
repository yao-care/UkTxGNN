---
layout: default
title: Glucagon
parent: Model Prediction Only (L5)
nav_order: 316
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Glucagon: predicted new indication Irritable bowel syndrome (evidence level L5). Approved use: Not stated in the UK BNF prescribing code data compiled for this report"
monitor_inn: "Glucagon"
predicted_indications: ["irritable bowel syndrome"]
---

# Glucagon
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

## Glucagon: From Hypoglycaemia Management to Irritable Bowel Syndrome
{: .text-alpha }

## One-Sentence Summary

Glucagon is a pancreatic peptide hormone, listed in the UK BNF prescribing codes as injections (powder-plus-diluent kits, vials and pre-filled devices). The TxGNN model predicts it may be effective for **irritable bowel syndrome (IBS)**. However, the supporting evidence is indirect: **2 clinical trials** and **20 publications** were identified, but the trials tested GLP-1 analogues rather than glucagon.

<!-- review:begin uk-lic-20261124b-glucagon-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Glucagon is a pancreatic peptide hormone, supplied in the UK as an injection (powder plus diluent)." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-glucagon-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF prescribing code data compiled for this report |
| Predicted New Indication | Irritable bowel syndrome |
| TxGNN Prediction Score | 0.9924 |
| Evidence Level | L5 (model prediction only; no study has tested glucagon in IBS) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-glucagon-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the UK licence data compiled for this report" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-glucagon-2 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for glucagon: "Glucagon increases blood glucose concentration by activating hepatic glucagon receptors, thereby stimulating glycogen breakdown and release of glucose from the liver. Hepatic stores of glycogen are necessary for glucagon to produce an antihypoglycemic effect." ([DailyMed: glucagon prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e4be1c0e-0fe6-45a0-9229-5cde98434b84), label version 2020-09-16; accessed 2026-11-19.) Glucagon acts on the glucagon receptor (GCGR) and is used clinically to raise blood glucose and, during gastrointestinal procedures, as an antispasmodic that relaxes gut smooth muscle.

A plausible but indirect link to IBS exists. Glucagon and GLP-1 come from the same proglucagon precursor, and both influence gut motility. GLP-1 and its analogue ROSE-010 have been reported to slow gastrointestinal motility and reduce pain during IBS attacks.

This link has an important limit: GLP-1 acts through a different receptor (GLP-1R) from glucagon (GCGR). Findings from GLP-1 studies cannot be directly extrapolated to glucagon, and no trial has tested glucagon in IBS patients. The high TxGNN score reflects network-based association, not clinical proof.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01056107](https://clinicaltrials.gov/study/NCT01056107) | Phase 1/2 | Completed | 52 | ROSE-010 (a GLP-1 analogue) and GI motor function in women with constipation-predominant IBS. Relevant population, but not glucagon. |
| [NCT02731664](https://clinicaltrials.gov/study/NCT02731664) | Phase 1 | Completed | 12 | Native GLP-1 versus ROSE-010 on upper GI motility in humans, with supplementary in vitro work. Not an IBS population and not glucagon. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40134805](https://pubmed.ncbi.nlm.nih.gov/40134805/) | 2025 | Systematic review / meta-analysis | Front Endocrinol | GLP-1 receptor agonists and IBS; GLP-1 and ROSE-010 reduce GI motility in IBS patients |
| [35234561](https://pubmed.ncbi.nlm.nih.gov/35234561/) | 2022 | Cross-analysis of clinical study data | Scand J Gastroenterol | ROSE-010 reduced pain during IBS attacks; exploratory analysis to identify suitable subpopulations |
| [30444291](https://pubmed.ncbi.nlm.nih.gov/30444291/) | 2019 | Review | Exp Physiol | Role of GLP-1 and L-cells in IBS pathophysiology |
| [40697433](https://pubmed.ncbi.nlm.nih.gov/40697433/) | 2025 | Cohort | Ann Gastroenterol | Prescription and discontinuation patterns of GLP-1 receptor agonists in IBS patients |
| [38997662](https://pubmed.ncbi.nlm.nih.gov/38997662/) | 2024 | Systematic review | J Headache Pain | GLP-1 receptor agonists in headache and pain disorders |
| [25427821](https://pubmed.ncbi.nlm.nih.gov/25427821/) | 2015 | Review | Adv Exp Med Biol | Aerosolised GLP-1 for diabetes and IBS |
| [26765585](https://pubmed.ncbi.nlm.nih.gov/26765585/) | 2016 | Review | Expert Opin Investig Drugs | Investigational drugs for constipation-predominant IBS |
| [40880735](https://pubmed.ncbi.nlm.nih.gov/40880735/) | 2025 | Clinical study | Front Nutr | Circulating GLP-1 rose after a low FODMAP diet in IBS patients |
| [30023410](https://pubmed.ncbi.nlm.nih.gov/30023410/) | 2018 | Review | Cell Mol Gastroenterol Hepatol | Brain-gut-microbiome axis interactions |
| [41974246](https://pubmed.ncbi.nlm.nih.gov/41974246/) | 2026 | Review | Clin Gastroenterol Hepatol | Care gaps in IBS and future therapies targeting visceral afferents |

Almost all of these publications concern GLP-1 or general IBS biology; none evaluates glucagon itself as an IBS treatment.

---

<!-- review:begin uk-lt-20261225-glucagon-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Glucagon as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04307797](https://clinicaltrials.gov/study/NCT04307797) | Effect of Glucagon and Glucagon-like Peptide-1 Co-agonism on Cardiac Function and Metabolism in Overweight Participants with Type 2 Diabetes | Phase 4 | Completed | 10 | Cambridge University Hospitals NHS Foundation Trust and The University of Cambridge | 2022-01-18 – 2022-10-07 |
| [NCT00105352](https://clinicaltrials.gov/study/NCT00105352) | Improving Metabolic Assessments in Type 1 Diabetes Mellitus Clinical Trials | N/A | Completed | 120 | University of Bristol | 2004-11 – 2005-11 |
| [NCT00745186](https://clinicaltrials.gov/study/NCT00745186) | Pharmacokinetics (PK) and Pharmacodynamics (PD) of Mayne Glucagon for Injection Compared With Glucagen® (Novo Nordisk) in Healthy Volunteers | Phase 1 | Completed | 28 | Charles River Laboratories | 2007-08 – 2008-03 |
| [NCT03835013](https://clinicaltrials.gov/study/NCT03835013) | Haemodynamic Effects of GLP-1 and Glucagon in Healthy Male Volunteers | N/A | Completed | 26 | Addenbrooke's Hospital | 2019-02-11 – 2021-11-01 |
| [NCT01935791](https://clinicaltrials.gov/study/NCT01935791) | Investigating Brown Adipose Tissue Activation in Humans | N/A | Completed | 11 | Imperial College London | 2013-07 – 2018-11-05 |
| [NCT02129179](https://clinicaltrials.gov/study/NCT02129179) | The Effect of Glucagon-Like Peptide-1 (GLP-1) on Pulmonary Vascular Resistance (PVR) in Patients With Heart Failure | Phase 1 | Completed | 10 | Papworth Hospital NHS Foundation Trust | 2014-06 – 2016-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-glucagon-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0601040H0AAAEAE | Glucagon 1mg inj vials | Glucagon |
| 0601040H0AAAFAF | Glucagon 1mg/0.2ml inj pre-filled disposable devices | Glucagon |
| 0601040H0AAAGAG | Glucagon 500micrograms/0.1ml inj pf disposable devices | Glucagon |
| 0601040H0BDAAAE | GlucaGen Hypokit 1mg inj | Glucagon |
| 0601040H0BDABAE | GlucaGen Hypokit 1mg inj (Imported) | Glucagon |
| 0601040H0BEAAAF | Ogluo 1mg/0.2ml solution for injection pre-filled pens | Glucagon |
| 0601040H0BEABAG | Ogluo 500micrograms/0.1ml inj pre-filled pens | Glucagon |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

This is a single valid, single-ingredient product. The BNF section reference implied by the product code (0601, drugs used in diabetes) is consistent with glucagon's use in severe hypoglycaemia.

---

<!-- review:begin uk-lf-20261225-glucagon-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Glucagon the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 7 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Glucagon | 3 |
| BNF product | Glucagen | 2 |
| BNF product | Ogluo | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-glucagon-1 -->

## Safety Considerations

- **Drug Interactions:** 25 interactions were identified; the 20 listed in the data are all classed as **Minor**. They are mainly with beta-blockers (for example atenolol, bisoprolol, carvedilol, metoprolol, propranolol, sotalol, labetalol, nadolol, pindolol, esmolol, and ophthalmic timolol, betaxolol, carteolol, levobunolol and metipranolol) and with **warfarin**.

Warning and contraindication text from the label was not available in the data compiled. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but the evidence is indirect. The trials and most publications concern GLP-1 analogues acting on a different receptor, and no study has tested glucagon in IBS. The evidence level is therefore L5, and label safety data is incomplete.

**To proceed, the following is needed:**
- Mechanistic evidence on whether glucagon (GCGR) signalling affects gut motility or visceral pain in IBS
- Any direct clinical or well-designed preclinical study of glucagon in IBS
- The glucagon mechanism of action and the UK licensed indication text
- Label warnings and contraindications from the SmPC and BNF, to allow safety screening
- An assessment of route and dosing feasibility, as the current product is an injection and chronic IBS use would need a different approach

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data for glucagon is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: glucagon prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e4be1c0e-0fe6-45a0-9229-5cde98434b84) |
| 2026-11-24 | Corrected: "Glucagon is a pancreatic peptide hormone, supplied in the UK as an injection (powder plus diluent)." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved use: Not stated in the UK licence data compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the UK licence data compiled for this report &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

