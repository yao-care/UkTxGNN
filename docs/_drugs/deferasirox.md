---
layout: default
title: Deferasirox
parent: Model Prediction Only (L5)
nav_order: 210
evidence_level: L5
indication_count: 5
monitor_inn: "Deferasirox"
predicted_indications: ["HIV infectious disease", "chronic hepatitis C virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia", "dermatofibrosarcoma protuberans"]
last_modified_at: 2026-11-24
description: "Deferasirox: predicted new indication HIV infectious disease (evidence level L5). In the UK: 12 NHSBSA BNF presentation codes"
---

# Deferasirox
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

## Deferasirox: iron chelator → HIV infectious disease
{: .text-alpha }

## One-Sentence Summary

Deferasirox is an oral iron chelator. The TxGNN model predicts it may be relevant to **HIV infectious disease**, but the supporting evidence is thin: there are **no registered clinical trials** and only **2 publications**, one a drug-news review and one a preclinical mechanistic study.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | HIV infectious disease |
| TxGNN Prediction Score | 0.9940 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for deferasirox: "Exjade (deferasirox) is an orally active chelator that is selective for iron (as Fe 3+ ). It is a tridentate ligand that binds iron with high affinity in a 2:1 ratio. Although deferasirox has very low affinity for zinc and copper there are variable decreases in the serum concentration of these trace metals after the administration of deferasirox." ([DailyMed: Exjade (deferasirox) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3495a70c-870c-4968-940e-8baea152cf85), label version 2026-01-28; accessed 2026-11-19.) Deferasirox is known as an iron chelator, so the rationale rests on iron biology rather than on a documented mechanism.

Intracellular iron availability supports HIV-1 replication. A 2021 preclinical study (PMID 34550543) reports that iron in endolysosomes restricts Tat-mediated activation of the HIV-1 long terminal repeat (LTR) promoter, by promoting Tat oligomerisation and increasing β-catenin expression. This suggests a plausible but indirect link between iron homeostasis and HIV transcription.

The direction of effect is unclear. Depending on context, chelating iron could suppress, or could alter in an unhelpful way, viral replication. The high TxGNN score is a computational prediction only and is not evidence of clinical benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34550543](https://pubmed.ncbi.nlm.nih.gov/34550543/) | 2021 | Preclinical/in vitro mechanistic study | J Neurovirol | Endolysosomal iron restricted HIV-1 Tat-mediated LTR transactivation by increasing Tat oligomerisation and β-catenin expression; this study does not test deferasirox in HIV patients |
| [16529348](https://pubmed.ncbi.nlm.nih.gov/16529348/) | 2006 | Review | J Am Pharm Assoc | Overview of newly marketed drugs, including deferasirox; no HIV-specific data |

Neither publication directly studies deferasirox as a treatment for HIV infection, so the evidence level remains L5.

<!-- review:begin uk-lt-20261225-deferasirox-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Deferasirox as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01709838](https://clinicaltrials.gov/study/NCT01709838) | Efficacy and Safety Study of Deferasirox in Patients With Non-transfusion Dependent Thalassemia | Phase 4 | Completed | 134 | Novartis Investigative Site | 2012-12-06 – 2019-01-17 |
| [NCT03372083](https://clinicaltrials.gov/study/NCT03372083) | Safety Study of Crushed Deferasirox Film Coated Tablets in Pediatric Patients With Transfusional Hemosiderosis | Phase 4 | Completed | 44 | Novartis Investigative Site | 2018-01-16 – 2019-12-05 |
| [NCT00171821](https://clinicaltrials.gov/study/NCT00171821) | A Study Assessing the Efficacy and Safety of Deferasirox in Patients With Transfusion-dependent Iron Overload | Phase 3 | Completed | 1784 | Novartis Investigative Site | 2005-04 – 2010-07 |
| [NCT00235391](https://clinicaltrials.gov/study/NCT00235391) | Expanded Access of Deferasirox to Patients With Congenital Disorders of Red Blood Cells and Chronic Iron Overload | Phase 3 | Completed | 1683 | Evelina Hospital St. Thomas' Hospital · North Middlesex University Hospital · The Royal Hospital London and 2 more site(s) | 2005-10 – 2008-10 |
| [NCT00171210](https://clinicaltrials.gov/study/NCT00171210) | An Extension Study of Iron Chelation Therapy With Deferasirox (ICL670) in β-thalassemia Patients With Transfusional Iron Overload | Phase 3 | Completed | 506 | Novartis Investigative Site | 2004-10 |
| [NCT01825512](https://clinicaltrials.gov/study/NCT01825512) | Efficacy/Safety Study of Deferiprone Compared to Deferasirox in Paediatric Patients | Phase 3 | Completed | 435 | Barts Health NHS Trust · Queen's Hospital | 2014-03-17 – 2017-09-21 |
| [NCT00940602](https://clinicaltrials.gov/study/NCT00940602) | Myelodysplastic Syndromes (MDS) Event Free Survival With Iron Chelation Therapy Study | Phase 2 | Completed | 225 | Novartis Investigative Site | 2010-03-22 – 2018-02-27 |
| [NCT00600938](https://clinicaltrials.gov/study/NCT00600938) | Evaluating Use of Deferasirox as Compared to Deferoxamine in Treating Cardiac Iron Overload | Phase 2 | Completed | 197 | Novartis Investigative Site | 2007-11 – 2013-03 |
| [NCT00303329](https://clinicaltrials.gov/study/NCT00303329) | Extension Study of Iron Chelation Therapy With Deferasirox in β-thalassemia and Rare Chronic Anemia Patients | Phase 2 | Completed | 184 | Novartis Investigative Site | 2004-03 – 2008-10 |
| [NCT02125877](https://clinicaltrials.gov/study/NCT02125877) | Phase II Study to Investigate the Benefits of an Improved Deferasirox Formulation (Film-coated Tablet) | Phase 2 | Completed | 173 | Novartis Investigative Site | 2014-07-08 – 2016-02-24 |
| [NCT00873041](https://clinicaltrials.gov/study/NCT00873041) | Efficacy and Safety of Deferasirox in Non-transfusion Dependent Thalassemia Patients With Iron Overload and a One Year Open-label Extension Study | Phase 2 | Completed | 166 | Novartis Investigative Site | 2008-11 – 2012-06 |
| [NCT01254227](https://clinicaltrials.gov/study/NCT01254227) | Efficacy and Safety of Deferasirox in Combination With Deferoxamine Followed by Deferasirox Monotherapy in Severe Cardiac Iron Overload | Phase 2 | Completed | 60 | Novartis Investigative Site | 2011-01 – 2013-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-deferasirox-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901030K0AAAAAA | Deferasirox 125mg dispersible tablets sugar free | Deferasirox |
| 0901030K0AAAEAE | Deferasirox 180mg tablets | Deferasirox |
| 0901030K0AAABAB | Deferasirox 250mg dispersible tablets sugar free | Deferasirox |
| 0901030K0AAAFAF | Deferasirox 360mg tablets | Deferasirox |
| 0901030K0AAACAC | Deferasirox 500mg dispersible tablets sugar free | Deferasirox |
| 0901030K0AAADAD | Deferasirox 90mg tablets | Deferasirox |
| 0901030K0BBAAAA | Exjade 125mg dispersible tablets | Deferasirox |
| 0901030K0BBAEAE | Exjade 180mg tablets | Deferasirox |
| 0901030K0BBABAB | Exjade 250mg dispersible tablets | Deferasirox |
| 0901030K0BBAFAF | Exjade 360mg tablets | Deferasirox |
| 0901030K0BBACAC | Exjade 500mg dispersible tablets | Deferasirox |
| 0901030K0BBADAD | Exjade 90mg tablets | Deferasirox |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No indication text, dosage form or manufacturer is recorded for it.

<!-- review:begin uk-lic-20261106-deferasirox-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient licence record is present in the local data (deferasirox dispersible tablet, 500 mg). No indication text, dosage form or manufacturer is recorded for it." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-deferasirox-1 -->

<!-- review:begin uk-lf-20261225-deferasirox-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Deferasirox the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 12 |
| Single ingredient or combination | Single ingredient | 6 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Deferasirox | 6 |
| BNF product | Exjade | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-deferasirox-1 -->

## Safety Considerations

**Drug Interactions** (100 interactions were recorded; examples of those classed as Major):
- Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone
- Amphotericin B (including lipid complex, cholesteryl sulfate and liposomal forms)
- Aspirin (acetylsalicylic acid)
- Mesalazine and balsalazide

Moderate interactions include rabeprazole, pioglitazone, clarithromycin, aprepitant, saxagliptin, alosetron, aluminium hydroxide and cisapride.

Please refer to the SmPC and BNF for full warnings and contraindications, which are not available in the data compiled for this report. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a high model score and one indirect preclinical study. There are no clinical trials and no study of deferasirox in HIV, and the direction of any effect is uncertain.

**To proceed, the following is needed:**
- In vitro and in vivo studies testing deferasirox directly against HIV-1 replication
- Mechanism-of-action data to clarify whether iron chelation would help or harm
- Review of safety in people living with HIV, including interactions with antiretroviral therapy and renal and hepatic risk
- Complete SmPC warnings and contraindications for the UK products

<!-- review:begin uk-lic-20261124d-deferasirox-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Complete SmPC warnings and contraindications for the UK-licensed product" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-deferasirox-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient licence record is present in the local data (deferasirox dispersible tablet, 500 mg)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Exjade (deferasirox) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3495a70c-870c-4968-940e-8baea152cf85) |
| 2026-11-24 | Corrected: "Complete SmPC warnings and contraindications for the UK-licensed product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

