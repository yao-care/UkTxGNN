---
layout: default
title: Orlistat
parent: Model Prediction Only (L5)
nav_order: 464
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Orlistat: predicted new indication Hypervitaminosis (evidence level L5). Approved use: Obesity disorder"
monitor_inn: "Orlistat"
predicted_indications: ["hypervitaminosis"]
---

# Orlistat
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

## Orlistat: From Obesity to Hypervitaminosis
{: .text-alpha }

## One-Sentence Summary

Orlistat is a lipase inhibitor originally used to treat obesity, including monogenic obesity.
The TxGNN model predicts it may be useful for **hypervitaminosis**,
but there are currently **no registered clinical trials** and **no publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Obesity disorder; monogenic obesity (the UK BNF presentation code records hold no indication text) |
| Predicted New Indication | Hypervitaminosis |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-orlistat-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Obesity disorder; monogenic obesity (the UK authorisation record holds no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-orlistat-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for orlistat: "Orlistat is a reversible inhibitor of gastrointestinal lipases. It exerts its therapeutic activity in the lumen of the stomach and small intestine by forming a covalent bond with the active serine residue site of gastric and pancreatic lipases." ([DailyMed: Xenical (orlistat) prescribing information, H2-Pharma LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6240792b-9224-2d10-e053-2a91aa0a2c3e), label version 2026-09-30; accessed 2026-11-19.) From general pharmacology, orlistat inhibits gastric and pancreatic lipases and reduces dietary fat absorption by about 30%.

Fat-soluble vitamins (A, D, E and K) are absorbed together with dietary fat. Orlistat is known to lower their absorption, and this is a recognised adverse effect in obesity treatment. The model's prediction may reflect this: in theory, reducing fat-soluble vitamin uptake could help in hypervitaminosis A or D.

This reasoning has important limits:
- The high TxGNN score is a computational prediction only and has not been tested clinically.
- The proposed benefit is the reverse of a known drug-related harm, and its safety and efficacy in this setting are unproven.
- Hypervitaminosis is usually managed by stopping the vitamin source, so the unmet need for a drug is unclear.
- Orlistat could cause deficiency of other fat-soluble vitamins and steatorrhoea.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-orlistat-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Orlistat as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00156897](https://clinicaltrials.gov/study/NCT00156897) | Efficacy and Safety of ATL-962 in Obese Diabetics | Phase 2 | Completed | 600 | Aberdeen Royal Infirmary · Royal United Hospital · Clinical Research Centre Edgbaston and 10 more site(s) | 2004-12 – 2005-10 |
| [NCT00422058](https://clinicaltrials.gov/study/NCT00422058) | The Effect of Liraglutide on Body Weight in Obese Subjects Without Diabetes | Phase 2 | Completed | 564 | Novo Nordisk Investigational Site | 2007-01-10 – 2009-04-30 |
| [NCT01550926](https://clinicaltrials.gov/study/NCT01550926) | A Study to Assess the Pharmacologic Equivalence of Two Orlistat Dosage Forms | Phase 1 | Completed | 48 | MDS Pharma Services | 2009-02 – 2009-03 |
| [NCT00292799](https://clinicaltrials.gov/study/NCT00292799) | An RCT of Metformin Vs Orlistat in Obese Anovulatory Women | N/A | Completed | 36 | Sheffield Teaching Hospitals NHS Trust, Jessop Wing | 2006-02 – 2008-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-orlistat-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0405010P0AAAAAA | Orlistat 120mg capsules | Orlistat |
| 0405010P0AAACAC | Orlistat 27mg chewable tablets | Orlistat |
| 0405010P0AAABAB | Orlistat 60mg capsules | Orlistat |
| 0405010P0BCABAC | Alli 27mg chewable tablets | Orlistat |
| 0405010P0BCAAAB | Alli 60mg capsules | Orlistat |
| 0405010P0BDAAAA | Beacita 120mg capsules | Orlistat |
| 0405010P0BEAAAB | Orlos 60mg capsules | Orlistat |
| 0405010P0BBAAAA | Xenical 120mg capsules | Orlistat |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

BNF chapter 4.5 (obesity) is the usual classification for orlistat, and the record above corresponds to this code. The compiled data hold no indication text or NICE appraisal information for this product.

<!-- review:begin uk-lf-20261225-orlistat-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Orlistat the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 8 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Orlistat | 3 |
| BNF product | Alli | 2 |
| BNF product | Beacita | 1 |
| BNF product | Orlos | 1 |
| BNF product | Xenical | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-orlistat-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (these come from model graph edges, not from product label text): liver failure, primary hyperoxaluria, anorexia nervosa, bulimia nervosa, vitamin deficiency disorder, cholestasis, benign recurrent intrahepatic cholestasis, familial intrahepatic cholestasis, and drug-induced liver injury. The vitamin deficiency disorder signal is particularly relevant to the proposed use.
- **Drug Interactions**: 100 interactions are recorded. Examples among those listed:
  - Moderate: abacavir, lamivudine, emtricitabine, atazanavir, acarbose, albiglutide, alogliptin, canagliflozin, metformin, chlorpropamide, amiodarone, cannabidiol, asparaginase products, brentuximab vedotin, calaspargase pegol, clofarabine.
  - Minor: cholecalciferol, calcifediol, calcitriol.

Warnings and contraindications from the product label were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no clinical or published support (evidence level L5). Its mechanistic basis is the inverse of a known adverse effect, and the clinical need is unclear because hypervitaminosis is normally managed by removing the vitamin source.

**To proceed, the following is needed:**
- Product label (SmPC) warnings and contraindications, which are currently missing and block safety screening
- Mechanism of action data
- Authorisation details (PL number, dosage form, approved indication) for the UK record
- A literature review and trial search for orlistat in hypervitaminosis, including any case reports
- A clinical rationale showing an unmet need beyond stopping the vitamin source, plus a safety assessment of fat-soluble vitamin depletion and interaction risks

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not included in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xenical (orlistat) prescribing information, H2-Pharma LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6240792b-9224-2d10-e053-2a91aa0a2c3e) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Obesity disorder; monogenic obesity (the UK authorisation record holds no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

