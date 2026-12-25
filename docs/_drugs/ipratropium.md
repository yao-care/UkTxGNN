---
layout: default
title: Ipratropium
parent: Model Prediction Only (L5)
nav_order: 341
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "ipratropium"
predicted_indications: ["nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "respiratory malformation", "papillary conjunctivitis", "Rienhoff syndrome", "tracheal disease", "anaphylaxis", "food-dependent exercise-induced anaphylaxis"]
description: "Ipratropium: predicted new indication Nasal cavity disease (evidence level L5). In the UK: 38 NHSBSA BNF presentation codes"
---

# Ipratropium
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

## Ipratropium: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Ipratropium is an inhaled anticholinergic bronchodilator, originally used for chronic obstructive pulmonary disease (COPD) and rhinitis.
This prediction largely overlaps with an established use, so it is not a true repurposing finding.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (38 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 38 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ipratropium: "Ipratropium bromide is an anticholinergic (parasympatholytic) agent which, based on animal studies, appears to inhibit vagally-mediated reflexes by antagonizing the action of acetylcholine, the transmitter agent released at the neuromuscular junctions in the lung. Anticholinergics prevent the increases in intracellular concentration of Ca++ which is caused by interaction of acetylcholine with the muscarinic receptors on bronchial smooth muscle." ([DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884), label version 2025-11-05; accessed 2026-11-19.) Ipratropium is a muscarinic (anticholinergic) antagonist. It blocks acetylcholine-mediated bronchoconstriction in airway smooth muscle. It is a quaternary ammonium derivative of atropine and is poorly absorbed after inhalation, so its action is mainly local.

The mechanism is the same: reducing vagal tone in the airways to relieve bronchoconstriction. Ipratropium is commonly combined with salbutamol, a beta-2 agonist. The two drugs act through different pathways and their effects are additive.

This prediction should therefore be seen as confirming existing use rather than opening a new therapeutic area.

---

## Clinical Trial Evidence

The data include 26 registered trials. The most relevant are listed below.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02177253](https://clinicaltrials.gov/study/NCT02177253) | Phase 3 | Completed | 1118 | 12-week comparison of ipratropium/salbutamol via Respimat versus Combivent aerosol, ipratropium alone and placebo in COPD |
| [NCT01136421](https://clinicaltrials.gov/study/NCT01136421) | Phase 3 | Completed | 124 | Magnesium sulfate versus ipratropium, each with a short-acting beta-agonist, in acute COPD exacerbation |
| [NCT02172469](https://clinicaltrials.gov/study/NCT02172469) | Phase 3 | Completed | 215 | Tiotropium versus Atrovent (ipratropium) MDI in COPD |
| [NCT00239434](https://clinicaltrials.gov/study/NCT00239434) | Phase 3 | Completed | 200 | Once-daily tiotropium versus Atrovent MDI four times daily in COPD |
| [NCT02172404](https://clinicaltrials.gov/study/NCT02172404) | Phase 3 | Completed | 160 | Inhaler technique and ease of use, HandiHaler versus MDI, in COPD (device study, not efficacy) |
| [NCT00371527](https://clinicaltrials.gov/study/NCT00371527) | N/A | Completed | 200 | Randomised, placebo-controlled trial of ipratropium in acute bronchitis without underlying lung disease |
| [NCT01691482](https://clinicaltrials.gov/study/NCT01691482) | Phase 4 | Completed | 56 | Four-week crossover of salbutamol and ipratropium, alone and combined, in COPD |
| [NCT06918418](https://clinicaltrials.gov/study/NCT06918418) | Phase 4 | Completed | 60 | Salbutamol alone versus salbutamol plus ipratropium in acute childhood asthma |
| [NCT04446637](https://clinicaltrials.gov/study/NCT04446637) | Phase 3 | Withdrawn | 0 | Ipratropium/levosalbutamol fixed-dose combination in COPD; no participants enrolled |
| [NCT02235428](https://clinicaltrials.gov/study/NCT02235428) | Phase 4 | Terminated | 3 | Ipratropium plus high-dose salbutamol in acute asthma in young children; too small to inform |

Only one trial, NCT02177253, is both large and directly relevant. Several others are small, terminated or withdrawn, or concern device use rather than efficacy.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26391969](https://pubmed.ncbi.nlm.nih.gov/26391969/) | 2015 | Cochrane review | Cochrane Database Syst Rev | Tiotropium versus ipratropium bromide in stable COPD |
| [24043433](https://pubmed.ncbi.nlm.nih.gov/24043433/) | 2013 | Cochrane review | Cochrane Database Syst Rev | Earlier version of the same tiotropium versus ipratropium comparison |
| [35616126](https://pubmed.ncbi.nlm.nih.gov/35616126/) | 2022 | Cochrane review | Cochrane Database Syst Rev | Magnesium sulfate as an adjunct in COPD exacerbations |
| [23170031](https://pubmed.ncbi.nlm.nih.gov/23170031/) | 2012 | Review | Ann Pharmacother | Efficacy and safety of ipratropium used together with tiotropium in COPD |
| [20163324](https://pubmed.ncbi.nlm.nih.gov/20163324/) | 2010 | Review | Expert Opin Drug Metab Toxicol | Mechanism, efficacy and safety of albuterol/salbutamol, ipratropium and their combination in COPD |
| [25515181](https://pubmed.ncbi.nlm.nih.gov/25515181/) | 2015 | Guideline | Basic Clin Pharmacol Toxicol | Finnish guidelines for diagnosis and pharmacotherapy of stable COPD |
| [38457591](https://pubmed.ncbi.nlm.nih.gov/38457591/) | 2024 | Retrospective study | Medicine | Probiotics added to budesonide and ipratropium in 118 COPD patients, assessing lung function and gut microbiota |
| [10565879](https://pubmed.ncbi.nlm.nih.gov/10565879/) | 1999 | Review | Respir Care Clin N Am | Ipratropium is an effective bronchodilator in COPD, alone and with albuterol |
| [6129123](https://pubmed.ncbi.nlm.nih.gov/6129123/) | 1982 | Review | Drugs | Anticholinergics, beta-agonists and methylxanthines are additive in combination |
| [2977109](https://pubmed.ncbi.nlm.nih.gov/2977109/) | 1988 | Review | Clin Pharm | Pharmacology, efficacy, adverse effects and dosing of ipratropium in obstructive lung disease |

---

<!-- review:begin uk-lt-20261225-ipratropium-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ipratropium as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00388882](https://clinicaltrials.gov/study/NCT00388882) | Trial Comparing Treatment With Tiotropium Inhalation Capsules to Combivent® Inhalation Aerosol in COPD Patients. | Phase 4 | Completed | 327 | 205.346.204 Boehringer Ingelheim Investigational Site · 205.346.203 Boehringer Ingelheim Investigational Site · 205.346.201 Boehringer Ingelheim Investigational Site and 4 more site(s) | 2006-10-04 |
| [NCT01691482](https://clinicaltrials.gov/study/NCT01691482) | A Study to Look at Day to Day Changes in Lung Function in COPD Subjects Taking Albuterol/Salbutamol and Ipratropium | Phase 4 | Completed | 56 | GSK Investigational Site | 2012-07-23 – 2012-10-22 |
| [NCT01426009](https://clinicaltrials.gov/study/NCT01426009) | Study to Investigate the Dose Response, Safety and Efficacy of Nebulized EP-101(SUN101) in Patients With Chronic Obstructive Pulmonary Disease (COPD):… | Phase 2 | Completed | 140 | Elevation Investigational Site | 2011-08 – 2011-12 |
| [NCT02542254](https://clinicaltrials.gov/study/NCT02542254) | The Effects of RPL554 on Top of Standard COPD Reliever Medications | Phase 2 | Completed | 36 | Medicines Evaluation Unit | 2015-10 – 2015-12 |
| [NCT00549120](https://clinicaltrials.gov/study/NCT00549120) | Optimising the Propranolol Block Model | Phase 1 | Completed | 18 | GSK Investigational Site | 2007-08-15 – 2007-10-26 |
| [NCT02207452](https://clinicaltrials.gov/study/NCT02207452) | Helium-3 MRI Imaging Study in COPD | Phase 1 | Completed | 11 | GSK Investigational Site | 2010-08-05 – 2011-07-04 |
| [NCT00180843](https://clinicaltrials.gov/study/NCT00180843) | Assessment of Ventilation-perfusion Abnormalities in Patients With Stable Smoking-related Airways Disease | N/A | Terminated | 2 | Imperial College Hammersmith Campus | 2005-09 – 2008-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ipratropium-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0301020I0BEAAAF | Ipratropium 250micrograms/1ml neb liq Steri-Neb ud vials | Ipratropium bromide |
| 0301020I0BHAAAF | Ipratropium 250micrograms/1ml neb liq ud Steripoule vials | Ipratropium bromide |
| 0301020I0BEABAC | Ipratropium 500micrograms/2ml neb liq Steri-Neb ud vials | Ipratropium bromide |
| 0301020I0BHABAC | Ipratropium 500micrograms/2ml neb liq ud Steripoule vials | Ipratropium bromide |
| 0301020I0AAAGAG | Ipratropium bromide 20micrograms/dose BA inhaler | Ipratropium bromide |
| 0301020I0AAAAAA | Ipratropium bromide 20micrograms/dose inhaler | Ipratropium bromide |
| 0301020I0AAANAN | Ipratropium bromide 20micrograms/dose inhaler CFC free | Ipratropium bromide |
| 1202020I0AAABAB | Ipratropium bromide 21micrograms/dose nasal spray | Ipratropium bromide |
| 0301020I0AAAFAF | Ipratropium bromide 250micrograms/1ml neb liq ud vials | Ipratropium bromide |
| 0301020I0AAAIAI | Ipratropium bromide 40microgram inhalation powder capsules | Ipratropium bromide |
| 0301020I0AAADAD | Ipratropium bromide 40micrograms/dose inhaler | Ipratropium bromide |
| 0301020I0AAACAC | Ipratropium bromide 500micrograms/2ml neb liq ud vials | Ipratropium bromide |
| 0301020I0BBAGAG | Atrovent 20micrograms/dose Autohaler | Ipratropium bromide |
| 0301020I0BBAAAA | Atrovent 20micrograms/dose inhaler | Ipratropium bromide |
| 0301020I0BBAJAN | Atrovent 20micrograms/dose inhaler CFC free | Ipratropium bromide |
| 0301020I0BBAFAF | Atrovent 250micrograms/1ml nebuliser liquid UDVs | Ipratropium bromide |
| 0301020I0BBAIAI | Atrovent 40microgram Aerocaps | Ipratropium bromide |
| 0301020I0BBAHAH | Atrovent 40microgram Aerocaps with Aerohaler | Ipratropium bromide |
| 0301020I0BBACAC | Atrovent 500micrograms/2ml nebuliser liquid UDVs | Ipratropium bromide |
| 0301020I0BBADAD | Atrovent Forte 40micrograms/dose inhaler | Ipratropium bromide |

Showing 20 of 38 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The number shown appears to be a BNF-style code (BNF section 3.1.4, antimuscarinic bronchodilators) rather than an MHRA PL number. No dosage form, manufacturer or indication text is recorded, so this should be checked against the MHRA register.

<!-- review:begin uk-lic-20261106-ipratropium-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The record holds one valid single-ingredient authorisation. The number shown appears to be a BNF-style code (BNF section 3.1.4, antimuscarinic bronchodilators) rather than an MHRA PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ipratropium-1 -->

---

<!-- review:begin uk-lf-20261225-ipratropium-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ipratropium the data hold 38 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 34 |
| BNF chapter | Ear, Nose and Oropharynx | 4 |
| Single ingredient or combination | Combination product | 26 |
| Single ingredient or combination | Single ingredient | 12 |
| BNF product | Ipratropium bromide (Bronchodilators) | 8 |
| BNF product | Atrovent | 8 |
| BNF product | Duovent | 3 |
| BNF product | Fenoterol hydrobromide/ipratropium | 3 |
| BNF product | Ipratropium Steri-Neb | 2 |
| BNF product | Ipratropium Steripoule | 2 |
| BNF product | 10 further value(s) | 12 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 38 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ipratropium-1 -->

## Safety Considerations

**Contraindications and cautions from the knowledge graph** (these come from drug-disease links, not from label text, and should be checked against the SmPC):
- Cardiovascular: hypertension, long QT syndrome, sudden cardiac arrest, heart conduction disease, myocardial ischaemia, coronary artery disease
- Metabolic and endocrine: diabetes mellitus, diabetic ketoacidosis, metabolic acidosis, potassium deficiency, hyperthyroidism (including Graves disease)
- Eye and urinary: angle-closure glaucoma, ocular hypertension, benign prostatic hyperplasia, bladder neck obstruction
- Neurological: epilepsy

Many of these probably reflect the salbutamol component of the combination product.

**Drug interactions:** 106 interactions were identified. The 20 listed in the data are all moderate. They are mostly other anticholinergic or antimuscarinic agents, including hyoscyamine, atropine, glycopyrronium, scopolamine, trospium and aclidinium. These carry additive anticholinergic effects. Other listed agents include promethazine, chlorpheniramine, prucalopride, eluxadoline and inhaled insulin.

**Other signals in the literature:** a case report describes severe anaphylaxis after ipratropium inhalation, and another describes unilateral mydriasis after inhalation.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Ipratropium and ipratropium/salbutamol are well established in COPD, and at least one large completed Phase 3 trial (NCT02177253, n=1118) supports the combination. The prediction overlaps with existing use, so it adds little new. Evidence is therefore strong but not novel, and the record lacks UK indication and safety label data.

**To proceed, the following is needed:**
- The MHRA marketing authorisation details (PL number, dosage form and approved indication) for the product concerned
- Mechanism of action data
- Confirmation of whether any new use beyond existing COPD labelling is intended
- Review of the NICE and BNF guidance on place in therapy

---

### Other Predicted Indications (for context)

| Rank | Predicted Indication | Score | Evidence Level | Suggested Decision |
|---|---|---|---|---|
| 2 | Nasal cavity disease | 0.9986 | L5 | Research question (a meta-analysis of intranasal anticholinergics in chronic rhinitis exists, but no trials in this dataset) |
| 3 | Pharyngitis | 0.9985 | L5 | Hold (weak, speculative rationale) |
| 4 | Acute laryngopharyngitis | 0.9984 | L5 | Hold (model prediction only) |
| 5 | Respiratory malformation | 0.9980 | L5 | Research question (small, mislabelled evidence) |
| 6 | Papillary conjunctivitis | 0.9975 | L5 | Hold (ocular exposure can cause mydriasis) |
| 7 | Rienhoff syndrome | 0.9969 | L5 | Hold (model prediction only) |
| 8 | Tracheal disease | 0.9966 | L4 | Research question (preclinical evidence only) |
| 9 | Anaphylaxis | 0.9938 | L4 | Hold (a case report shows the drug can trigger anaphylaxis) |
| 10 | Food-dependent exercise-induced anaphylaxis | 0.9936 | L5 | Hold (model prediction only) |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record holds one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 38 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

