---
layout: default
title: Triamterene
parent: Model Prediction Only (L5)
nav_order: 639
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
monitor_inn: "Triamterene"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "chronic pulmonary heart disease"]
description: "Triamterene: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 12 NHSBSA BNF presentation codes"
---

# Triamterene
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

## Triamterene: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Triamterene is a potassium-sparing diuretic, originally used for hypertension and congestive heart failure.
It rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of triamterene as: Amiloride-sensitive sodium channel, ENaC blocker ([ChEMBL CHEMBL585 (triamterene): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL585), CC BY-SA 3.0; accessed 2026-11-19.) Based on general pharmacology, triamterene is a potassium-sparing diuretic that blocks the epithelial sodium channel (ENaC) in the distal nephron. This promotes sodium loss and reduces fluid volume, which lowers blood pressure. It is already used for hypertension and congestive heart failure.

The link to malignant renovascular hypertension is weak. This condition is driven mainly by activation of the renin-angiotensin system and renal artery stenosis. A diuretic alone is unlikely to be adequate, and volume depletion could worsen renal perfusion. The high TxGNN score probably reflects similarity to the approved hypertension indication rather than independent evidence.

Other predictions for this drug follow the same pattern:
- **Malignant hypertensive renal disease** (0.9989): the score appears inherited from the parent hypertension indication. Hyperkalaemia risk in renal impairment makes triamterene a poor fit.
- **Pulmonary hypertension** (two forms, 0.9988): diuretics can relieve right-heart congestion, but there is no known action on pulmonary vascular remodelling.
- **Braddock syndrome** (0.9984): no mechanistic rationale is identifiable.
- **Chronic pulmonary heart disease** (0.9975): the most plausible of the group, as diuretics are used for volume overload in right-sided heart failure and triamterene is already used in congestive heart failure. The evidence remains indirect.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

The table below lists publications retrieved for the related predictions, and none of them directly supports the lead indication.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2924690](https://pubmed.ncbi.nlm.nih.gov/2924690/) | 1989 | Randomised crossover study (16 patients; classified as review) | Dtsch Med Wochenschr | Hydrochlorothiazide plus triamterene compared with a digitalis glycoside in chronic heart failure. Relevant to heart failure in general, not pulmonary heart disease specifically. |
| [1916562](https://pubmed.ncbi.nlm.nih.gov/1916562/) | 1991 | Clinical study | Fortschr Med | Fixed verapamil/triamterene/hydrochlorothiazide combination in 12 patients with chronic heart failure lowered blood pressure and heart rate over four weeks. Combination therapy, so triamterene's own effect cannot be isolated. |
| [2766837](https://pubmed.ncbi.nlm.nih.gov/2766837/) | 1989 | Case report | Chest | Low-pressure pulmonary oedema after a triamterene-hydrochlorothiazide tablet, thought to be due to the hydrochlorothiazide component. This is a safety signal, not efficacy evidence. |
| [5639361](https://pubmed.ncbi.nlm.nih.gov/5639361/) | 1968 | Preclinical (animal physiology) | J Physiol | Study of electrical potential across rat colon mucosa. Unrelated to the predicted indication. |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0202030W0AAAAAA | Triamterene 50mg capsules | Triamterene |
| 0202040H0AAAAAA | Co-triamterzide 50mg/25mg tablets | Co-triamterzide(Triamterene/hydrochlorothiazide) |
| 0202040H0BBAAAA | Dyazide 50mg/25mg tablets | Co-triamterzide(Triamterene/hydrochlorothiazide) |
| 0202030W0BBAAAA | Dytac 50mg capsules | Triamterene |
| 0202040V0BDAAAC | Dytide capsules | Triamterene with thiazides |
| 0202040U0BBAAAA | Frusene 50mg/40mg tablets | Triamterene with loop diuretics |
| 0202040V0BBAAAA | Kalspare tablets | Triamterene with thiazides |
| 0202040H0BCAAAA | Triam-Co 50mg/25mg tablets | Co-triamterzide(Triamterene/hydrochlorothiazide) |
| 0202040H0BDAAAA | Triamaxco 50mg/25mg tablets | Co-triamterzide(Triamterene/hydrochlorothiazide) |
| 0202040V0AAACAC | Triamterene 50mg / Benzthiazide 25mg capsules | Triamterene with thiazides |
| 0202040V0AAAAAA | Triamterene 50mg / Chlortalidone 50mg tablets | Triamterene with thiazides |
| 0202040U0AAAAAA | Triamterene 50mg / Furosemide 40mg tablets | Triamterene with loop diuretics |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the product's SmPC and the BNF classification for the licensed indications.

---

<!-- review:begin uk-lf-20261225-triamterene-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Triamterene the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 12 |
| Single ingredient or combination | Combination product | 11 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Triamterene with thiazides | 2 |
| BNF product | Triamterene | 1 |
| BNF product | Triamterene/hydrochlorothiazide | 1 |
| BNF product | Dyazide | 1 |
| BNF product | Dytac | 1 |
| BNF product | Dytide | 1 |
| BNF product | 5 further value(s) | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-triamterene-1 -->

## Safety Considerations

These should be verified against the SmPC.
- **Renal:** kidney disease, anuria, nephrolithiasis, nephrocalcinosis, acute urate nephropathy
- **Hepatic:** liver failure, liver disease, hepatic coma, hepatic encephalopathy
- **Metabolic and endocrine:** diabetes mellitus (type 1 and type 2), diabetic ketoacidosis, gout, hyperuricaemia, hyperparathyroidism, hypercalcaemia, acidosis, lactic acidosis
- **Other:** pancreatitis, gallbladder disease, systemic lupus erythematosus, folic acid deficiency anaemia, neonatal jaundice

**Drug Interactions:** 100 interactions were recorded. Those retrieved include:
- **Major:** potassium citrate (risk of hyperkalaemia)
- **Moderate:** metformin, canagliflozin, dapagliflozin, hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide, bupropion, morphine, dronabinol, bisacodyl, picosulfuric acid, polyethylene glycol with electrolytes
- **Minor:** famotidine, ranitidine, cimetidine, doxycycline, minocycline

Hyperkalaemia and renal function monitoring would be essential in any further assessment. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone, with no trials or supporting literature (Evidence Level L5). A diuretic is unlikely to be adequate for a renin-driven condition, and hyperkalaemia and renal risks make triamterene a poor fit for malignant renovascular hypertension. Chronic pulmonary heart disease (L4) is the only related prediction with a plausible indirect link, and it is better framed as a research question.

**To proceed, the following is needed:**
- Mechanism of action data and a clearer pharmacological rationale for the predicted condition
- Retrieval of SmPC warnings and contraindications to complete the safety review
- Controlled clinical evidence in the target population
- A hyperkalaemia and renal function monitoring plan for any further assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL585 (triamterene): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL585) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

