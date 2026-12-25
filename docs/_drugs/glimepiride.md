---
layout: default
title: Glimepiride
parent: Model Prediction Only (L5)
nav_order: 315
evidence_level: L5
indication_count: 9
monitor_inn: "Glimepiride"
predicted_indications: ["classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
last_modified_at: 2026-11-24
description: "Glimepiride: predicted new indication Classic stiff person syndrome (evidence level L5). In the UK: 14 NHSBSA BNF presentation codes"
---

# Glimepiride
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Glimepiride: Classic stiff person syndrome
{: .text-alpha }

## One-Sentence Summary

Glimepiride is a sulfonylurea medicine originally used to treat type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **classic stiff person syndrome**, but **no clinical trials and no publications** in the data compiled for this report support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Classic stiff person syndrome |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for glimepiride: "Glimepiride primarily lowers blood glucose by stimulating the release of insulin from pancreatic beta cells. Sulfonylureas bind to the sulfonylurea receptor in the pancreatic beta-cell plasma membrane, leading to closure of the ATP-sensitive potassium channel, thereby stimulating the release of insulin." ([DailyMed: Glimepiride 3 Mg (glimepiride) prescribing information, Lifsa Drugs LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=51157849-7990-4a8b-ae50-eda1baf93cfa), label version 2024-08-20; accessed 2026-11-19.) Glimepiride is a sulfonylurea, a class known to close ATP-sensitive potassium (KATP) channels on pancreatic beta cells and so stimulate insulin release.

Classic stiff person syndrome is an autoimmune neurological disorder, usually linked to anti-GAD65 antibodies and impaired GABAergic signalling. No clear mechanistic link to glimepiride has been identified. The high score probably reflects network associations, such as the frequent co-occurrence of diabetes and GAD autoimmunity, rather than a therapeutic mechanism.

The other top-ranked predictions are similarly weak:
- **Focal stiff limb syndrome** (score 0.9975): a focal variant of the stiff person spectrum. The prediction probably comes from network proximity to stiff person syndrome.
- **Opsismodysplasia** (0.9974): a skeletal dysplasia involving INPPL1/SHIP2 and insulin signalling. The link is speculative.
- **Thiamine-responsive dysfunction syndrome** (0.9973): can involve diabetes, but treatment is thiamine, and a sulfonylurea would at most address the hyperglycaemia.
- **Lipodystrophy-type conditions** (drug-induced localised, centrifugal, pressure-induced and idiopathic; 0.9956 to 0.9962): probably linked through metabolic and insulin-injection network context, with no known therapeutic effect of glimepiride.
- **Pancreatic agenesis** (0.9955): glimepiride needs functional beta cells, so it would be expected to be ineffective where they are absent.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the lead prediction. The only publication retrieved for any of the top predictions concerns pancreatic agenesis (PMID [12720536](https://pubmed.ncbi.nlm.nih.gov/12720536/), 2003, *European Journal of Endocrinology*). It is a study of endosonographic imaging pitfalls in suspected insulinomas and is not relevant to treatment.

<!-- review:begin uk-lt-20261225-glimepiride-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Glimepiride as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01006603](https://clinicaltrials.gov/study/NCT01006603) | Saxagliptin Compared to Glimepiride in Elderly Type 2 Diabetes Patients, With Inadequate Glycemic Control on Metformin | Phase 4 | Completed | 957 | Research Site | 2009-10 – 2012-06 |
| [NCT02072096](https://clinicaltrials.gov/study/NCT02072096) | A Comparison of Two Treatment Strategies in Older Participants With Type 2 Diabetes Mellitus (T2DM) | Phase 4 | Terminated | 192 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2014-02 – 2015-10 |
| [NCT00360698](https://clinicaltrials.gov/study/NCT00360698) | Insulin Glulisine in Type 2 Diabetic Patients | Phase 4 | Completed | 106 | Sanofi-aventis | 2006-07 – 2008-08 |
| [NCT02694263](https://clinicaltrials.gov/study/NCT02694263) | Canagliflozin (Invokana™) vs. Standard Dual Therapy Regimen for T2DM During Ramadan | Phase 4 | Completed | 25 | University Hospitals of Leicester NHS Trust · University Hospitals Birmingham NHS Foundation Trust | 2016-07 – 2018-09-13 |
| [NCT01243424](https://clinicaltrials.gov/study/NCT01243424) | CAROLINA: Cardiovascular Outcome Study of Linagliptin Versus Glimepiride in Patients With Type 2 Diabetes | Phase 3 | Completed | 6103 | Crouch Oak Family Practice · Ash Vale Health Centre, Aldershot · Birmingham Heartlands Hospital and 7 more site(s) | 2010-11-11 – 2018-08-21 |
| [NCT01481116](https://clinicaltrials.gov/study/NCT01481116) | Efficacy and Safety of TAK-875 Compared to Glimepiride When Used With Metformin in Participants With Type 2 Diabetes | Phase 3 | Terminated | 2454 | Cardiff · Cheadle · Plymouth and 8 more site(s) | 2012-01 – 2014-04 |
| [NCT00622284](https://clinicaltrials.gov/study/NCT00622284) | Efficacy and Safety of BI 1356 in Combination With Metformin in Patients With Type 2 Diabetes | Phase 3 | Completed | 1560 | 1218.20.44108 Boehringer Ingelheim Investigational Site · 1218.20.44115 Boehringer Ingelheim Investigational Site · 1218.20.44110 Boehringer Ingelheim Investigational Site and 13 more site(s) | 2008-02 |
| [NCT01167881](https://clinicaltrials.gov/study/NCT01167881) | Efficacy and Safety of Empagliflozin (BI 10773) With Metformin in Patients With Type 2 Diabetes | Phase 3 | Completed | 1549 | 1245.28.44006 Boehringer Ingelheim Investigational Site · 1245.28.44020 Boehringer Ingelheim Investigational Site · 1245.28.44008 Boehringer Ingelheim Investigational Site and 13 more site(s) | 2010-08 – 2015-08 |
| [NCT00318461](https://clinicaltrials.gov/study/NCT00318461) | To Compare the Effect of Liraglutide When Given Together With Metformin With the Effect of Metformin Given Alone and With the Effect of Glimepiride an… | Phase 3 | Completed | 1091 | Novo Nordisk Investigational Site | 2006-05 – 2008-11 |
| [NCT00838903](https://clinicaltrials.gov/study/NCT00838903) | Efficacy and Safety of Albiglutide in Treatment of Type 2 Diabetes | Phase 3 | Completed | 1049 | GSK Investigational Site | 2009-02 – 2013-04 |
| [NCT00359762](https://clinicaltrials.gov/study/NCT00359762) | Exenatide Versus Glimepiride in Patients With Type 2 Diabetes | Phase 3 | Completed | 1029 | Research Site | 2006-09 – 2011-03 |
| [NCT00839527](https://clinicaltrials.gov/study/NCT00839527) | A Study to Determine the Safety and Efficacy of Albiglutide in Subjects With Type 2 Diabetes | Phase 3 | Completed | 685 | GSK Investigational Site | 2009-02 – 2013-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 19 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-glimepiride-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0601021A0AAABAB | Glimepiride 1mg tablets | Glimepiride |
| 0601021A0AAAAAA | Glimepiride 2mg tablets | Glimepiride |
| 0601021A0AAAGAG | Glimepiride 2mg/5ml oral liquid | Glimepiride |
| 0601021A0AAACAC | Glimepiride 3mg tablets | Glimepiride |
| 0601021A0AAADAD | Glimepiride 4mg tablets | Glimepiride |
| 0601021A0AAAHAH | Glimepiride 6mg/5ml oral suspension | Glimepiride |
| 0601021A0BBABAB | Amaryl 1mg tablets | Glimepiride |
| 0601021A0BBAAAA | Amaryl 2mg tablets | Glimepiride |
| 0601021A0BBACAC | Amaryl 3mg tablets | Glimepiride |
| 0601021A0BBADAD | Amaryl 4mg tablets | Glimepiride |
| 0601021A0BCAAAB | Niddaryl 1mg tablets | Glimepiride |
| 0601021A0BCABAA | Niddaryl 2mg tablets | Glimepiride |
| 0601021A0BCACAC | Niddaryl 3mg tablets | Glimepiride |
| 0601021A0BCADAD | Niddaryl 4mg tablets | Glimepiride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The list is complete.

<!-- review:begin uk-lic-20261106-glimepiride-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report show one single-ingredient authorisation (valid). The list is complete." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-glimepiride-1 -->

<!-- review:begin uk-lf-20261225-glimepiride-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Glimepiride the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 14 |
| Single ingredient or combination | Combination product | 8 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Glimepiride | 6 |
| BNF product | Amaryl | 4 |
| BNF product | Niddaryl | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-glimepiride-1 -->

## Safety Considerations

**Contraindications or conditions of concern recorded in the knowledge graph** (these are graph relations, not label text): kidney disease, liver disease, gallbladder disease, congestive heart failure, hypopituitarism and other pituitary hormone deficiencies, hypogonadotropic hypogonadism (including Kallmann syndrome), osteoporosis (including postmenopausal), thymus gland disease and infectious disease.

**Drug interactions:** 100 interactions were identified. Examples from the first 20 listed:
- **Moderate:** phenylephrine, acebutolol, acetazolamide, famotidine, ranitidine, acitretin, formoterol, pseudoephedrine, ketorolac, epinephrine, ibuprofen, ethinylestradiol, hydrocortisone, albiglutide, salbutamol, ethanol, nitazoxanide, hydrochlorothiazide
- **Minor:** topical hydrocortisone, topical alclometasone

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications and no plausible mechanism, so the evidence level is L5. The high TxGNN score appears to reflect network proximity rather than pharmacology.

**To proceed, the following is needed:**
- Mechanism of action data for glimepiride and a credible mechanistic hypothesis for stiff person syndrome
- Preclinical or clinical studies that directly address stiff person syndrome
- Label-based safety information (SmPC/BNF warnings and contraindications)
- Licence indication text and dosage form details for the UK products

<!-- review:begin uk-lic-20261124c-glimepiride-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and dosage form details for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-glimepiride-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report show one single-ingredient authorisation (valid)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this drug in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Glimepiride 3 Mg (glimepiride) prescribing information, Lifsa Drugs LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=51157849-7990-4a8b-ae50-eda1baf93cfa) |
| 2026-11-24 | Corrected: "Licence indication text and dosage form details for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

