---
layout: default
title: Hydromorphone
parent: Model Prediction Only (L5)
nav_order: 325
drugbank_id: DB00327
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Hydromorphone"
predicted_indications: ["pharyngitis", "allergic urticaria", "nasal cavity disease", "acute laryngopharyngitis", "headache disorder", "trigeminal autonomic cephalalgia"]
description: "Hydromorphone: predicted new indication Pharyngitis (evidence level L5). In the UK: 23 NHSBSA BNF presentation codes"
---

# Hydromorphone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Hydromorphone: Pharyngitis
{: .text-alpha }

## One-Sentence Summary

Hydromorphone is a strong opioid analgesic (mu-opioid agonist).
The TxGNN model predicts it may be useful for **pharyngitis**, but the **3 linked clinical trials** study post-tonsillectomy pain rather than pharyngitis, and **no publications** were found for this prediction. Evidence is therefore very limited.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pharyngitis |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for hydromorphone: "Hydromorphone is a full opioid agonist and is relatively selective for the mu-opioid receptor, although it can bind to other opioid receptors at higher doses. The principal therapeutic action of hydromorphone is analgesia." ([DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d), label version 2026-07-15; accessed 2026-11-19.) Based on known information, hydromorphone is a mu-opioid receptor agonist that acts centrally to relieve pain and suppress cough. The pharyngitis prediction comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The link is probably symptomatic only. Hydromorphone has no antimicrobial or anti-inflammatory action against the cause of pharyngitis. The three linked trials involve pain after tonsillectomy, which is surgical pain and not pharyngitis as a disease. The high TxGNN score most likely reflects the closeness of pharyngitis to the cold and nasopharyngitis indications in the network, and not trial data on pharyngitis itself.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04230681](https://clinicaltrials.gov/study/NCT04230681) | Early Phase 1 | Completed | 189 | Hydromorphone vs fentanyl for pain after tonsillectomy or adenotonsillectomy in children. The condition is surgical pain, not pharyngitis. |
| [NCT05244226](https://clinicaltrials.gov/study/NCT05244226) | Phase 2 | Completed | 66 | Short-acting opioids (fentanyl/hydromorphone) vs methadone for paediatric post-tonsillectomy pain. Hydromorphone is not the studied intervention. |
| [NCT06576830](https://clinicaltrials.gov/study/NCT06576830) | Phase 4 | Recruiting | 440 | Single-dose intraoperative methadone vs short-acting opioids (fentanyl/hydromorphone) in paediatric tonsillectomy. Little relevance to hydromorphone for pharyngitis. |

All three trials were graded as having low relevance (grade C) to this prediction.

---

<!-- review:begin uk-lt-20261225-hydromorphone-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Hydromorphone as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00992576](https://clinicaltrials.gov/study/NCT00992576) | Optimisation of Hydromorphone - Naloxone Ratio for the Treatment of Pain | Phase 2/3 | Completed | 600 | Avondale Surgery | 2010-01 – 2012-01 |
| [NCT00980798](https://clinicaltrials.gov/study/NCT00980798) | Placebo-controlled Trial With OROS Hydromorphone Hydrochloride to Treat Patients With Moderate to Severe Pain Induced by Osteoarthritis of the Hip or… | Phase 3 | Completed | 288 | London | 2007-10 – 2008-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-hydromorphone-1 -->

## UK Market Information

The data compiled for this report contain no dosage form or approved indication text for it.

<!-- review:begin uk-lic-20261106-hydromorphone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient marketing authorisation is recorded for hydromorphone. The data compiled for this report contain no dosage form or approved indication text for it." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-hydromorphone-1 -->

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 040702050AAAEAE | Hydromorphone 1.3mg capsules | Hydromorphone hydrochloride |
| 040702050AAANAN | Hydromorphone 10mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAAAAA | Hydromorphone 16mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAADAD | Hydromorphone 2.6mg capsules | Hydromorphone hydrochloride |
| 040702050AAAMAM | Hydromorphone 20mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAABAB | Hydromorphone 24mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAAFAF | Hydromorphone 2mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAALAL | Hydromorphone 2mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAAGAG | Hydromorphone 4mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAAPAP | Hydromorphone 50mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAAKAK | Hydromorphone 5mg/5ml oral solution | Hydromorphone hydrochloride |
| 040702050AAACAC | Hydromorphone 8mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050BBAAAE | Palladone 1.3mg capsules | Hydromorphone hydrochloride |
| 040702050BBAJAN | Palladone 10mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBABAD | Palladone 2.6mg capsules | Hydromorphone hydrochloride |
| 040702050BBAIAM | Palladone 20mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBAHAL | Palladone 2mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBAKAP | Palladone 50mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBAFAA | Palladone SR 16mg capsules | Hydromorphone hydrochloride |
| 040702050BBAGAB | Palladone SR 24mg capsules | Hydromorphone hydrochloride |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-hydromorphone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Hydromorphone the data hold 23 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 23 |
| Single ingredient or combination | Single ingredient | 12 |
| Single ingredient or combination | Combination product | 11 |
| BNF product | Hydromorphone hydrochloride | 12 |
| BNF product | Palladone | 11 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 23 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-hydromorphone-1 -->

## Safety Considerations

**Contraindications (from knowledge graph drug-disease edges, not label text):** the knowledge graph links hydromorphone with the following conditions, which warrant caution or avoidance:
- Hepatic and renal: liver failure, liver disease, kidney disease
- Respiratory and cardiovascular: respiratory failure, hypotensive disorder, sudden cardiac arrest, heart conduction disease
- Neurological: epilepsy
- Endocrine: hypothyroidism (including myxedema and congenital hypothyroidism), and adrenal insufficiency (including Addison disease and congenital adrenal hyperplasia)
- Gastrointestinal: inflammatory bowel disease, ulcerative colitis, constipation, gallbladder disease
- Genitourinary: benign prostatic hyperplasia, pyoureter
- Other: substance-related disorder and drug dependence, butyrylcholinesterase deficiency

**Drug Interactions:** 100 interactions were identified. The major-level interactions in the listed results are:
- Alvimopan
- Bupropion
- Morphine
- Naltrexone

Moderate-level interactions include anticholinergics (hyoscyamine, atropine, glycopyrronium, dicyclomine, trospium), loperamide, eluxadoline, naloxone, cimetidine, cannabinoids (dronabinol, nabilone), 5-HT3 antagonists (dolasetron, palonosetron) and bowel-preparation agents.

For full safety information, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Other Predicted Indications (for context)

| Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|
| Allergic urticaria | 0.9981 | L5 | No evidence. Opioids can release histamine and cause urticaria, so worsening is more likely than benefit. |
| Nasal cavity disease | 0.9980 | L5 | No evidence and no defined mechanism. |
| Acute laryngopharyngitis | 0.9975 | L5 | No evidence. Central antitussive effect may ease cough but does not treat the underlying condition. |
| Headache disorder | 0.9965 | L3 | The only prediction with a completed trial (NCT02389829, Phase 4, n=127) and published studies. Hydromorphone was less effective than prochlorperazine plus diphenhydramine, and guidelines advise against routine opioid use for acute migraine. This is a real but unfavourable use, not a recommended repurposing. |
| Trigeminal autonomic cephalalgia | 0.9958 | L5 | No evidence. Opioids are not recommended for cluster headache, and established therapies exist. |

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The pharyngitis prediction rests on a high model score alone. The linked trials address post-tonsillectomy pain, not pharyngitis, and no literature supports it. Hydromorphone also carries significant risks (respiratory depression, dependence, many interactions), which are hard to justify for a usually self-limiting condition with safer symptomatic options.

**To proceed, the following is needed:**
- Trials or literature that directly assess hydromorphone in pharyngitis (not post-surgical pain)
- Mechanism of action data and a clear rationale beyond symptomatic analgesia
- Approved indication text, dosage form and SmPC warnings and contraindications for the UK products
- A benefit-risk assessment against established first-line options for sore throat

<!-- review:begin uk-lic-20261124c-hydromorphone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text, dosage form and SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-hydromorphone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient marketing authorisation is recorded for hydromorphone" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d) |
| 2026-11-24 | Corrected: "Approved indication text, dosage form and SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 23 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

