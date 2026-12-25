---
layout: default
title: Tranexamic Acid
parent: Model Prediction Only (L5)
nav_order: 633
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
monitor_inn: "Tranexamic acid"
predicted_indications: ["amenorrhea (disease)"]
description: "Tranexamic Acid: predicted new indication Amenorrhea (disease) (evidence level L5). In the UK: 26 NHSBSA BNF presentation codes"
---

# Tranexamic Acid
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

## Tranexamic Acid: Amenorrhea (disease)
{: .text-alpha }

## One-Sentence Summary

Tranexamic acid is an antifibrinolytic medicine. Its original indication is endometriosis, although it is best known clinically for heavy menstrual bleeding.
The TxGNN model predicts it may be effective for **amenorrhoea**, but there are **no registered clinical trials** and only **2 publications** (both narrative reviews), and these do not directly support the prediction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Amenorrhea (disease) |
| TxGNN Prediction Score | 0.9919 |
| Evidence Level | L5 (see note below) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (26 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 26 |
| Recommended Decision | Hold |

*Note on evidence level:* Strictly, the grading rules would place this at L5 (model prediction only), because there are no clinical trials and only narrative reviews. L4 is retained here from the underlying assessment, but it rests on general pharmacology, not on studies of this indication.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tranexamic acid: "Tranexamic acid is a synthetic lysine amino acid derivative, which diminishes the dissolution of hemostatic fibrin by plasmin. In the presence of tranexamic acid, the lysine receptor binding sites of plasmin for fibrin are occupied, preventing binding to fibrin monomers, thus preserving and stabilizing fibrin's matrix structure." ([DailyMed: Cyklokapron (tranexamic acid) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e89a7d9-4da4-42aa-b7f8-c602c24eefe5), label version 2025-09-03; accessed 2026-11-19.) Based on general pharmacology, tranexamic acid is an antifibrinolytic. It inhibits plasminogen activation and so reduces fibrinolysis-mediated breakdown of the endometrium. It is an established treatment for heavy menstrual bleeding, which gives a plausible indirect link to menstrual suppression.

However, **suppressing menses is not the same as treating amenorrhoea**, which is the absence of menses. Amenorrhoea is usually hormonal or structural in origin, and an antifibrinolytic would not be expected to restore menstruation. The high TxGNN score probably reflects network proximity to menstrual disorders rather than a true therapeutic relationship.

The two publications retrieved concern abnormal uterine bleeding and menses suppression in haematology patients. In that setting, reducing bleeding is the goal, so they do not show benefit in amenorrhoea itself.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21701432](https://pubmed.ncbi.nlm.nih.gov/21701432/) | 2011 | Review | Menopause | Evidence-based review of drug therapies for abnormal uterine bleeding. Non-hormonal options (including NSAIDs, which reduce bleeding by 25–35%) are effective and generally well tolerated. Choice depends on cause, bleeding volume, contraception and fertility needs, and perimenopausal status. |
| [39043214](https://pubmed.ncbi.nlm.nih.gov/39043214/) | 2024 | Review | J Oncol Pharm Pract | Systematic approach to menses prophylaxis and suppression in pre-menopausal women with haematological cancers, where cytopenias make menstrual bleeding hazardous. Comparative data between agents are scarce. |

---

<!-- review:begin uk-lt-20261225-tranexamic_acid-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tranexamic Acid as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03690037](https://clinicaltrials.gov/study/NCT03690037) | Investigating the Effect of Intravenous and Oral Tranexamic Acid on Blood Loss After Primary Hip and Knee Arthroplasty | Phase 4 | Completed | 1089 | Primary Joint Unit, Musgrave Park Hospital, BHSCT | 2016-07-07 – 2019-07-08 |
| [NCT00375258](https://clinicaltrials.gov/study/NCT00375258) | Clinical Randomisation of an Antifibrinolytic in Significant Haemorrhage | Phase 3 | Completed | 20211 | Over 50 countries Worldwide | 2005-05 – 2010-03 |
| [NCT01658124](https://clinicaltrials.gov/study/NCT01658124) | Haemorrhage Alleviation With Tranexamic Acid- Intestinal System | Phase 3 | Completed | 12009 | Over 50 countries Worldwide | 2013-07 – 2019-07-19 |
| [NCT03505723](https://clinicaltrials.gov/study/NCT03505723) | PeriOperative ISchemic Evaluation-3 Trial | Phase 3 | Completed | 9535 | Medway NHS Foundation Trust · Chelsea & Westminster Hospital · West Middlesex Hospital | 2018-06-27 – 2023-02-03 |
| [NCT04521881](https://clinicaltrials.gov/study/NCT04521881) | Clinical Randomisation of an Anti-fibrinolytic in Symptomatic Mild Head Injury in Older Adults | Phase 3 | Recruiting | 5000 | The Royal London Hospital · St George's Hospital | 2021-04-18 – 2028-01-31 |
| [NCT03136445](https://clinicaltrials.gov/study/NCT03136445) | TRial to EvaluAte Tranexamic Acid Therapy in Thrombocytopenia | Phase 3 | Completed | 616 | Royal United Hospital · Belfast City Hospital · Heartlands Hospital and 13 more site(s) | 2015-06 – 2022-06-18 |
| [NCT00378872](https://clinicaltrials.gov/study/NCT00378872) | Tranexamic Acid vs. Quixil - Reducing Blood Loss in Joint Replacement | N/A | Completed | 132 | Golden Jubilee National Hospital | 2006-06 – 2008-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-tranexamic_acid-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0211000P0AAAQAQ | Tranexamic acid 100mg/5ml oral solution | Tranexamic acid |
| 0211000P0AABFBF | Tranexamic acid 150mg/5ml oral solution | Tranexamic acid |
| 0211000P0AABGBG | Tranexamic acid 1g granules sachets | Tranexamic acid |
| 0211000P0AABHBH | Tranexamic acid 1g/100ml infusion polyethylene bottles | Tranexamic acid |
| 0211000P0AAAJAJ | Tranexamic acid 1g/5ml oral solution | Tranexamic acid |
| 0211000P0AAAKAK | Tranexamic acid 2.5g/5ml oral solution | Tranexamic acid |
| 0211000P0AABABA | Tranexamic acid 225mg/5ml oral solution | Tranexamic acid |
| 0211000P0AAAZAZ | Tranexamic acid 240mg/5ml oral solution | Tranexamic acid |
| 0211000P0AAAIAI | Tranexamic acid 250mg/5ml oral solution | Tranexamic acid |
| 0211000P0AABEBE | Tranexamic acid 250mg/5ml oral suspension | Tranexamic acid |
| 0211000P0AAAUAU | Tranexamic acid 25mg/5ml oral solution | Tranexamic acid |
| 0211000P0AAARAR | Tranexamic acid 300mg/5ml oral solution | Tranexamic acid |
| 0211000P0AAAWAW | Tranexamic acid 350mg/5ml oral solution | Tranexamic acid |
| 0211000P0AAANAN | Tranexamic acid 400mg/5ml oral solution | Tranexamic acid |
| 0211000P0AAAXAX | Tranexamic acid 425mg/5ml oral solution | Tranexamic acid |
| 0211000P0AABDBD | Tranexamic acid 5% mouthwash | Tranexamic acid |
| 0211000P0AAACAC | Tranexamic acid 500mg tablets | Tranexamic acid |
| 0211000P0AABIBI | Tranexamic acid 500mg/50ml infusion polyethylene bottles | Tranexamic acid |
| 0211000P0AABBBB | Tranexamic acid 500mg/5ml oral solution | Tranexamic acid |
| 0211000P0AABCBC | Tranexamic acid 500mg/5ml oral suspension | Tranexamic acid |

Showing 20 of 26 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the MHRA register, the BNF and the current SmPC for licensed indications.

<!-- review:begin uk-lic-20261106-tranexamic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation (single-ingredient, valid) is recorded, and its dosage form and approved indication text are not available in the data compiled for this report. Please check the MHRA register, the BNF and the current SmPC for licensed indications. The record does not follow the usual UK "PL" numbering format, so the identifier should be verified." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tranexamic_acid-1 -->

---

<!-- review:begin uk-lf-20261225-tranexamic_acid-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tranexamic Acid the data hold 26 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 26 |
| Single ingredient or combination | Single ingredient | 21 |
| Single ingredient or combination | Combination product | 5 |
| BNF product | Tranexamic acid | 21 |
| BNF product | Cyklokapron | 2 |
| BNF product | Cyklo-f Heavy Period Relief | 1 |
| BNF product | Evana Heavy Period Relief | 1 |
| BNF product | Menstralite | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 26 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tranexamic_acid-1 -->

## Safety Considerations

**Contraindications flagged in the knowledge graph** (these come from drug-disease network links, not from label text, and should be verified against the SmPC):
- Cardiovascular and thrombotic: thrombophlebitis, coronary artery disease, stroke, cerebrovascular disorder, hypertension
- Hormone-sensitive cancers: female breast carcinoma, endometrial cancer and related uterine neoplasms
- Metabolic: diabetes mellitus, diabetic ketoacidosis, hyperglycaemia, hyperlipidaemia, hypertriglyceridaemia, obesity
- Hepatic and porphyria: liver disease, gallbladder disease, porphyria
- Neurological and psychiatric: migraine, brain oedema, anxiety and neurotic disorders, dysthymic disorder

**Drug Interactions:** 35 interactions were identified. Examples of those listed:
- **Major:** oestrogen-containing products (ethinylestradiol, estradiol, conjugated oestrogens, estrone, diethylstilbestrol and others), progestogens (norethisterone, drospirenone, etonogestrel), anti-inhibitor coagulant complex, factor IX complex (human) and carfilzomib. The main concern with hormonal products and procoagulant agents is additive thrombotic risk.
- **Moderate:** thrombolytics (alteplase, anistreplase), which have opposing pharmacological effects.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a high model score and a loose mechanistic link to menstrual bleeding. There are no clinical trials, and the only publications are narrative reviews of bleeding control, which is the opposite of the clinical need in amenorrhoea. The drug's antifibrinolytic action gives no clear reason to expect restoration of menses.

**To proceed, the following is needed:**
- Clarification of whether a bleeding-related indication (for example, menses suppression or heavy menstrual bleeding) is the more appropriate target than amenorrhoea
- Detailed mechanism of action data and a clearer mechanistic argument for the new indication
- Verified UK licence details (dosage form and approved indication) from the MHRA register and SmPC
- Review of label-based warnings and contraindications, particularly thrombotic risk and interactions with hormonal products
- Any clinical or observational data in the target population before further investment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation (single-ingredient, valid) is recorded, and its dosage form and approved indication text are not available in the dat" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this drug in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cyklokapron (tranexamic acid) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e89a7d9-4da4-42aa-b7f8-c602c24eefe5) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 26 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

