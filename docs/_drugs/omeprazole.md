---
layout: default
title: Omeprazole
parent: Model Prediction Only (L5)
nav_order: 463
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Omeprazole"
predicted_indications: ["duodenal obstruction"]
description: "Omeprazole: predicted new indication Duodenal obstruction (evidence level L5). In the UK: 66 NHSBSA BNF presentation codes"
---

# Omeprazole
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

## Omeprazole: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Omeprazole is a proton pump inhibitor originally used for acid-related upper gastrointestinal conditions such as gastric and duodenal ulcers, gastro-oesophageal reflux disease and Zollinger-Ellison syndrome.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9964 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (66 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 66 |
| Recommended Decision | Hold (research question only) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for omeprazole: "Omeprazole belongs to a class of antisecretory compounds, the substituted benzimidazoles, that suppress gastric acid secretion by specific inhibition of the H + /K + ATPase enzyme system at the secretory surface of the gastric parietal cell. Because this enzyme system is regarded as the acid (proton) pump within the gastric mucosa, omeprazole has been characterized as a gastric acid-pump inhibitor, in that it blocks the final step of acid production." ([DailyMed: Prilosec (omeprazole magnesium) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b6761f84-53ac-4745-a8c8-1e5427d7e179), label version 2024-03-19; accessed 2026-11-19.) Based on known information, omeprazole is a proton pump inhibitor that suppresses gastric acid secretion. Its efficacy in acid-related disease is well established, and mechanistically it may be relevant to conditions that coexist with acid injury.

Duodenogastric reflux involves bile and duodenal contents flowing back into the stomach. It often occurs alongside acid-related disease such as gastro-oesophageal reflux disease and Barrett's oesophagus. Small human studies in Barrett's oesophagus and in children with oesophageal bile reflux suggest omeprazole may reduce symptoms and acid-related mucosal injury.

The link is, however, indirect. Omeprazole does not directly treat bile reflux, and some data suggest it does not reduce reflux. Rat studies also raise a safety concern: acid blockade combined with duodenogastric reflux promoted gastric neoplasia. The high TxGNN score is a model prediction, not clinical evidence.

A second candidate, **duodenal obstruction** (score 0.9964), was also generated. It is a mechanical condition needing endoscopic or surgical relief, and omeprazole would not resolve an established obstruction. The retrieved literature consists of case reports and does not test omeprazole for this purpose. The evidence level is L5 and the recommendation is **Hold**. The score likely reflects network proximity to peptic ulcer disease rather than a distinct therapeutic effect.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02685150](https://clinicaltrials.gov/study/NCT02685150) | N/A | Completed | 157 | Imaging study (tri-modal endoscopy) to distinguish functional dyspepsia from reflux disease. It does not test omeprazole and provides no efficacy evidence. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9824338](https://pubmed.ncbi.nlm.nih.gov/9824338/) | 1998 | Clinical study (human) | Gut | Omeprazole 20 mg twice daily and its effect on duodenogastric and gastro-oesophageal bile reflux in Barrett's oesophagus |
| [10994616](https://pubmed.ncbi.nlm.nih.gov/10994616/) | 2000 | Clinical study (human) | Scand J Gastroenterol | Effect of omeprazole on antral duodenogastric reflux in Barrett's oesophagus; earlier work suggested it may reduce reflux |
| [16641575](https://pubmed.ncbi.nlm.nih.gov/16641575/) | 2006 | Prospective study | J Pediatr Gastroenterol Nutr | Proton pump inhibitor (omeprazole) therapy for oesophageal bile reflux in children |
| [10389684](https://pubmed.ncbi.nlm.nih.gov/10389684/) | 1999 | Animal study (rat) | Dig Dis Sci | Acid blockade with omeprazole promoted gastric carcinogenesis induced by duodenogastric reflux |
| [33027361](https://pubmed.ncbi.nlm.nih.gov/33027361/) | 2020 | Animal study (rat) | Acta Cir Bras | Investigated omeprazole and nitrites on gastric mucosa in rats with induced duodenogastric reflux (carcinogenesis safety signal) |
| [8943968](https://pubmed.ncbi.nlm.nih.gov/8943968/) | 1996 | Animal study (rat) | Dig Dis Sci | Duodenogastric reflux stimulated foregut mucosal growth, which was potentiated by gastric acid blockade |
| [12836018](https://pubmed.ncbi.nlm.nih.gov/12836018/) | 2003 | Clinical study (paediatric) | Eur J Pediatr | Primary duodenogastric reflux described in six children and adolescents unresponsive to antacid therapy |
| [8076761](https://pubmed.ncbi.nlm.nih.gov/8076761/) | 1994 | Clinical study (physiology) | Gastroenterology | Relationship of pH and duodenogastro-oesophageal reflux to oesophageal damage in Barrett's oesophagus |
| [18679668](https://pubmed.ncbi.nlm.nih.gov/18679668/) | 2008 | Review | Eur J Clin Pharmacol | Update on clinical use and pharmacokinetics of proton pump inhibitors |

The remaining retrieved publications were about gastric acid physiology or other topics and are not listed because they are not directly relevant.

<!-- review:begin uk-lic-20261106-omeprazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation record is available in the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-omeprazole-1 -->

---

<!-- review:begin uk-lt-20261225-omeprazole-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Omeprazole as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00141102](https://clinicaltrials.gov/study/NCT00141102) | Study Of Celecoxib Or Diclofenac And Omeprazole For Gastrointestinal (GI) Safety In High GI Risk Patients With Arthritis | Phase 4 | Completed | 4484 | Pfizer Investigational Site | 2005-10 – 2009-05 |
| [NCT02586636](https://clinicaltrials.gov/study/NCT02586636) | Impact of OCT1 on Metformin Tolerance | Phase 4 | Completed | 61 | Ninewells Hospital | 2016-03 – 2018-04-09 |
| [NCT01661101](https://clinicaltrials.gov/study/NCT01661101) | Management of Myocardial Injury After Noncardiac Surgery Trial | Phase 3 | Completed | 1754 | Belfast Health and Social Care Trust, Royal Victoria Hospital · Russell Halls Hospital, Dudley Group NHS | 2013-01 – 2018-03-01 |
| [NCT00669955](https://clinicaltrials.gov/study/NCT00669955) | Efficacy and Safety of Quadruple Therapy in Eradication of H. Pylori: A Comparison to Triple Therapy | Phase 3 | Completed | 440 | Dr. I. Orpen | 2008-06 – 2009-08 |
| [NCT05646862](https://clinicaltrials.gov/study/NCT05646862) | A Study Evaluating the Efficacy and Safety of Inavolisib Plus Fulvestrant Compared With Alpelisib Plus Fulvestrant in Participants With HR-Positive, H… | Phase 3 | Recruiting | 420 | Basingstoke and North Hampshire Hospital · Blackpool Victoria Hospital · Dumfries and Galloway Royal Infirmary and 9 more site(s) | 2023-06-07 – 2029-03-30 |
| [NCT00003617](https://clinicaltrials.gov/study/NCT00003617) | Chlorambucil Compared With No Further Therapy Following Anti-Helicobacter Therapy in Treating Patients With Low-Grade Lymphoma of the Stomach | Phase 3 | Unknown | 200 | Stoke Mandeville Hospital · Bradford Hospitals NHS Trust · Kent and Canterbury Hospital and 23 more site(s) | 1995-03 |
| [NCT00668317](https://clinicaltrials.gov/study/NCT00668317) | Bronchial Hyper-responsiveness in Reflux Cough | Phase 3 | Terminated | 5 | Clinical Trials Unit , Cardiovascular and respiratory studies, Castle Hill Hospital | 2006-09 – 2010-01 |
| [NCT02609386](https://clinicaltrials.gov/study/NCT02609386) | IRX-2 Regimen in Patients With Newly Diagnosed Stage II, III, or IVA Squamous Cell Carcinoma of the Oral Cavity | Phase 2 | Completed | 105 | Queen Elizabeth University Hospital Glasgow | 2016-01-11 – 2022-02-28 |
| [NCT00003151](https://clinicaltrials.gov/study/NCT00003151) | Antibiotic Therapy in Treating Patients With Low Grade Gastric Lymphoma | Phase 2 | Completed | 96 | Royal United Hospital · University Birmingham N.H.S. Trust · Royal Free Hospital and 19 more site(s) | 1997-09 |
| [NCT02085018](https://clinicaltrials.gov/study/NCT02085018) | Pilot Trial Of Omeprazole in Idiopathic Pulmonary Fibrosis (IPF) | Phase 2 | Completed | 45 | The Newcastle upon Tyne Hospitals NHS Foundation Trust | 2014-03-28 – 2016-09-27 |
| [NCT04333407](https://clinicaltrials.gov/study/NCT04333407) | Preventing Cardiac Complication of COVID-19 Disease With Early Acute Coronary Syndrome Therapy: A Randomised Controlled Trial. | N/A | Terminated | 320 | Charing Cross Hospital | 2020-04-03 – 2021-11-30 |
| [NCT07978620](https://clinicaltrials.gov/study/NCT07978620) | A Study to Assess the Effect of Rabeprazole and Omeprazole on the Pharmacokinetics of Remibrutinib in Healthy Participants | Phase 1 | Completed | 75 | Novartis Investigational site | 2025-07-08 – 2025-10-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 25 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-omeprazole-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0103050P0AAAMAM | Omeprazole 10mg dispersible gastro-resistant tablets | Omeprazole |
| 0103050P0AAAFAF | Omeprazole 10mg gastro-resistant capsules | Omeprazole |
| 0103050P0AABCBC | Omeprazole 10mg gastro-resistant tablets | Omeprazole |
| 0103050P0AABXBX | Omeprazole 10mg/15ml oral solution unit dose sugar free | Omeprazole |
| 0103050P0AAAJAJ | Omeprazole 10mg/5ml oral solution | Omeprazole |
| 0103050P0AABLBL | Omeprazole 10mg/5ml oral suspension | Omeprazole |
| 0103050P0AABUBU | Omeprazole 10mg/5ml oral suspension sugar free | Omeprazole |
| 0103050P0AABBBB | Omeprazole 12.5mg/5ml oral liquid | Omeprazole |
| 0103050P0AAAXAX | Omeprazole 15.5mg/5ml oral liquid | Omeprazole |
| 0103050P0AABHBH | Omeprazole 15mg/5ml oral liquid | Omeprazole |
| 0103050P0AABWBW | Omeprazole 1mg/ml oral suspension sugar free | Omeprazole |
| 0103050P0AAALAL | Omeprazole 2.5mg/5ml oral suspension | Omeprazole |
| 0103050P0AAANAN | Omeprazole 20mg dispersible gastro-resistant tablets | Omeprazole |
| 0103050P0AAAAAA | Omeprazole 20mg gastro-resistant capsules | Omeprazole |
| 0103050P0AABDBD | Omeprazole 20mg gastro-resistant tablets | Omeprazole |
| 0103050P0AABYBY | Omeprazole 20mg/15ml oral solution unit dose sugar free | Omeprazole |
| 0103050P0AAAQAQ | Omeprazole 20mg/5ml oral solution | Omeprazole |
| 0103050P0AABMBM | Omeprazole 20mg/5ml oral suspension | Omeprazole |
| 0103050P0AABVBV | Omeprazole 20mg/5ml oral suspension sugar free | Omeprazole |
| 0103050P0AAARAR | Omeprazole 25mg/5ml oral liquid | Omeprazole |

Showing 20 of 66 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-omeprazole-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Omeprazole the data hold 66 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Gastro-Intestinal System | 62 |
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 41 |
| Single ingredient or combination | Combination product | 25 |
| BNF product | Omeprazole | 41 |
| BNF product | Losec | 8 |
| BNF product | Mezzopram | 6 |
| BNF product | Omeran | 3 |
| BNF product | Axorid | 2 |
| BNF product | Ketoprofen (Systemic) | 2 |
| BNF product | 3 further value(s) | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 66 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-omeprazole-1 -->

## Safety Considerations

- **Conditions linked to contraindication or caution in the knowledge graph** (not taken from label text): liver failure, liver disease, gallbladder disease, congestive heart failure, osteoporosis, postmenopausal osteoporosis, bone fracture and chronic atrophic gastritis.
- **Drug interactions:** the interaction query returned 100 interactions, 20 of which are listed in the data. Major-severity examples are **acalabrutinib** and **atazanavir**. Moderate examples include hydrochlorothiazide, alprazolam, atorvastatin, fenofibrate, apalutamide, armodafinil, amphetamine, anagrelide, and several amphotericin B and aminoglycoside (amikacin) products. Minor examples include aspirin, nifedipine, lidocaine and ambrisentan.
- **Preclinical signal:** two rat studies suggest acid suppression combined with duodenogastric reflux may promote gastric neoplasia. The relevance to humans is unknown.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
The TxGNN score is very high, but the human evidence is limited to small studies in Barrett's oesophagus and paediatric bile reflux. There is no trial testing omeprazole for duodenogastric reflux. Omeprazole also does not directly address bile reflux, and the rat data raise a carcinogenesis concern. Duodenal obstruction should remain on hold, as omeprazole cannot relieve a mechanical obstruction.

**To proceed, the following is needed:**
- Mechanism of action data to clarify the link with bile reflux
- Controlled human studies of omeprazole in duodenogastric reflux, with objective measurement of bile exposure
- Clarification of the long-term gastric neoplasia signal in the setting of reflux plus acid suppression
- SmPC warnings, contraindications and indication text for the UK products, as these are not available in the compiled data

<!-- review:begin uk-lic-20261124c-omeprazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "SmPC warnings, contraindications and indication text for the UK authorisation, as these are not available in the compiled data" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-omeprazole-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation record is available in the data compiled for this report" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Prilosec (omeprazole magnesium) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b6761f84-53ac-4745-a8c8-1e5427d7e179) |
| 2026-11-24 | Corrected: "SmPC warnings, contraindications and indication text for the UK authorisation, as these are not available in the compiled data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 66 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

