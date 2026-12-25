---
layout: default
title: Bumetanide
parent: Model Prediction Only (L5)
nav_order: 114
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Bumetanide: predicted new indication Acute pulmonary heart disease (evidence level L5). Approved use: Congestive heart failure"
monitor_inn: "Bumetanide"
predicted_indications: ["acute pulmonary heart disease"]
---

# Bumetanide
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

## Bumetanide: From Congestive Heart Failure to Acute Pulmonary Heart Disease
{: .text-alpha }

## One-Sentence Summary

Bumetanide is a loop diuretic, originally used to treat congestive heart failure.
The TxGNN model predicts it may be effective for **acute pulmonary heart disease**, but there are currently **no registered clinical trials** and only **5 publications** (mostly general reviews of heart failure and diuretics), so the evidence for this specific new indication is weak.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Congestive heart failure (the approved indication text for the UK products is not available in the data compiled for this report) |
| Predicted New Indication | Acute pulmonary heart disease |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 (model prediction only; no studies specific to the predicted indication) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (11 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 11 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-bumetanide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Congestive heart failure (the approved indication text for the UK authorisation is not available in the data compiled for this report)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-bumetanide-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for bumetanide: "Bumetanide primarily inhibits the reabsorption of sodium and chloride in the proximal and distal tubules and in the loop of Henle. The high degree of diuresis is largely due to the unique site of action. The action on the distal tubule is independent of any inhibitory effect on carbonic anhydrase and aldosterone." ([DailyMed: Enbumyst (bumetanide) prescribing information, Corstasis USA LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d6f752c5-d2bd-4f77-9611-ca2110066d1f), label version 2026-08-27; accessed 2026-11-19.) Based on general pharmacology, bumetanide is a loop diuretic that inhibits the Na-K-2Cl cotransporter (NKCC2) in the thick ascending limb of the loop of Henle. This produces rapid natriuresis and diuresis.

Acute pulmonary heart disease (acute cor pulmonale) involves right ventricular overload, for example from pulmonary embolism or acute lung injury. Reducing right-sided preload and systemic venous congestion could plausibly relieve right ventricular distension and peripheral or hepatic congestion. This is the same principle that underpins bumetanide's use in congestive heart failure and volume overload.

This link is indirect. It rests on the drug's established use in heart failure, not on studies in acute pulmonary heart disease. The high TxGNN score is a computational prediction and probably reflects similarity to the approved heart failure indication. There is also a physiological caution: the failing right ventricle in acute cor pulmonale depends on adequate preload, so excessive diuresis could reduce cardiac output and make the condition worse.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [3304383](https://pubmed.ncbi.nlm.nih.gov/3304383/) | 1987 | Clinical haemodynamic study | Br J Clin Pharmacol | Intravenous bumetanide in 24 patients with coronary artery disease and acute exercise-induced or chronic heart failure. Cardiac index and pulmonary artery occluded pressure fell, while systemic arterial pressure and vascular resistance rose. |
| [6391889](https://pubmed.ncbi.nlm.nih.gov/6391889/) | 1984 | Review | Drugs | Review of bumetanide pharmacology and use. A potent loop diuretic for oedema in congestive heart failure, hepatic and renal disease and acute pulmonary congestion, with rapid onset (within 30 minutes) and a duration of 3 to 6 hours. |
| [19142155](https://pubmed.ncbi.nlm.nih.gov/19142155/) | 2009 | Review | Am J Ther | Reviews treatment options and recent trials in acute heart failure, where most patients are managed with diuretics. |
| [19843838](https://pubmed.ncbi.nlm.nih.gov/19843838/) | 2009 | Review | Ann Pharmacother | Compares the pharmacokinetics, safety, efficacy and cost of loop diuretics, and asks whether furosemide should be first line. |
| [39366035](https://pubmed.ncbi.nlm.nih.gov/39366035/) | 2024 | Cohort | Am J Emerg Med | Epidemiology of heart failure presentations to US emergency departments from 2016 to 2023. This is background data rather than evidence on bumetanide. |

None of these publications studies bumetanide specifically in acute pulmonary heart disease.

---

<!-- review:begin uk-lt-20261225-bumetanide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Bumetanide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03715153](https://clinicaltrials.gov/study/NCT03715153) | Efficacy and Safety of Bumetanide Oral Liquid Formulation in Children Aged From 2 to Less Than 7 Years Old With Autism Spectrum Disorder. | Phase 3 | Terminated | 211 | Colchester Hospital · ReCognition Health · The Winnicott Centre 195-197 Hathersage Road | 2018-10-04 – 2021-10-26 |
| [NCT03715166](https://clinicaltrials.gov/study/NCT03715166) | Efficacy and Safety of Bumetanide Oral Liquid Formulation in Children and Adolescents Aged From 7 to Less Than 18 Years Old With Autism Spectrum Disor… | Phase 3 | Terminated | 211 | Forward Thinking Birmingham_Birmingham Women's and Children's NHS Foundation Trust · ReCognition Health · The Winnicott Centre | 2018-09-24 – 2021-09-13 |
| [NCT01434225](https://clinicaltrials.gov/study/NCT01434225) | NEMO1:NEonatal Seizure Using Medication Off-patent | Phase 1/2 | Completed | 14 | Leeds General Infirmary · University College London Hospitals NHS Foundation Trust | 2011-08 – 2013-06 |
| [NCT02582476](https://clinicaltrials.gov/study/NCT02582476) | Bumetanide in Hypokalaemic Periodic Paralysis | Phase 2 | Terminated | 12 | MRC Centre for Neuromuscular Disorders | 2015-01 – 2017-05-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-bumetanide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0202020D0AAAEAE | Bumetanide 1mg tablets | Bumetanide |
| 0202020D0AAADAD | Bumetanide 1mg/5ml oral solution sugar free | Bumetanide |
| 0202020D0AAABAB | Bumetanide 2mg/4ml solution for injection ampoules | Bumetanide |
| 0202020D0AAAFAF | Bumetanide 5mg tablets | Bumetanide |
| 0202020D0AAAGAG | Bumetanide 5mg/5ml oral suspension | Bumetanide |
| 0202040D0AAAAAA | Amiloride 5mg / Bumetanide 1mg tablets | Amiloride hydrochloride with loop diuretics |
| 0202080C0AAAAAA | Bumetanide 500microg/Pot chlor 573mg (pot 7.7mmol) MR tab | Bumetanide/potassium |
| 0202020D0BBAAAE | Burinex 1mg tablets | Bumetanide |
| 0202020D0BBABAF | Burinex 5mg tablets | Bumetanide |
| 0202040D0BBAAAA | Burinex A 5mg/1mg tablets | Amiloride hydrochloride with loop diuretics |
| 0202080C0BBAAAA | Burinex K modified-release tablets | Bumetanide/potassium |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the BNF classification and the current SmPC for the authorised indications. Whether NICE has appraised any indication was not covered by the data compiled for this report.

---

<!-- review:begin uk-lf-20261225-bumetanide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Bumetanide the data hold 11 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 11 |
| Single ingredient or combination | Combination product | 6 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Bumetanide | 5 |
| BNF product | Burinex | 2 |
| BNF product | Amiloride hydrochloride with loop diuretic | 1 |
| BNF product | Bumetanide/potassium | 1 |
| BNF product | Burinex-A | 1 |
| BNF product | Burinex-K | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 11 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-bumetanide-1 -->

## Safety Considerations

**Contraindication-related conditions (from the TxGNN knowledge graph, not label text):**
The knowledge graph links bumetanide to the following conditions as contraindications or cautions: liver disease, hepatic coma and hepatic encephalopathy, gallbladder disease, thrombocytopenia, potassium deficiency, diabetes mellitus, diabetic ketoacidosis, hyperuricaemia, anuria, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disease, and hearing disorders or auditory system disease. These should be checked against the SmPC.

**Drug Interactions:**
A total of 100 interactions were recorded. Examples from the first 20 are:
- **Moderate:** acarbose, metformin, alogliptin and albiglutide (antidiabetic agents); corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, beclomethasone); amphotericin B formulations; omeprazole and rabeprazole; bupropion; morphine; bisacodyl; acetohexamide.
- **Minor:** doxycycline, acetylsalicylic acid.

**Specific concern for the proposed use:** reducing preload in acute right ventricular failure may lower cardiac output.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible but indirect. There are no clinical trials and no studies in acute pulmonary heart disease, and the physiological risk of preload reduction in acute right ventricular failure is not addressed by the available evidence.

**To proceed, the following is needed:**
- Clinical or mechanistic studies of loop diuretics in acute cor pulmonale, particularly on haemodynamic safety
- Detailed mechanism of action data
- The approved indication text, warnings and contraindications from the SmPC
- Review of current guidelines on managing acute right ventricular failure, to see where diuretics are positioned
- Dosage form and manufacturer details for the UK products

<!-- review:begin uk-lic-20261124c-bumetanide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Dosage form and manufacturer details for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-bumetanide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Enbumyst (bumetanide) prescribing information, Corstasis USA LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d6f752c5-d2bd-4f77-9611-ca2110066d1f) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Congestive heart failure (the approved indication text for the UK authorisation is not available in the data compiled for this report) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Dosage form and manufacturer details for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 11 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

