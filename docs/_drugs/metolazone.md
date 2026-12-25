---
layout: default
title: Metolazone
parent: Model Prediction Only (L5)
nav_order: 408
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Metolazone"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
description: "Metolazone: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 11 NHSBSA BNF presentation codes"
---

# Metolazone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Metolazone: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Metolazone is a thiazide-like diuretic, originally used to treat hypertension.
but there are currently **no registered clinical trials** and **no relevant publications** supporting this direction. The evidence is model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (11 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 11 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of metolazone as: Thiazide-sensitive sodium-chloride cotransporter inhibitor ([ChEMBL CHEMBL878 (metolazone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL878), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, metolazone is a thiazide-like diuretic that inhibits the Na+/Cl- cotransporter in the distal convoluted tubule. Its efficacy in hypertension is established, and mechanistically a diuretic could reduce volume load in other hypertensive conditions.

Malignant renovascular hypertension is a severe, renin-driven form of hypertension. A diuretic could plausibly lower volume load, but thiazide-type agents are not first-line here. Management centres on blood pressure control and revascularisation, and RAAS blockade is hazardous in bilateral renal artery stenosis. The high TxGNN score most likely reflects the similarity of this condition to the original hypertension indication rather than any specific supporting evidence.

Other predicted indications are also weakly supported:
- **Malignant hypertensive renal disease** (score 0.9984): metolazone retains efficacy at reduced GFR and is used with loop diuretics for diuretic resistance, but this is a hypertensive emergency where parenteral agents and rapid controlled blood pressure reduction are standard. Oral metolazone has no established role, and there is a risk of excessive volume or electrolyte depletion.
- **Pulmonary hypertension (unclear multifactorial mechanism, and owing to lung disease/hypoxia)** (score 0.9983): diuretics offer indirect symptomatic relief of right-heart volume overload, but metolazone does not act on the pulmonary vascular mechanisms driving the disease.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top predicted indication.

For the fourth-ranked prediction (pulmonary hypertension owing to lung disease and/or hypoxia), one paper was retrieved. It is preclinical and does not support the indication:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2916665](https://pubmed.ncbi.nlm.nih.gov/2916665/) | 1989 | Preclinical/Basic research | The American Journal of Physiology | In rats, binding of [3H]metolazone to thiazide receptors in the renal cortex fell by about 90% after 10 minutes of acute renal ischaemia, and this was reversible. It concerns renal receptor biology, not pulmonary hypertension. |

<!-- review:begin uk-lt-20261225-metolazone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Metolazone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04860011](https://clinicaltrials.gov/study/NCT04860011) | DAPAgliflozin Versus Thiazide Diuretic in Patients With Heart Failure and Diuretic RESISTance | Phase 3 | Unknown | 61 | Glasgow Royal Infirmary · Queen Elizabeth University Hospital | 2021-04-27 – 2023-04-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-metolazone-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0202010V0AAAMAM | Metolazone 1.25mg/5ml oral liquid | Metolazone |
| 0202010V0AAAFAF | Metolazone 1mg/5ml oral liquid | Metolazone |
| 0202010V0AAANAN | Metolazone 2.5mg tablets | Metolazone |
| 0202010V0AAAKAK | Metolazone 2.5mg/5ml oral liquid | Metolazone |
| 0202010V0AAAJAJ | Metolazone 500micrograms/5ml oral liquid | Metolazone |
| 0202010V0AAAAAA | Metolazone 5mg tablets | Metolazone |
| 0202010V0AAAHAH | Metolazone 5mg/5ml oral liquid | Metolazone |
| 0202010V0BBAAAA | Metenix 5mg tablets | Metolazone |
| 0202010V0BFAAAA | Xaqua 5mg tablets | Metolazone |
| 0202010V0BEAAAN | Zaroxolyn 2.5mg tablets | Metolazone |
| 0202010V0BEABAA | Zaroxolyn 5mg tablets | Metolazone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and approved indication text are not available, so please check the current SmPC and BNF entry.

<!-- review:begin uk-lic-20261106-metolazone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Note: the licence data compiled for this report contain one valid single-ingredient authorisation. Dosage form and approved indication text are not available, so please check the current SmPC and BNF entry." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-metolazone-1 -->

<!-- review:begin uk-lf-20261225-metolazone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Metolazone the data hold 11 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 11 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Metolazone | 7 |
| BNF product | Zaroxolyn | 2 |
| BNF product | Metenix | 1 |
| BNF product | Xaqua | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 11 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-metolazone-1 -->

## Safety Considerations

**Contraindication signals from the knowledge graph** (drug-disease relationships in the TxGNN knowledge graph, not label text):
- Fluid and electrolyte or metabolic: potassium deficiency, hypercalcaemia, phosphorus metabolism disease, nephrocalcinosis, gout, anuria
- Hepatic: liver failure, hepatic coma, hepatic encephalopathy
- Diabetes-related: diabetes mellitus, diabetic ketoacidosis
- Cardiovascular and autonomic: orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy
- Other: pancreatitis, systemic lupus erythematosus (including paediatric), HELLP syndrome

**Drug Interactions:** 100 interactions were identified in the interaction database; examples are below.
- Moderate: acarbose, alogliptin, albiglutide (antidiabetic agents, possible loss of glycaemic control); hydrocortisone, dexamethasone, betamethasone, triamcinolone, beclomethasone (corticosteroids); amphotericin B (including lipid complex); omeprazole, rabeprazole; bupropion; morphine; bisacodyl; cholecalciferol; calcium phosphate
- Minor: doxycycline, hyoscyamine, atropine

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN score. There are no clinical trials and no relevant clinical literature. The clinical rationale is weak, because first-line management of malignant renovascular hypertension relies on RAAS blockade and revascularisation, and parenteral agents are standard in hypertensive emergencies. Metolazone also carries a risk of volume and electrolyte depletion in these settings.

**To proceed, the following is needed:**
- Mechanism of action data, to allow mechanistic-link analysis
- SmPC and BNF warnings and contraindications for formal safety screening
- Approved indication text, dosage form and manufacturer details for the UK products
- Clinical or observational evidence in the predicted indication, followed by a specialist (nephrology/cardiology) review of whether any role exists beyond adjunctive diuretic use

<!-- review:begin uk-lic-20261124c-metolazone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text, dosage form and manufacturer details for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-metolazone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Note: the licence data compiled for this report contain one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL878 (metolazone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL878) |
| 2026-11-24 | Corrected: "Approved indication text, dosage form and manufacturer details for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 11 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

