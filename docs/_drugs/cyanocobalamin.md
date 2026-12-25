---
layout: default
title: Cyanocobalamin
parent: Model Prediction Only (L5)
nav_order: 192
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Cyanocobalamin: predicted new indication Biotin metabolic disease (evidence level L5). Approved use: Vitamin B12 deficiency…"
monitor_inn: "Cyanocobalamin"
predicted_indications: ["biotin metabolic disease"]
---

# Cyanocobalamin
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

## Cyanocobalamin: From Vitamin B12 Deficiency to Biotin Metabolic Disease
{: .text-alpha }

## One-Sentence Summary

Cyanocobalamin (vitamin B12) is originally used to treat vitamin B12 deficiency and related anaemias, including pernicious anaemia.
The TxGNN model predicts it may be relevant to **biotin metabolic disease**, but this is a model prediction only: **no clinical trials** and only **1 publication** (a general review of vitamin production, not a clinical study) were found.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Vitamin B12 deficiency, pernicious anaemia and other deficiency anaemias (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Biotin metabolic disease |
| TxGNN Prediction Score | 0.9960 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (37 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 37 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-cyanocobalamin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Vitamin B12 deficiency, pernicious anaemia and other deficiency anaemias (the UK authorisation record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-cyanocobalamin-1 -->

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for cyanocobalamin: "CLINICAL PHAMRACOLOGY Vitamin B12 is essential to growth, cell reproduction, hematopoiesis, and nucleoprotein and myelin synthesis." ([DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d), label version 2025-12-08; accessed 2026-11-19.) From general pharmacology, cyanocobalamin is a cofactor for methionine synthase and methylmalonyl-CoA mutase. Biotin is a cofactor for carboxylases such as propionyl-CoA carboxylase. Both pathways feed into propionate and methylmalonate metabolism, so a plausible but unverified link may exist through shared organic acid metabolism.

However, the link is weak. Biotin-responsive disorders, such as biotinidase deficiency and holocarboxylase synthetase deficiency, are treated with biotin, not vitamin B12. The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No direct mechanistic link between cyanocobalamin and biotin metabolism is established in the data supplied.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1368195](https://pubmed.ncbi.nlm.nih.gov/1368195/) | 1992 | Review | Journal of Chemical Technology and Biotechnology | Overview of biotechnological production of vitamins, coenzymes and related biochemicals. It does not address treating biotin metabolic disease with cyanocobalamin. |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901020D0AAAJAJ | Cyanocobalamin 100microgram tablets | Cyanocobalamin |
| 0901020D0AAAHAH | Cyanocobalamin 1mg modified-release tablets | Cyanocobalamin |
| 0901020D0AAAIAI | Cyanocobalamin 1mg sublingual tablets sugar free | Cyanocobalamin |
| 0901020D0AAAFAF | Cyanocobalamin 1mg tablets | Cyanocobalamin |
| 0901020D0AAADAD | Cyanocobalamin 1mg/1ml solution for injection ampoules | Cyanocobalamin |
| 0901020D0AAAGAG | Cyanocobalamin 35micrograms/5ml oral solution | Cyanocobalamin |
| 0901020D0AAAKAK | Cyanocobalamin 500microgram tablets | Cyanocobalamin |
| 0901020D0AAAEAE | Cyanocobalamin 50microgram tablets | Cyanocobalamin |
| 0901020D0BQADAJ | ActivB12 100microgram tablets | Cyanocobalamin |
| 0901020D0BQABAH | ActivB12 1mg modified-release tablets | Cyanocobalamin |
| 0901020D0BQAAAF | ActivB12 1mg tablets | Cyanocobalamin |
| 0901020D0BQACAE | ActivB12 50microgram tablets | Cyanocobalamin |
| 0901020D0BMAAAK | Acyanocomin 500microgram tablets | Cyanocobalamin |
| 0901020D0BDAAAF | Behepan 1mg tablets | Cyanocobalamin |
| 0901020D0BKADAJ | CyanocoB12 100microgram tablets | Cyanocobalamin |
| 0901020D0BKAAAH | CyanocoB12 1mg modified-release tablets | Cyanocobalamin |
| 0901020D0BKABAF | CyanocoB12 1mg tablets | Cyanocobalamin |
| 0901020D0BKAEAK | CyanocoB12 500microgram tablets | Cyanocobalamin |
| 0901020D0BKACAE | CyanocoB12 50microgram tablets | Cyanocobalamin |
| 0901020D0BIADAJ | CyanocoMinn 100microgram tablets | Cyanocobalamin |

Showing 20 of 37 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is a BNF-style code rather than an MHRA PL number, so the MHRA record should be checked directly.

<!-- review:begin uk-lic-20261106-cyanocobalamin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient product is recorded, and it is currently valid. The identifier shown is a BNF-style code rather than an MHRA PL number, so the MHRA record should be checked directly." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-cyanocobalamin-1 -->

---

<!-- review:begin uk-lf-20261225-cyanocobalamin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Cyanocobalamin the data hold 37 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 37 |
| Single ingredient or combination | Combination product | 29 |
| Single ingredient or combination | Single ingredient | 8 |
| BNF product | Cyanocobalamin | 8 |
| BNF product | CyanocoB12 | 5 |
| BNF product | ActivB12 | 4 |
| BNF product | CyanocoMinn | 4 |
| BNF product | SunVit Pro Vitamin B12 | 3 |
| BNF product | Cytacon | 2 |
| BNF product | 10 further value(s) | 11 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 37 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-cyanocobalamin-1 -->

## Safety Considerations

**Drug interactions:** The data compiled for this report lists 100 potential interactions. The 20 shown are mostly of minor severity or unclassified.

- **Minor:** acid-suppressing drugs (famotidine, ranitidine, cimetidine, nizatidine, omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole, rabeprazole) and potassium chloride. These are generally linked to reduced B12 absorption.
- **Severity not classified:** metformin, glimepiride, acarbose, rosiglitazone, mesalazine, doxycycline, sucralfate and morphine.

Please refer to the SmPC and BNF for warnings and contraindications, as label-based data were not available. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no registered trials, no relevant clinical literature and no established mechanistic link. Established treatment for biotin-related disorders is biotin itself.

**To proceed, the following is needed:**
- Mechanism of action data for cyanocobalamin, to test any link to biotin-dependent pathways
- Targeted literature review on vitamin B12 in biotinidase and holocarboxylase synthetase deficiency, and in organic acid disorders
- Label warnings and contraindications from the SmPC and BNF
- Confirmation of the MHRA authorisation number and approved indication for the listed product
- Preclinical or biochemical evidence before any clinical study is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient product is recorded, and it is currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Vitamin B12 deficiency, pernicious anaemia and other deficiency anaemias (the UK authorisation record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 37 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

