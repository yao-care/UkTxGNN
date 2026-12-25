---
layout: default
title: Diphenhydramine
parent: Model Prediction Only (L5)
nav_order: 232
drugbank_id: DB01075
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
description: "Diphenhydramine: predicted new indication rosacea conjunctivitis (evidence level L5). Approved use: Insomnia"
monitor_inn: "Diphenhydramine"
predicted_indications: ["rosacea conjunctivitis"]
---

# Diphenhydramine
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

## Diphenhydramine: Rosacea Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Diphenhydramine is a first-generation H1 antihistamine, originally used for insomnia, allergic and vasomotor rhinitis, and several forms of conjunctivitis.
The TxGNN model's top-ranked prediction is **rosacea conjunctivitis** (no supporting evidence), but the best-supported prediction is **rhinitis**, which has **5 clinical trials** and **19 publications** (including 2 RCTs), although it largely overlaps with the existing use of the drug.
This report evaluates the best-supported prediction, rhinitis, and summarises the other predictions briefly at the end.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Insomnia; vasomotor rhinitis; allergic rhinitis; atopic, papillary and vernal conjunctivitis (the product record held no approved indication text) |
| Predicted New Indication | Rhinitis (rank 2; the rank 1 prediction, rosacea conjunctivitis, has no evidence) |
| TxGNN Prediction Score | 0.9920 (rosacea conjunctivitis) |
| Evidence Level | L5 (for rhinitis, per the data compiled for this report) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (56 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 56 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for diphenhydramine: "Diphenhydramine hydrochloride is an antihistamine with anticholinergic (drying) and sedative side effects. Antihistamines appear to compete with histamine for cell receptor sites on effector cells. Diphenhydramine hydrochloride in the injectable form has a rapid onset of action." ([DailyMed: diphenhydramine hydrochloride prescribing information, Henry Schein, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af972e71-62ab-40c6-925a-cbcb4d6720a4), label version 2026-10-28; accessed 2026-11-19.) Based on known pharmacology, diphenhydramine is a first-generation H1 receptor antagonist. It blocks histamine-mediated nasal symptoms such as sneezing, rhinorrhoea and itching.

The drug is already used for allergic and vasomotor rhinitis, so the predicted indication is largely a label-consistent extension and not a true repurposing. The model is effectively recognising an established use, which supports its plausibility.

The main caveat is tolerability. Sedation, anticholinergic effects and cognitive impairment (including in children and older adults) mean that second-generation antihistamines are generally preferred as first-line therapy.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00648973](https://clinicaltrials.gov/study/NCT00648973) | Phase 4 | Completed | 1021 | Randomised, double-blind, placebo- and pseudoephedrine-controlled study of diphenhydramine 25 mg and 50 mg for nasal congestion in seasonal allergic rhinitis. Directly relevant and the strongest trial. |
| [NCT00762749](https://clinicaltrials.gov/study/NCT00762749) | Phase 1 | Completed | 36 | Single-dose pharmacokinetics in children (2 to <12 years) and adolescents (12 to <18 years). Informs dosing, not efficacy. |
| [NCT05586477](https://clinicaltrials.gov/study/NCT05586477) | Phase 4 | Completed | 20 | Effect of diphenhydramine on thermoregulation during exercise. A physiological safety study, not efficacy. |
| [NCT06217367](https://clinicaltrials.gov/study/NCT06217367) | Phase 4 | Unknown | 16 | Thermoregulatory effects of over-the-counter antihistamines during passive heat stress. Peripheral safety information only. |
| [NCT01177852](https://clinicaltrials.gov/study/NCT01177852) | Phase 3 | Withdrawn | 0 | Planned comparison of a diphenhydramine, dropropizine and pseudoephedrine combination in children aged 2 to 12 with cough and acute rhinitis. Withdrawn, so no evidence. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16680933](https://pubmed.ncbi.nlm.nih.gov/16680933/) | 2006 | RCT | Ann Allergy Asthma Immunol | Diphenhydramine compared with desloratadine and placebo in moderate-to-severe seasonal allergic rhinitis. |
| [14582817](https://pubmed.ncbi.nlm.nih.gov/14582817/) | 2003 | RCT | Ann Allergy Asthma Immunol | Diphenhydramine versus desloratadine on vigilance and cognitive function in ragweed-induced allergic rhinitis. |
| [8634878](https://pubmed.ncbi.nlm.nih.gov/8634878/) | 1996 | RCT | Ann Allergy Asthma Immunol | Effects of acrivastine/pseudoephedrine and diphenhydramine on learning in seasonal allergic rhinitis. |
| [40152721](https://pubmed.ncbi.nlm.nih.gov/40152721/) | 2025 | Review | Med Lett Drugs Ther | Treatment of allergic rhinitis and allergic conjunctivitis. |
| [12113226](https://pubmed.ncbi.nlm.nih.gov/12113226/) | 2002 | Review | Clin Allergy Immunol | H1-antihistamines in children are useful in allergic rhinoconjunctivitis; use in upper respiratory infections is not well supported. |
| [31582993](https://pubmed.ncbi.nlm.nih.gov/31582993/) | 2019 | Position statement | Allergy Asthma Clin Immunol | CSACI statement: newer-generation H1-antihistamines are safer and should be first-line over first-generation agents such as diphenhydramine. |
| [16278258](https://pubmed.ncbi.nlm.nih.gov/16278258/) | 2005 | Review | Ann Pharmacother | Efficacy and safety of first- and newer-generation oral antihistamines in allergic rhinitis and urticaria. |
| [36420548](https://pubmed.ncbi.nlm.nih.gov/36420548/) | 2022 | Pilot study | Tokai J Exp Clin Med | Transdermal diphenhydramine applied to the nasal ala in allergic rhinitis and asthma. |
| [12743547](https://pubmed.ncbi.nlm.nih.gov/12743547/) | 2003 | Consensus statement | J Allergy Clin Immunol | Expert consensus on managing antihistamine-related impairment in allergic rhinitis. |
| [36759413](https://pubmed.ncbi.nlm.nih.gov/36759413/) | 2023 | Preclinical | AAPS PharmSciTech | Diphenhydramine nasal nano-gel and nano-emulgel in a rabbit model of allergic rhinitis. |

---

<!-- review:begin uk-lt-20261225-diphenhydramine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Diphenhydramine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT05405166](https://clinicaltrials.gov/study/NCT05405166) | SC Versus IV Isatuximab in Combination With Pomalidomide and Dexamethasone in RRMM | Phase 3 | Active Not Recruiting | 531 | Investigational Site Number : 8260003 · Investigational Site Number : 8260004 · Investigational Site Number : 8260002 and 2 more site(s) | 2022-06-23 – 2027-10-22 |
| [NCT04270409](https://clinicaltrials.gov/study/NCT04270409) | Isatuximab in Combination With Lenalidomide and Dexamethasone in High-risk Smoldering Multiple Myeloma | Phase 3 | Active Not Recruiting | 337 | Investigational Site Number :8260002 · Investigational Site Number :8260003 · Investigational Site Number :8260001 and 1 more site(s) | 2020-06-16 – 2033-10-21 |
| [NCT01264939](https://clinicaltrials.gov/study/NCT01264939) | A Safety Study of Xolair (Omalizumab) in Patients With Chronic Idiopathic Urticaria (CIU) Who Remain Symptomatic Despite Treatment With H1 Antihistami… | Phase 3 | Completed | 336 | Cambridge · Leicester · London and 3 more site(s) | 2011-02 – 2012-11 |
| [NCT04963296](https://clinicaltrials.gov/study/NCT04963296) | A Study to Evaluate the Efficacy and Safety of Obinutuzumab in Participants With Systemic Lupus Erythematosus | Phase 3 | Active Not Recruiting | 303 | Addenbrooke'S Hospital · Chapel Allerton Hospital · Royal Free Hospital and 2 more site(s) | 2021-10-26 – 2028-03-13 |
| [NCT04221477](https://clinicaltrials.gov/study/NCT04221477) | A Study to Evaluate the Efficacy and Safety of Obinutuzumab in Participants With ISN/RPS 2003 Class III or IV Lupus Nephritis | Phase 3 | Active Not Recruiting | 271 | Cambridge University Hospitals NHS Foundation Trust - Addenbrookes Hospital | 2020-08-10 – 2031-03-02 |
| [NCT05039619](https://clinicaltrials.gov/study/NCT05039619) | A Study to Evaluate the Efficacy, Safety, and Pharmacokinetics of Obinutuzumab in Adolescents With Active Class III or IV Lupus Nephritis and the Safe… | Phase 2 | Recruiting | 40 | Royal Hospital For Children · Alder Hey Childrens Hospital · Great Ormond Street Hospital for Children | 2022-05-12 – 2030-06-14 |
| [NCT02363946](https://clinicaltrials.gov/study/NCT02363946) | A Study of ARC-AAT in Healthy Volunteer Subjects and Patients With Alpha-1 Antitrypsin Deficiency (AATD) | Phase 1 | Terminated | 65 | Research Site 4 | 2015-02 – 2016-11 |
| [NCT04580121](https://clinicaltrials.gov/study/NCT04580121) | A Dose Escalation and Expansion Study Evaluating the Safety, Tolerability, Pharmacokinetics, and Pharmacodynamics of RO7283420. | Phase 1 | Completed | 59 | Churchill Hospital · Royal Marsden NHS Foundation Trust | 2020-11-04 – 2023-08-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-diphenhydramine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0304010N0AAAKAK | Diphenhydramine 10mg/5ml oral solution | Diphenhydramine hydrochloride |
| 1303000J0AAAAAA | Diphenhydramine 2% cream | Diphenhydramine hydrochloride |
| 0304010N0AAAGAG | Diphenhydramine 25mg tablets | Diphenhydramine hydrochloride |
| 0304010N0AAAPAP | Diphenhydramine 50mg tablets | Diphenhydramine hydrochloride |
| 030902040AAABAB | Diphenhydramine 6.25mg/5ml oral solution sugar free | Diphenhydramine hydrochloride |
| 0309020AHAAAAAA | Ammonium chloride 130mg/5ml / Diphenhydramine 14mg/5ml soln | Ammonium chloride/diphenhydramine hydrochloride |
| 0309020AHBCAAAA | Bell's Dual Action Chesty Cough oral solution | Ammonium chloride/diphenhydramine hydrochloride |
| 1303000J0BFAAAB | Benadryl Skin Allergy Relief cream | Diphenhydramine hydrochloride |
| 1303000J0BFABAC | Benadryl Skin Allergy Relief lotion | Diphenhydramine hydrochloride |
| 030902040BBAAA0 | Benylin Chesty Coughs Original oral solution | Diphenhydramine hydrochloride |
| 030902040BBADAA | Benylin Children's Night Coughs oral solution | Diphenhydramine hydrochloride |
| 030902040BBACA0 | Benylin with Codeine oral solution | Diphenhydramine hydrochloride |
| 0309020ABBDAAAA | Boots Night Cough Relief oral solution | Diphenhydramine hydrochloride/pholcodine |
| 1303000J0BHAAAA | Boots Skin Allergy Relief 2% cream | Diphenhydramine hydrochloride |
| 0407010X0CTAABM | CalCold Six Plus oral solution | Paracetamol combined preparations |
| 0407010X0CUAABM | Calpol Night oral solution | Paracetamol combined preparations |
| 0304010N0BSAAAG | Care Night Time Sleep Aid 25mg tablets | Diphenhydramine hydrochloride |
| 0309020ABBBAAAA | Cough Nurse Night Time Liquid | Diphenhydramine hydrochloride/pholcodine |
| 0309020R0BDABAB | Covonia Hot Dose Cough & Cold syrup | Dextromethorphan hydrobrom compound prepartions |
| 0309020R0BDAAAB | Covonia night time formula oral solution | Dextromethorphan hydrobrom compound prepartions |

Showing 20 of 56 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current SmPC and the BNF (antihistamines chapter) for the licensed indications and doses, as well as any relevant NICE guidance.

<!-- review:begin uk-lic-20261106-diphenhydramine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The compiled data holds one valid single-ingredient product record. Please check the current SmPC and the BNF (antihistamines chapter) for the licensed indications and doses, as well as any relevant NICE guidance." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-diphenhydramine-1 -->

---

<!-- review:begin uk-lf-20261225-diphenhydramine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Diphenhydramine the data hold 56 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 40 |
| BNF chapter | Skin | 9 |
| BNF chapter | Central Nervous System | 7 |
| Single ingredient or combination | Combination product | 51 |
| Single ingredient or combination | Single ingredient | 5 |
| BNF product | Diphenhydramine hydrochloride (Antihistamine) | 4 |
| BNF product | Diphenhydramine hydrochloride (Topical) | 3 |
| BNF product | Benylin | 3 |
| BNF product | Nytol | 3 |
| BNF product | Diphenhydramine hydrochloride/menthol | 2 |
| BNF product | Benadryl (Topical) | 2 |
| BNF product | 32 further value(s) | 39 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 56 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-diphenhydramine-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 interactions; 20 are shown in the data compiled for this report. Two are classed as **Major**: **potassium citrate** and **eliglustat**. The rest listed are Moderate, and many are additive anticholinergic or sedative combinations, including hyoscyamine, atropine, glycopyrronium, dicyclomine, clidinium, mepenzolate, methscopolamine, loperamide, morphine, nabilone, dronabinol, bupropion, metoclopramide, eluxadoline, lorcaserin and glycerol phenylbutyrate.
- **Class concerns from the literature**: Sedation, cognitive impairment, dry mouth, dizziness and orthostatic hypotension, with particular caution in children and older adults.

Label warnings and contraindications are not available in the compiled data. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Other Predicted Indications (Brief Summary)

| Rank | Predicted Indication | Score | Evidence Level | Recommendation | Comment |
|------|------|------|------|------|------|
| 1 | Rosacea conjunctivitis | 0.9920 | L5 | Hold | No trials or literature; the disease is driven mainly by meibomian gland dysfunction and inflammation, so the link is weak. |

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (for rhinitis)

**Rationale:**
Rhinitis is supported by a large completed trial (n=1021) and several RCTs, but it is essentially an existing use of diphenhydramine, so it is not a novel repurposing finding. The drug's sedative and anticholinergic burden favours second-generation antihistamines as first-line therapy. The top-scoring prediction, rosacea conjunctivitis, has no supporting evidence and should be held.

**To proceed, the following is needed:**
- Mechanism of action data and UK label information (approved indications, warnings and contraindications from the SmPC)
- Confirmation of the product's dosage form, marketing authorisation number and licensed indications
- Comparative effectiveness and safety data against second-generation antihistamines, with specific guardrails for children and older adults
- Review of the major interactions (potassium citrate, eliglustat) and additive anticholinergic or sedative combinations
- For the lower-ranked predictions, targeted studies only where a plausible mechanism exists (for example, urticaria in acute settings)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The compiled data holds one valid single-ingredient product record" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: diphenhydramine hydrochloride prescribing information, Henry Schein, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af972e71-62ab-40c6-925a-cbcb4d6720a4) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 56 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

