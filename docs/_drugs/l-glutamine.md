---
layout: default
title: L-Glutamine
parent: Model Prediction Only (L5)
nav_order: 353
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "L-Glutamine"
predicted_indications: ["drug-induced osteoporosis", "hemorrhagic disease of newborn", "dermatitis", "acrodermatitis chronica atrophicans", "neonatal dermatomyositis", "acne keloid", "severe nonproliferative diabetic retinopathy", "hydroa vacciniforme, familial", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease", "amyopathic dermatomyositis"]
description: "L-Glutamine: predicted new indication Drug-induced osteoporosis (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# L-Glutamine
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

## L-Glutamine: Drug-induced osteoporosis
{: .text-alpha }

## One-Sentence Summary

L-Glutamine is an amino acid supplement, originally associated with short bowel syndrome.
The TxGNN model predicts it may be effective for **dermatitis** (the highest-ranked prediction with any supporting data), with **1 registered clinical trial** (withdrawn, no participants enrolled) and **11 publications** (mostly preclinical or indirect) currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold (treat as a research question) |

**Note on prediction selection:** The top-ranked prediction by TxGNN score was drug-induced osteoporosis (0.9998), followed by haemorrhagic disease of the newborn (0.9996). Neither has any trials or publications, so both remain at L5 with a Hold recommendation. This report focuses on dermatitis (rank 3), the highest-ranked prediction with any supporting data. The other seven predictions (ranks 4-10) also have no supporting evidence.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for l-glutamine: "The mechanism of action of the amino acid L-glutamine in treating sickle cell disease (SCD) is not fully understood. Oxidative stress phenomena are involved in the pathophysiology of SCD. Sickle red blood cells (RBCs) are more susceptible to oxidative damage than normal RBCs, which may contribute to the chronic hemolysis and vaso-occlusive events associated with SCD." ([DailyMed: l-glutamine prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4d99b233-992f-4adb-aaab-ef0021a3807f), label version 2026-06-10; accessed 2026-11-19.) L-Glutamine is the most abundant amino acid in plasma and is used clinically as a nutritional and gut-supportive supplement. Its link to short bowel syndrome relates to intestinal and nutritional support.

For dermatitis, the supporting rationale comes mainly from preclinical work:

- Glutamine suppressed DNFB-induced allergic contact dermatitis in mice, apparently by deactivating p38 MAPK through induction of MAPK phosphatase-1 (PMID 23076500).
- It induced MAPK phosphatase-1 via a Ca2+/ERK pathway (PMID 28955885).
- It attenuated itch in animal models via GRK2 induction (PMID 29530536).

Indirect clinical signals also exist in chemotherapy- or radiotherapy-induced mucositis and dermatitis, and in hand-foot skin reactions. However, these involve glutamine-containing supplements or elemental diets, and they do not establish efficacy in dermatitis as a disease. The link between short bowel syndrome and dermatitis is therefore weak. The prediction rests on a plausible anti-inflammatory mechanism rather than on clinical proof.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04019769](https://clinicaltrials.gov/study/NCT04019769) | Early Phase 1 | Withdrawn | 0 | Glutamine supplementation in people aged 5-65 with atopic dermatitis and other immune dysregulation. Withdrawn before enrolment, so no efficacy or safety data exist. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28588793](https://pubmed.ncbi.nlm.nih.gov/28588793/) | 2017 | RCT (double-blind; indirect) | Mol Clin Oncol | 50 head and neck cancer patients given oral glutamine (10 g three times daily) or placebo to reduce radio/chemotherapy-induced mucositis and dermatitis. |
| [32699632](https://pubmed.ncbi.nlm.nih.gov/32699632/) | 2020 | Clinical study (indirect) | Mol Clin Oncol | Glutamine-rich elemental diet (Elental®) examined for chemotherapy-induced dermatitis and raw wound areas. |
| [30587616](https://pubmed.ncbi.nlm.nih.gov/30587616/) | 2019 | Clinical study (indirect) | In Vivo | HMB/L-arginine/L-glutamine supplement assessed for preventing sorafenib-associated hand-foot skin reaction in hepatocellular carcinoma. |
| [24394143](https://pubmed.ncbi.nlm.nih.gov/24394143/) | 2013 | Clinical study (indirect) | Gan To Kagaku Ryoho | Abound™ (HMB, L-glutamine, L-arginine) evaluated for capecitabine-induced hand-foot syndrome. |
| [17984413](https://pubmed.ncbi.nlm.nih.gov/17984413/) | 2007 | Clinical study (indirect) | Arch Pediatr Adolesc Med | Glutamine-enriched enteral nutrition in very low-birth-weight infants; effect on allergic and infectious disease incidence in the first year. |
| [22727501](https://pubmed.ncbi.nlm.nih.gov/22727501/) | 2012 | Preclinical | J Dermatol Sci | Glutamine suppressed DNFB-induced allergic contact dermatitis and itching in an animal model. |
| [23076500](https://pubmed.ncbi.nlm.nih.gov/23076500/) | 2013 | Preclinical | J Invest Dermatol | Topical glutamine suppressed contact dermatitis in mice via p38 MAPK deactivation through MKP-1 induction. |
| [29530536](https://pubmed.ncbi.nlm.nih.gov/29530536/) | 2018 | Preclinical | J Invest Dermatol | L-Glutamine attenuated itch through rapid, ERK-dependent GRK2 induction. |
| [28955885](https://pubmed.ncbi.nlm.nih.gov/28955885/) | 2016 | Preclinical (mechanistic) | Biochem Biophys Rep | Glutamine up-regulated MKP-1 through the Ca2+/ERK cascade, supporting its anti-inflammatory activity. |

Two further retrieved papers (a broiler chicken study and a tear fluid amino acid analysis) are not relevant to human dermatitis and are not listed.

<!-- review:begin uk-lic-20261106-l-glutamine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation (valid status) was identified. The record carries a non-MHRA-style number, and no dosage form text, manufacturer or indication text was supplied, so the UK regulatory details should be verified against the MHRA register and the BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-l-glutamine-2 -->

<!-- review:begin uk-lt-20261225-l-glutamine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name L-Glutamine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00647036](https://clinicaltrials.gov/study/NCT00647036) | Microbial Invasion During Parenteral Nutrition in Surgical Infants Receiving Glutamine | Phase 4 | Completed | 60 | Institute of Child Health, 30 Guilford Street | 2009-07 – 2012-05 |
| [NCT00943020](https://clinicaltrials.gov/study/NCT00943020) | Effects of Glutamine on Gastric Emptying | Phase 4 | Completed | 15 | Nottingham Digestive Diseases Centre Biomedical Research Unit | 2009-07 – 2009-11 |
| [NCT00985205](https://clinicaltrials.gov/study/NCT00985205) | The RE-ENERGIZE Study: RandomizEd Trial of ENtERal Glutamine to minimIZE Thermal Injury | Phase 3 | Unknown | 1201 | University Hospitals Birmingham NHS Foundation Trust · St Helens & Knowsley Teaching Hospitals · Chelsea and Westminster Hospital and 3 more site(s) | 2010-12 – 2021-12 |
| [NCT01750138](https://clinicaltrials.gov/study/NCT01750138) | SNE1725: Can Oral Glutamine Facilitate Early Return of Gut Function | N/A | Unknown | 206 | Scarborough District Hospital | 2011-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-l-glutamine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 091101000AAFFFF | Glutamine 500mg capsules | Other amino acidandnutritional agent preparations |
| 090401000AABWBW | Glutamine 5g oral powder sachets sugar free | Other food for special diet preparations |
| 090401000BBIDBW | GlutaminOx 5g oral powder sachets sugar free | Other food for special diet preparations |
| 090402000BBQIA0 | Impact with Glutamine liquid | Enteral nutrition |
| 091101000BBPXFF | Quest L-Glutamine 500mg capsules | Other amino acidandnutritional agent preparations |
| 091101000BBQPFF | Solgar L-Glutamine 500mg capsules | Other amino acidandnutritional agent preparations |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-l-glutamine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For L-Glutamine the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 6 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Proprietary compound preparation BNF 0911010 | 2 |
| BNF product | Generic compound preparation BNF 0911010 | 1 |
| BNF product | Generic compound foods for special diets | 1 |
| BNF product | Proprietary compound foods for special diets | 1 |
| BNF product | Proprietary compound enteral nutrition | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-l-glutamine-1 -->

## Safety Considerations

No usable warning, contraindication or interaction data were compiled for this report. No drug-interaction records were found, and no knowledge-graph contraindicated diseases were listed.

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Evidence is L4 at best for dermatitis, and L5 for all other predictions. This is best treated as a research question rather than a candidate for clinical use.

<!-- review:begin uk-lic-20261031-l-glutamine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The TxGNN scores are high, but the only dermatitis trial was withdrawn with no participants, and the supporting literature is preclinical or indirect (mostly supplement combinations in cancer-therapy skin toxicity). Evidence is L4 at best for dermatitis, and L5 for all other predictions." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-10-31, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261031-l-glutamine-1 -->

**To proceed, the following is needed:**
- Mechanism-of-action data for L-glutamine
- Safety information (warnings, contraindications and interactions) from the SmPC and BNF
- Verified UK authorisation details, including dosage form and approved indication
- Controlled clinical studies of glutamine in a defined dermatitis population (for example, atopic or contact dermatitis), with the route of administration clarified (oral versus topical)
- Evidence clarifying whether the dermatitis signal is specific to glutamine rather than to the combination supplements studied

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The TxGNN scores are high, but the only dermatitis trial was withdrawn with no participants, and the supporting literature is preclinical or" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "Only one single-ingredient authorisation (valid status) was identified. The record carries a non-MHRA-style number, and no dosage form text," | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism-of-action data for L-glutamine are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: l-glutamine prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4d99b233-992f-4adb-aaab-ef0021a3807f) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

