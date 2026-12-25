---
layout: default
title: Phenytoin
parent: Model Prediction Only (L5)
nav_order: 495
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Phenytoin: predicted new indication Trigeminal nerve neoplasm (evidence level L5). Approved use: Epilepsy (including generalised tonic-clonic seizures…"
monitor_inn: "Phenytoin"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia", "beta-ketothiolase deficiency"]
---

# Phenytoin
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

## Phenytoin: From Epilepsy to Trigeminal Nerve Neoplasm
{: .text-alpha }

## One-Sentence Summary

Phenytoin is an established anticonvulsant, originally used to treat epilepsy and related seizure disorders.
The TxGNN model's top-ranked prediction is **trigeminal nerve neoplasm**, but there are **no clinical trials** and only **2 publications** (neither about treating a neoplasm), so this prediction is not supported by evidence. The data compiled for this report indicate that the closely related, clinically plausible prediction is **trigeminal neuralgia** (rank 9).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Epilepsy (including generalised tonic-clonic seizures, partial epilepsy, Lennox-Gastaut syndrome and status epilepticus) |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (25 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 25 |
| Recommended Decision | Hold |

The approved indication text was not available in the UK BNF presentation code records, so the original indications above come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

<!-- review:begin uk-lic-20261124c-phenytoin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The approved indication text was not available in the UK licence record, so the original indications above come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence." Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-phenytoin-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for phenytoin: "The precise mechanism by which phenytoin exerts its therapeutic effect has not been established but is thought to involve the voltage-dependent blockade of membrane sodium channels resulting in a reduction in sustained high-frequency neuronal discharges." ([DailyMed: Extended Phenytoin Sodium (phenytoin sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=363cd347-d25e-42b9-9ce7-30642f3cb353), label version 2026-06-25; accessed 2026-11-19.) Phenytoin is a well-known antiepileptic whose action is generally attributed to blockade of voltage-gated sodium channels. Its efficacy in epilepsy is established.

For **trigeminal nerve neoplasm**, the prediction is **not mechanistically convincing**. The high score likely reflects network proximity to trigeminal neuralgia and seizure-related nodes rather than any antitumour effect. Sodium channel blockade might relieve neuropathic pain symptoms, but there is no plausible mechanism for treating the neoplasm itself. The two retrieved papers concern trigeminal neuralgia and Sturge-Weber syndrome, not neoplasm treatment.

The more credible repurposing signal is for **trigeminal neuralgia** (score 0.9997, rank 9). There, phenytoin reduces ectopic high-frequency firing in the trigeminal nerve, the same mechanism as carbamazepine, the first-line drug. Phenytoin has been mentioned as an alternative or add-on, and intravenous use has been studied for acute exacerbations.

Other predictions (reflex seizures such as audiogenic, reading, startle, eating, micturition-induced and thinking seizures) are theoretically plausible as seizure types, but have little or no direct human evidence. Beta-ketothiolase deficiency has no recognisable mechanistic link and is likely a network artefact.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Literature for the top-ranked prediction (trigeminal nerve neoplasm):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17997704](https://pubmed.ncbi.nlm.nih.gov/17997704/) | 2007 | Review | Expert Rev Neurother | Overview of medical and surgical treatments for trigeminal neuralgia; does not address neoplasm |
| [9157801](https://pubmed.ncbi.nlm.nih.gov/9157801/) | 1997 | Case series | An Esp Pediatr | 14 cases of Sturge-Weber syndrome, covering clinical features and treatment response; not about neoplasm |

Supporting literature for the related prediction, trigeminal neuralgia:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30860637](https://pubmed.ncbi.nlm.nih.gov/30860637/) | 2019 | Guideline | Eur J Neurol | European Academy of Neurology guideline on managing trigeminal neuralgia |
| [28761370](https://pubmed.ncbi.nlm.nih.gov/28761370/) | 2017 | Review | J Pain Res | Compares phenytoin and carbamazepine in trigeminal neuralgia, contrasting marketing-based with evidence-based treatment |
| [35469475](https://pubmed.ncbi.nlm.nih.gov/35469475/) | 2022 | Cohort | Cephalalgia | Retrospective analysis of 144 cases of IV lacosamide and phenytoin for acute exacerbations |
| [32981076](https://pubmed.ncbi.nlm.nih.gov/32981076/) | 2020 | Cohort | Headache | Retrospective cohort of IV phenytoin as acute rescue treatment in trigeminal neuralgia crisis |
| [22592741](https://pubmed.ncbi.nlm.nih.gov/22592741/) | 2012 | Systematic review | Cochrane Database Syst Rev | Phenytoin for neuropathic pain and fibromyalgia; notes occasional use in intractable trigeminal neuralgia |
| [31908187](https://pubmed.ncbi.nlm.nih.gov/31908187/) | 2020 | Review | Mol Pain | Pathophysiology and pharmacological treatments of trigeminal neuralgia |

<!-- review:begin uk-lt-20261225-phenytoin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Phenytoin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01451593](https://clinicaltrials.gov/study/NCT01451593) | Neuroprotection With Phenytoin in Optic Neuritis | Phase 2 | Completed | 92 | National Hospital for Neurology and Neurosurgery · Royal Hallamshire Hospital | 2011-11 – 2015-03 |
| [NCT06379958](https://clinicaltrials.gov/study/NCT06379958) | Drug-Drug Interaction (DDI) Study of Leramistat in Healthy Adult Subjects | Phase 1 | Unknown | 48 | Celerion | 2024-04-08 – 2024-09-30 |
| [NCT07783503](https://clinicaltrials.gov/study/NCT07783503) | A Drug-drug Interaction Study to Assess the Effect of Phenytoin and Itraconazole on the Pharmacokinetics of Pelabresib in Healthy Participants | Phase 1 | Active Not Recruiting | 30 | Novartis Investigative Site | 2026-09-02 – 2026-12-19 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-phenytoin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010Z0AABHBH | Phenytoin 300mg/5ml oral liquid | Phenytoin |
| 0408010Z0AAAAAA | Phenytoin 30mg/5ml oral suspension | Phenytoin |
| 0408010Z0AAACAC | Phenytoin 50mg chewable tablets | Phenytoin |
| 0408010Z0AABIBI | Phenytoin 90mg/5ml oral solution | Phenytoin |
| 0408010Z0AAALAL | Phenytoin 90mg/5ml oral suspension | Phenytoin |
| 0408010Q0AAAAAA | Phenytoin sodium 100mg capsules | Phenytoin sodium |
| 0408010Q0AAAGAG | Phenytoin sodium 100mg tablets | Phenytoin sodium |
| 0408020T0AAAAAA | Phenytoin sodium 250mg/5ml solution for injection ampoules | Phenytoin sodium |
| 0408010Q0AAADAD | Phenytoin sodium 25mg capsules | Phenytoin sodium |
| 0408010Q0AAAQAQ | Phenytoin sodium 300mg capsules | Phenytoin sodium |
| 0408010Q0AAAZAZ | Phenytoin sodium 400mg/5ml oral liquid | Phenytoin sodium |
| 0408010Q0AAAPAP | Phenytoin sodium 50mg capsules | Phenytoin sodium |
| 0408010Q0AAAFAF | Phenytoin sodium 50mg tablets | Phenytoin sodium |
| 0408010Q0AAAXAX | Phenytoin sodium 50mg/5ml oral liquid | Phenytoin sodium |
| 0408010Q0AABABA | Phenytoin sodium 54mg/5ml oral suspension | Phenytoin sodium |
| 0408010Q0AAAVAV | Phenytoin sodium 84mg/5ml oral liquid | Phenytoin sodium |
| 0408010Z0BCAAAC | Dilantin Infatabs 50mg chewable tablets | Phenytoin |
| 0408010Z0BCABAA | Dilantin-30 suspension | Phenytoin |
| 0408010Q0BBAEAA | Epanutin 100mg capsules | Phenytoin sodium |
| 0408010Q0BBACAD | Epanutin 25mg capsules | Phenytoin sodium |

Showing 20 of 25 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is the code in the data compiled for this report, and it is not in the usual PL number format. Please verify the licence details against the MHRA register and the BNF (antiepileptic drugs section).

<!-- review:begin uk-lic-20261106-phenytoin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "It is a single-ingredient product with a valid status. Please verify the licence details against the MHRA register and the BNF (antiepileptic drugs section)." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-phenytoin-1 -->

<!-- review:begin uk-lf-20261225-phenytoin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Phenytoin the data hold 25 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 25 |
| Single ingredient or combination | Single ingredient | 16 |
| Single ingredient or combination | Combination product | 9 |
| BNF product | Phenytoin sodium (Systemic) | 10 |
| BNF product | Phenytoin | 5 |
| BNF product | Epanutin (Capsule) | 4 |
| BNF product | Dilantin | 2 |
| BNF product | Epanutin (Suspension/Tablet) | 2 |
| BNF product | Phenytoin sodium (parent) | 1 |
| BNF product | 1 further value(s) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 25 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-phenytoin-1 -->

## Safety Considerations

**Contraindication-related conditions (from the knowledge graph, not label text):** the graph links phenytoin to caution or contraindication in conditions including:
- Cardiac: long QT syndrome, torsades de pointes, hypotensive disorder
- Hepatic and renal: liver disease, liver failure, hepatic coma/encephalopathy, kidney disease, gallbladder disease
- Metabolic: porphyria (including inherited forms), diabetes mellitus, diabetic ketoacidosis, hyperglycaemia
- Haematological: thrombocytopenia, neutropenia, agranulocytosis
- Other: systemic lupus erythematosus, sleep apnoea syndromes, substance abuse/dependence

These scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; they should be checked against the SmPC.

**Drug interactions:** 100 interactions were identified; the main examples listed (mostly moderate severity) include:
- Antidiabetic agents: acarbose, metformin, pioglitazone, alogliptin, albiglutide
- Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone
- Acid suppressants: omeprazole, famotidine, ranitidine
- Antimicrobials: doxycycline, metronidazole
- Others: bupropion, aprepitant, morphine, cholecalciferol, calcifediol
- Acetylsalicylic acid was classed as minor.

Literature also describes phenytoin-associated thrombocytopenia, hyperglycaemia/diabetic ketoacidosis, and erythema multiforme in patients receiving cranial radiotherapy (EMPACT syndrome). Label-level warnings were not available, so please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, trigeminal nerve neoplasm, has no plausible antitumour mechanism, no trials and no supporting literature, so the high TxGNN score appears to be a network artefact. The related prediction of trigeminal neuralgia has some observational and review-level support (L3), but carbamazepine and oxcarbazepine remain preferred, so phenytoin would at most be a second-line or acute-setting option.

**To proceed, the following is needed:**
- Do not pursue trigeminal nerve neoplasm further unless new mechanistic or clinical evidence emerges
- If pursuing trigeminal neuralgia, a focused question on IV phenytoin for acute exacerbations, with a prospective or controlled study design
- Mechanism of action data and label-level warnings and contraindications from the SmPC and BNF
- Confirmation of the UK product details (PL number, dosage form, approved indication)
- A safety plan covering narrow therapeutic index, interactions, and the cardiac, hepatic and haematological risks

<!-- review:begin uk-lic-20261124c-phenytoin-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK marketing authorisation details (PL number, dosage form, approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-phenytoin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "It is a single-ingredient product with a valid status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Extended Phenytoin Sodium (phenytoin sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=363cd347-d25e-42b9-9ce7-30642f3cb353) |
| 2026-11-24 | Corrected: "The approved indication text was not available in the UK licence record, so the original indications above come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the UK marketing authorisation details (PL number, dosage form, approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 25 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

