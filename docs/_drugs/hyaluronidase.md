---
layout: default
title: Hyaluronidase
parent: Model Prediction Only (L5)
nav_order: 324
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Hyaluronidase: predicted new indication Diabetic retinopathy (evidence level L5). Approved use: Not available in the UK BNF prescribing code data"
monitor_inn: "Hyaluronidase"
predicted_indications: ["esotropia", "amenorrhea (disease)", "severe nonproliferative diabetic retinopathy", "renal tubular acidosis", "dermatitis", "diabetic retinopathy", "acrodermatitis chronica atrophicans", "diabetic cataract", "neonatal dermatomyositis", "non-syndromic esophageal malformation"]
---

# Hyaluronidase
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Hyaluronidase: From Adjunct Use to Diabetic Retinopathy
{: .text-alpha }

## One-Sentence Summary

Hyaluronidase is an enzyme that breaks down hyaluronan, but no approved indication text was available for this report.
Among the ten predictions, the TxGNN model's best-supported one is **diabetic retinopathy**, with **3 clinical trials** (two completed Phase 3 trials of intravitreal ovine hyaluronidase) and **19 publications**.
The Phase 3 results were not available in the data compiled for this report, so efficacy is unconfirmed.

<!-- review:begin uk-lic-20261106-hyaluronidase-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Hyaluronidase is an enzyme that breaks down hyaluronan, and it has one UK marketing authorisation (a 1,500 unit injection ampoule), but no approved indication text was available for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-hyaluronidase-1 -->

---

## Quick Overview

The first-ranked TxGNN prediction (esotropia) has no clinical support. This report therefore focuses on diabetic retinopathy, which has the strongest evidence among the predictions. Its model score is 0.9971 (rank 6 of 10).

| Item | Content |
|------|------|
| Original Indication | Not available in the UK BNF prescribing code data |
| Predicted New Indication | Diabetic retinopathy (top-ranked prediction by TxGNN score: esotropia, which is unsupported) |
| TxGNN Prediction Score | 0.9971 (diabetic retinopathy); 0.9989 (esotropia) |
| Evidence Level | L5 (two completed Phase 3 trials; results not available) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold (research question only; verify published Phase 3 results first) |

<!-- review:begin uk-lic-20261124c-hyaluronidase-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not available in the UK licence data" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-hyaluronidase-2 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for hyaluronidase: "Hyaluronidase is a dispersion agent, which modifies the permeability of connective tissue through the hydrolysis of hyaluronic acid, a polysaccharide found in the intercellular ground substance of connective tissue, and of certain specialized tissues, such as the umbilical cord and vitreous humor. Hyaluronic acid is also present in the capsules of type A and C hemolytic streptococci." ([DailyMed: Hylenex Recombinant (hyaluronidase) prescribing information, Antares Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3023cc56-ed4b-4e87-b3a1-81b20943f658), label version 2024-11-11; accessed 2026-11-19.) Hyaluronidase is known to degrade hyaluronan, a major component of the extracellular matrix and the vitreous gel.

In the eye, this is the basis of "pharmacologic vitreolysis". The enzyme liquefies the vitreous and promotes posterior vitreous detachment. This may improve diffusion of oxygen and nutrients and help clear vitreous haemorrhage. It may also reduce vitreous-driven VEGF/HIF-1α signalling, which contributes to diabetic retinopathy progression. Animal studies support this (diabetic rats, enzyme-induced vitreolysis acting through the HIF-1α pathway, and retinal endothelial glycocalyx work in mice). A 2026 study of dysregulated hyaluronan metabolism in proliferative diabetic retinopathy has renewed mechanistic interest.

Important caveats:
- The Phase 3 trials studied **vitreous haemorrhage**, not diabetic retinopathy as such.
- Ovine hyaluronidase (Vitrase) did not reach FDA approval for this use.
- Neither the original indication nor its relationship to the new one could be assessed, because no approved indication text was available.

Other predictions are weak. Esotropia, amenorrhoea, renal tubular acidosis, dermatitis, acrodermatitis chronica atrophicans, diabetic cataract, neonatal dermatomyositis and non-syndromic oesophageal malformation have no trials and no supporting mechanism, or only indirect literature. The esotropia literature describes strabismus as a complication of local anaesthesia, not a treatment target.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00198510](https://clinicaltrials.gov/study/NCT00198510) | Phase 3 | Completed | 750 | Intravitreal ovine hyaluronidase (Vitrase) to clear severe vitreous haemorrhage; 1998–2003; results not supplied |
| [NCT00198497](https://clinicaltrials.gov/study/NCT00198497) | Phase 3 | Completed | 510 | Companion trial with the same intervention and aim; 1999–2003; results not supplied |
| [NCT00198471](https://clinicaltrials.gov/study/NCT00198471) | Phase 2 | Completed | 10 | Open-label study of intravitreous Vitrase to induce posterior vitreous detachment in moderate to severe non-proliferative diabetic retinopathy; no control arm, preliminary feasibility and safety only |

No ISRCTN or EU Clinical Trials Register entries were found.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20939804](https://pubmed.ncbi.nlm.nih.gov/20939804/) | 2011 | Review | Curr Pharm Biotechnol | Reviews pharmacologic vitreolysis; intravitreal ovine hyaluronidase was effective in clearing vitreous haemorrhage |
| [17713597](https://pubmed.ncbi.nlm.nih.gov/17713597/) | 2007 | Review | Exp Diabetes Res | Current and future pharmacotherapies for diabetic retinopathy |
| [19644368](https://pubmed.ncbi.nlm.nih.gov/19644368/) | 2009 | Review | Curr Opin Ophthalmol | Changing treatment paradigms in diabetic retinopathy |
| [12757408](https://pubmed.ncbi.nlm.nih.gov/12757408/) | 2003 | Drug profile | Drugs R D | Vitrase development for vitreous haemorrhage and diabetic retinopathy |
| [41789111](https://pubmed.ncbi.nlm.nih.gov/41789111/) | 2026 | Mechanistic study | Front Immunol | Dysregulated hyaluronan metabolism drives inflammation and angiogenesis in proliferative diabetic retinopathy |
| [23847321](https://pubmed.ncbi.nlm.nih.gov/23847321/) | 2013 | Animal study | Invest Ophthalmol Vis Sci | Enzyme-induced vitreolysis may slow diabetic retinopathy progression via the HIF-1α pathway |
| [19050667](https://pubmed.ncbi.nlm.nih.gov/19050667/) | 2009 | Animal study | Retina | Feasibility of inducing posterior vitreous detachment with plasmin and hyaluronidase in diabetic rats |
| [30445048](https://pubmed.ncbi.nlm.nih.gov/30445048/) | 2019 | Animal study | Exp Eye Res | Effect of diabetes and hyaluronidase on the retinal endothelial glycocalyx in mice |
| [34293791](https://pubmed.ncbi.nlm.nih.gov/34293791/) | 2022 | Pharmacokinetic study | Ophthalmic Plast Reconstr Surg | Examines whether retrobulbar hyaluronidase reaches the vitreous cavity |
| [19668479](https://pubmed.ncbi.nlm.nih.gov/19668479/) | 2007 | Review | Clin Ophthalmol | Clinical and economic review of diabetic retinopathy management |

---

<!-- review:begin uk-lt-20261225-hyaluronidase-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Hyaluronidase as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00198497](https://clinicaltrials.gov/study/NCT00198497) | Safety and Efficacy Study of Vitrase for Clearance of Severe Vitreous Hemorrhage | Phase 3 | Completed | 510 | H. M. Stanley Hospital · Sussex Eye Hospital · Aberdeen Royal Infirmary and 9 more site(s) | 1999-06 – 2003-06 |
| [NCT02715804](https://clinicaltrials.gov/study/NCT02715804) | A Study of PEGylated Recombinant Human Hyaluronidase in Combination With Nab-Paclitaxel Plus Gemcitabine Compared With Placebo Plus Nab-Paclitaxel and… | Phase 3 | Terminated | 492 | Addenbrooke's Hospital, Cambridge · Peterborough And Stamford Hospitals · Beatson West of Scotland Cancer Centre and 11 more site(s) | 2016-03-14 – 2019-11-04 |
| [NCT05388669](https://clinicaltrials.gov/study/NCT05388669) | A Study of Lazertinib With Subcutaneous Amivantamab Compared With Intravenous Amivantamab in Participants With Epidermal Growth Factor Receptor (EGFR)… | Phase 3 | Active Not Recruiting | 418 | Birmingham Heartlands Hospital · Imperial College Healthcare · Newcastle Freeman Hospital and 1 more site(s) | 2022-08-05 – 2027-06-30 |
| [NCT03281369](https://clinicaltrials.gov/study/NCT03281369) | A Study of Multiple Immunotherapy-Based Treatment Combinations in Patients With Locally Advanced Unresectable or Metastatic Gastric or Gastroesophagea… | Phase 1/2 | Terminated | 219 | Beatson West of Scotland Cancer Centre · Barts and The London School of Medicine and Dentistry - Barts Cancer Institute (BCI)-CECM · The Royal Marsden and 2 more site(s) | 2017-10-13 – 2025-10-09 |
| [NCT07161414](https://clinicaltrials.gov/study/NCT07161414) | A Study to Investigate the Pharmacokinetics and Safety of Subcutaneous Rilvegostomig in Adult Participants With Advanced Solid Tumors Previously Treat… | Phase 1 | Recruiting | 40 | Research Site | 2025-11-25 – 2029-07-24 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-hyaluronidase-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1003010P0AAAAAA | Hyaluronidase 1,500unit inj ampoules | Hyaluronidase |
| 1003010P0BBAAAA | Hyalase 1500unit powder for solution for injection ampoules | Hyaluronidase |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The compiled data contains no approved indication text, so the original indication could not be confirmed.

<!-- review:begin uk-lic-20261106-hyaluronidase-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The marketing authorisation is a single-ingredient product with valid status. The compiled data contains no approved indication text, so the original indication could not be confirmed." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-hyaluronidase-2 -->

---

<!-- review:begin uk-lf-20261225-hyaluronidase-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Hyaluronidase the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Hyaluronidase | 1 |
| BNF product | Hyalase | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-hyaluronidase-1 -->

## Safety Considerations

- **Allergic reactions:** A 2024 review of hyaluronidase injection describes allergic complications and notes that hyaluronidase allergy is frequently misdiagnosed. Risk factors and management are covered there.
- **Ocular context:** A 1978 double-blind study reported cystoid macular oedema in 25% of aphakic patients receiving hyaluronidase mixed with local anaesthetic, versus none in the control group. This is historical, but relevant to any ocular use.
- **Drug interactions:** 63 interactions were recorded, all of those listed being minor. Examples include corticosteroids (hydrocortisone, dexamethasone, prednisolone, triamcinolone, betamethasone, budesonide), aspirin, antihistamines (promethazine, chlorphenamine, cetirizine, loratadine), oestrogens (oestradiol, ethinylestradiol, conjugated oestrogens) and local anaesthetics (lidocaine, articaine).

Formal warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
Diabetic retinopathy is the only prediction with substantial evidence: two completed Phase 3 trials and supportive preclinical work. However, those trials addressed vitreous haemorrhage, results are not available here, the product did not gain FDA approval for this use, and the Phase 2 diabetic retinopathy study was very small and uncontrolled. All other predictions lack clinical support and should not be pursued on the model score alone.

**To proceed, the following is needed:**
- Published results and regulatory outcome of NCT00198497 and NCT00198510
- Approved indication text and SmPC safety information (warnings, contraindications) for the UK products
- Mechanism of action data
- Assessment of route compatibility, since intravitreal use differs from the existing injection licence
- Clarification of whether the evidence applies to diabetic retinopathy itself or only to vitreous haemorrhage

<!-- review:begin uk-lic-20261124c-hyaluronidase-3 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and SmPC safety information (warnings, contraindications) for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-hyaluronidase-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "and it has one UK marketing authorisation (a 1,500 unit injection ampoule)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "The marketing authorisation is a single-ingredient product with valid status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Hylenex Recombinant (hyaluronidase) prescribing information, Antares Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3023cc56-ed4b-4e87-b3a1-81b20943f658) |
| 2026-11-24 | Corrected: "Approved use: Not available in the UK licence data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not available in the UK licence data &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved indication text and SmPC safety information (warnings, contraindications) for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

