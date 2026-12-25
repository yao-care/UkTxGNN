---
layout: default
title: Aspirin
parent: Model Prediction Only (L5)
nav_order: 75
evidence_level: L5
indication_count: 7
drugbank_id: DB00945
monitor_inn: "Acetylsalicylic acid"
predicted_indications: ["atrophoderma vermiculata", "ulerythema ophryogenesis", "heparin cofactor 2 deficiency", "factor 5 excess with spontaneous thrombosis", "antithrombin deficiency type 2", "trigeminal autonomic cephalalgia", "thrombophilia"]
last_modified_at: 2026-11-25
description: "Aspirin: predicted new indication Atrophoderma vermiculata (evidence level L5). In the UK: 78 NHSBSA BNF presentation codes"
---

# Aspirin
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

## Aspirin: Atrophoderma vermiculata
{: .text-alpha }

## One-Sentence Summary

Aspirin is a long-established cyclooxygenase inhibitor with antiplatelet activity, listed in the UK BNF prescribing codes in many single-ingredient products.
The TxGNN model predicts it may be relevant to **atrophoderma vermiculata**, a rare atrophic skin disorder affecting hair follicles.
There are currently **no registered clinical trials and no publications** supporting this prediction, so it rests on the computational score alone.

<!-- review:begin uk-lic-20261125-aspirin-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Aspirin is a long-established cyclooxygenase inhibitor with antiplatelet activity, marketed in the UK in many single-ingredient products." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-aspirin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Atrophoderma vermiculata |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (78 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 78 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for aspirin and extended - release dipyridamole (a combination product containing aspirin): "Aspirin Aspirin inhibits platelet aggregation by irreversible inhibition of platelet cyclooxygenase and thus inhibits the generation of thromboxane A 2, a powerful inducer of platelet aggregation and vasoconstriction." ([DailyMed: Aspirin And Extended - Release Dipyridamole Capsules, 25 Mg / 200 Mg (aspirin and extended - release dipyridamole) prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6e652e1-b2e4-47ba-bed2-c5e902f8b8f1), label version 2026-08-19; accessed 2026-11-19.) Aspirin is generally known to irreversibly inhibit cyclooxygenase enzymes. This reduces prostaglandin and thromboxane production, which gives it antiplatelet, anti-inflammatory and analgesic effects.

Atrophoderma vermiculata is a rare follicular atrophic skin disorder. The data compiled for this report show no clear mechanistic link between aspirin's COX-inhibition or antiplatelet action and this condition. The high TxGNN score (0.9959) reflects a model-derived association only. Without clinical or literature support, the prediction should be treated as a hypothesis, not as a basis for use.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-aspirin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Aspirin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02415400](https://clinicaltrials.gov/study/NCT02415400) | A Study of Apixaban in Patients With Atrial Fibrillation, Not Caused by a Heart Valve Problem, Who Are at Risk for Thrombosis (Blood Clots) Due to Hav… | Phase 4 | Completed | 4614 | Local Institution | 2015-06-04 – 2018-11-10 |
| [NCT01938248](https://clinicaltrials.gov/study/NCT01938248) | Apixaban for the Reduction of Thrombo-Embolism in Patients With Device-Detected Sub-Clinical Atrial Fibrillation | Phase 4 | Completed | 4012 | Dorset County Hospital NHS Foundation Trust · Hampshire Hospitals (NHS Foundation Trust) · Portsmouth Hospitals NHS Trust and 6 more site(s) | 2015-05 – 2023-11-03 |
| [NCT07683923](https://clinicaltrials.gov/study/NCT07683923) | Spontaneous Coronary Artery Dissection - AntipLatelet Therapy Intensity in Guided coNservative Management (SCAD-ALIGN) Trial | Phase 4 | Not Yet Recruiting | 3518 | University Hospitals of Leicester NHS Trust | 2027-03-01 – 2033-02-28 |
| [NCT01464983](https://clinicaltrials.gov/study/NCT01464983) | Placebo and Active Controlled, Double Dummy Study to Compare Efficacy of Aspirin and Ibuprofen in Treatment of Episodic Tension-type Headache | Phase 4 | Completed | 1115 | Reading · Manchester · Chorley and 7 more site(s) | 2004-01 – 2004-08 |
| [NCT01465009](https://clinicaltrials.gov/study/NCT01465009) | Placebo and Active Controlled Study to Compare the Efficacy of Aspirin and Paracetamol in Treatment of Sore Throat Associated With a Common Cold | Phase 4 | Completed | 508 | Reading · Manchester · Chorley and 4 more site(s) | 2003-11 – 2005-03 |
| [NCT02090413](https://clinicaltrials.gov/study/NCT02090413) | Phase 4 Study of Effect of Aspirin on Flushing in Dimethyl Fumarate-Treated Participants With Relapsing-Remitting Multiple Sclerosis | Phase 4 | Completed | 241 | Research Site | 2014-05 – 2015-11 |
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Basildon Hospital · Basingstoke and North Hampshire Hospital · Royal United Hospital, Bath and 150 more site(s) | 2016-04-11 – 2029-02 |
| [NCT01813435](https://clinicaltrials.gov/study/NCT01813435) | GLOBAL LEADERS: A Clinical Study Comparing Two Forms of Anti-platelet Therapy After Stent Implantation | Phase 3 | Completed | 15991 | Research centre Belfast, 4420 · Research Centre Belfast, 4423 · Research centre Blackburn, 4404 and 15 more site(s) | 2013-07-01 – 2018-04-26 |
| [NCT00501059](https://clinicaltrials.gov/study/NCT00501059) | A Study to Assess the Efficacy and Safety of Enteric-Coated Acetylsalicylic Acid in Patients at Moderate Risk of Cardiovascular Disease | Phase 3 | Completed | 12546 | Ballymena · Crumlin · Newtonabbey and 89 more site(s) | 2007-07-05 – 2016-11-15 |
| [NCT02313909](https://clinicaltrials.gov/study/NCT02313909) | Rivaroxaban Versus Aspirin in Secondary Prevention of Stroke and Prevention of Systemic Embolism in Patients With Recent Embolic Stroke of Undetermine… | Phase 3 | Terminated | 7213 | High Wycombe · Milton Keynes · Cambridge and 27 more site(s) | 2014-12-23 – 2018-02-15 |
| [NCT00496769](https://clinicaltrials.gov/study/NCT00496769) | A Phase III Study of Apixaban in Patients With Atrial Fibrillation | Phase 3 | Completed | 6421 | Local Institution | 2007-08-31 – 2017-05-25 |
| [NCT02556203](https://clinicaltrials.gov/study/NCT02556203) | Global Study Comparing a rivAroxaban-based Antithrombotic Strategy to an antipLatelet-based Strategy After Transcatheter aortIc vaLve rEplacement to O… | Phase 3 | Terminated | 1653 | Brighton · Southampton · Blackpool and 7 more site(s) | 2015-12-16 – 2018-11-27 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 23 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-aspirin-1 -->

## UK Market Information

A selection is shown below. Licence indication text is not recorded in the local data, and the list is not exhaustive.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0407010B0AAAWAW | Acetylsalicylic acid mixture | Aspirin |
| 0209000A0AAA5A5 | Aspirin 100mg/5ml oral liquid | Aspirin |
| 0407010B0AABCBC | Aspirin 150mg suppositories | Aspirin |
| 0209000A0AABHBH | Aspirin 15mg/5ml oral liquid | Aspirin |
| 0209000A0AABJBJ | Aspirin 225mg/5ml oral liquid | Aspirin |
| 0209000A0AAATAT | Aspirin 25mg capsules | Aspirin |
| 0209000A0AABABA | Aspirin 25mg/5ml oral liquid | Aspirin |
| 0407010B0AAAEAE | Aspirin 300mg dispersible tablets | Aspirin |
| 0407010B0AACCCC | Aspirin 300mg effervescent tablets sugar free | Aspirin |
| 0407010B0AAA3A3 | Aspirin 300mg gastro-resistant tablets | Aspirin |
| 0407010B0AACGCG | Aspirin 300mg modified-release tablets | Aspirin |
| 0407010B0AAANAN | Aspirin 300mg orodispersible tablets sugar free | Aspirin |
| 0407010B0AABEBE | Aspirin 300mg suppositories | Aspirin |
| 0407010B0AAAFAF | Aspirin 300mg tablets | Aspirin |
| 0407010B0AAABAB | Aspirin 300mg/5ml oral liquid | Aspirin |
| 0209000A0AABFBF | Aspirin 30mg/5ml oral liquid | Aspirin |
| 0209000A0AACCCC | Aspirin 37.5mg oral powder sachets | Aspirin |
| 0209000A0AABIBI | Aspirin 37.5mg/5ml oral liquid | Aspirin |
| 0209000A0AACDCD | Aspirin 40mg oral powder sachets | Aspirin |
| 0209000A0AABBBB | Aspirin 40mg/5ml oral liquid | Aspirin |

Showing 20 of 78 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

None of the UK BNF presentation code records compiled for this report lists atrophoderma vermiculata as an approved use.

<!-- review:begin uk-lic-20261124d-aspirin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "No licence reviewed for this report lists atrophoderma vermiculata as an approved use." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-aspirin-1 -->

<!-- review:begin uk-lf-20261225-aspirin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Aspirin the data hold 78 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 41 |
| BNF chapter | Central Nervous System | 37 |
| Single ingredient or combination | Combination product | 48 |
| Single ingredient or combination | Single ingredient | 30 |
| BNF product | Aspirin (Antiplatelet) | 17 |
| BNF product | Aspirin (Analgesic) | 13 |
| BNF product | Bisoprolol fumarate/aspirin | 4 |
| BNF product | Disprin | 3 |
| BNF product | Isosorbide mononitrate/aspirin | 2 |
| BNF product | Aspirin/caffeine | 2 |
| BNF product | 32 further value(s) | 37 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 78 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-aspirin-1 -->

## Safety Considerations

Specific warning, contraindication and interaction data were not available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials, no literature and no plausible mechanistic link to aspirin's known pharmacology in the data reviewed. The evidence level is L5, which does not support progressing to clinical or regulatory action.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible biological rationale linking aspirin to atrophoderma vermiculata
- A systematic literature search for case reports or preclinical studies in this condition
- Dermatology expert review of whether the disorder's pathology could respond to COX inhibition
- Review of the safety profile, including bleeding risk, in the relevant patient population (SmPC and BNF)
- Assessment of route and formulation suitability, for example oral versus topical delivery

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "UK regulatory records returned zero marketing authorisations, which is inconsistent with Aspirin's known presence in the UK market and almos" | No longer present after the report was regenerated (2026-11-16: the report was regenerated in 2026-11 and no longer contains this statement; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "No marketing authorisation records were returned for Aspirin in this Evidence Pack. This is inconsistent with the known UK market: aspirin-c" | No longer present after the report was regenerated (2026-11-16: the report was regenerated in 2026-11 and no longer contains this statement; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "**Re-query MHRA Product Licence database** to populate UK marketing authorisation records" | No longer present after the report was regenerated (2026-11-16: the report was regenerated in 2026-11 and no longer contains this statement; was: Corrected) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-06 | Removed: "A re-query against the MHRA Product Licence database is strongly recommended before proceeding" | No longer present after the report was regenerated (2026-11-16: the report was regenerated in 2026-11 and no longer contains this statement; was: Corrected) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data for this drug is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Aspirin And Extended - Release Dipyridamole Capsules, 25 Mg / 200 Mg (aspirin and extended - release dipyridamole) prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6e652e1-b2e4-47ba-bed2-c5e902f8b8f1) |
| 2026-11-24 | Corrected: "No licence reviewed for this report lists atrophoderma vermiculata as an approved use." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Aspirin is a long-established cyclooxygenase inhibitor with antiplatelet activity, marketed in the UK in many single-ingredient products." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 78 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

