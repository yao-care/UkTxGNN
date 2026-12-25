---
layout: default
title: Oxybutynin
parent: Model Prediction Only (L5)
nav_order: 470
drugbank_id: DB01062
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Oxybutynin"
predicted_indications: ["restless legs syndrome", "gastroduodenitis", "peptic ulcer disease"]
description: "Oxybutynin: predicted new indication Restless legs syndrome (evidence level L5). In the UK: 30 NHSBSA BNF presentation codes"
---

# Oxybutynin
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

## Oxybutynin: Restless legs syndrome
{: .text-alpha }

## One-Sentence Summary

Oxybutynin is an antimuscarinic drug originally used to treat overactive bladder and related neurogenic bladder conditions.
The TxGNN model predicts it may be effective for **restless legs syndrome**, but there are currently **no clinical trials** and **no publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Restless legs syndrome |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (30 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 30 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for oxybutynin: "Oxybutynin relaxes bladder smooth muscle. Oxybutynin chloride exerts a direct antispasmodic effect on smooth muscle and inhibits the muscarinic action of acetylcholine on smooth muscle. No blocking effects occur at skeletal neuromuscular junctions or autonomic ganglia (antinicotinic effects)." ([DailyMed: Oxybutynin Chloride Extended Release (oxybutynin chloride) prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5653b7e-1e3b-4da3-b3a2-33318f448c67), label version 2026-11-11; accessed 2026-11-19.) Oxybutynin is a muscarinic antagonist with a direct musculotropic antispasmodic effect on smooth muscle. This is how it reduces involuntary bladder contractions in overactive bladder.

The link to restless legs syndrome is weak. The condition is mainly associated with dopaminergic dysfunction and brain iron deficiency, and anticholinergic drugs are not normally used for it. They may even worsen symptoms through sedation or other central effects. The very high score (0.9974) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The data compiled for this report do not support a plausible mechanistic link.

Two other predictions were also generated, both with no clinical trials. They are lower priority for this report:
- **Gastroduodenitis** (score 0.9962, L5): anticholinergic activity could in theory reduce GI motility and secretion, but no data support efficacy, and anticholinergic effects may worsen reflux and dyspepsia.
- **Peptic ulcer disease** (score 0.9931, L4): anticholinergics were historically used to reduce gastric secretion and motility, so the mechanism is plausible. However, the evidence is indirect and dated, and modern acid suppression (PPIs, *H. pylori* eradication) has replaced these drugs.

## Clinical Trial Evidence

Currently no related clinical trials registered for restless legs syndrome.

## Literature Evidence

Currently no related literature available for restless legs syndrome.

For context, the following publications relate to the lower-ranked prediction of peptic ulcer disease:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2360335](https://pubmed.ncbi.nlm.nih.gov/2360335/) | 1990 | Case report (adverse event) | DICP: The Annals of Pharmacotherapy | Reported oxybutynin-induced reflux esophagitis, probably from reduced lower oesophageal sphincter tone; a safety signal for upper GI harm |
| [4380481](https://pubmed.ncbi.nlm.nih.gov/4380481/) | 1965 | Pharmacology / mechanism review | Archives Internationales de Pharmacodynamie et de Thérapie | Describes oxybutynin as a musculotropic antispasmodic with moderate anticholinergic action |
| [14173506](https://pubmed.ncbi.nlm.nih.gov/14173506/) | 1964 | Clinical evaluation (older, likely uncontrolled) | Current Therapeutic Research | Clinical evaluation of oxybutynin chloride in gastrointestinal disease |

<!-- review:begin uk-lt-20261225-oxybutynin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Oxybutynin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00629642](https://clinicaltrials.gov/study/NCT00629642) | Clinical Study of Solifenacin Succinate in Patients With Bladder Symptoms Due to Spinal Cord Injury or Multiple Sclerosis | Phase 4 | Completed | 249 | Cardiff · Newcastle upon Tyne | 2008-03-14 – 2011-01-28 |
| [NCT01126424](https://clinicaltrials.gov/study/NCT01126424) | A Study to Compare Two Medications With an Inactive Medication and Look at the Effect on a Person's Mental Ability | Phase 4 | Completed | 26 | Blackpool · Manchester · Bradford | 2010-04 – 2010-12 |
| [NCT01557244](https://clinicaltrials.gov/study/NCT01557244) | A Study To Find Out How Fesoterodine Works In Children Aged 6 To 17 Years With Bladder Overactivity Caused By A Neurological Condition | Phase 3 | Completed | 181 | Leicester Royal Infirmary · Alder Hey Children's Hospital · Sheffield Children's NHS Foundation Trust | 2012-07-02 – 2020-02-13 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-oxybutynin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0704020J0AAATAT | Oxybutynin 10mg modified-release tablets | Oxybutynin |
| 0704040G0AAAHAH | Oxybutynin 10mg/10ml intravesical solution pfs | Oxybutynin hydrochloride |
| 0704020J0AAARAR | Oxybutynin 12.5mg/5ml oral solution | Oxybutynin |
| 0704020J0AAAAAA | Oxybutynin 2.5mg tablets | Oxybutynin |
| 0704020J0AAAZAZ | Oxybutynin 2.5mg/5ml oral solution | Oxybutynin |
| 0704020J0AAAFAF | Oxybutynin 2.5mg/5ml oral solution sugar free | Oxybutynin |
| 0704020J0AAAKAK | Oxybutynin 2.5mg/5ml oral suspension | Oxybutynin |
| 0704020J0AAAUAU | Oxybutynin 3.9mg/24hours transdermal patches | Oxybutynin |
| 0704020J0AAABAB | Oxybutynin 3mg tablets | Oxybutynin |
| 0704020J0AAALAL | Oxybutynin 3mg/5ml oral solution | Oxybutynin |
| 0704020J0AAAYAY | Oxybutynin 3mg/5ml oral suspension | Oxybutynin |
| 0704020J0AAASAS | Oxybutynin 5mg modified-release tablets | Oxybutynin |
| 0704020J0AAACAC | Oxybutynin 5mg tablets | Oxybutynin |
| 0704040G0AAAGAG | Oxybutynin 5mg/15ml bladder irrigation vials | Oxybutynin hydrochloride |
| 0704040G0AAADAD | Oxybutynin 5mg/30ml bladder irrigation pre-filled syringes | Oxybutynin hydrochloride |
| 0704040G0AAABAB | Oxybutynin 5mg/30ml bladder irrigation vials | Oxybutynin hydrochloride |
| 0704020J0AAAMAM | Oxybutynin 5mg/5ml oral liquid | Oxybutynin |
| 0704020J0AAAGAG | Oxybutynin 5mg/5ml oral solution sugar free | Oxybutynin |
| 0704020J0AAAPAP | Oxybutynin 8mg/5ml oral solution | Oxybutynin |
| 0704020J0BBAAAB | Cystrin 3mg tablets | Oxybutynin |

Showing 20 of 30 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers listed appear to be BNF-style product codes (BNF section 7.4.2, drugs for urinary frequency, enuresis and incontinence) rather than MHRA PL numbers, so they should be checked against the MHRA register.

<!-- review:begin uk-lic-20261106-oxybutynin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid single-ingredient products. The identifiers listed appear to be BNF-style product codes (BNF section 7.4.2, drugs for urinary frequency, enuresis and incontinence) rather than MHRA PL numbers, so they should be checked against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-oxybutynin-1 -->

<!-- review:begin uk-lf-20261225-oxybutynin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Oxybutynin the data hold 30 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 30 |
| Single ingredient or combination | Single ingredient | 19 |
| Single ingredient or combination | Combination product | 11 |
| BNF product | Oxybutynin (Systemic) | 15 |
| BNF product | Ditropan (Urinary Incontinence) | 5 |
| BNF product | Oxybutynin hydrochloride (Bladder) | 4 |
| BNF product | Cystrin | 2 |
| BNF product | Lyrinel | 2 |
| BNF product | Kentera | 1 |
| BNF product | 1 further value(s) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 30 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-oxybutynin-1 -->

## Safety Considerations

- **Contraindications (from the TxGNN model (deep learning), not label text):** The model links oxybutynin to the following conditions. This may reflect similarities the model learned between related diseases, not biological evidence. These should be verified against the SmPC.
  - Urinary and genitourinary: bladder neck obstruction, benign prostatic hyperplasia, pyoureter
  - Gastrointestinal: paralytic ileus, intestinal obstruction, toxic megacolon, ulcerative colitis, inflammatory bowel disease, hiatus hernia, gastro-oesophageal reflux disease, oesophagitis, familial visceral myopathy
  - Ocular: angle-closure glaucoma
  - Neuromuscular: myasthenia gravis and other neuromuscular junction disease
  - Cardiovascular: hypertension, coronary artery disease, sudden cardiac arrest, heart conduction disease
  - Endocrine: hyperthyroidism, Graves disease, thyrotoxicosis
  - Hepatic and renal: liver disease, kidney disease, gallbladder disease
- **Drug Interactions:** The interaction screen returned 100 interactions in total; the 20 listed in the compiled data are mostly moderate.
  - **Major:** potassium citrate and potassium chloride
  - **Moderate (additive anticholinergic effects):** hyoscyamine, atropine, glycopyrronium, clidinium, dicyclomine, trospium, mepenzolate, methscopolamine, propantheline
  - **Moderate (other):** loperamide, morphine, opium, eluxadoline, metoclopramide, aprepitant, pramlintide
- **Safety signal relevant to GI predictions:** A published case report links oxybutynin to reflux oesophagitis.

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for restless legs syndrome rests only on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or publications, and the pharmacology argues against benefit, since anticholinergic effects may worsen symptoms. The gastrointestinal predictions are also unsupported by modern evidence and carry a safety signal.

**To proceed, the following is needed:**
- A documented mechanistic rationale linking muscarinic antagonism to restless legs syndrome
- Preclinical or early clinical data in restless legs syndrome
- Detailed mechanism of action data
- Approved indication text and SmPC safety information for the UK products
- A review of the contraindication associations against the SmPC, particularly given the interaction burden with other anticholinergics

<!-- review:begin uk-lic-20261124d-oxybutynin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and SmPC safety information for the UK authorisations" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-oxybutynin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Oxybutynin Chloride Extended Release (oxybutynin chloride) prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5653b7e-1e3b-4da3-b3a2-33318f448c67) |
| 2026-11-24 | Corrected: "Approved indication text and SmPC safety information for the UK authorisations" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 30 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

