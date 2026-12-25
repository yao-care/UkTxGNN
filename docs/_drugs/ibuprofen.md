---
layout: default
title: Ibuprofen
parent: Model Prediction Only (L5)
nav_order: 331
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "Ibuprofen"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "brachydactyly-syndactyly syndrome", "pseudoachondroplasia", "colobomatous microphthalmia-rhizomelic dysplasia syndrome"]
description: "Ibuprofen: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the UK: 205 NHSBSA BNF presentation codes"
---

# Ibuprofen
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Ibuprofen: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Ibuprofen is a non-steroidal anti-inflammatory drug (NSAID), originally used for inflammatory and degenerative joint conditions, headache and patent ductus arteriosus.
The TxGNN model predicts it may be effective for **acromesomelic dysplasia, Hunter-Thompson type**, but there are currently **no clinical trials and no publications** supporting this prediction. It rests on a computational score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (205 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 205 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ibuprofen: "Ibuprofen has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of CALDOLOR, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Caldolor (ibuprofen) prescribing information, Cumberland Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1eaa7790-f1a1-4f51-b10a-cbbaf033f684), label version 2026-01-29; accessed 2026-11-19.) Based on general knowledge, ibuprofen is a non-selective cyclooxygenase (COX) inhibitor with analgesic and anti-inflammatory effects, and its efficacy in arthritis is well established.

Hunter-Thompson type acromesomelic dysplasia is a rare genetic skeletal disorder linked to variants in *GDF5* (CDMP1) and impaired cartilage formation. COX inhibition would not be expected to correct this developmental defect. The high score (0.9974) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. At most, ibuprofen might offer symptomatic pain relief, which is not disease modification.

Other top-ranked predictions show the same pattern:

| Rank | Predicted Indication | Score | Assessment |
|------|------|------|------|
| 2 | Brachyolmia-amelogenesis imperfecta syndrome | 0.9971 | No mechanistic link; genetic skeletal and enamel disorder |
| 3 | Myosclerosis | 0.9968 | Possible symptomatic relief only; no evidence on fibrosis |
| 4 | Brachyolmia | 0.9967 | No mechanistic link; genetic skeletal dysplasia |
| 5 | Brachydactyly-syndactyly syndrome | 0.9966 | No mechanistic link; congenital malformation |
| 6 | Pseudoachondroplasia | 0.9966 | Speculative symptomatic joint pain relief only (COMP variants; secondary osteoarthritis) |
| 7 | Colobomatous microphthalmia-rhizomelic dysplasia syndrome | 0.9960 | No mechanistic link; developmental syndrome |

All seven predictions have no registered trials and no literature.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-ibuprofen-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ibuprofen as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01464983](https://clinicaltrials.gov/study/NCT01464983) | Placebo and Active Controlled, Double Dummy Study to Compare Efficacy of Aspirin and Ibuprofen in Treatment of Episodic Tension-type Headache | Phase 4 | Completed | 1115 | Reading · Manchester · Chorley and 7 more site(s) | 2004-01 – 2004-08 |
| [NCT00630929](https://clinicaltrials.gov/study/NCT00630929) | Efficacy and Safety of Celecoxib Versus Ibuprofen in the Treatment of Osteoarthritis of the Knee (Europe) | Phase 4 | Completed | 388 | Pfizer Investigational Site | 2003-01 – 2004-02 |
| [NCT00880373](https://clinicaltrials.gov/study/NCT00880373) | Ibuprofen and Opioid (Morphine or Diamorphine) for Acute Pain in Sickle Cell Disease - Sickle With Ibuprofen & Morphine | Phase 4 | Terminated | 320 | North West London Hospitals NHS Trust · Imperial College Healthcare NHS Trust | 2011-03 – 2014-08 |
| [NCT07936006](https://clinicaltrials.gov/study/NCT07936006) | Effects of Hypoxia or Caffeine on 4km Time-trial Morning Cycling. | Phase 4 | Recruiting | 20 | Tom Reilly Building | 2026-11-15 – 2027-06-01 |
| [NCT04334629](https://clinicaltrials.gov/study/NCT04334629) | LIBERATE Trial in COVID-19 | Phase 4 | Withdrawn | 0 | Guy's and St Thomas' NHS Foundation Trust | 2020-05-26 – 2021-09-25 |
| [NCT01785862](https://clinicaltrials.gov/study/NCT01785862) | Ibuprofen Lozenge in Acute Sore Throat Pain | Phase 3 | Completed | 427 | Cardiff · Glasgow | 2013-02 – 2013-06 |
| [NCT01028079](https://clinicaltrials.gov/study/NCT01028079) | Placebo and Active Controlled, Double Dummy Study to Prove Efficacy of Aspirin in Treatment of Acute Low Back Pain | Phase 3 | Completed | 338 | Fowey · Saltash · Sheffield | 2005-11 – 2006-12 |
| [NCT02330926](https://clinicaltrials.gov/study/NCT02330926) | Multimodal Intervention for Cachexia in Advanced Cancer Patients Undergoing Chemotherapy | Phase 3 | Completed | 221 | NHS Forth Valley · Queen Margaret Hospital · Llandough Hospital and 4 more site(s) | 2015-04 – 2023-04 |
| [NCT04986839](https://clinicaltrials.gov/study/NCT04986839) | PAIR (Paracetamol and Ibuprofen Research) Pilot Trial | Phase 2/3 | Unknown | 32 | Manchester University NHS Foundation Trust | 2021-09-03 – 2024-01-01 |
| [NCT01307020](https://clinicaltrials.gov/study/NCT01307020) | Analgesic Effect of Different Combinations of Dexketoprofen Trometamol With Tramadol Hydrochloride in a Model of Moderate to Severe Pain | Phase 2 | Completed | 745 | The School of Dentistry, College of Medical and Dental Sciences, University of Birmingham · University Dental School Manchester · University Dental Hospital | 2011-02 – 2011-10 |
| [NCT00644319](https://clinicaltrials.gov/study/NCT00644319) | Ibuprofen or Morphine in Treating Pain in Patients Undergoing Pleurodesis for Malignant Pleural Effusion | Phase 2 | Unknown | 320 | Oxford Radcliffe Hospital | 2007-03 |
| [NCT01535079](https://clinicaltrials.gov/study/NCT01535079) | Acute Sore Throat Pain Study | Phase 2 | Completed | 186 | Cardiff | 2012-02 – 2012-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 27 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ibuprofen-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1003020P0AAAIAI | Ibuprofen 10% gel | Ibuprofen |
| 1001010J0AABQBQ | Ibuprofen 100mg chewable capsules | Ibuprofen |
| 1001010J0AAACAC | Ibuprofen 100mg/5ml oral suspension | Ibuprofen |
| 1001010J0AABMBM | Ibuprofen 100mg/5ml oral suspension 5ml sachets sugar free | Ibuprofen |
| 1001010J0AABHBH | Ibuprofen 100mg/5ml oral suspension sugar free | Ibuprofen |
| 0701011F0AAAAAA | Ibuprofen 10mg/2ml solution for infusion ampoules | Ibuprofen |
| 1001010J0AAAAAA | Ibuprofen 200mg capsules | Ibuprofen |
| 1001010J0AABPBP | Ibuprofen 200mg effervescent tablets | Ibuprofen |
| 1003020P0AAAKAK | Ibuprofen 200mg medicated plasters | Ibuprofen |
| 1001010J0AABABA | Ibuprofen 200mg modified-release capsules | Ibuprofen |
| 1001010J0AABNBN | Ibuprofen 200mg orodispersible tablets sugar free | Ibuprofen |
| 1001010J0AAADAD | Ibuprofen 200mg tablets | Ibuprofen |
| 1001010J0AABIBI | Ibuprofen 200mg/5ml oral suspension | Ibuprofen |
| 1001010J0AABRBR | Ibuprofen 200mg/5ml oral suspension sugar free | Ibuprofen |
| 1001010J0AAABAB | Ibuprofen 300mg modified-release capsules | Ibuprofen |
| 1001010J0AAAUAU | Ibuprofen 400mg capsules | Ibuprofen |
| 1001010J0AAAEAE | Ibuprofen 400mg tablets | Ibuprofen |
| 1003020P0AAAAAA | Ibuprofen 5% cream | Ibuprofen |
| 1003020P0AAAFAF | Ibuprofen 5% foam | Ibuprofen |
| 1003020P0AAACAC | Ibuprofen 5% gel | Ibuprofen |

Showing 20 of 205 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Ibuprofen is classed in the BNF as a non-steroidal anti-inflammatory drug. The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register. The wider UK ibuprofen product range, including NICE-appraised uses, was not captured in the data compiled for this report.

<!-- review:begin uk-lic-20261124d-ibuprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The authorisation number above is in a format that does not look like a standard MHRA PL number, so it should be verified against the MHRA register." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-ibuprofen-1 -->

<!-- review:begin uk-lf-20261225-ibuprofen-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ibuprofen the data hold 205 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 186 |
| BNF chapter | Respiratory System | 11 |
| BNF chapter | Central Nervous System | 6 |
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 2 |
| Single ingredient or combination | Combination product | 178 |
| Single ingredient or combination | Single ingredient | 27 |
| BNF product | Nurofen (NSAID) | 25 |
| BNF product | Ibuprofen (NSAID) | 22 |
| BNF product | Ibuleve | 11 |
| BNF product | Ibuprofen (Topical Antirheumatic) | 7 |
| BNF product | Anadin (Ibuprofen) | 6 |
| BNF product | Brufen | 6 |
| BNF product | 68 further value(s) | 128 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 205 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ibuprofen-1 -->

## Safety Considerations

**Contraindications and cautions flagged by the knowledge graph** (these come from drug-disease links in the knowledge graph, not from product label text, and must be checked against the SmPC):

- **Cardiovascular and cerebrovascular:** hypertension, hypotension, stroke, cerebrovascular disorder, cerebral infarction, myocardial infarction
- **Gastrointestinal:** peptic ulcer disease, inflammatory bowel disease, gallbladder disease
- **Renal and hepatic:** kidney disease, liver disease, liver failure
- **Haematological:** thrombocytopenia, blood coagulation disease
- **Respiratory and neurological:** chronic obstructive pulmonary disease, epilepsy
- **Endocrine and metabolic:** diabetes mellitus, diabetic ketoacidosis, hypothyroidism, potassium deficiency
- **Other:** systemic lupus erythematosus, benign prostatic hyperplasia, substance abuse/dependence

**Drug interactions** (100 interactions were found; the first 20 returned are summarised here):

- **Major:** acetylsalicylic acid
- **Moderate:** corticosteroids (betamethasone, budesonide, dexamethasone, hydrocortisone), sulfonylureas (acetohexamide, chlorpropamide, glimepiride, glipizide, glyburide), exenatide, aprepitant, balsalazide, fenfluramine, dexfenfluramine, kanamycin, levofloxacin
- **Minor:** famotidine, ranitidine, cimetidine

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. There are no trials or publications, and no plausible mechanism by which COX inhibition would modify these genetic developmental disorders. Long-term NSAID use also carries gastrointestinal, renal and cardiovascular risks.

**To proceed, the following is needed:**
- Mechanism of action data and a biological rationale linking COX inhibition to the target disease
- Preclinical or clinical evidence in the predicted indication
- Verified UK product details (dosage form, approved indication, authorisation number) and SmPC safety data
- A benefit-risk assessment for long-term NSAID use in the affected paediatric and adult populations, if symptomatic pain relief is the only goal

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Caldolor (ibuprofen) prescribing information, Cumberland Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1eaa7790-f1a1-4f51-b10a-cbbaf033f684) |
| 2026-11-24 | Corrected: "The authorisation number above is in a format that does not look like a standard MHRA PL number, so it should be verified against the MHRA register." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 205 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

