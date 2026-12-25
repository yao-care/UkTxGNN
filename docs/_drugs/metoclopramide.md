---
layout: default
title: Metoclopramide
parent: Model Prediction Only (L5)
nav_order: 407
drugbank_id: DB01233
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Metoclopramide"
predicted_indications: ["gastroduodenitis", "peptic ulcer perforation"]
description: "Metoclopramide: predicted new indication Gastroduodenitis (evidence level L5). In the UK: 24 NHSBSA BNF presentation codes"
---

# Metoclopramide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Metoclopramide: Gastroduodenitis
{: .text-alpha }

## One-Sentence Summary

Metoclopramide is a prokinetic medicine originally used for gastro-oesophageal reflux disease and oesophagitis.
The TxGNN model predicts it may be useful for **gastric ulcer**, but the supporting evidence is weak: **1 clinical trial** (indirectly relevant) and **20 publications**, mostly reviews and mechanistic studies, are linked to this prediction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gastroduodenitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (24 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 24 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metoclopramide: "Metoclopramide stimulates motility of the upper gastrointestinal tract without stimulating gastric, biliary, or pancreatic secretions. The exact mechanism of action of metoclopramide in the treatment of gastroesophageal reflux and acute and recurrent diabetic gastroparesis has not been fully established." ([DailyMed: Reglan (metoclopramide hydrochloride) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de55c133-eb08-4a35-91a2-5dc093027397), label version 2026-02-09; accessed 2026-11-19.) Based on known pharmacology, metoclopramide is a dopamine D2 antagonist and 5-HT4 agonist prokinetic. It enhances gastric emptying and raises lower oesophageal sphincter tone, which explains its use in reflux disease.

The relationship between the original and predicted indications is indirect. Metoclopramide does not suppress acid or protect the mucosa, so it has no direct ulcer-healing action. It may relieve symptoms of delayed gastric emptying or duodenogastric reflux that coexist with ulcer disease.

Other candidate indications ranked by the model (gastroduodenitis, peptic ulcer disease, peptic ulcer perforation, gastrojejunal ulcer) have even weaker support. For peptic ulcer perforation, prokinetics have no plausible therapeutic role and could be harmful.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05746377](https://clinicaltrials.gov/study/NCT05746377) | Phase 4 | Unknown | 60 | Double-blind randomised trial of metoclopramide premedication in upper gastrointestinal bleeding. It tests whether endoscopic visualisation improves and repeat interventions fall. This is a procedural use, so it is only indirectly relevant to gastric ulcer treatment. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42259699](https://pubmed.ncbi.nlm.nih.gov/42259699/) | 2026 | RCT (procedural) | Rev Gastroenterol Mex | High-dose IV metoclopramide vs placebo for endoscopic visualisation in acute upper GI bleeding; procedural, not ulcer treatment |
| [38059896](https://pubmed.ncbi.nlm.nih.gov/38059896/) | 2024 | RCT (procedural) | Am J Gastroenterol | Metoclopramide for gastric visualisation in active upper GI bleeding; indirect relevance |
| [786607](https://pubmed.ncbi.nlm.nih.gov/786607/) | 1976 | Review | Drugs | Pharmacology and clinical use of metoclopramide, including easing emergency endoscopy in upper GI haemorrhage |
| [6336644](https://pubmed.ncbi.nlm.nih.gov/6336644/) | 1983 | Review | Ann Intern Med | Pharmacology and clinical application; antiemetic and gastrointestinal motility effects |
| [8095331](https://pubmed.ncbi.nlm.nih.gov/8095331/) | 1993 | Review | Postgrad Med | Strategies for ulcers and reflux oesophagitis resistant to standard therapy |
| [2730234](https://pubmed.ncbi.nlm.nih.gov/2730234/) | 1989 | Animal study | Arch Int Pharmacodyn Ther | Ulcer-protective effect in rat aspirin-induced and pylorus-ligated models; preclinical only |
| [42127996](https://pubmed.ncbi.nlm.nih.gov/42127996/) | 2026 | Guideline | Endoscopy | ESGE guideline update on endoscopic management of peptic ulcer bleeding; metoclopramide has at most an adjunctive role |
| [6782467](https://pubmed.ncbi.nlm.nih.gov/6782467/) | 1981 | Crossover study | MMW Munch Med Wochenschr | No significant change in serum gastrin or acid secretion with metoclopramide in healthy volunteers |
| [15259526](https://pubmed.ncbi.nlm.nih.gov/15259526/) | 2004 | Review | Am Fam Physician | Evaluation and management of non-ulcer dyspepsia |
| [12825960](https://pubmed.ncbi.nlm.nih.gov/12825960/) | 2003 | Review | Drugs | Diabetic gastroparesis and its limited treatment options |

---

<!-- review:begin uk-lt-20261225-metoclopramide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Metoclopramide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00275184](https://clinicaltrials.gov/study/NCT00275184) | Bowel Preparation and Prokinetics in Capsule Endoscopy | Phase 3 | Unknown | 150 | St Mark's Hospital, North West London Hospitals NHS Trust | 2006-01 |
| [NCT03477903](https://clinicaltrials.gov/study/NCT03477903) | TAK-954 in Critically Ill Participants With Enteral Feeding Intolerance (EFI) | Phase 2 | Terminated | 1 | University Hospitals Birmingham NHS Foundation Trust · Royal Sussex County Hospital · University Hospitals Bristol NHS Foundation Trust and 10 more site(s) | 2018-08-25 – 2018-08-29 |
| [NCT06379217](https://clinicaltrials.gov/study/NCT06379217) | NEPC Study: An Exploratory Safety and Efficacy Study With PSMA, SSTR2 and GRPR Targeted Radioligand Therapy in Metastatic Neuroendocrine Prostate Canc… | Phase 1 | Terminated | 31 | Novartis Investigative Site | 2024-07-29 – 2026-10-16 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-metoclopramide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0406000P0AAAFAF | Metoclopramide 100mg/20ml solution for injection ampoules | Metoclopramide hydrochloride |
| 0406000P0AAAEAE | Metoclopramide 10mg tablets | Metoclopramide hydrochloride |
| 0406000P0AAABAB | Metoclopramide 10mg/2ml solution for injection ampoules | Metoclopramide hydrochloride |
| 0406000P0AAASAS | Metoclopramide 12.5mg/5ml oral solution | Metoclopramide hydrochloride |
| 0406000P0AAAJAJ | Metoclopramide 15mg modified-release capsules | Metoclopramide hydrochloride |
| 0406000P0AAAHAH | Metoclopramide 15mg modified-release tablets | Metoclopramide hydrochloride |
| 0406000P0AAAPAP | Metoclopramide 5mg tablets | Metoclopramide hydrochloride |
| 0406000P0AAADAD | Metoclopramide 5mg/5ml oral solution sugar free | Metoclopramide hydrochloride |
| 0407041A0AAAJAJ | Aspirin 900mg / Metoclopramide 10mg oral pdr sach sugar free | Analgesics with anti-emetics |
| 0406000P0BIAAAH | Gastrobid Continus 15mg tablets | Metoclopramide hydrochloride |
| 0406000P0BLAAAE | Gastroflux 10mg tablets | Metoclopramide hydrochloride |
| 0406000P0BBAAAE | Maxolon 10mg tablets | Metoclopramide hydrochloride |
| 0406000P0BBADAB | Maxolon 10mg/2ml solution for injection ampoules | Metoclopramide hydrochloride |
| 0406000P0BBAIAP | Maxolon 5mg tablets | Metoclopramide hydrochloride |
| 0406000P0BBABAD | Maxolon 5mg/5ml syrup | Metoclopramide hydrochloride |
| 0406000P0BBAGAF | Maxolon High Dose 100mg/20ml solution for injection ampoules | Metoclopramide hydrochloride |
| 0406000P0BBACAD | Maxolon Paediatric 5mg/5ml liquid | Metoclopramide hydrochloride |
| 0406000P0BBAHAJ | Maxolon SR 15mg capsules | Metoclopramide hydrochloride |
| 0406000P0BMAAAE | Metoclomex 10mg tablets | Metoclopramide hydrochloride |
| 0407041A0BIAAAJ | MigraMax oral powder sachets | Analgesics with anti-emetics |

Showing 20 of 24 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-metoclopramide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Metoclopramide the data hold 24 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 24 |
| Single ingredient or combination | Combination product | 16 |
| Single ingredient or combination | Single ingredient | 8 |
| BNF product | Metoclopramide hydrochloride | 8 |
| BNF product | Maxolon | 7 |
| BNF product | Analgesics with anti-emetics | 3 |
| BNF product | Paramax | 2 |
| BNF product | Gastrobid Continus | 1 |
| BNF product | Gastroflux | 1 |
| BNF product | 2 further value(s) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 24 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-metoclopramide-1 -->

## Safety Considerations

**Contraindications and cautions flagged in the knowledge graph** (these come from the TxGNN knowledge graph, not from label text, and should be checked against the SmPC):
- Neurological and movement disorders: Parkinson's disease and parkinsonian disorders, tardive dyskinesia, torsion dystonia, epilepsy, neuroleptic malignant syndrome
- Phaeochromocytoma and related tumours (adrenal gland, sympathetic paraganglioma)
- Hypertension
- Porphyria
- Impaired renal function and cirrhosis of the liver
- Active peptic ulcer disease
- Anxiety and related disorders
- Methaemoglobinaemia due to methaemoglobin reductase deficiency

**Drug Interactions:** The interaction screen returned 100 interacting drugs in total, and 20 are shown here. Notable ones include:
- **Major:** tramadol, amisulpride
- **Moderate:** opioids (fentanyl, alfentanil, codeine, dihydrocodeine), sedating antihistamines (chlorpheniramine, cetirizine), alprazolam, amitriptyline, amobarbital, amantadine, abiraterone, ethanol
- **Minor:** paracetamol

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Metoclopramide has no direct ulcer-healing mechanism, and the only trial and recent RCTs concern endoscopic visualisation in GI bleeding, not ulcer treatment. The graph-listed caution for active peptic ulcer disease adds further concern.

**To proceed, the following is needed:**
- Mechanism of action data and a clear rationale for an ulcer-specific effect
- Controlled trials of metoclopramide, alone or alongside standard acid suppression, with ulcer healing or symptom endpoints
- Full SmPC warnings and contraindications, and the approved indication text for the UK products
- A review of whether any benefit is limited to a symptom subgroup (for example delayed gastric emptying or bile reflux) rather than ulcer disease itself

<!-- review:begin uk-lic-20261124c-metoclopramide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Full SmPC warnings and contraindications, and the approved indication text for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-metoclopramide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Reglan (metoclopramide hydrochloride) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de55c133-eb08-4a35-91a2-5dc093027397) |
| 2026-11-24 | Corrected: "Full SmPC warnings and contraindications, and the approved indication text for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 24 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

