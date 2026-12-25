---
layout: default
title: Didanosine
parent: Model Prediction Only (L5)
nav_order: 221
evidence_level: L5
indication_count: 3
monitor_inn: "Didanosine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
last_modified_at: 2026-11-24
description: "Didanosine: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: HIV infection and AIDS"
---

# Didanosine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Didanosine: From HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Didanosine was originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome**, but there are **no registered clinical trials** and only **2 publications**, neither of which tests efficacy in infected cats. The evidence for this prediction is therefore very limited.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infection and AIDS (relation recorded in the knowledge graph; the UK record contains no approved indication text) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9933 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of didanosine as: Human immunodeficiency virus type 1 reverse transcriptase inhibitor ([ChEMBL CHEMBL1460 (didanosine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1460), CC BY-SA 3.0; accessed 2026-11-19.) Didanosine is, however, a nucleoside reverse transcriptase inhibitor (NRTI) acting on the reverse transcriptase of retroviruses. Feline immunodeficiency virus (FIV) is a lentivirus related to HIV, so antiviral activity is mechanistically plausible.

The two publications retrieved do not support efficacy. One examines didanosine-induced sensory neuropathy in an FIV animal model (a toxicity finding), and the other examines neuronal autophagy and the neuroprotective effects of antiretroviral therapy in lentivirus infection. The high score most likely reflects the drug's known anti-HIV activity rather than feline-specific data. Neither study directly tests whether didanosine treats the disease in cats, so the evidence level is capped at L5.

Two other predictions were also generated: simian immunodeficiency virus (SIV) infection and a rare neurodevelopmental disorder. The SIV prediction has preclinical support (see below) but is not a human indication. The neurodevelopmental prediction has no supporting evidence and is mechanistically implausible, since didanosine is associated with mitochondrial toxicity and neuropathy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17616550](https://pubmed.ncbi.nlm.nih.gov/17616550/) | 2007 | Animal study | Brain | In an FIV-infected animal model, didanosine caused sensory neuropathy with impaired mitochondrial and neurotrophic factor gene expression (a toxicity finding, not efficacy) |
| [19380511](https://pubmed.ncbi.nlm.nih.gov/19380511/) | 2009 | Animal/in vitro study | FASEB J | Lentivirus infection activated CXCR3 and suppressed neuronal autophagy; antiretroviral therapy showed neuroprotective effects |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010N0AAAFAF | Didanosine 125mg gastro-resistant capsules | Didanosine |
| 0503010N0AAADAD | Didanosine 150mg dispersible chewable tablets sugar free | Didanosine |
| 0503010N0AAAEAE | Didanosine 200mg dispersible chewable tablets sugar free | Didanosine |
| 0503010N0AAAGAG | Didanosine 200mg gastro-resistant capsules | Didanosine |
| 0503010N0AAAHAH | Didanosine 250mg gastro-resistant capsules | Didanosine |
| 0503010N0AAACAC | Didanosine 25mg dispersible chewable tablets sugar free | Didanosine |
| 0503010N0AAAIAI | Didanosine 400mg gastro-resistant capsules | Didanosine |
| 0503010N0BBADAD | Videx 150mg chewable dispersible tablets | Didanosine |
| 0503010N0BBAEAE | Videx 200mg chewable dispersible tablets | Didanosine |
| 0503010N0BBACAC | Videx 25mg chewable dispersible tablets | Didanosine |
| 0503010N0BBAFAF | Videx EC 125mg capsules | Didanosine |
| 0503010N0BBAGAG | Videx EC 200mg capsules | Didanosine |
| 0503010N0BBAHAH | Videx EC 250mg capsules | Didanosine |
| 0503010N0BBAIAI | Videx EC 400mg capsules | Didanosine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The approved indication text is not available, so the original indications above are not confirmed by licence text.

<!-- review:begin uk-lic-20261124-didanosine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product record. The approved indication text is not available, so the original indications above are not confirmed by licence text." Removed: it described the table above as a single record or a single product, but the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more than one BNF presentation code for this drug, and the table above is generated from that list. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124-didanosine-1 -->

<!-- review:begin uk-lf-20261225-didanosine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Didanosine the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 14 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 7 |
| BNF product | Didanosine | 7 |
| BNF product | Videx | 7 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-didanosine-1 -->

## Cytotoxicity

Didanosine is an antiviral, not an antineoplastic, so this section does not apply.

## Safety Considerations

**Contraindication relations recorded in the knowledge graph** (these are not label text and should be verified against the SmPC):
kidney disease and impaired renal function, liver disease, gallbladder disease, peripheral neuropathy and peripheral nervous system disease, diabetes mellitus, diabetic ketoacidosis, hypertension, coronary artery disease, hypertriglyceridemia, obesity, nephrolithiasis, acute urate nephropathy, hyperparathyroidism, hypercalcemia, adrenocortical insufficiency (Addison disease), sarcoidosis, diarrhoeal disease, and substance abuse/dependence, among others.

**Drug Interactions** (100 recorded; main examples from the first 20 listed):
- **Moderate:** acetylsalicylic acid, metronidazole, levofloxacin, naltrexone, nitisinone, orlistat, rosuvastatin, simvastatin, tinidazole
- **Minor:** ranitidine, doxycycline, minocycline, tetracycline
- **Unknown severity:** levocarnitine, amphotericin B, pantoprazole, glimepiride, morphine, metformin

The preclinical literature also links didanosine to sensory neuropathy and mitochondrial toxicity.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no clinical trials, and no cited study directly shows efficacy against feline immunodeficiency. The only retrieved studies concern toxicity and neuroprotection. The prediction is plausible mainly because didanosine is already known as an anti-HIV drug.

**To proceed, the following is needed:**
- Mechanism of action data
- Efficacy studies of didanosine in FIV-infected cats (veterinary context, outside the UK human-medicine products)
- Licence indication text and SmPC safety data for the UK products
- Consideration of the existing neuropathy and mitochondrial toxicity signals before any new use
- Note: the SIV prediction has macaque data (PMID 9282812, didanosine rescued animals from a lethal SIV challenge), but it is a preclinical model and not a new human indication

<!-- review:begin uk-lic-20261124c-didanosine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Efficacy studies of didanosine in FIV-infected cats (veterinary context, outside the human UK licence)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-didanosine-1 -->

<!-- review:begin uk-lic-20261124c-didanosine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and SmPC safety data for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-didanosine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1460 (didanosine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1460) |
| 2026-11-24 | Removed: "This is a single-ingredient product record." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Efficacy studies of didanosine in FIV-infected cats (veterinary context, outside the human UK licence)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licence indication text and SmPC safety data for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

