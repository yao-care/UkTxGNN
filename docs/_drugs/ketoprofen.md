---
layout: default
title: Ketoprofen
parent: Model Prediction Only (L5)
nav_order: 351
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Ketoprofen"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachydactyly-syndactyly syndrome", "pseudoachondroplasia", "WHIM syndrome", "juvenile arthritis due to defect in LACC1"]
description: "Ketoprofen: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the UK: 37 NHSBSA BNF presentation codes"
---

# Ketoprofen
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

## Ketoprofen: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Ketoprofen is a non-steroidal anti-inflammatory drug (NSAID) originally used for rheumatoid arthritis, osteoarthritis and other arthropathies.
The TxGNN model predicts it may be effective for **acromesomelic dysplasia, Hunter-Thompson type**, but there are **no clinical trials and no publications** supporting this prediction, so it rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (37 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 37 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for ketoprofen: "In anti-inflammatory models ketoprofen has been shown to have inhibitory effects on prostaglandin and leukotriene synthesis, to have antibradykinin activity, as well as to have lysosomal membrane-stabilizing action. However, its mode of action, like that of other non-steroidal anti-inflammatory drugs, is not fully understood." ([DailyMed: Orudis (ketoprofen) prescribing information, Allegis Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=47d0b808-7142-c7a9-e063-6394a90a6e0d), label version 2026-01-07; accessed 2026-11-19.) Ketoprofen is a non-selective cyclooxygenase (COX) inhibitor, and its efficacy in inflammatory and degenerative joint disease is well established. It works by reducing prostaglandin synthesis.

Acromesomelic dysplasia, Hunter-Thompson type, is a genetic skeletal dysplasia caused by loss of function of the *GDF5* (CDMP1) gene. Ketoprofen has no established mechanism for correcting this defect. At most it could offer symptomatic pain relief, which is not a disease-modifying rationale. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The prediction should therefore be treated as a hypothesis only.

Other predicted indications were also screened. Most are rare developmental or genetic disorders with no plausible COX-related mechanism. Two stand out as research questions:

- This is class-level evidence that overlaps with ketoprofen's existing indications, so it is probably not true repurposing.
- **Juvenile arthritis due to defect in LACC1** (score 0.9974): NSAIDs are commonly used for symptom control in juvenile arthritis, but this monogenic autoinflammatory-type disease usually needs biologic therapy, so ketoprofen would be adjunctive at best.

Pseudoachondroplasia (score 0.9995) has a plausible indirect link, as early-onset joint pain and osteoarthritis are common, but this is symptomatic use only and no data were supplied.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

<!-- review:begin uk-lt-20261225-ketoprofen-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ketoprofen as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00716547](https://clinicaltrials.gov/study/NCT00716547) | Safety and Efficacy of Two Dosages of Diractin® in Osteoarthritis (OA) | Phase 3 | Completed | 1399 | Chapel Allerton Hospital | 2008-05 – 2009-05 |
| [NCT04802967](https://clinicaltrials.gov/study/NCT04802967) | A Study on Ketoprofen Lysine Salt (KLS) + Gabapentin (GABA) vs KLS to Investigate Their Pharmacodynamic in Healthy Males | Phase 1 | Completed | 141 | MAC Clinical Research Early Phase Unit | 2021-02-08 – 2022-04-25 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ketoprofen-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 100302010AAACAC | Ketoprofen 10% gel | Ketoprofen |
| 1001010L0AAABAB | Ketoprofen 100mg capsules | Ketoprofen |
| 1001010L0AAAIAI | Ketoprofen 100mg modified-release capsules | Ketoprofen |
| 1001010L0AAAPAP | Ketoprofen 100mg suppositories | Ketoprofen |
| 1001010L0AAAGAG | Ketoprofen 100mg/2ml solution for injection ampoules | Ketoprofen |
| 1001010L0AAALAL | Ketoprofen 150mg modified-release capsules | Ketoprofen |
| 100302010AAAAAA | Ketoprofen 2.5% gel | Ketoprofen |
| 1001010L0AAAJAJ | Ketoprofen 200mg modified-release capsules | Ketoprofen |
| 1001010L0AAAAAA | Ketoprofen 50mg capsules | Ketoprofen |
| 1001010L0BQAAAM | Axorid 100mg/20mg modified-release capsules | Ketoprofen |
| 1001010L0BQABAN | Axorid 200mg/20mg modified-release capsules | Ketoprofen |
| 1001010L0BJAAAJ | Fenoket 200mg modified-release capsules | Ketoprofen |
| 1001010L0BMAAAJ | Jomethid XL 200mg capsules | Ketoprofen |
| 1001010L0BIAAAJ | Ketocid 200 modified-release capsules | Ketoprofen |
| 1001010L0AAAMAM | Ketoprofen 100mg / Omeprazole 20mg modified-release capsules | Ketoprofen |
| 1001010L0AAANAN | Ketoprofen 200mg / Omeprazole 20mg modified-release capsules | Ketoprofen |
| 1001010L0BLAAAJ | Ketotard XL 200mg capsules | Ketoprofen |
| 1001010L0BEAAAI | Ketovail 100mg modified-release capsules | Ketoprofen |
| 1001010L0BEABAJ | Ketovail 200mg modified-release capsules | Ketoprofen |
| 1001010L0BKAAAJ | Ketozip 200 XL capsules | Ketoprofen |

Showing 20 of 37 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register. Dosage form and indication text are missing and should be confirmed against the current SmPC and BNF.

<!-- review:begin uk-lic-20261106-ketoprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation is recorded, for a topical gel. The authorisation number in the compiled data does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ketoprofen-1 -->

---

<!-- review:begin uk-lf-20261225-ketoprofen-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ketoprofen the data hold 37 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 37 |
| Single ingredient or combination | Combination product | 28 |
| Single ingredient or combination | Single ingredient | 9 |
| BNF product | Ketoprofen (Systemic) | 9 |
| BNF product | Oruvail (Systemic) | 4 |
| BNF product | Tiloket | 4 |
| BNF product | Orudis | 3 |
| BNF product | Ketoprofen (Topical) | 2 |
| BNF product | Axorid | 2 |
| BNF product | 11 further value(s) | 13 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 37 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ketoprofen-1 -->

## Safety Considerations

- **Contraindications and conditions of concern (from the knowledge graph, not label text):** hypertension, liver failure, kidney disease, peptic ulcer disease (including active disease), blood coagulation disease, myocardial infarction and coronary thrombosis, cardiovascular and heart disease, and haemoglobinopathy. These are consistent with the known NSAID class risks (gastrointestinal, cardiovascular, renal and bleeding). They must be verified against the SmPC.
- **Drug Interactions:** the interaction screen returned 100 interacting drugs. Examples from the 20 retrieved entries:
  - *Moderate:* corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), aspirin (acetylsalicylic acid), metformin, glimepiride and chlorpropamide, mesalazine and balsalazide, naltrexone, potassium citrate and bicarbonate, and the bowel preparations picosulfuric acid and polyethylene glycol with electrolytes.
  - *Minor:* famotidine, ranitidine, cimetidine and linaclotide.

Label warnings and contraindications were not available for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no trials, no publications and no plausible mechanism linking COX inhibition to a *GDF5*-related skeletal dysplasia. The same applies to most of the other top-ranked predictions. Only the spondyloarthropathy and LACC1-related juvenile arthritis predictions merit follow-up as research questions, and these largely reflect existing NSAID class use.

**To proceed, the following is needed:**
- Ketoprofen-specific clinical or literature evidence for any chosen indication, with priority on spondyloarthropathy and juvenile arthritis
- Mechanism of action data
- Label warnings and contraindications from the SmPC and BNF
- Confirmation of the UK product details (number, dosage form, approved indication)
- Assessment of route compatibility

<!-- review:begin uk-lic-20261124b-ketoprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Assessment of route compatibility, as only a topical gel is recorded in the UK data" Removed or corrected only the premise that the UK data list a single product or dosage form; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in other dosage forms. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-ketoprofen-1 -->

<!-- review:begin uk-lic-20261124c-ketoprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details (number, dosage form, approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ketoprofen-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation is recorded, for a topical gel" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Orudis (ketoprofen) prescribing information, Allegis Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=47d0b808-7142-c7a9-e063-6394a90a6e0d) |
| 2026-11-24 | Corrected: "- Assessment of route compatibility, as only a topical gel is recorded in the UK data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details (number, dosage form, approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 37 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

