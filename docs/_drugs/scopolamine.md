---
layout: default
title: Scopolamine
parent: Model Prediction Only (L5)
nav_order: 563
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
monitor_inn: "Scopolamine"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "papillary conjunctivitis", "atopic conjunctivitis", "rosacea conjunctivitis", "vernal conjunctivitis"]
description: "Scopolamine: predicted new indication Cauda equina syndrome (evidence level L5). In the UK: 48 NHSBSA BNF presentation codes"
---

# Scopolamine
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

## Scopolamine: Cauda equina syndrome
{: .text-alpha }

## One-Sentence Summary

Scopolamine (hyoscine) is a non-selective muscarinic antagonist, originally used for motion sickness, peptic ulcer disease, irritable bowel syndrome and ophthalmic conditions such as cycloplegia and uveitis.
The TxGNN model predicts it may be effective for **cauda equina syndrome** (the top-ranked of six predictions), but there are currently **no clinical trials and no publications** supporting this direction; the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (48 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 48 |
| Recommended Decision | Hold |

Other predictions in the same list, all at evidence level L5 with a Hold recommendation:

| Rank | Predicted Indication | TxGNN Score |
|------|------|------|
| 2 | Neurogenic bladder (term flagged obsolete in the ontology) | 0.9998 |
| 3 | Papillary conjunctivitis | 0.9998 |
| 4 | Atopic conjunctivitis | 0.9980 |
| 5 | Rosacea conjunctivitis | 0.9940 |
| 6 | Vernal conjunctivitis | 0.9908 |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for scopolamine: "Scopolamine, a belladonna alkaloid, is an anticholinergic. Scopolamine acts: i) as a competitive inhibitor at postganglionic muscarinic receptor sites of the parasympathetic nervous system, and ii) on smooth muscles that respond to acetylcholine but lack cholinergic innervation." ([DailyMed: Transderm Scop (scopolamine) prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b877a694-a1d0-4280-937a-a06820b12a88), label version 2025-06-10; accessed 2026-11-19.) Based on known pharmacology, scopolamine is a non-selective muscarinic antagonist. Its efficacy in motion sickness and in smooth-muscle and secretory conditions is established, and mechanistically it may modulate autonomic function of the bladder and bowel.

For cauda equina syndrome, the link is theoretical only. The condition is a structural, compressive neurological emergency treated surgically. An antimuscarinic could at most address secondary symptoms such as detrusor overactivity, not the underlying disease. The high TxGNN score is therefore a network-based model prediction with no supporting trial or literature data.

Among the other predictions, **neurogenic bladder** has the most biologically plausible rationale: muscarinic antagonism reduces detrusor overactivity, the established mechanism of agents such as oxybutynin and tolterodine. However, scopolamine penetrates the central nervous system (sedation, confusion, cognitive effects), making it less suitable than peripherally selective agents. The conjunctivitis predictions (papillary, atopic, rosacea, vernal) have weak rationales. These conditions are driven by mechanical irritation, allergic/Th2 inflammation or meibomian gland dysfunction, not cholinergic signalling, and antimuscarinics may worsen dry eye. A cycloplegic effect might at most relieve ciliary spasm or photophobia symptomatically in vernal disease.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lt-20261225-scopolamine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Scopolamine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02051335](https://clinicaltrials.gov/study/NCT02051335) | Roflumilast and Donepezil to Reverse Scopolamine Induced Cognitive Deficits in Healthy Adults | Phase 1 | Completed | 27 | London | 2014-01 – 2014-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-scopolamine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0406000A0AAADAD | Hyoscine 1mg/72hours transdermal patches | Hyoscine |
| 0102000N0AAADAD | Hyoscine butylbromide 100mg/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAABAB | Hyoscine butylbromide 10mg tablets | Hyoscine butylbromide |
| 0102000N0AAAPAP | Hyoscine butylbromide 10mg/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAAQAQ | Hyoscine butylbromide 10mg/5ml oral suspension | Hyoscine butylbromide |
| 0102000N0AAAEAE | Hyoscine butylbromide 1mg/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAAUAU | Hyoscine butylbromide 20mg tablets | Hyoscine butylbromide |
| 0102000N0AAAAAA | Hyoscine butylbromide 20mg/1ml inj ampoules | Hyoscine butylbromide |
| 0102000N0AAAHAH | Hyoscine butylbromide 20mg/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAATAT | Hyoscine butylbromide 20mg/5ml oral suspension | Hyoscine butylbromide |
| 0102000N0AAANAN | Hyoscine butylbromide 4.9mg/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAAMAM | Hyoscine butylbromide 400micrograms/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAAFAF | Hyoscine butylbromide 500micrograms/5ml oral solution | Hyoscine butylbromide |
| 0102000N0AAAIAI | Hyoscine butylbromide 5mg/5ml oral solution | Hyoscine butylbromide |
| 1105000J0AAADAD | Hyoscine hydrobromide 0.5% eye drops | Hyoscine hydrobromide |
| 0406000L0AABCBC | Hyoscine hydrobromide 100micrograms/5ml oral solution | Hyoscine hydrobromide |
| 0406000L0AABABA | Hyoscine hydrobromide 125micrograms/5ml oral solution | Hyoscine hydrobromide |
| 0406000L0AAAWAW | Hyoscine hydrobromide 150microgram chewable tab sugar free | Hyoscine hydrobromide |
| 0406000L0AAACAC | Hyoscine hydrobromide 150microgram tablets | Hyoscine hydrobromide |
| 0406000L0AAAKAK | Hyoscine hydrobromide 150micrograms/5ml oral solution | Hyoscine hydrobromide |

Showing 20 of 48 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text are not captured in the compiled record; please verify against the current MHRA record, SmPC and BNF.

<!-- review:begin uk-lic-20261106-scopolamine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation, a single-ingredient product, is recorded. Dosage form and indication text are not captured in the compiled record; please verify against the current MHRA record, SmPC and BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-scopolamine-1 -->

<!-- review:begin uk-lf-20261225-scopolamine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Scopolamine the data hold 48 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 25 |
| BNF chapter | Gastro-Intestinal System | 20 |
| BNF chapter | Anaesthesia | 2 |
| BNF chapter | Eye | 1 |
| Single ingredient or combination | Single ingredient | 35 |
| Single ingredient or combination | Combination product | 13 |
| BNF product | Hyoscine hydrobromide (Systemic) | 18 |
| BNF product | Hyoscine butylbromide | 13 |
| BNF product | Buscopan | 4 |
| BNF product | Sigmopan | 3 |
| BNF product | Hyoscine hydrob (parent) | 2 |
| BNF product | Kwells | 2 |
| BNF product | 5 further value(s) | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 48 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-scopolamine-1 -->

## Safety Considerations

**Contraindications / cautions flagged in the knowledge graph** (drug–disease edges, not label text; verify against the SmPC):
- Cardiovascular and respiratory: hypertension, chronic obstructive pulmonary disease
- Neurological and psychiatric: epilepsy, anxiety and neurotic disorders, dysthymic disorder, psychotic and schizophreniform disorders, schizoaffective disorder, mental disorder
- Hepatic and renal: liver failure, liver disease, hepatic coma, kidney disease, pyoureter
- Gastrointestinal and pancreatic: gastric ulcer, pancreatitis, gallbladder disease
- Metabolic: diabetes mellitus, diabetic ketoacidosis, porphyria (including inherited porphyria)
- Haematological: thrombocytopenia, neutropenia, agranulocytosis
- Ophthalmic and urological: open-angle glaucoma, benign prostatic hyperplasia

**Drug Interactions:** 100 interactions were identified; most of those shown are Moderate, a few Minor. Main examples:
- Other anticholinergic or antimuscarinic agents (additive effects): aclidinium, hyoscyamine, amitriptyline, amantadine, acetylcholine
- Sedating antihistamines: chlorpheniramine, acrivastine, phenyltoloxamine
- CNS depressants (additive sedation): opioids (fentanyl, alfentanil, codeine, dihydrocodeine, tramadol), ethanol
- Others: botulinum toxin type A, phenylephrine, acebutolol, loperamide
- Minor: acetaminophen, hydrochlorothiazide

Label warnings and contraindications were not available in the compiled data. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All six predictions are supported only by the TxGNN model, with no clinical trials or publications. Mechanistic plausibility is weak for cauda equina syndrome and the conjunctivitis conditions, and modest for neurogenic bladder, where better-suited peripheral antimuscarinics already exist.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- Label warnings and contraindications from the SmPC and BNF, which are required before any safety screening
- A systematic literature and trial registry search, prioritising neurogenic bladder, to see whether any evidence exists
- Complete MHRA authorisation details (dosage form, indication, PL number) and clarification of whether any non-patch formulation would suit the target route
- For neurogenic bladder, a comparison against peripherally selective antimuscarinics, with attention to central nervous system adverse effects

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation, a single-ingredient product, is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Transderm Scop (scopolamine) prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b877a694-a1d0-4280-937a-a06820b12a88) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 48 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

