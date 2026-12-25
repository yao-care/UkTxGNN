---
layout: default
title: Trandolapril
parent: Model Prediction Only (L5)
nav_order: 632
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Trandolapril"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome", "chronic pulmonary heart disease"]
description: "Trandolapril: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the UK: 14 NHSBSA BNF presentation codes"
---

# Trandolapril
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

## Trandolapril: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Trandolapril is an ACE inhibitor originally used to treat hypertension.
The prediction rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for trandolapril: "Trandolapril is deesterified to the diacid metabolite, trandolaprilat, which is approximately eight times more active as an inhibitor of ACE activity. ACE is a peptidyl dipeptidase that catalyzes the conversion of angiotensin I to the vasoconstrictor, angiotensin II." ([DailyMed: trandolapril prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8143a6cf-dadc-4ef7-a8db-d16d7150ad34), label version 2025-10-31; accessed 2026-11-19.) Based on known pharmacology, trandolapril is an angiotensin-converting enzyme (ACE) inhibitor. Its efficacy in hypertension is established, and mechanistically it may be applicable to renovascular hypertension.

Renovascular hypertension is strongly driven by activation of the renin-angiotensin system, so blocking this pathway is biologically plausible. The predicted indication is also a severe form of the already-approved hypertension indication.

There are important caveats. The high TxGNN score likely reflects similarity to the approved hypertension indication rather than independent evidence. ACE inhibitors also carry a known risk of acute renal failure in bilateral renal artery stenosis, which is a direct safety concern in this population.

Other predictions in the list include malignant hypertensive renal disease (0.9992), pulmonary hypertension owing to lung disease and/or hypoxia (0.9992), pulmonary hypertension with unclear multifactorial mechanism (0.9992), Braddock syndrome (0.9988) and chronic pulmonary heart disease (0.9919). None has clinical trial support. Only the pulmonary hypertension and chronic pulmonary heart disease predictions have any literature, and that literature is preclinical or indirect.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for malignant renovascular hypertension.

For context, the literature found for related pulmonary predictions is indirect and mostly preclinical:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [8909991](https://pubmed.ncbi.nlm.nih.gov/8909991/) | 1996 | Preclinical (animal/ex vivo) | General Pharmacology | Trandolapril plus verapamil inhibited hypoxia-induced coronary vasospasm after ischaemia-reperfusion injury in dogs |
| [8989645](https://pubmed.ncbi.nlm.nih.gov/8989645/) | 1996 | Preclinical (animal) | J Card Fail | Long-term trandolapril treatment assessed for augmented vasoconstriction in rats with chronic heart failure |
| [7511729](https://pubmed.ncbi.nlm.nih.gov/7511729/) | 1994 | Preclinical (animal) | J Cardiovasc Pharmacol | Trandolapril regressed left ventricular hypertrophy in ageing spontaneously hypertensive rats |
| [9218195](https://pubmed.ncbi.nlm.nih.gov/9218195/) | 1997 | Preclinical (animal) | J Hypertens Suppl | Preclinical results for verapamil plus trandolapril on blood pressure and cardiovascular or metabolic disease |
| [8166049](https://pubmed.ncbi.nlm.nih.gov/8166049/) | 1994 | Review | Am J Cardiol | Molecular basis of regression of cardiac hypertrophy |
| [17393952](https://pubmed.ncbi.nlm.nih.gov/17393952/) | 2007 | Case report | J Natl Med Assoc | Pain from sickle cell disease resolved on an ACE inhibitor in one patient (indirect relevance) |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205051U0AAABAB | Trandolapril 1mg capsules | Trandolapril |
| 0205051U0AAACAC | Trandolapril 2mg capsules | Trandolapril |
| 0205051U0AAAGAG | Trandolapril 2mg/5ml oral suspension | Trandolapril |
| 0205051U0AAAFAF | Trandolapril 4mg capsules | Trandolapril |
| 0205051U0AAAAAA | Trandolapril 500microgram capsules | Trandolapril |
| 0205051U0BBABAB | Gopten 1mg capsules | Trandolapril |
| 0205051U0BBACAC | Gopten 2mg capsules | Trandolapril |
| 0205051U0BBADAF | Gopten 4mg capsules | Trandolapril |
| 0205051U0BBAAAA | Gopten 500microgram capsules | Trandolapril |
| 0205051U0BCABAB | Odrik 1mg capsules | Trandolapril |
| 0205051U0BCACAC | Odrik 2mg capsules | Trandolapril |
| 0205051U0BCAAAA | Odrik 500microgram capsules | Trandolapril |
| 0205051V0BBAAAA | Tarka modified-release capsules | Trandolapril with calcium channel blocker |
| 0205051V0AAAAAA | Verapamil 180mg modified-release / Trandolapril 2mg capsules | Trandolapril with calcium channel blocker |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the SmPC for the licensed indications.

<!-- review:begin uk-lic-20261106-trandolapril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is currently valid. Please check the SmPC for the licensed indications." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-trandolapril-1 -->

---

<!-- review:begin uk-lf-20261225-trandolapril-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Trandolapril the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 14 |
| Single ingredient or combination | Combination product | 9 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Trandolapril | 5 |
| BNF product | Gopten | 4 |
| BNF product | Odrik | 3 |
| BNF product | Tarka | 1 |
| BNF product | Trandolapril/verapamil hydrochloride | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-trandolapril-1 -->

## Cytotoxicity

Not applicable. Trandolapril is not an antineoplastic drug.

---

## Safety Considerations

- **Contraindications and disease associations (knowledge-graph derived, not label text):** The knowledge graph links trandolapril to caution or contraindication in several conditions. The most relevant to this report are:
  - Renal artery obstruction and kidney disease
  - Angioedema, including hereditary and ACE inhibitor-related forms
  - Aortic stenosis and hypertrophic cardiomyopathy
  - Hypotensive disorders
  - Liver disease
  - Neutropenia and agranulocytosis
  - Heart failure and some arrhythmias (ventricular tachycardia, atrioventricular block)

  These should be checked against the SmPC.
- **Drug Interactions:** 100 interactions were recorded. Major-level interactions include **potassium citrate** and **potassium bicarbonate**, which raise the risk of hyperkalaemia. Moderate-level interactions include corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), antidiabetic drugs (metformin, alogliptin, canagliflozin, dapagliflozin, empagliflozin, glimepiride, chlorpropamide), aspirin, morphine, bupropion, dronabinol, and bowel preparations (picosulfuric acid, polyethylene glycol with electrolytes).
- **Indication-specific concern:** Because the predicted indication involves renal artery disease, the risk of acute renal failure with ACE inhibitors in bilateral renal artery stenosis is particularly important. Renal function and potassium monitoring would be essential.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There is also a recognised renal safety concern in this setting.

**To proceed, the following is needed:**
- Mechanism of action data to support the mechanistic-link analysis
- Label-based warnings and contraindications from the SmPC and BNF, as the available safety data is knowledge-graph derived only
- Clinical or observational data on trandolapril in renovascular or malignant hypertension
- A renal safety and monitoring plan covering renal function and potassium, especially for renal artery stenosis
- Confirmation of the UK product details (PL number, dosage form, licensed indications)

<!-- review:begin uk-lic-20261124c-trandolapril-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details (PL number, dosage form, licensed indications)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-trandolapril-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: trandolapril prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8143a6cf-dadc-4ef7-a8db-d16d7150ad34) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details (PL number, dosage form, licensed indications)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

