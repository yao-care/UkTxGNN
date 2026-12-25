---
layout: default
title: Fenofibrate
parent: Model Prediction Only (L5)
nav_order: 282
evidence_level: L5
indication_count: 1
monitor_inn: "Fenofibrate"
predicted_indications: ["cholesterol-ester transfer protein deficiency"]
last_modified_at: 2026-11-20
description: "Fenofibrate: predicted new indication Cholesterol-ester transfer protein deficiency (evidence level L5). Approved use: Hypertriglyceridaemia, hyperlipidaemia, familial hyperlipidaemia…"
---

# Fenofibrate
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

## Fenofibrate: From Hypertriglyceridaemia to Cholesterol-Ester Transfer Protein Deficiency
{: .text-alpha }

## One-Sentence Summary

Fenofibrate is a lipid-lowering drug used for hypertriglyceridaemia and related hyperlipidaemias.
The TxGNN model predicts it may be relevant to **cholesterol-ester transfer protein (CETP) deficiency**, but the supporting evidence is limited to **0 clinical trials** and **3 preclinical or mechanistic publications**, none of which studies the disease directly.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertriglyceridaemia, hyperlipidaemia, familial hyperlipidaemia, hypoalphalipoproteinaemia (relations recorded in the knowledge graph; the licence text in the data compiled for this report is empty) |
| Predicted New Indication | Cholesterol-ester transfer protein deficiency |
| TxGNN Prediction Score | 0.9961 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (15 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 15 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fenofibrate: "The active moiety of Antara is fenofibric acid. The pharmacological effects of fenofibric acid in both animals and humans have been studied through oral administration of fenofibrate. The lipid-modifying effects of fenofibric acid seen in clinical practice have been explained in vivo in transgenic mice and in vitro in human hepatocyte cultures by the activation of PPAR alpha receptor." ([DailyMed: Antara (fenofibrate) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=24790a18-0291-4b88-a724-acac43b616ce), label version 2025-10-01; accessed 2026-11-19.) Fenofibrate is generally known as a PPARα agonist, and the mechanistic link described here is drawn from the supporting literature. In mice, fenofibrate raises HDL cholesterol and lowers triglycerides, partly by increasing apoA-I/apoA-II expression and inducing the phospholipid transfer protein (PLTP) gene, which enlarges HDL particles.

CETP deficiency is characterised by markedly raised HDL cholesterol and altered reverse cholesterol transport. Fenofibrate acts on overlapping lipoprotein pathways (HDL remodelling, PLTP induction, and, in preclinical models, combined CETP inhibition with PPARα agonism). However, the link is indirect and biologically ambiguous. CETP deficiency is already a high-HDL state, so there is no clear therapeutic reason to raise HDL further.

The high TxGNN score probably reflects network proximity of lipid-metabolism genes rather than a validated treatment opportunity.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20332533](https://pubmed.ncbi.nlm.nih.gov/20332533/) | 2010 | Preclinical | J Cardiovasc Pharmacol Ther | In human ApoB100/CETP transgenic mice, CETP inhibition (torcetrapib) and PPARα agonism (fenofibrate) were studied for effects on lipid profiles, including HDL and LDL cholesterol |
| [11342537](https://pubmed.ncbi.nlm.nih.gov/11342537/) | 2001 | Preclinical | J Biol Chem | Fenofibrate induced the PLTP gene, accounting for the enlarged, cholesteryl ester-rich HDL seen in treated mice |
| [30271349](https://pubmed.ncbi.nlm.nih.gov/30271349/) | 2018 | Preclinical / mechanistic | Front Physiol | Plasma HDL cholesterol did not correlate with faecal cholesterol excretion or cholesterol efflux capacity, suggesting HDL function matters more than HDL level |

None of these studies addresses CETP deficiency in patients.

<!-- review:begin uk-lic-20261106-fenofibrate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The list contains one single-ingredient authorisation." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-fenofibrate-1 -->

---

<!-- review:begin uk-lt-20261225-fenofibrate-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fenofibrate as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03439345](https://clinicaltrials.gov/study/NCT03439345) | Lowering Events in Non-proliferative Retinopathy in Scotland | Phase 4 | Completed | 1151 | NHS Grampian · NHS Lanarkshire · NHS Ayrshire and Arran and 8 more site(s) | 2018-07-23 – 2024-02-16 |
| [NCT02642159](https://clinicaltrials.gov/study/NCT02642159) | Efficacy and Safety of Alirocumab Versus Usual Care on Top of Maximally Tolerated Statin Therapy in Patients With Type 2 Diabetes and Mixed Dyslipidem… | Phase 4 | Completed | 413 | Investigational Site Number 826104 · Investigational Site Number 826106 · Investigational Site Number 826105 and 3 more site(s) | 2016-03-15 – 2017-05-15 |
| [NCT01320345](https://clinicaltrials.gov/study/NCT01320345) | The Fenofibrate And Microvascular Events in Type 1 Diabetes Eye. | Phase 3 | Active Not Recruiting | 412 | Belfast Health and Social Care Trust | 2016-11-03 – 2026-12 |
| [NCT00349128](https://clinicaltrials.gov/study/NCT00349128) | Fenofibrate in Dyslipidemia and Metformin-Controlled Diabetes | Phase 2/3 | Completed | 382 | Site 35 · Site 21 · Site 14 and 32 more site(s) | 2004-01 |
| [NCT00683176](https://clinicaltrials.gov/study/NCT00683176) | Effect of Choline Fenofibrate (SLV348) on Macular Edema | Phase 2 | Completed | 110 | Site Reference ID/Investigator# 54271 | 2008-09 – 2011-03 |
| [NCT04907084](https://clinicaltrials.gov/study/NCT04907084) | Serine and Fenofibrate Study in Patients With MacTel Type 2 | Phase 2 | Completed | 89 | Moorfields Eye Hospital | 2022-04-07 – 2024-09-30 |
| [NCT05256758](https://clinicaltrials.gov/study/NCT05256758) | Oxford - Fibrates in Aortic Stenosis | N/A | Unknown | 67 | OUH NHS trust | 2019-05-29 – 2022-03-31 |
| [NCT01109758](https://clinicaltrials.gov/study/NCT01109758) | Effects of Fenofibrate on Gene Expression in Healthy Volunteers | Phase 1 | Completed | 26 | Site 1 | 2008-03 – 2008-08 |
| [NCT00543647](https://clinicaltrials.gov/study/NCT00543647) | Effect of Fenofibrate on Kidney Function: a Six-week Randomized Cross-over Trial in Healthy People | Phase 1 | Completed | 24 | Site 1 | 2002-08 – 2003-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-fenofibrate-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0212000P0AAAGAG | Fenofibrate 160mg/5ml oral solution | Fenofibrate |
| 0212000P0AAAFAF | Fenofibrate 200mg capsules | Fenofibrate |
| 0212000P0AAAEAE | Fenofibrate micronised 160mg tablets | Fenofibrate |
| 0212000P0AAABAB | Fenofibrate micronised 200mg capsules | Fenofibrate |
| 0212000P0AAADAD | Fenofibrate micronised 267mg capsules | Fenofibrate |
| 0212000P0AAACAC | Fenofibrate micronised 67mg capsules | Fenofibrate |
| 0212000AJBBAAAA | Cholib 145mg/20mg tablets | Fenofibrate/simvastatin |
| 0212000AJBBABAB | Cholib 145mg/40mg tablets | Fenofibrate/simvastatin |
| 0212000AJAAAAAA | Fenofibrate 145mg / Simvastatin 20mg tablets | Fenofibrate/simvastatin |
| 0212000AJAAABAB | Fenofibrate 145mg / Simvastatin 40mg tablets | Fenofibrate/simvastatin |
| 0212000P0BDAAAF | Fenogal 200mg capsules | Fenofibrate |
| 0212000P0BBABAB | Lipantil Micro 200 capsules | Fenofibrate |
| 0212000P0BBADAD | Lipantil Micro 267 capsules | Fenofibrate |
| 0212000P0BBACAC | Lipantil Micro 67 capsules | Fenofibrate |
| 0212000P0BCAAAE | Supralip 160mg tablets | Fenofibrate |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-fenofibrate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Fenofibrate the data hold 15 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 15 |
| Single ingredient or combination | Combination product | 9 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Fenofibrate | 6 |
| BNF product | Lipantil | 3 |
| BNF product | Cholib | 2 |
| BNF product | Fenofibrate/simvastatin | 2 |
| BNF product | Fenogal | 1 |
| BNF product | Supralip | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 15 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-fenofibrate-1 -->

## Safety Considerations

- **Contraindications recorded in the knowledge graph (not label text):** liver failure and liver disease, pancreatitis, gallbladder disease and cholelithiasis, myopathy and rhabdomyolysis, thrombocytopenia, anaemia, impaired renal function, and leukopenia, agranulocytosis and neutropenia (including congenital forms).
- **Drug interactions:** the interaction screen returned 100 records. The entries listed are all Moderate severity: sulfonylureas (acetohexamide, chlorpropamide, glimepiride, glipizide, glyburide), many insulin preparations, chenodeoxycholic acid and esomeprazole. Glucose-lowering therapy warrants attention when co-prescribed.

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication studies fenofibrate in CETP deficiency itself, so the evidence level is L5. The mechanistic link is indirect, and raising HDL further in a condition that already has high HDL has no clear therapeutic basis.

**To proceed, the following is needed:**
- A clear clinical rationale showing that fenofibrate would benefit people with CETP deficiency, beyond HDL modulation
- Disease-specific preclinical or clinical studies in CETP deficiency
- Mechanism of action data and the licence indication and warning text from the SmPC
- A safety review of the contraindications and interactions above for this population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The list contains one single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Antara (fenofibrate) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=24790a18-0291-4b88-a724-acac43b616ce) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 15 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

