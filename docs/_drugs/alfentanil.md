---
layout: default
title: Alfentanil
parent: Model Prediction Only (L5)
nav_order: 32
drugbank_id: DB00802
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Alfentanil: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Not stated in the UK BNF prescribing code data compiled for this report (general use:…"
monitor_inn: "Alfentanil"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
---

# Alfentanil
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

## Alfentanil: From Anaesthesia and Analgesia to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Alfentanil is a short-acting mu-opioid receptor agonist used for anaesthesia and analgesia.
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**,
but there are currently **no clinical trials** and **no publications** supporting this direction. The prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF prescribing code data compiled for this report (general use: anaesthesia and analgesia) |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-alfentanil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the licence data compiled for this report (general use: anaesthesia and analgesia)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-alfentanil-1 -->

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of alfentanil as: Mu opioid receptor agonist ([ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531), CC BY-SA 3.0; accessed 2026-12-01.) Based on known pharmacology, alfentanil is a short-acting mu-opioid receptor agonist. Its efficacy in anaesthesia and analgesia is established, but this does not obviously carry over to NSIAD.

NSIAD is caused by gain-of-function mutations in the vasopressin V2 receptor (AVPR2). These cause water retention and low blood sodium (hyponatraemia) independent of vasopressin. Opioids can influence vasopressin release in the brain: kappa-opioid agonists tend to suppress it, whereas mu-opioids are often associated with antidiuresis.

The biological plausibility is weak. NSIAD is a receptor-level disorder in the kidney, so central modulation of vasopressin would not be expected to correct constitutive V2 receptor activity. Opioid-induced antidiuresis could even worsen hyponatraemia. The high score is most likely a TxGNN model (deep learning) artefact and should not be read as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-alfentanil-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Alfentanil as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01049672](https://clinicaltrials.gov/study/NCT01049672) | Diamorphine or Alfentanil for Subcutaneous Use in Hospice In-patients? | N/A | Completed | 18 | Sue Ryder Care Leckhampton Court Hospice | 2010-09 – 2014-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-alfentanil-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1501043A0AAAEAE | Alfentanil 0.1% nasal spray | Alfentanil hydrochloride |
| 1501043A0AAABAB | Alfentanil 1mg/2ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0AAAHAH | Alfentanil 25mg/50ml solution for injection vials | Alfentanil hydrochloride |
| 1501043A0AAAFAF | Alfentanil 500micrograms/1ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0AAACAC | Alfentanil 5mg/10ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0AAADAD | Alfentanil 5mg/1ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0BBAAAB | Rapifen 1mg/2ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0BBABAC | Rapifen 5mg/10ml solution for injection ampoules | Alfentanil hydrochloride |
| 1501043A0BBADAD | Rapifen Intensive Care 5mg/1ml inj ampoules | Alfentanil hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-alfentanil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Alfentanil the data hold 9 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Anaesthesia | 9 |
| Single ingredient or combination | Single ingredient | 6 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Alfentanil hydrochloride | 6 |
| BNF product | Rapifen | 3 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 9 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-alfentanil-1 -->

## Safety Considerations

- **Disease-related cautions (knowledge graph):** The TxGNN knowledge graph links alfentanil to contraindication relationships with kidney disease, pyoureter, liver disease, gallbladder disease, hypotensive disorder, pseudotumor cerebri and intracranial hypertension. These come from graph relationships, not from product label text. Renal involvement is particularly relevant given the proposed kidney-related indication.
- **Drug Interactions:** The interaction screen returned 100 interacting drugs; the main ones listed are below.
  - **Major:** aprepitant, bupropion, clarithromycin, clotrimazole, dexfenfluramine, dolasetron, fenfluramine, granisetron, lorcaserin
  - **Moderate:** atropine, cimetidine, clidinium, dexamethasone, dicyclomine, dronabinol, eluxadoline, glycerol phenylbutyrate, glycopyrronium, hyoscyamine, mazindol

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a high model score (L5). There are no trials or publications, and the mechanism argues against benefit: NSIAD is driven by a renal V2 receptor defect, and mu-opioid antidiuresis could worsen hyponatraemia.

**To proceed, the following is needed:**
- Mechanism of action data and a clear mechanistic rationale linking mu-opioid agonism to V2 receptor-mediated antidiuresis
- Preclinical evidence (for example, AVPR2 gain-of-function models) showing any benefit
- Label-based warnings and contraindications from the SmPC and BNF, including renal safety review
- Licensed indication text and dosage form for the UK products
- Assessment of route compatibility

<!-- review:begin uk-lic-20261124b-alfentanil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Assessment of route compatibility, since alfentanil is available only as an injection in the data compiled" Removed or corrected only the premise that the UK data list a single product or dosage form; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in other dosage forms. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-alfentanil-1 -->

<!-- review:begin uk-lic-20261124c-alfentanil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licensed indication text and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-alfentanil-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "- Assessment of route compatibility, since alfentanil is available only as an injection in the data compiled" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Licensed indication text and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the licence data compiled for this report (general use: anaesthesia and analgesia) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the licence data compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 9 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

