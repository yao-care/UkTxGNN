---
layout: default
title: Etonogestrel
parent: Model Prediction Only (L5)
nav_order: 266
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Etonogestrel: predicted new indication amenorrhea (disease) (evidence level L5). Approved use: Not stated in the data compiled for this report (implant product…"
monitor_inn: "Etonogestrel"
predicted_indications: ["amenorrhea (disease)", "breast fibrocystic disease", "blunt duct adenosis of breast", "apocrine adenosis of breast", "benign mammary dysplasia"]
---

# Etonogestrel
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Etonogestrel: From Contraception to Amenorrhea (disease)
{: .text-alpha }

## One-Sentence Summary

Etonogestrel is a progestin, listed in the UK BNF prescribing codes as a 68 mg subdermal implant and, with ethinylestradiol, as a vaginal delivery system. The TxGNN model predicts it may be effective for **amenorrhoea**, but there are **no registered clinical trials** and **no relevant publications** supporting this prediction. The only linked paper concerns a different drug in COVID-19, so this is a model prediction only.

<!-- review:begin uk-lic-20261124b-etonogestrel-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Etonogestrel is a progestin, marketed in the UK as a 68 mg subdermal implant." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-etonogestrel-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (implant product, 68 mg) |
| Predicted New Indication | Amenorrhoea |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for etonogestrel: "The contraceptive effect of NEXPLANON is achieved by suppression of ovulation, increased viscosity of the cervical mucus, and alterations in the endometrium." ([DailyMed: Nexplanon (etonogestrel) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=487f8a62-e142-457c-97cc-2e398fde7594), label version 2026-05-28; accessed 2026-11-19.) Etonogestrel is a progestin. Progestins generally suppress the hypothalamic-pituitary-ovarian axis and cause endometrial atrophy.

This prediction is probably not a genuine therapeutic signal. Amenorrhoea is a well-known effect of the etonogestrel implant, which alters bleeding patterns. The model has likely picked up an existing pharmacological action, not a treatment use. Using a drug that induces amenorrhoea to treat amenorrhoea is mechanistically contradictory.

Other predicted indications are benign breast conditions: fibrocystic breast disease (score 0.9961), blunt duct adenosis of the breast and apocrine adenosis of the breast (both 0.9929, identical scores that come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence), and benign mammary dysplasia (0.9921). The rationale is hypothetical progestogenic counter-regulation of oestrogen-driven breast tissue proliferation. None has supporting trials or publications.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33430924](https://pubmed.ncbi.nlm.nih.gov/33430924/) | 2021 | RCT protocol (unrelated) | Trials | Study protocol for BIO101 in preventing respiratory deterioration in COVID-19 pneumonia. Not relevant to etonogestrel or amenorrhoea. |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0703022P0AAAAAA | Etonogestrel 68mg implant | Etonogestrel |
| 0703011A0AAAAAA | Ethinylest 2.7mg/Etonogestrel 11.7mg vaginal delivery system | Etonogestrel/ethinylestradiol |
| 0703022P0BBAAAA | Implanon 68mg implant | Etonogestrel |
| 0703022P0BCAAAA | Nexplanon 68mg implant | Etonogestrel |
| 0703011A0BBAAAA | NuvaRing 0.12mg/0.015mg per day vaginal delivery system | Etonogestrel/ethinylestradiol |
| 0703011A0BCAAAA | SyreniRing 0.12mg/0.015mg per day vaginal delivery system | Etonogestrel/ethinylestradiol |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classification code (section 7.3.2, progestogen-only contraceptives) is shown in place of a PL number.

---

<!-- review:begin uk-lf-20261225-etonogestrel-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Etonogestrel the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 6 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Etonogestrel | 1 |
| BNF product | Etonogestrel/ethinylestradiol (Vaginal Delivery System) | 1 |
| BNF product | Implanon | 1 |
| BNF product | Nexplanon | 1 |
| BNF product | NuvaRing | 1 |
| BNF product | SyreniRing | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-etonogestrel-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (drug-disease links in the TxGNN knowledge graph, not label text): hypertension, epilepsy, anxiety and neurotic disorders, porphyria, kidney disease, liver disease, gallbladder disease, systemic lupus erythematosus, asthma, diabetes mellitus and diabetic ketoacidosis, hypertriglyceridaemia and hyperlipidaemia, female breast carcinoma, thrombophlebitis, migraine, coronary artery disease and obesity. These must be checked against the SmPC.
- **Drug Interactions** (100 recorded; mostly moderate severity). Examples include:
  - Antidiabetic agents: acarbose, metformin, alogliptin, saxagliptin, canagliflozin, dapagliflozin, empagliflozin, glimepiride, chlorpropamide, semaglutide, dulaglutide, albiglutide and various insulins.
  - Others: aprepitant, clarithromycin and linaclotide.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5). Amenorrhoea is an expected effect of etonogestrel, not a plausible treatment target. The same applies to the benign breast conditions, which have no supporting trials or literature.

**To proceed, the following is needed:**
- Approved indication and SmPC details for the UK implant product
- Mechanism of action data
- Published or registered clinical evidence for any predicted indication, particularly benign breast conditions
- Clarification of whether the amenorrhoea prediction reflects therapeutic use or an adverse effect
- Review of the knowledge-graph contraindications against the SmPC, and of the antidiabetic interactions, before any new use is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nexplanon (etonogestrel) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=487f8a62-e142-457c-97cc-2e398fde7594) |
| 2026-11-24 | Corrected: "Etonogestrel is a progestin, marketed in the UK as a 68 mg subdermal implant." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

