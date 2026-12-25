---
layout: default
title: Fusidic Acid
parent: Model Prediction Only (L5)
nav_order: 309
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Fusidic acid"
predicted_indications: ["exposure keratitis", "non-human animal disease", "otitis externa", "postinfectious vasculitis", "post-bacterial disorder", "post-infectious syndrome", "infective urethral stricture", "Chagas cardiomyopathy", "infection-related hemolytic uremic syndrome", "parasitic eyelid infestation"]
description: "Fusidic Acid: predicted new indication Exposure keratitis (evidence level L5). In the UK: 14 NHSBSA BNF presentation codes"
---

# Fusidic Acid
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

## Fusidic Acid: Exposure keratitis
{: .text-alpha }

## One-Sentence Summary

Fusidic acid is an antibiotic that inhibits bacterial protein synthesis, originally used for bacterial infections (particularly Gram-positive skin and soft tissue infections).
The TxGNN model predicts it may be useful for **exposure keratitis**,
but there are currently **no registered clinical trials** and only **1 indirect publication** (a case series), so the evidence is very limited.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Exposure keratitis |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Fusidic acid blocks bacterial protein synthesis by inhibiting elongation factor G (EF-G). It is particularly active against Gram-positive bacteria such as *Staphylococcus aureus*. This description draws on the rationale recorded for the prediction. ChEMBL (EMBL-EBI) records the mechanism of action of fusidic acid as: Elongation factor G inhibitor ([ChEMBL CHEMBL374975 (fusidic acid): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL374975), CC BY-SA 3.0; accessed 2026-11-19.)

Exposure keratitis is a disorder of the corneal surface, usually caused by incomplete eyelid closure and drying, and the damaged cornea can become secondarily infected. Any benefit from fusidic acid would be limited to treating or preventing bacterial superinfection. It would not address the underlying disease. The UK BNF prescribing codes include an ocular formulation (fusidic acid viscous eye drops 1%), which fits the ocular route, although route compatibility has not yet been assessed.

<!-- review:begin uk-lic-20261124c-fusidic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The UK product recorded is an ocular formulation (fusidic acid viscous eye drops 1%), which fits the ocular route, although route compatibility has not yet been assessed." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-fusidic_acid-1 -->

The only linked publication is a case series of ocular *Tsukamurella* infections. It is indirect and does not evaluate fusidic acid for this condition. The high model score therefore comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31246677](https://pubmed.ncbi.nlm.nih.gov/31246677/) | 2019 | Case series | Cornea | Largest case series of *Tsukamurella* ophthalmic infections, covering clinical spectrum, risk factors, treatment and outcome. Indirect evidence; fusidic acid was not evaluated for exposure keratitis |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1103010H0AAAAAA | Fusidic acid 1% modified-release eye drops | Fusidic acid |
| 1310012F0AAABAB | Fusidic acid 2% cream | Fusidic acid |
| 1310012F0AAACAC | Fusidic acid 2% gel | Fusidic acid |
| 0501070M0AAAAAA | Fusidic acid 250mg/5ml oral suspension | Fusidic acid |
| 1304000F0AACCCC | Betamethasone valerate 0.1% / Fusidic acid 2% cream | Betamethasone valerate |
| 1304000F0BCACCC | Fucibet Lipid cream | Betamethasone valerate |
| 1304000F0BCABCC | Fucibet cream | Betamethasone valerate |
| 1310012F0BBABAC | Fucidin 2% gel | Fusidic acid |
| 1310012F0BBAAAB | Fucidin 20mg/g cream | Fusidic acid |
| 0501070M0BBAAAA | Fucidin 250mg/5ml oral suspension | Fusidic acid |
| 1304000X0BHABCB | Fucidin H cream | Hydrocortisone acetate |
| 1103010H0BBAAAA | Fucithalmic 1% eye drops | Fusidic acid |
| 1304000X0AACBCB | Hydrocortisone acetate 1% / Fusidic acid 2% cream | Hydrocortisone acetate |
| 1304000F0BHAACC | Xemacort 20mg/g / 1mg/g cream | Betamethasone valerate |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is the code held in the compiled record and is not in the standard PL number format. Please verify it against the MHRA register.

---

<!-- review:begin uk-lf-20261225-fusidic_acid-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Fusidic Acid the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 10 |
| BNF chapter | Eye | 2 |
| BNF chapter | Infections | 2 |
| Single ingredient or combination | Combination product | 10 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Fusidic acid (Topical) | 2 |
| BNF product | Fucibet | 2 |
| BNF product | Fucidin (Topical Cream/Gel) | 2 |
| BNF product | Fusidic acid (Eye) | 1 |
| BNF product | Fusidic acid (Systemic) | 1 |
| BNF product | Betamethasone valerate (Topical) | 1 |
| BNF product | 5 further value(s) | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-fusidic_acid-1 -->

## Safety Considerations

The following are drawn from knowledge-graph contraindication associations, not from product label text, so they should be treated as signals to verify rather than confirmed contraindications. Conditions flagged include:

- **Eye-related:** herpes simplex virus keratitis, open-angle glaucoma, glaucoma, ocular hypertension, eye infectious disease, conjunctivitis
- **Liver, kidney and gallbladder:** liver failure, liver disease, kidney disease, gallbladder disease
- **Gastrointestinal:** *Clostridium difficile* colitis, colitis, perinatal necrotizing enterocolitis
- **Metabolic and electrolyte:** diabetes mellitus, diabetic ketoacidosis, potassium deficiency, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disease
- **Cardiac:** atrial fibrillation, atrioventricular block, Adams-Stokes syndrome, Wolff-Parkinson-White syndrome
- **Neuromuscular and respiratory:** myasthenia gravis, neuromuscular junction disease, respiratory failure
- **Other:** pyoureter, central nervous system origin vertigo, oesophageal dyskinesia

Many of these associations look unrelated to a topical ocular product and probably reflect systemic exposure or class-level links in the graph. Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by model score and mechanistic plausibility. There are no clinical trials, the single publication is an indirect case series, and any benefit would be limited to managing secondary bacterial infection. This overlaps with existing antibiotic practice and does not treat the underlying condition.

**To proceed, the following is needed:**
- Product label information (indications, warnings, contraindications) for the UK ocular formulation
- Detailed mechanism of action data
- Evidence of fusidic acid use in infected exposure keratitis, such as microbiological susceptibility data for corneal isolates and comparative clinical studies against current topical antibiotics
- Route and formulation compatibility assessment
- Review of the knowledge-graph contraindication signals for relevance to topical ocular use

**Other predictions reviewed:** The remaining nine predictions (for example otitis externa, postinfectious vasculitis and Chagas cardiomyopathy) also have no clinical trial support. Otitis externa has plausible Gram-positive coverage, but its literature is mostly veterinary or bacteriological surveys. It is best treated as a research question rather than a candidate for progression.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so this description draws on the rationale recorded for the prediction" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [ChEMBL CHEMBL374975 (fusidic acid): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL374975) |
| 2026-11-24 | Corrected: "The UK product recorded is an ocular formulation (fusidic acid viscous eye drops 1%), which fits the ocular route, although route compatibility has not yet been assessed." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

