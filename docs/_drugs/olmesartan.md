---
layout: default
title: Olmesartan
parent: Model Prediction Only (L5)
nav_order: 460
evidence_level: L5
indication_count: 10
last_modified_at: 2026-12-01
description: "Olmesartan: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Not stated in the data compiled for this report (olmesartan is an ARB…"
monitor_inn: "Olmesartan"
predicted_indications: ["Prinzmetal angina", "hypotrichosis simplex of the scalp", "migraine disorder", "alopecia", "pulmonary hypertension", "congenital hypotrichosis milia", "diffuse alopecia areata", "migraine with brainstem aura", "kyphoscoliotic heart disease", "open-angle glaucoma"]
---

# Olmesartan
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

## Olmesartan: From Hypertension to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Olmesartan is an angiotensin II receptor blocker (ARB) listed in the UK BNF prescribing codes as tablets, alone and in combination with amlodipine and/or hydrochlorothiazide, and as an oral liquid. The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials and no publications** were found for this specific prediction, so it rests on model output alone.

<!-- review:begin uk-lic-20261124d-olmesartan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Olmesartan is an angiotensin II receptor blocker (ARB) with a UK marketing authorisation for its tablet formulation." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-olmesartan-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (olmesartan is an ARB, conventionally used for hypertension) |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (29 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 29 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Olmesartan is an angiotensin II type 1 (AT1) receptor blocker. According to the Mechanism of Action section of the US FDA-approved prescribing information for olmesartan: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the renin-angiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation and renal reabsorption of sodium. […] Olmesartan blocks the vasoconstrictor effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in vascular smooth muscle." ([DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dc3f1fd4-5578-4c5d-be7b-12e3f8f3e7df), label version 2025-09-23; accessed 2026-12-01.) The drug class is well characterised: AT1 blockade reduces vascular tone through modulation of the renin-angiotensin-aldosterone system (RAAS).

Prinzmetal (vasospastic) angina is caused by coronary artery spasm. Reduced vascular tone through RAAS modulation could plausibly lessen vasospasm, which is the link the model appears to have found. However, this is a hypothesis only. The high TxGNN score (0.9984) is a model output and is not clinical evidence. No trials or literature were retrieved for this indication.

**Other predictions reviewed**

The model produced ten predictions in total. The most notable are below.

| Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|
| Migraine disorder | 0.9964 | L4 | Three publications: a 2006 commentary, a 2006 clinical study in hypertensive patients, and a 2019 systematic review of ACE inhibitors and ARBs. Evidence is class-level and indirect. Whether olmesartan works independently of blood pressure lowering is unclear. Suitable as a research question. |
| Pulmonary hypertension | 0.9961 | L4 | Preclinical rat and mouse studies support biological plausibility. No human efficacy data. The one trial retrieved (NCT04330300) is a COVID-19 ACEi/ARB study and is not relevant. Suitable as a research question. |
| Open-angle glaucoma | 0.9940 | L5 | Only a 2009 general review of glaucoma treatment was retrieved, and its relevance to olmesartan is unconfirmed. Hold. |
| Hair disorders (hypotrichosis simplex of the scalp, alopecia, congenital hypotrichosis milia, diffuse alopecia areata) | 99.56–0.9965 | L5 | No plausible mechanism and no evidence. Likely network artefacts. |
| Migraine with brainstem aura, kyphoscoliotic heart disease | 99.47–0.9957 | L5 | Prediction only. |

---

## Clinical Trial Evidence

Currently no related clinical trials registered for Prinzmetal angina.

---

## Literature Evidence

Currently no related literature available for Prinzmetal angina.

---

<!-- review:begin uk-lt-20261225-olmesartan-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Olmesartan as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00311155](https://clinicaltrials.gov/study/NCT00311155) | Olmesartan and an add-on Treatment in Patients With Mild to Moderate Hypertension | Phase 4 | Completed | 694 | The Atherstone Surgery · The Medical Centre · Waterloo Medical Centre and 11 more site(s) | 2006-03 – 2008-04 |
| [NCT00185172](https://clinicaltrials.gov/study/NCT00185172) | Olmesartan in Essential Hypertension | Phase 3 | Completed | 2333 | Inveresk Ltd. | 2002-01 – 2005-06 |
| [NCT00996281](https://clinicaltrials.gov/study/NCT00996281) | Safety and Tolerability of Azilsartan Medoxomil Plus Chlorthalidone Compared to Olmesartan Medoxomil Plus Hydrochlorothiazide in Participants With Ess… | Phase 3 | Completed | 837 | Avon · Bolton · Chorley and 4 more site(s) | 2009-10 – 2011-11 |
| [NCT05103332](https://clinicaltrials.gov/study/NCT05103332) | Zilebesiran as Add-on Therapy in Patients With Hypertension Not Adequately Controlled by a Standard of Care Antihypertensive Medication (KARDIA-2) | Phase 2 | Completed | 663 | Clinical Trial Site | 2021-11-05 – 2024-09-13 |
| [NCT01870739](https://clinicaltrials.gov/study/NCT01870739) | A Study to Evaluate the Effect of LCZ696 on Aortic Stiffness in Subjects With Hypertension | Phase 2 | Completed | 115 | Novartis Investigative Site | 2013-10 – 2015-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-olmesartan-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0205052B0AAAAAA | Olmesartan medoxomil 10mg tablets | Olmesartan medoxomil |
| 0205052B0AAADAD | Olmesartan medoxomil 10mg/5ml oral liquid | Olmesartan medoxomil |
| 0205052B0AAABAB | Olmesartan medoxomil 20mg tablets | Olmesartan medoxomil |
| 0205052B0AAACAC | Olmesartan medoxomil 40mg tablets | Olmesartan medoxomil |
| 0205052ACAAAAAA | Generic Sevikar HCT 20mg/5mg/12.5mg tablets | Olmesartan medoxomil/amlodipine/hydrochlorothiazide |
| 0205052ACAAACAC | Generic Sevikar HCT 40mg/10mg/12.5mg tablets | Olmesartan medoxomil/amlodipine/hydrochlorothiazide |
| 0205052ACAAAEAE | Generic Sevikar HCT 40mg/10mg/25mg tablets | Olmesartan medoxomil/amlodipine/hydrochlorothiazide |
| 0205052ACAAABAB | Generic Sevikar HCT 40mg/5mg/12.5mg tablets | Olmesartan medoxomil/amlodipine/hydrochlorothiazide |
| 0205052ACAAADAD | Generic Sevikar HCT 40mg/5mg/25mg tablets | Olmesartan medoxomil/amlodipine/hydrochlorothiazide |
| 0205052ABAAAAAA | Olmesartan medoxomil 20mg / Amlodipine 5mg tablets | Olmesartan medoxomil/amlodipine |
| 0205052Y0AAAAAA | Olmesartan medoxomil 20mg / Hydrochlorothiazide 12.5mg tab | Olmesartan medoxomil/hydrochlorothiazide |
| 0205052Y0AAABAB | Olmesartan medoxomil 20mg / Hydrochlorothiazide 25mg tablets | Olmesartan medoxomil/hydrochlorothiazide |
| 0205052ABAAACAC | Olmesartan medoxomil 40mg / Amlodipine 10mg tablets | Olmesartan medoxomil/amlodipine |
| 0205052ABAAABAB | Olmesartan medoxomil 40mg / Amlodipine 5mg tablets | Olmesartan medoxomil/amlodipine |
| 0205052Y0AAACAC | Olmesartan medoxomil 40mg / Hydrochlorothiazide 12.5mg tab | Olmesartan medoxomil/hydrochlorothiazide |
| 0205052B0BBAAAA | Olmetec 10mg tablets | Olmesartan medoxomil |
| 0205052B0BBABAB | Olmetec 20mg tablets | Olmesartan medoxomil |
| 0205052B0BBACAC | Olmetec 40mg tablets | Olmesartan medoxomil |
| 0205052Y0BBAAAA | Olmetec Plus 20mg/12.5mg tablets | Olmesartan medoxomil/hydrochlorothiazide |
| 0205052Y0BBABAB | Olmetec Plus 20mg/25mg tablets | Olmesartan medoxomil/hydrochlorothiazide |

Showing 20 of 29 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is as supplied and is not in the standard UK PL number format. Authorisation details should be verified against the MHRA register and the BNF.

---

<!-- review:begin uk-lf-20261225-olmesartan-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Olmesartan the data hold 29 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 29 |
| Single ingredient or combination | Combination product | 25 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Olmesartan medoxomil/amlodipine/hydrochlorothiazide | 5 |
| BNF product | Sevikar HCT | 5 |
| BNF product | Olmesartan medoxomil | 4 |
| BNF product | Olmesartan medoxomil/amlodipine | 3 |
| BNF product | Olmesartan medoxomil/hydchlorothiazide | 3 |
| BNF product | Olmetec | 3 |
| BNF product | 2 further value(s) | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 29 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-olmesartan-1 -->

## Safety Considerations

**Drug Interactions**

The interaction screen identified 94 potential interactions. Those listed in the compiled data include:

- **Major:** potassium bicarbonate and potassium chloride (risk of hyperkalaemia, which is a recognised concern with ARBs).
- **Moderate:** hydrocortisone, eluxadoline, exenatide, polyethylene glycol (3350 with electrolytes), and a wide range of insulin preparations (human, aspart, degludec, detemir, glargine, glulisine, lispro and others).

Please refer to the SmPC and BNF for full safety information, including warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Prinzmetal angina prediction is supported only by the TxGNN model score and a plausible but unproven RAAS mechanism. No trials or publications were found, so the evidence level is L5.

**To proceed, the following is needed:**
- A systematic literature search for ARBs and RAAS inhibitors in vasospastic angina
- Confirmation of the licensed indication and product details from the MHRA register and the SmPC
- Detailed mechanism of action data and warnings/contraindications from the SmPC and BNF
- For a more evidence-supported direction, consider prioritising **migraine prevention** (class-level evidence, including candesartan RCTs) or **pulmonary hypertension** (preclinical data) as research questions, with olmesartan-specific data needed in either case

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: "Olmesartan is an angiotensin II receptor blocker (ARB) with a UK marketing authorisation for its tablet formulation." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data are not available in the data compiled for this report, but t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dc3f1fd4-5578-4c5d-be7b-12e3f8f3e7df) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 29 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

