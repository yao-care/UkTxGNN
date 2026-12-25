---
layout: default
title: Nadolol
parent: Model Prediction Only (L5)
nav_order: 431
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Nadolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertension (hypertensive disorder)"
monitor_inn: "Nadolol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
---

# Nadolol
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

## Nadolol: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Nadolol is a non-selective beta-blocker, originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**, but there are currently **no clinical trials** and **no publications** specific to this condition, so the prediction rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (hypertensive disorder) |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for nadolol: "Nadolol is a nonselective beta-adrenergic receptor blocking agent. Clinical pharmacology studies have demonstrated beta-blocking activity by showing reduction in heart rate and cardiac output at rest and on exercise, reduction of systolic and diastolic blood pressure at rest and on exercise, inhibition of isoproterenol-induced tachycardia, and reduction of reflex orthostatic tachycardia." ([DailyMed: nadolol prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f11553f1-18ec-41b0-a7ad-1c9f21ef2c9f), label version 2026-09-07; accessed 2026-11-19.) Based on known pharmacology, nadolol is a non-selective beta-blocker. Its efficacy in hypertension is established, and beta-blockade reduces renin release and blood pressure, which may be relevant to hypertensive renal disease.

The predicted indication is closely related to the original one. The high score (0.9959) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, rather than an independent repurposing signal. In practice, malignant hypertension is a hypertensive emergency usually managed with intravenous agents, so oral nadolol is unlikely to be first-line.

Other predictions in the same list were assessed in the same way:

- **Pulmonary hypertension with unclear multifactorial mechanism** (score 0.9953, L5): no trials or literature. Beta-blockers have historically been avoided in pulmonary arterial hypertension because of concerns about cardiac output and right ventricular function.
- **Pulmonary hypertension owing to lung disease and/or hypoxia** (score 0.9953, L4): 12 publications were returned, but all are preclinical or indirect (see Literature Evidence). Beta-blockade may worsen outcomes in patients with COPD.
- **Braddock syndrome** (score 0.9943, L5): no plausible mechanistic rationale is evident, and the signal is probably a network-connectivity artefact.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No literature is available for the top-ranked prediction (malignant hypertensive renal disease). For the fourth-ranked prediction, pulmonary hypertension owing to lung disease and/or hypoxia, the following publications were returned. None is a nadolol-specific clinical study in patients.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6488695](https://pubmed.ncbi.nlm.nih.gov/6488695/) | 1984 | Animal study | Clin Physiol Biochem | Chronic propranolol lowered pulmonary artery pressure in conscious dogs; nadolol, a structurally dissimilar beta-blocker, produced a similar decrease in total pulmonary resistance |
| [2566504](https://pubmed.ncbi.nlm.nih.gov/2566504/) | 1989 | Preclinical/Review | Eur J Pharmacol | Beta-blockers of various profiles showed cardioprotective effects in a guinea pig heart model of anoxia |
| [8729060](https://pubmed.ncbi.nlm.nih.gov/8729060/) | 1996 | Preclinical | J Mol Cell Cardiol | Catecholamine-mediated chloride currents and early action potential shortening in hypoxic rabbit hearts; nadolol used as a tool |
| [25350545](https://pubmed.ncbi.nlm.nih.gov/25350545/) | 2014 | Animal study | PLoS One | β2-adrenergic receptor-dependent attenuation of hypoxic pulmonary vasoconstriction in intermittent hypoxic rats |
| [24795691](https://pubmed.ncbi.nlm.nih.gov/24795691/) | 2014 | Preclinical | Front Neurol | β1-blockers lowered norepinephrine release in normotensive and hypertensive rats |
| [39252618](https://pubmed.ncbi.nlm.nih.gov/39252618/) | 2025 | Preclinical | CNS Neurol Disord Drug Targets | Nadolol attenuated brain cell ferroptosis in ischaemic stroke rats via the HOIL-1/IRP2 pathway |

The remaining records (PMIDs 8935706, 1913717, 31527180, 1670627, 11076740, 10684471) are animal or isolated-tissue studies of hypoxia, ischaemia and catecholamines in the heart, with little relevance to this indication.

---

<!-- review:begin uk-lt-20261225-nadolol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nadolol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04739423](https://clinicaltrials.gov/study/NCT04739423) | A Study of Clenbuterol (CST-103) Co-administered With Nadolol (CST-107) in Subjects With Neurodegenerative Disorders | Phase 2 | Completed | 41 | MAC | 2021-06-28 – 2022-08-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-nadolol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0204000M0AAALAL | Nadolol 100mg/5ml oral suspension | Nadolol |
| 0204000M0AAADAD | Nadolol 10mg/5ml oral liquid | Nadolol |
| 0204000M0AAAGAG | Nadolol 20mg/5ml oral solution | Nadolol |
| 0204000M0AAAHAH | Nadolol 20mg/5ml oral suspension | Nadolol |
| 0204000M0AAAKAK | Nadolol 25mg/5ml oral solution | Nadolol |
| 0204000M0AAAFAF | Nadolol 30mg/5ml oral solution | Nadolol |
| 0204000M0AAAIAI | Nadolol 30mg/5ml oral suspension | Nadolol |
| 0204000M0AAAAAA | Nadolol 40mg tablets | Nadolol |
| 0204000M0AAACAC | Nadolol 40mg/5ml oral solution | Nadolol |
| 0204000M0AAAJAJ | Nadolol 40mg/5ml oral suspension | Nadolol |
| 0204000M0AAABAB | Nadolol 80mg tablets | Nadolol |
| 0204000M0AAAEAE | Nadolol 80mg/5ml oral liquid | Nadolol |
| 0204000M0BBAAAA | Corgard 40mg tablets | Nadolol |
| 0204000M0BBABAB | Corgard 80mg tablets | Nadolol |
| 0204000X0BBAAAA | Corgaretic 40mg tablets | Nadolol with diuretic |
| 0204000X0BBABAB | Corgaretic 80mg tablets | Nadolol with diuretic |
| 0204000X0AAAAAA | Nadolol 40mg / Bendroflumethiazide 5mg tablets | Nadolol with diuretic |
| 0204000X0AAABAB | Nadolol 80mg / Bendroflumethiazide 5mg tablets | Nadolol with diuretic |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is not in the usual MHRA PL format, so the authorisation details should be verified against the MHRA register and the BNF (beta-blocker section).

<!-- review:begin uk-lic-20261106-nadolol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report list one valid single-ingredient authorisation. The identifier shown is not in the usual MHRA PL format, so the authorisation details should be verified against the MHRA register and the BNF (beta-blocker section)." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nadolol-1 -->

---

<!-- review:begin uk-lf-20261225-nadolol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nadolol the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 18 |
| Single ingredient or combination | Single ingredient | 12 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Nadolol | 12 |
| BNF product | Corgard | 2 |
| BNF product | Corgaretic | 2 |
| BNF product | Nadolol/bendroflumethiazide | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nadolol-1 -->

## Safety Considerations

**Contraindication signals from the knowledge graph** (not label text; to be confirmed against the SmPC):
- Cardiorespiratory: atrioventricular block, pulmonary emphysema, bronchial disease
- Metabolic and endocrine: diabetes mellitus, diabetic ketoacidosis, potassium deficiency, hypercalcaemia, hyperparathyroidism, gout, hyperuricaemia, phosphorus metabolism disease
- Renal and hepatic: kidney disease, anuria, liver disease, hepatic coma and encephalopathy, pancreatitis, gallbladder disease, nephrocalcinosis
- Neuromuscular: myasthenia gravis, neuromuscular junction disease
- Other: systemic lupus erythematosus, anxiety and neurotic disorders, dysthymic disorder, neonatal jaundice

**Drug Interactions** (100 interactions recorded; selected examples):
- **Major:** epinephrine
- **Moderate:** corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), anticholinergics (atropine, hyoscyamine, methscopolamine), bupropion, morphine, cimetidine, SGLT2 inhibitors (canagliflozin, dapagliflozin), chlorpropamide, calcium salts
- **Minor:** acetylsalicylic acid, clarithromycin, magnesium oxide

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF, and report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is an extension of nadolol's existing hypertension indication, with a high model score but no clinical trials or publications for malignant hypertensive renal disease. Oral nadolol is unlikely to be suitable for a hypertensive emergency, and the other predicted indications show no supportive evidence or raise safety concerns.

**To proceed, the following is needed:**
- Mechanism of action data and SmPC-based warnings and contraindications
- Clinical evidence specific to hypertensive renal disease or renovascular hypertension
- Clarification of the UK product details (PL number, dosage form, approved indication)
- Review of the safety signals (renal disease, bronchial disease, atrioventricular block, diabetes) for the target population

<!-- review:begin uk-lic-20261124c-nadolol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Clarification of the UK authorisation details (PL number, dosage form, approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-nadolol-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report list one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available from the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nadolol prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f11553f1-18ec-41b0-a7ad-1c9f21ef2c9f) |
| 2026-11-24 | Corrected: "Clarification of the UK authorisation details (PL number, dosage form, approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

