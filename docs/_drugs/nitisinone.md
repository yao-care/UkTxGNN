---
layout: default
title: Nitisinone
parent: Model Prediction Only (L5)
nav_order: 449
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Nitisinone"
predicted_indications: ["renal tubular acidosis", "galactosemia", "serpinopathy with toxic serpin polymerization", "C1 inhibitor deficiency", "glycogen storage disease", "adult polyglucosan body disease", "glycogen storage disease due to glucose-6-phosphatase deficiency", "Griscelli syndrome", "granulomatous disease, chronic, X-linked", "ermine phenotype"]
description: "Nitisinone: predicted new indication Renal tubular acidosis (evidence level L5). In the UK: 10 NHSBSA BNF presentation codes"
---

# Nitisinone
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

## Nitisinone: Renal tubular acidosis
{: .text-alpha }

## One-Sentence Summary

Nitisinone was originally used to treat hereditary tyrosinaemia. The TxGNN model predicts it may be effective for **renal tubular acidosis**, but **no clinical trials and no publications** currently support this direction. This is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Renal tubular acidosis |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (10 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 10 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nitisinone: "Nitisinone is a competitive inhibitor of 4-hydroxyphenyl-pyruvate dioxygenase, an enzyme upstream of fumarylacetoacetate hydrolase (FAH) in the tyrosine catabolic pathway. By inhibiting the normal catabolism of tyrosine in patients with HT-1, nitisinone prevents the accumulation of the catabolic intermediates maleylacetoacetate and fumarylacetoacetate." ([DailyMed: Nityr (nitisinone) prescribing information, Cycle Pharmaceuticals Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=00fd1905-27e4-420e-8dc5-a69e4ddc1526), label version 2026-10-21; accessed 2026-11-19.) Based on the rationale in the data, nitisinone inhibits 4-hydroxyphenylpyruvate dioxygenase (HPPD) and is used in hereditary tyrosinaemia type 1. In that condition, renal tubular dysfunction (Fanconi-type proximal tubulopathy) is a recognised feature.

The link to renal tubular acidosis is therefore indirect. Treatment may improve tubular function secondary to tyrosinaemia, but nothing suggests it treats primary renal tubular acidosis. The high TxGNN score most likely reflects network proximity to tyrosinaemia-associated tubulopathy rather than a validated mechanism.

Other predictions are weaker still. These include galactosaemia, glycogen storage disease, serpin-related disorders (alpha-1 antitrypsin deficiency and C1 inhibitor deficiency), Griscelli syndrome and X-linked chronic granulomatous disease. Most share only liver-disease or metabolic-network features with tyrosinaemia, and none has a plausible direct mechanism. For galactosaemia and glycogen storage disease, the only support is general paediatric hepatology reviews.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature is available for renal tubular acidosis.

<!-- review:begin uk-lt-20261225-nitisinone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nitisinone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01916382](https://clinicaltrials.gov/study/NCT01916382) | Suitability of Nitisinone in Alkaptonuria 2 | Phase 3 | Unknown | 140 | Royal Liverpool Hospital | 2014-04 – 2020-02-02 |
| [NCT01828463](https://clinicaltrials.gov/study/NCT01828463) | Dose Response Study of Nitisinone in Alkaptonuria | Phase 2 | Completed | 40 | Royal Liverpool Hospital | 2013-05 – 2013-12 |
| [NCT01734889](https://clinicaltrials.gov/study/NCT01734889) | Taste and Palatability of Orfadin Suspension | Phase 1 | Completed | 18 | Birmingham Children's Hospital · Evelina Children's Hospital, St Thomas' Hospital · St Mary's Hospital | 2012-10 – 2013-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-nitisinone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0908010AFAAACAC | Nitisinone 10mg capsules | Nitisinone |
| 0908010AFAAADAD | Nitisinone 20mg capsules | Nitisinone |
| 0908010AFAAAAAA | Nitisinone 2mg capsules | Nitisinone |
| 0908010AFAAAEAE | Nitisinone 4mg/ml oral suspension sugar free | Nitisinone |
| 0908010AFAAABAB | Nitisinone 5mg capsules | Nitisinone |
| 0908010AFBBACAC | Orfadin 10mg capsules | Nitisinone |
| 0908010AFBBADAD | Orfadin 20mg capsules | Nitisinone |
| 0908010AFBBAAAA | Orfadin 2mg capsules | Nitisinone |
| 0908010AFBBAEAE | Orfadin 4mg/1ml oral suspension | Nitisinone |
| 0908010AFBBABAB | Orfadin 5mg capsules | Nitisinone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA product database. Dosage form and indication text are missing. NICE appraisal and BNF classification information is not included in the compiled data.

<!-- review:begin uk-lic-20261106-nitisinone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report lists one valid single-ingredient authorisation. The authorisation number appears to be a non-MHRA format, so it should be checked against the MHRA product database." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nitisinone-1 -->

<!-- review:begin uk-lf-20261225-nitisinone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nitisinone the data hold 10 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Nutrition and Blood | 10 |
| Single ingredient or combination | Single ingredient | 5 |
| Single ingredient or combination | Combination product | 5 |
| BNF product | Nitisinone | 5 |
| BNF product | Orfadin | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 10 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nitisinone-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): kidney disease, pyoureter, thrombocytopenia, leukopenia, hypophosphataemia and tyrosinaemia. These are database associations and need confirming against the SmPC.
- **Drug Interactions**: The interaction screen returned 100 interacting drugs. Most of those listed are of moderate severity, with armodafinil rated minor. Examples include:
  - amiodarone
  - amlodipine
  - nifedipine
  - ibuprofen
  - dexamethasone
  - pioglitazone
  - isotretinoin
  - abiraterone
  - apalutamide
  - aprepitant
  - atazanavir
  - baricitinib
  - bexarotene
  - bicalutamide
  - aldesleukin
  - amobarbital
  - avatrombopag
  - abametapir (topical)
  - ginger

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials or publications behind it (evidence level L5), and the proposed link to renal tubular acidosis is indirect and secondary to tyrosinaemia. Label-based safety data are also missing. The other nine predictions are similarly unsupported or only weakly supported by indirect reviews (L4–L5).

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to allow a proper mechanistic analysis
- SmPC warnings and contraindications for the UK products, to complete safety screening
- Confirmation of the UK product details (MHRA licence number, dosage form, approved indication)
- Evidence that nitisinone affects primary renal tubular acidosis, such as preclinical or mechanistic studies, or case series
- Review of renal and haematological safety signals (kidney disease, thrombocytopenia, leukopenia, hypophosphataemia) in the target population

<!-- review:begin uk-lic-20261124c-nitisinone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "SmPC warnings and contraindications for the UK product, to complete safety screening" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-nitisinone-1 -->

<!-- review:begin uk-lic-20261124c-nitisinone-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details (MHRA licence number, dosage form, approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-nitisinone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report lists one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nityr (nitisinone) prescribing information, Cycle Pharmaceuticals Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=00fd1905-27e4-420e-8dc5-a69e4ddc1526) |
| 2026-11-24 | Corrected: "SmPC warnings and contraindications for the UK product, to complete safety screening" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details (MHRA licence number, dosage form, approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 10 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

