---
layout: default
title: Nicardipine Hcl
parent: Model Prediction Only (L5)
nav_order: 493
evidence_level: L5
indication_count: 4
drugbank_id: DB00622
monitor_inn: "Nicardipine"
predicted_indications: ["pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "malignant hypertensive renal disease", "Braddock syndrome"]
last_modified_at: 2026-12-22
description: "Nicardipine Hcl: predicted new indication Pulmonary hypertension owing to lung disease and/or hypoxia (evidence level L5). In the UK: 9 NHSBSA BNF presentation codes"
---

# Nicardipine Hcl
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

## Nicardipine Hcl: Pulmonary hypertension owing to lung disease and/or hypoxia
{: .text-alpha }

## One-Sentence Summary

Nicardipine is a dihydropyridine calcium channel blocker that relaxes vascular smooth muscle.
The TxGNN model predicts it may be relevant to **pulmonary hypertension owing to lung disease and/or hypoxia**, but there are **no registered clinical trials** and **no publications that directly study nicardipine for this condition**; the retrieved literature mainly points to a hypoxia-related safety signal.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension owing to lung disease and/or hypoxia |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nicardipine hcl: "Nicardipine inhibits the transmembrane influx of calcium ions into cardiac muscle and smooth muscle without changing serum calcium concentrations. The contractile processes of cardiac muscle and vascular smooth muscle are dependent upon the movement of extracellular calcium ions into these cells through specific ion channels." ([DailyMed: Nicardipine Hydrochloride In Sodium Chloride (nicardipine hydrochloride) prescribing information, WG Critical Care, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ffe6b6f-b8bc-413f-9bec-7639e9d71d3d), label version 2026-07-31; accessed 2026-12-21.) Nicardipine belongs to the dihydropyridine calcium channel blocker class, which lowers vascular tone by blocking calcium entry into vascular smooth muscle. In theory, this could reduce pulmonary vascular resistance.

However, the mechanistic argument is weak and points in the opposite direction in this setting. In lung disease and hypoxia, hypoxic pulmonary vasoconstriction diverts blood towards better-ventilated lung regions. Systemic vasodilators such as nicardipine can blunt this protective reflex, worsen ventilation-perfusion matching and aggravate hypoxaemia. The retrieved literature includes a pharmacovigilance study linking dihydropyridine calcium channel blockers to hypoxia and a case report of nicardipine-induced acute respiratory failure. These describe a safety concern, not a therapeutic benefit.

The high TxGNN score is a computational prediction only and is not supported by clinical data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the retrieved publications evaluates nicardipine as a treatment for pulmonary hypertension owing to lung disease and/or hypoxia. The most relevant items are listed below; most concern hypoxia more broadly, and several are preclinical.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37309986](https://pubmed.ncbi.nlm.nih.gov/37309986/) | 2023 | Pharmacovigilance study | Clin Pharmacol Ther | WHO VigiBase analysis of the reporting association between dihydropyridine calcium channel blockers and hypoxia, based on their negative effect on hypoxic pulmonary vasoconstriction |
| [37143457](https://pubmed.ncbi.nlm.nih.gov/37143457/) | 2023 | Case report / Review | Clin Case Rep | Nicardipine-induced acute respiratory failure, linked to interference with hypoxic pulmonary vasoconstriction |
| [2693295](https://pubmed.ncbi.nlm.nih.gov/2693295/) | 1989 | Review | Fundam Clin Pharmacol | Calcium antagonists' effects on the central nervous system, including cerebral ischaemia, vasospasm and hypoxia |
| [1735870](https://pubmed.ncbi.nlm.nih.gov/1735870/) | 1992 | Review | J Post Anesth Nurs | Acute postoperative hypertension in patients with pre-existing hypertension |
| [7645376](https://pubmed.ncbi.nlm.nih.gov/7645376/) | 1995 | Animal study | Acta Paediatr Jpn | Effect of nicardipine on cerebral blood flow in postasphyxial newborn piglets |
| [2391009](https://pubmed.ncbi.nlm.nih.gov/2391009/) | 1990 | Case series | Dev Med Child Neurol | Nicardipine infusion in four severely asphyxiated newborns; marked blood pressure falls in some infants |
| [14751848](https://pubmed.ncbi.nlm.nih.gov/14751848/) | 2004 | In vitro study | Am J Physiol Lung Cell Mol Physiol | Calcium signalling to 5-HT in rat small intrapulmonary artery, relevant to hypoxic pulmonary vasoconstriction |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0206020Q0AAAAAA | Nicardipine 20mg capsules | Nicardipine hydrochloride |
| 0206020Q0AAAFAF | Nicardipine 20mg/5ml oral liquid | Nicardipine hydrochloride |
| 0206020Q0AAABAB | Nicardipine 30mg capsules | Nicardipine hydrochloride |
| 0206020Q0AAACAC | Nicardipine 30mg modified-release capsules | Nicardipine hydrochloride |
| 0206020Q0AAADAD | Nicardipine 45mg modified-release capsules | Nicardipine hydrochloride |
| 0206020Q0BBAAAA | Cardene 20mg capsules | Nicardipine hydrochloride |
| 0206020Q0BBABAB | Cardene 30mg capsules | Nicardipine hydrochloride |
| 0206020Q0BBACAC | Cardene SR 30mg capsules | Nicardipine hydrochloride |
| 0206020Q0BBADAD | Cardene SR 45mg capsules | Nicardipine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Detailed label warnings and contraindications are not available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Of particular relevance to this prediction, the retrieved literature describes hypoxia and acute respiratory failure associated with nicardipine and other dihydropyridine calcium channel blockers, especially in patients with a pulmonary shunt.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a computational score. No trials or direct studies exist for this disease, and the available literature suggests a plausible harm (worsened hypoxaemia) rather than benefit, so the evidence level is L5.

**To proceed, the following is needed:**
- Detailed mechanism of action data
- Preclinical or clinical data showing that nicardipine lowers pulmonary pressure without worsening gas exchange in hypoxic lung disease
- A full safety review against the SmPC and BNF, focusing on hypoxia and ventilation-perfusion matching
- Clarification of the approved indications held under the UK product records

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nicardipine Hydrochloride In Sodium Chloride (nicardipine hydrochloride) prescribing information, WG Critical Care, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ffe6b6f-b8bc-413f-9bec-7639e9d71d3d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

