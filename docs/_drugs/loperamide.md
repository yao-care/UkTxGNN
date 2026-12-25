---
layout: default
title: Loperamide
parent: Model Prediction Only (L5)
nav_order: 378
drugbank_id: DB00836
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Loperamide"
predicted_indications: ["acute contagious conjunctivitis", "amebic dysentery", "conjunctivitis", "gastroduodenitis", "pseudomembranous conjunctivitis", "serous conjunctivitis except viral", "chronic follicular conjunctivitis", "parasitic conjunctivitis", "conjunctival folliculosis", "Angelucci syndrome"]
description: "Loperamide: predicted new indication Acute contagious conjunctivitis (evidence level L5). In the UK: 46 NHSBSA BNF presentation codes"
---

# Loperamide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Loperamide: Acute contagious conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Loperamide is a peripherally acting anti-motility agent, originally used to treat diarrhoeal disease and dysentery.
The TxGNN model predicts it may be effective for **acute contagious conjunctivitis**, but there are **no clinical trials** and **no publications** supporting this prediction. It is a model output only, with no known biological rationale.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acute contagious conjunctivitis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (46 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 46 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Loperamide is a peripherally acting mu-opioid receptor agonist that slows gut motility. This description is based on general pharmacological knowledge. According to the Mechanism of Action section of the US FDA-approved prescribing information for loperamide: "In vitro and animal studies show that loperamide hydrochloride capsules act by slowing intestinal motility and by affecting water and electrolyte movement through the bowel. Loperamide binds to the opiate receptor in the gut wall." ([DailyMed: loperamide hydrochloride prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74b9893a-18c3-4117-85c2-edab8e7b3b3b), label version 2026-07-09; accessed 2026-11-19.)

The original indications (diarrhoeal disease and dysentery) are gastrointestinal conditions. Conjunctivitis is an eye condition. No ocular or anti-infective mechanism of loperamide is established. The very high score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The other top-ranked predictions are mostly conjunctivitis subtypes, which supports this interpretation.

In short, this prediction should be regarded as a computational hypothesis only, with no plausible mechanistic link identified.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top-ranked prediction.

For context, literature exists for other lower-ranked predictions, but it describes safety concerns rather than benefit:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17241255](https://pubmed.ncbi.nlm.nih.gov/17241255/) | 2007 | Case report | Journal of Travel Medicine | Fulminant amoebic colitis with toxic megacolon in a patient with heavy loperamide use (amebic dysentery prediction). Suggests possible harm. |
| [41924411](https://pubmed.ncbi.nlm.nih.gov/41924411/) | 2026 | Case report | Cureus | Loperamide-induced respiratory depression in severe chemotherapy-related gastrointestinal inflammation (gastroduodenitis prediction). Suggests increased systemic exposure when the gut mucosa is compromised. |
| [3893119](https://pubmed.ncbi.nlm.nih.gov/3893119/) | 1985 | Review | The American Journal of Medicine | General review of non-fluid therapy and chemoprophylaxis for acute diarrhoea. Not specific to amebic dysentery. |

<!-- review:begin uk-lt-20261225-loperamide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Loperamide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00933465](https://clinicaltrials.gov/study/NCT00933465) | Imodium Syrup Versus Imodium Tablets for Faecal Incontinence | Phase 4 | Withdrawn | 0 | Southampton General Hospital | 2009-10 – 2010-05 |
| [NCT03501498](https://clinicaltrials.gov/study/NCT03501498) | Gut Transit Effect on Enterohepatic Circulation | N/A | Completed | 19 | Derriford Hospital | 2017-04-10 – 2022-03-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-loperamide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0104020L0AAASAS | Loperamide 15mg/5ml oral solution | Loperamide hydrochloride |
| 0104020L0AAAFAF | Loperamide 1mg/5ml oral liquid | Loperamide hydrochloride |
| 0104020L0AAABAB | Loperamide 1mg/5ml oral solution sugar free | Loperamide hydrochloride |
| 0104020L0AAAKAK | Loperamide 2.5mg/5ml oral liquid | Loperamide hydrochloride |
| 0104020L0AAAQAQ | Loperamide 25mg/5ml oral solution | Loperamide hydrochloride |
| 0104020L0AAAPAP | Loperamide 25mg/5ml oral suspension | Loperamide hydrochloride |
| 0104020L0AAAAAA | Loperamide 2mg capsules | Loperamide hydrochloride |
| 0104020L0AAATAT | Loperamide 2mg oral lyophilisates sugar free | Loperamide hydrochloride |
| 0104020L0AAARAR | Loperamide 2mg orodispersible tablets sugar free | Loperamide hydrochloride |
| 0104020L0AAADAD | Loperamide 2mg tablets | Loperamide hydrochloride |
| 0104020L0AAAHAH | Loperamide 4mg/5ml oral liquid | Loperamide hydrochloride |
| 0104020L0BDAAAA | Arret 2mg capsules | Loperamide hydrochloride |
| 0104020L0BWAAAA | Bell's Diarrhoea Relief 2mg capsules | Loperamide hydrochloride |
| 0104020L0BLAAAA | Diah-Limit 2mg capsules | Loperamide hydrochloride |
| 0104020L0BRAAAA | Diaquitte 2mg capsules | Loperamide hydrochloride |
| 0104020L0BCAAAA | Diareze Diarrhoea Relief 2mg capsules | Loperamide hydrochloride |
| 0104020L0BSAAAA | Diarrhoea Relief 2mg capsules | Loperamide hydrochloride |
| 0104020L0BHAAAA | Diasorb 2mg capsules | Loperamide hydrochloride |
| 0104020L0BNAAAM | Diocalm Complete pack | Loperamide hydrochloride |
| 0104020L0BEAAAA | Diocalm Ultra 2mg capsules | Loperamide hydrochloride |

Showing 20 of 46 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier above is in the format of a BNF-style code rather than a standard MHRA PL number, so the authorisation details should be verified against the MHRA database.

<!-- review:begin uk-lf-20261225-loperamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Loperamide the data hold 46 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Gastro-Intestinal System | 46 |
| Single ingredient or combination | Combination product | 35 |
| Single ingredient or combination | Single ingredient | 11 |
| BNF product | Loperamide hydrochloride | 12 |
| BNF product | Imodium | 10 |
| BNF product | Imodium Plus | 3 |
| BNF product | Loperamide hydrochloride/simeticone | 2 |
| BNF product | Numark (Loperamide) | 2 |
| BNF product | Arret | 1 |
| BNF product | 16 further value(s) | 16 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 46 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-loperamide-1 -->

## Safety Considerations

- **Contraindications (not label text):** liver disease, gallbladder disease, paralytic ileus, intestinal obstruction, familial visceral myopathy, dysentery, diarrhoeal disease, infectious diarrhoeal disease, intestinal infectious disease.
- **Drug Interactions:** 100 interactions were recorded. Major-level examples include abiraterone, ranitidine, fosamprenavir and gemfibrozil. Moderate-level examples include codeine, dihydrocodeine, tramadol, ethanol and several antihistamines (chlorpheniramine, cetirizine, acrivastine).
- **Case-report safety signals:** worsening of invasive intestinal infection (toxic megacolon in amoebic colitis) and central opioid effects such as respiratory depression when gut inflammation increases systemic absorption.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests solely on a model score. There are no trials or publications, and no plausible mechanism links an anti-motility gut agent to conjunctivitis. Related predictions in the gastrointestinal area yielded safety warnings rather than supportive evidence.

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis for an ocular effect, supported by preclinical data
- Mechanism of action data for loperamide
- Label warnings and contraindications from the SmPC and BNF
- Verification of the MHRA authorisation details, including approved indication and dosage form
- Evidence of a suitable ocular formulation or route, as none is currently identified

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism of action data is not available in the data compiled for this report, so this description is based on general pharmacological knowledge" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: loperamide hydrochloride prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74b9893a-18c3-4117-85c2-edab8e7b3b3b) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 46 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

