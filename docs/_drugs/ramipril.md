---
layout: default
title: Ramipril
parent: Model Prediction Only (L5)
nav_order: 534
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Ramipril: predicted new indication Pulmonary hypertension with unclear multifactorial mechanism (evidence level L5). Approved use: Hypertension (also stroke and cerebrovascular disorders…"
monitor_inn: "Ramipril"
predicted_indications: ["pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "malignant hypertensive renal disease", "Braddock syndrome", "brain stem infarction", "Prinzmetal angina", "intracerebral hemorrhage", "ABri amyloidosis", "cerebral artery occlusion"]
---

# Ramipril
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

## Ramipril: From Hypertension to pulmonary hypertension with unclear multifactorial mechanism (Prediction-Only)
{: .text-alpha }

## One-Sentence Summary

Ramipril is an angiotensin-converting enzyme (ACE) inhibitor, originally used to treat hypertension and to reduce stroke and cerebrovascular risk.
The TxGNN model predicts it may be effective for **pulmonary hypertension with unclear multifactorial mechanism**, but **no clinical trials and no supporting publications** were found for this indication. The closest supporting literature (preclinical, one animal study) relates to the related prediction of pulmonary hypertension owing to lung disease and/or hypoxia.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (also stroke and cerebrovascular disorders, cerebral infarction) |
| Predicted New Indication | Pulmonary hypertension with unclear multifactorial mechanism |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (36 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 36 |
| Recommended Decision | Hold |

*Note: The data compiled for this report contain 9 ranked predictions. The top-ranked prediction has no supporting studies. The best-supported prediction is **cerebral artery occlusion** (L4, preclinical and one small clinical study); it is discussed under "Other Predictions" below.*

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ramipril: "Ramipril and ramiprilat inhibit ACE in human subjects and animals. Angiotensin converting enzyme is a peptidyl dipeptidase that catalyzes the conversion of angiotensin I to the vasoconstrictor substance, angiotensin II. Angiotensin II also stimulates aldosterone secretion by the adrenal cortex." ([DailyMed: ramipril prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=245d3580-77c6-4c0f-b324-c8514b792c59), label version 2026-11-11; accessed 2026-11-19.) Based on known pharmacology, ramipril is an ACE inhibitor. It reduces the conversion of angiotensin I to angiotensin II, lowering angiotensin II-mediated vasoconstriction and vascular remodelling.

Its efficacy in systemic hypertension is established. Because the renin-angiotensin system is also implicated in pulmonary vascular tone and remodelling, ACE inhibition is mechanistically plausible in pulmonary hypertension. This is a theoretical link only: no trials or literature were supplied for the top-ranked indication.

For the closely related prediction of pulmonary hypertension owing to lung disease and/or hypoxia, one 1996 rat study (PMID 9200213) reported that ramipril attenuated the effects of chronic hypoxia on pulmonary blood vessels. This is indirect, animal-only evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publications were retrieved for the top-ranked indication. The table below shows the most relevant publications for the related hypoxic pulmonary hypertension prediction (rank 2). Most other retrieved papers were off-topic and are omitted.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9200213](https://pubmed.ncbi.nlm.nih.gov/9200213/) | 1996 | Preclinical (animal) | Physiological Research | Ramipril (10 mg/kg daily) in rats exposed to chronic hypoxia lowered baseline perfusion pressure in the pulmonary vasculature, attenuating hypoxic pulmonary hypertension |
| [15671045](https://pubmed.ncbi.nlm.nih.gov/15671045/) | 2005 | Preclinical/Translational | European Heart Journal | ACE2 expression increased after myocardial infarction in rats and humans; only indirectly relevant |
| [18464162](https://pubmed.ncbi.nlm.nih.gov/18464162/) | 2008 | Preclinical (animal, renal) | Microcirculation | Ramipril or valsartan preserved peritubular capillaries; renal, not pulmonary |

## Other Predictions

| Predicted Indication | TxGNN Score | Evidence Level | Summary |
|------|------|------|------|
| Cerebral artery occlusion | 0.9974 | L5 | One small clinical study (PMID 8797135, 1996) of ramipril vs enalapril on cerebral blood flow in 15 elderly patients with asymptomatic carotid stenosis. Animal studies are mixed: ACE inhibition reduced infarction in normotensive but not hypertensive rats (PMID 20407464), and candesartan but not ramipril improved outcome (PMID 18300867). |
| Intracerebral haemorrhage | 0.9982 | L5 | Indirect animal data only (e.g. PMID 15721222); no direct clinical evidence |
| Malignant hypertensive renal disease | 0.9993 | L5 | Prediction only |
| Braddock syndrome | 0.9991 | L5 | Prediction only; no clear mechanistic rationale |
| Brain stem infarction | 0.9989 | L5 | Prediction only |
| Prinzmetal angina | 0.9983 | L5 | Prediction only; the single retrieved paper is unrelated to ramipril |
| ABri amyloidosis | 0.9979 | L5 | Prediction only; no clear mechanistic rationale |

<!-- review:begin uk-lt-20261225-ramipril-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ramipril as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00153101](https://clinicaltrials.gov/study/NCT00153101) | Effectiveness and Safety of Ramipril Alone Compared With Telmisartan Alone and in Combination With Ramipril in Patients at High Risk for Cardiovascula… | Phase 4 | Completed | 31546 | 502.373.1698 Boehringer Ingelheim Investigational Site · 502.373.1706 Boehringer Ingelheim Investigational Site · 502.373.1690 Boehringer Ingelheim Investigational Site and 18 more site(s) | 2001-11 |
| [NCT00274612](https://clinicaltrials.gov/study/NCT00274612) | Prospective Randomised Investigation of the Safety and Efficacy of Micardis® vs Ramipril Using ABPM | Phase 4 | Completed | 801 | Boehringer Ingelheim Investigational Site · York District Hospital | 2002-10 – 2003-11 |
| [NCT00095290](https://clinicaltrials.gov/study/NCT00095290) | Irbesartan Versus Placebo in Combination With Ramipril for Treatment of Albuminuria | Phase 4 | Completed | 400 | Local Institution | 2004-09 – 2005-11 |
| [NCT00542269](https://clinicaltrials.gov/study/NCT00542269) | Efficacy and Safety of Aliskiren/Ramipril/Amlodipine Compared With Ramipril/Amlodipine and Aliskiren/Amlodipine in Patients With Metabolic Syndrome | Phase 4 | Terminated | 178 | Addenbrookes Hospital | 2008-03 – 2009-07 |
| [NCT01037530](https://clinicaltrials.gov/study/NCT01037530) | Clinical and Cost Effectiveness of ACE Inhibitor, Ramipril, in Intermittent Claudicants | Phase 4 | Completed | 33 | Hull and East Yorkshire Hospitals | 2010-12 – 2012-12 |
| [NCT02924727](https://clinicaltrials.gov/study/NCT02924727) | Prospective ARNI vs ACE Inhibitor Trial to DetermIne Superiority in Reducing Heart Failure Events After MI | Phase 3 | Completed | 5669 | Novartis Investigative Site | 2016-12-09 – 2021-02-26 |
| [NCT03715998](https://clinicaltrials.gov/study/NCT03715998) | Firibastat or Ramipril After Acute Myocardial Infarction for Prevention of Left Ventricular Dysfunction | Phase 2 | Completed | 295 | Freeman Hospital Newcastle upon Tyne | 2019-06-04 – 2021-07-08 |
| [NCT01504828](https://clinicaltrials.gov/study/NCT01504828) | Cardiac Energetics and Function in Normal Human Ageing | N/A | Completed | 135 | Campus for Ageing and Vitality | 2012-07 – 2015-12 |
| [NCT00292162](https://clinicaltrials.gov/study/NCT00292162) | Curing Atrial Fibrillation in Heart Failure | N/A | Completed | 41 | Glasgow Royal Infirmary | 2007-01 – 2009-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ramipril-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205051R0AAAAAA | Ramipril 1.25mg capsules | Ramipril |
| 0205051R0AAAKAK | Ramipril 1.25mg tablets | Ramipril |
| 0205051R0AAAGAG | Ramipril 1.25mg/5ml oral liquid | Ramipril |
| 0205051R0AAADAD | Ramipril 10mg capsules | Ramipril |
| 0205051R0AAANAN | Ramipril 10mg tablets | Ramipril |
| 0205051R0AAAHAH | Ramipril 10mg/5ml oral solution | Ramipril |
| 0205051R0AABABA | Ramipril 10mg/5ml oral solution sugar free | Ramipril |
| 0205051R0AAAWAW | Ramipril 10mg/5ml oral suspension | Ramipril |
| 0205051R0AAABAB | Ramipril 2.5mg capsules | Ramipril |
| 0205051R0AAALAL | Ramipril 2.5mg tablets | Ramipril |
| 0205051R0AAAFAF | Ramipril 2.5mg/5ml oral liquid | Ramipril |
| 0205051R0AAATAT | Ramipril 2.5mg/5ml oral solution sugar free | Ramipril |
| 0205051R0AAACAC | Ramipril 5mg capsules | Ramipril |
| 0205051R0AAAMAM | Ramipril 5mg tablets | Ramipril |
| 0205051R0AAAEAE | Ramipril 5mg/5ml oral liquid | Ramipril |
| 0205051R0AAAZAZ | Ramipril 5mg/5ml oral solution sugar free | Ramipril |
| 0205051R0AAAJAJ | Ramipril 750micrograms/5ml oral liquid | Ramipril |
| 0205051S0AAAAAA | Felodipine 2.5mg modified-release / Ramipril 2.5mg tablets | Ramipril with calcium channel blocker |
| 0205051S0AAABAB | Felodipine 5mg modified-release / Ramipril 5mg tablets | Ramipril with calcium channel blocker |
| 0205051R0AAAIAI | Generic Tritace titration pack capsules | Ramipril |

Showing 20 of 36 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers. MHRA licence details should be checked in the MHRA register. Ramipril is classified in the BNF under ACE inhibitors (cardiovascular system).

<!-- review:begin uk-lic-20261124d-ramipril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation number above is in the format supplied in the data and does not follow the usual MHRA "PL" format. It should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-ramipril-1 -->

<!-- review:begin uk-lf-20261225-ramipril-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ramipril the data hold 36 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 36 |
| Single ingredient or combination | Combination product | 19 |
| Single ingredient or combination | Single ingredient | 17 |
| BNF product | Ramipril | 19 |
| BNF product | Tritace | 10 |
| BNF product | Lopace | 3 |
| BNF product | Felodipine/ramipril | 2 |
| BNF product | Triapin | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 36 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ramipril-1 -->

## Safety Considerations

**Contraindication-related conditions (from the knowledge graph, not label text):** kidney disease, liver disease, renal artery obstruction, hereditary angioedema, hypotensive disorder, neutropenia and agranulocytosis, systemic lupus erythematosus, scleroderma and systemic sclerosis, connective tissue disease, gallbladder disease, bone and cartilage disease.

**Drug Interactions (100 interactions recorded; examples shown):**
- **Major:** potassium citrate, potassium bicarbonate (risk of hyperkalaemia)
- **Moderate:** corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), acetylsalicylic acid, morphine, and several antidiabetic drugs (metformin, glimepiride, chlorpropamide, alogliptin, and SGLT2 inhibitors such as canagliflozin, dapagliflozin and empagliflozin)

Product-specific warnings and contraindications from the SmPC were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction rests on model output alone (L5), with no trials or literature. The only supporting evidence for related pulmonary hypertension is a single 1996 animal study. Ramipril is already marketed and well characterised, but there is no basis yet to pursue pulmonary hypertension as a new indication.

**To proceed, the following is needed:**
- Targeted literature review of ACE inhibitors in pulmonary hypertension, ideally with human data
- Detailed mechanism of action data to support the pulmonary vascular link
- Approved indication text and dosage form details for the UK products
- SmPC-based safety data (warnings and contraindications), and a review of the safety implications of the knowledge-graph contraindications, particularly renal disease
- If a repurposing direction is pursued, consider prioritising cerebral artery occlusion, which has the strongest (though still L4) evidence among the predictions

<!-- review:begin uk-lic-20261124c-ramipril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage form details for the UK marketing authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ramipril-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: ramipril prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=245d3580-77c6-4c0f-b324-c8514b792c59) |
| 2026-11-24 | Corrected: "Approved indication text and dosage form details for the UK marketing authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "The authorisation number above is in the format supplied in the data and does not follow the usual MHRA "PL" format. It should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 36 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

