---
layout: default
title: Ethanol
parent: Model Prediction Only (L5)
nav_order: 261
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Ethanol: predicted new indication Migraine disorder (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Ethanol"
predicted_indications: ["migraine disorder", "migraine with brainstem aura"]
---

# Ethanol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Ethanol: From No Recorded Original Indication to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

> Ethanol is a long-established agent, but no approved indication text is available in the data compiled for this report.
> The TxGNN model predicts it may be relevant to **migraine disorder**, but there are **no clinical trials** and the retrieved literature mainly describes ethanol as a migraine **trigger**, not a treatment.
> This prediction should be regarded as unsupported as a repurposing opportunity.

<!-- review:begin uk-lic-20261106-ethanol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "> Ethanol is a long-established agent with one UK marketing authorisation on record, but no approved indication text is available in the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ethanol-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9929 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available for ethanol, and no original indication is recorded, so the link between an existing use and migraine cannot be established from the data compiled.

The high TxGNN score (0.9929) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence of therapeutic benefit. The supporting literature points in the harmful direction:

- Ethanol-derived acetaldehyde acts through the CGRP receptor and TRPA1 in Schwann cells to evoke periorbital mechanical allodynia in mice (PMID 37101198).
- Opening of ATP-sensitive potassium channels activates meningeal nociceptors, a proposed route to migraine headache (PMID 40785517).
- Genetic association studies (alcohol dehydrogenase genotype, GABA receptor polymorphisms) link alcohol metabolism and GABAergic signalling to migraine susceptibility, not to treatment response.

Alcohol is widely regarded as a migraine trigger. The prediction should therefore not be read as support for repurposing. A second predicted indication, migraine with brainstem aura (score 0.9914), has the same weaknesses: no trials and no ethanol-specific therapeutic evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

None of the publications below reports ethanol as a treatment for migraine. Several describe other compounds or are keyword-matching artefacts.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36373782](https://pubmed.ncbi.nlm.nih.gov/36373782/) | 2022 | Review | Headache | Reviews the complex relationship between alcohol and migraine |
| [37101198](https://pubmed.ncbi.nlm.nih.gov/37101198/) | 2023 | Preclinical | J Biomed Sci | Acetaldehyde, via CGRP receptor and TRPA1, mediates ethanol-evoked allodynia in mice, relevant to migraine triggering |
| [40785517](https://pubmed.ncbi.nlm.nih.gov/40785517/) | 2025 | Preclinical | Cephalalgia | KATP channel opening activates meningeal nociceptors; implications for migraine origin |
| [19486361](https://pubmed.ncbi.nlm.nih.gov/19486361/) | 2010 | Genetic association | Headache | Alcohol dehydrogenase 2 genotype and migraine risk |
| [35063053](https://pubmed.ncbi.nlm.nih.gov/35063053/) | 2022 | Cohort | Aerosp Med Hum Perform | Migraine history and outcomes in military pilots |
| [29299688](https://pubmed.ncbi.nlm.nih.gov/29299688/) | 2018 | Genetic association | J Neural Transm | GABA receptor gene polymorphisms and migraine risk |
| [19222595](https://pubmed.ncbi.nlm.nih.gov/19222595/) | 2009 | RCT (different drug: carisbamate) | Headache | Dose-response of carisbamate for migraine prevention; not ethanol |
| [20456191](https://pubmed.ncbi.nlm.nih.gov/20456191/) | 2010 | RCT (different intervention: menthol) | Int J Clin Pract | Topical menthol 10% for acute migraine; not ethanol |
| [30177906](https://pubmed.ncbi.nlm.nih.gov/30177906/) | 2018 | Pilot study (different compound: palmitoylethanolamide) | Front Neurol | Add-on palmitoylethanolamide in migraine with aura; not ethanol |
| [42153521](https://pubmed.ncbi.nlm.nih.gov/42153521/) | 2026 | Scoping review | Drug Alcohol Rev | CGRP signalling in alcohol use disorders |

---

<!-- review:begin uk-lt-20261225-ethanol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ethanol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03404947](https://clinicaltrials.gov/study/NCT03404947) | Substrate Metabolism During Exercise Following Ingestion of Ethanol | N/A | Completed | 8 | University of Bath | 2017-11-13 – 2018-06-29 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ethanol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 190100000AAABAB | Ethanol 100% solution for injection 2ml ampoules | Other alcohol, wine and spirit preparations |
| 190100000AAAAAA | Ethanol 100% solution for injection 5ml ampoules | Other alcohol, wine and spirit preparations |
| 190100000AAAIAI | Ethanol 70% duty paid | Other alcohol, wine and spirit preparations |
| 190100000AAAEAE | Ethanol 90% excluding rebate | Other alcohol, wine and spirit preparations |
| 190100000AAADAD | Ethanol 90% including duty | Other alcohol, wine and spirit preparations |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-ethanol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ethanol the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Other Drugs and Preparations | 5 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Generic compound preparation BNF 1901000 | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ethanol-1 -->

## Safety Considerations

**Drug Interactions** (100 interactions recorded; selected examples shown):

- **Major:** eluxadoline
- **Moderate:** acarbose, albiglutide, acetohexamide, alogliptin, acetylsalicylic acid, atropine, bupropion, canagliflozin, chlorpropamide, dapagliflozin, dicyclomine, dronabinol, dulaglutide, empagliflozin
- **Minor:** doxycycline, cimetidine

Many of the moderate interactions involve antidiabetic agents, which is relevant to glycaemic control.

Please refer to the SmPC and BNF for warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is high, but there are no clinical trials, and the literature indicates ethanol is a migraine trigger rather than a treatment. Evidence is at L5 (model prediction only).

**To proceed, the following is needed:**
- Clarification of the approved indication(s) and dosage form for the UK products
- Mechanism of action data
- Warnings and contraindications from the SmPC and BNF
- Any credible clinical or mechanistic evidence of therapeutic benefit in migraine, as opposed to trigger effects

<!-- review:begin uk-lic-20261124c-ethanol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Clarification of the approved indication(s) and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ethanol-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "with one UK marketing authorisation on record" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Clarification of the approved indication(s) and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

