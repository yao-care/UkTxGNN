---
layout: default
title: Methylphenidate
parent: Model Prediction Only (L5)
nav_order: 404
drugbank_id: DB00422
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Methylphenidate: predicted new indication Faciodigitogenital syndrome (evidence level L5). Approved use: Attention deficit hyperactivity disorder (ADHD)"
monitor_inn: "Methylphenidate"
predicted_indications: ["faciodigitogenital syndrome", "chondromyxoid fibroma", "specific developmental disorder", "dysthymic disorder"]
---

# Methylphenidate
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

## Methylphenidate: From Attention Deficit Hyperactivity Disorder to Faciodigitogenital Syndrome
{: .text-alpha }

## One-Sentence Summary

Methylphenidate is a central nervous system stimulant, originally used for attention deficit hyperactivity disorder (ADHD) and narcolepsy.
The TxGNN model predicts it may be effective for **faciodigitogenital syndrome** (Aarskog-Scott syndrome), but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction, so it is a purely computational signal.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Attention deficit hyperactivity disorder (ADHD); narcolepsy (no approved indication text is available in the UK BNF presentation code records) |
| Predicted New Indication | Faciodigitogenital syndrome |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (115 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 115 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-methylphenidate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Attention deficit hyperactivity disorder (ADHD); narcolepsy (no approved indication text is available in the UK licence record)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-methylphenidate-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for methylphenidate: "Methylphenidate hydrochloride is a central nervous system (CNS) stimulant. The mode of therapeutic action of METADATE CD in the treatment of ADHD in pediatric patients 6 years of age and older is not known. Methylphenidate blocks the reuptake of norepinephrine and dopamine into the presynaptic neuron and increases the release of these monoamines into the extraneuronal space." ([DailyMed: Metadate Cd (methylphenidate hydrochloride) prescribing information, Lannett Company, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=29f06562-6b6a-4ca6-b62e-d08a45fb3dd4), label version 2026-10-21; accessed 2026-11-19.) Methylphenidate is, however, widely known as a dopamine and norepinephrine reuptake inhibitor, and its efficacy in ADHD is well established.

Faciodigitogenital syndrome is an X-linked developmental disorder in which ADHD-like behavioural features can occur. A symptomatic rationale is therefore conceivable: methylphenidate could treat the attention and hyperactivity symptoms, not the underlying genetic condition. No evidence in the compiled data supports this, and no mechanistic link has been established. The very high TxGNN score should be treated as a hypothesis only.

**Other predictions considered (all lower-ranked):**
- **Chondromyxoid fibroma** (score 0.9999): no plausible mechanistic link. This is a benign cartilage-derived bone tumour, and the score is likely a TxGNN model (deep learning) artefact. No trials or literature (L5, Hold).
- **Specific developmental disorder** (score 0.9999): indirect ADHD-focused literature that largely overlaps with the existing indication (L4, Research Question).
- **Dysthymic disorder** (score 0.9911): indirect evidence from ADHD with comorbid depressive symptoms; no trial of methylphenidate in dysthymia (L4, Research Question).

---

## Clinical Trial Evidence

Currently no related clinical trials registered for faciodigitogenital syndrome.

---

## Literature Evidence

Currently no related literature available for faciodigitogenital syndrome.

For context, the literature retrieved for the related predictions (specific developmental disorder and dysthymic disorder) is indirect. The most relevant items are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24045603](https://pubmed.ncbi.nlm.nih.gov/24045603/) | 2013 | Cohort | Clin Neuropharmacol | Effect of methylphenidate on ADHD and mood symptoms in young people with comorbid subsyndromal depression |
| [40527386](https://pubmed.ncbi.nlm.nih.gov/40527386/) | 2025 | Cohort | Prog Neuropsychopharmacol Biol Psychiatry | Longitudinal MRI study of cumulative methylphenidate exposure, brain structure and symptom improvement in youth with ADHD |
| [41128391](https://pubmed.ncbi.nlm.nih.gov/41128391/) | 2026 | Cohort | Psychiatry Clin Neurosci | Extended-release methylphenidate and dopamine/norepinephrine transporter binding in adults with ADHD (PET study) |
| [19627998](https://pubmed.ncbi.nlm.nih.gov/19627998/) | 2009 | Review | Neuropharmacology | Neurobiology of ADHD |
| [22923783](https://pubmed.ncbi.nlm.nih.gov/22923783/) | 2015 | Review | J Atten Disord | Overview of methylphenidate efficacy, safety and dosing in adult and juvenile brains |
| [14609500](https://pubmed.ncbi.nlm.nih.gov/14609500/) | 2003 | Observational | Curr Psychiatry Rep | Effects of antidepressants, amphetamine and methylphenidate on negative interpersonal perception in depression/dysphoria |

None of these studies addresses faciodigitogenital syndrome.

---

<!-- review:begin uk-lt-20261225-methylphenidate-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Methylphenidate as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02015949](https://clinicaltrials.gov/study/NCT02015949) | The Relationship Between Traumatic Brain Injury and Dopamine (a Chemical in the Brain) | Phase 4 | Completed | 40 | Imperial College | 2014-02 |
| [NCT00763971](https://clinicaltrials.gov/study/NCT00763971) | Randomized, Double-blind Safety and Efficacy Study of Lisdexamfetamine Dimesylate (LDX) in Children and Adolescents Aged 6-17 | Phase 3 | Completed | 336 | Basildon Hospital, Child Developement Centre, Nethermayne · Lighthouse Child Development Centre, Snakes Lane · Victoria Hospital, Paediatric Unit, Hayfield Road and 2 more site(s) | 2008-11-17 – 2011-03-16 |
| [NCT00714688](https://clinicaltrials.gov/study/NCT00714688) | A Study to Evaluate Effectiveness and Safety of Prolonged Release OROS Methylphenidate in Adults With Attention Deficit Hyperactivity Disorder | Phase 3 | Completed | 279 | Cambridge · Swansea | 2008-02 – 2009-04 |
| [NCT02643732](https://clinicaltrials.gov/study/NCT02643732) | Fatigue in Sarcoidosis - Treatment With Methylphenidate | N/A | Unknown | 30 | Norfolk and Norwich University Hospital | 2016-11 – 2018-07 |
| [NCT01183234](https://clinicaltrials.gov/study/NCT01183234) | SPD544 High Strength Bioequivalence Study | Phase 1 | Completed | 28 | Paraxel International | 2010-08-27 – 2010-10-22 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-methylphenidate-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0404000M0AAAUAU | Methylphenidate 10mg modified-release capsules | Methylphenidate hydrochloride |
| 0404000M0AAAAAA | Methylphenidate 10mg tablets | Methylphenidate hydrochloride |
| 0404000M0AAACAC | Methylphenidate 10mg/5ml oral solution | Methylphenidate hydrochloride |
| 0404000M0AAAIAI | Methylphenidate 12.5mg/5ml oral solution | Methylphenidate hydrochloride |
| 0404000M0AAAXAX | Methylphenidate 15mg/5ml oral solution | Methylphenidate hydrochloride |
| 0404000M0AAAMAM | Methylphenidate 18mg modified-release tablets | Methylphenidate hydrochloride |
| 0404000M0AAALAL | Methylphenidate 2.5mg/5ml oral solution | Methylphenidate hydrochloride |
| 0404000M0AABDBD | Methylphenidate 20mg MR chew tab sugar free | Methylphenidate hydrochloride |
| 0404000M0AAAQAQ | Methylphenidate 20mg modified-release capsules | Methylphenidate hydrochloride |
| 0404000M0AAAHAH | Methylphenidate 20mg modified-release tablets | Methylphenidate hydrochloride |
| 0404000M0AAAKAK | Methylphenidate 20mg tablets | Methylphenidate hydrochloride |
| 0404000M0AAAGAG | Methylphenidate 20mg/5ml oral solution | Methylphenidate hydrochloride |
| 0404000M0AAATAT | Methylphenidate 27mg modified-release tablets | Methylphenidate hydrochloride |
| 0404000M0AABCBC | Methylphenidate 2mg/ml oral solution sugar free | Methylphenidate hydrochloride |
| 0404000M0AABEBE | Methylphenidate 30mg MR chew tab sugar free | Methylphenidate hydrochloride |
| 0404000M0AAAVAV | Methylphenidate 30mg modified-release capsules | Methylphenidate hydrochloride |
| 0404000M0AAANAN | Methylphenidate 36mg modified-release tablets | Methylphenidate hydrochloride |
| 0404000M0AABFBF | Methylphenidate 40mg MR chew tab sugar free | Methylphenidate hydrochloride |
| 0404000M0AAAWAW | Methylphenidate 40mg modified-release capsules | Methylphenidate hydrochloride |
| 0404000M0AABGBG | Methylphenidate 45mg modified-release tablets | Methylphenidate hydrochloride |

Showing 20 of 115 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and approved indication text are not available in the data compiled for this report. Please check the current MHRA record, SmPC and BNF for authoritative details.

<!-- review:begin uk-lic-20261106-methylphenidate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The record is a single-ingredient, valid authorisation. Dosage form and approved indication text are not available in the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-methylphenidate-1 -->

---

<!-- review:begin uk-lf-20261225-methylphenidate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Methylphenidate the data hold 115 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 115 |
| Single ingredient or combination | Combination product | 87 |
| Single ingredient or combination | Single ingredient | 28 |
| BNF product | Methylphenidate hydrochloride | 28 |
| BNF product | Medikinet | 10 |
| BNF product | Ambinet | 7 |
| BNF product | Ritalin | 7 |
| BNF product | Concerta | 6 |
| BNF product | Equasym | 6 |
| BNF product | 13 further value(s) | 51 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 115 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-methylphenidate-1 -->

## Safety Considerations

**Contraindications flagged in the knowledge graph** (derived from drug-disease relationships, not from label text), including:
- **Cardiovascular and cerebrovascular:** hypertension, coronary artery disease, myocardial infarction, stroke and cerebral infarction, sudden cardiac arrest, heart conduction disease
- **Psychiatric:** bipolar disorder, psychotic disorders including schizoaffective disorder, substance abuse/dependence, anorexia nervosa
- **Neurological:** epilepsy
- **Haematological:** thrombocytopenia, leukopenia, anaemia, haemoglobinopathy
- **Other:** glaucoma, hyperthyroidism (Graves disease, thyrotoxicosis)

**Drug Interactions** (100 interactions recorded; main ones shown):
- **Major:** bupropion
- **Moderate:** isometheptene, ephedrine, epinephrine, and bowel preparations (polyethylene glycol with electrolytes, sodium picosulfate, sodium sulfate)
- Several others are recorded with an unclassified severity (for example metformin, morphine, omeprazole, pantoprazole, simvastatin, prednisone).

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for faciodigitogenital syndrome rests on a very high TxGNN score alone, with no clinical trials, no literature and no established mechanistic link. The knowledge-graph contraindication profile also includes several common conditions, which warrants caution.

**To proceed, the following is needed:**
- Mechanism of action data for methylphenidate, to support any mechanistic-link analysis
- Published or registered evidence (case series, trials) of methylphenidate for behavioural symptoms in faciodigitogenital syndrome
- Verified label-based warnings and contraindications from the SmPC and BNF, as these are currently missing
- Confirmation of the licensed indications and dosage forms for the UK products
- Independent validation of the TxGNN signal, ideally by clinical review of whether the proposal is a genuine repurposing opportunity or simply symptomatic ADHD treatment within an existing licensed use

<!-- review:begin uk-lic-20261124c-methylphenidate-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the licensed indications and dosage forms for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-methylphenidate-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record is a single-ingredient, valid authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Metadate Cd (methylphenidate hydrochloride) prescribing information, Lannett Company, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=29f06562-6b6a-4ca6-b62e-d08a45fb3dd4) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Attention deficit hyperactivity disorder (ADHD); narcolepsy (no approved indication text is available in the UK licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the licensed indications and dosage forms for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 115 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

