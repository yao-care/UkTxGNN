---
layout: default
title: Zonisamide
parent: Model Prediction Only (L5)
nav_order: 663
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-25
description: "Zonisamide: predicted new indication Tourette syndrome (evidence level L5). Approved use: Epilepsy"
monitor_inn: "Zonisamide"
predicted_indications: ["Tourette syndrome", "trichotillomania", "methemoglobinemia, alpha type", "methemoglobinemia", "Prinzmetal angina", "methemoglobin reductase deficiency", "manic bipolar affective disorder", "fibromyalgia", "conjunctivitis"]
---

# Zonisamide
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

## Zonisamide: From Epilepsy to Tourette Syndrome
{: .text-alpha }

## One-Sentence Summary

Zonisamide is an antiseizure medication listed in the UK BNF prescribing codes, and its original use is in epilepsy.
The TxGNN model predicts it may be effective for **Tourette syndrome** with a very high score, but **no clinical trials and no directly relevant publications** support this prediction.
The only related signal found is a review reporting that antiseizure medications can induce tic disorders.

<!-- review:begin uk-lic-20261125-zonisamide-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Zonisamide is an antiseizure medication marketed in the UK, and its original use is in epilepsy." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-zonisamide-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Epilepsy (the licence indication text was not recorded in the data compiled for this report) |
| Predicted New Indication | Tourette syndrome |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 (model prediction only) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (13 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 13 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for zonisamide: "The precise mechanism(s) by which zonisamide exerts its antiseizure effect is unknown. Zonisamide demonstrated anticonvulsant activity in several experimental models. In animals, zonisamide was effective against tonic extension seizures induced by maximal electroshock but ineffective against clonic seizures induced by subcutaneous pentylenetetrazol." ([DailyMed: Zonegran (zonisamide) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d12de43e-3ac3-4335-bc85-70d7366a91eb), label version 2026-09-23; accessed 2026-11-19.) Based on known pharmacology, zonisamide blocks voltage-gated sodium channels and T-type calcium channels, and it is thought to have weak dopaminergic and serotonergic effects. Its efficacy in epilepsy is established, and these actions could plausibly modulate the neural circuits involved in tics.

This link is **speculative**. The high TxGNN score is a prediction from the TxGNN model (deep learning) and is not clinical evidence. The mechanistic reasoning has not been tested in Tourette syndrome. One review found during the evidence search (PMID 36005856) points the other way, as it describes antiseizure medication-induced obsessive-compulsive and tic disorders.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for Tourette syndrome.

The review "Antiseizure medication-induced obsessive-compulsive disorder and tic disorder: a pragmatic review" ([36005856](https://pubmed.ncbi.nlm.nih.gov/36005856/), *Expert Review of Neurotherapeutics*, 2022) was retrieved under a different indication. It does not support efficacy, and it raises a possible safety signal for tic symptoms with antiseizure medications.

---

<!-- review:begin uk-lt-20261225-zonisamide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Zonisamide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00215592](https://clinicaltrials.gov/study/NCT00215592) | Open Label, Zonegran (Zonisamide) In Partial Onset Seizures | Phase 4 | Completed | 1000 | University Hospital of Wales · University Hospital of North Staffordshire Royal Infirmary | 2005-10 |
| [NCT01546688](https://clinicaltrials.gov/study/NCT01546688) | A Study to Evaluate the Safety and Tolerability and Explore the Efficacy of Zonisamide as add-on Therapy in Elderly Patients With Refractory Partial S… | Phase 4 | Terminated | 41 | Whipps Cross university Hospital · University Hospital of North Staffordshire · The Royal Cornwall Hospital | 2008-11 – 2011-08 |
| [NCT00477295](https://clinicaltrials.gov/study/NCT00477295) | A Double-blind Study to Compare the Efficacy and Safety of Zonisamide and Carbamazepine as Monotherapy, in Newly Diagnosed Partial Epilepsy | Phase 3 | Completed | 583 | Bristol · Liverpool · Treliske | 2007-05 – 2011-01 |
| [NCT00848549](https://clinicaltrials.gov/study/NCT00848549) | Assessing The Long-Term Safety And To Explore The Long-Term Efficacy Of Zonisamide As Monotherapy In Newly Diagnosed Partial Seizures | Phase 3 | Completed | 295 | Bristol · Cardiff · Glasgow and 3 more site(s) | 2008-10 – 2011-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-zonisamide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010ADAAAAAA | Zonisamide 100mg capsules | Zonisamide |
| 0408010ADAAAGAG | Zonisamide 100mg/5ml oral suspension | Zonisamide |
| 0408010ADAAAIAI | Zonisamide 200mg capsules | Zonisamide |
| 0408010ADAAAHAH | Zonisamide 20mg/ml oral suspension sugar free | Zonisamide |
| 0408010ADAAABAB | Zonisamide 25mg capsules | Zonisamide |
| 0408010ADAAAFAF | Zonisamide 25mg/5ml oral suspension | Zonisamide |
| 0408010ADAAACAC | Zonisamide 50mg capsules | Zonisamide |
| 0408010ADAAADAD | Zonisamide 50mg/5ml oral solution | Zonisamide |
| 0408010ADAAAEAE | Zonisamide 50mg/5ml oral suspension | Zonisamide |
| 0408010ADBCAAAG | Desizon 20mg/ml oral suspension | Zonisamide |
| 0408010ADBBADAA | Zonegran 100mg capsules | Zonisamide |
| 0408010ADBBABAB | Zonegran 25mg capsules | Zonisamide |
| 0408010ADBBACAC | Zonegran 50mg capsules | Zonisamide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

This identifier follows the BNF classification code format rather than a standard PL number, so verify it against the MHRA register. BNF chapter 4.8.1 covers antiepileptic drugs. The licence indication text and NICE-appraised indications were not available in the data compiled.

---

<!-- review:begin uk-lf-20261225-zonisamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Zonisamide the data hold 13 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 13 |
| Single ingredient or combination | Single ingredient | 9 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Zonisamide | 9 |
| BNF product | Zonegran | 3 |
| BNF product | Desizon | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 13 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-zonisamide-1 -->

## Safety Considerations

**Knowledge-graph contraindication signals.** These come from drug-disease contraindication links in the TxGNN knowledge graph (PrimeKG), not from SmPC label text, and they need confirmation against the SmPC. The conditions flagged include:
- Kidney disease and nephrolithiasis, including acute urate nephropathy
- Liver disease and gallbladder disease
- Metabolic acidosis and acidosis disorders
- Neutropenia, agranulocytosis, and related congenital neutropenia syndromes
- Psychiatric conditions, including anxiety disorder, psychotic disorder, schizoaffective disorder, schizophreniform disorder, dysthymic disorder, neurotic disorder, and mental disorder broadly
- Diarrhoeal disease

**Drug interactions.** The interaction query returned 100 records, and the first 20 are summarised here.
- **Major:**
  - Metformin
  - Anticholinergic agents: atropine, hyoscyamine, scopolamine, methscopolamine, glycopyrronium, clidinium, dicyclomine, trospium, mepenzolate, propantheline
- **Moderate:** aprepitant, morphine, dexamethasone, cimetidine, clarithromycin, dronabinol, nabilone, metoclopramide, miconazole

**Indication-specific signals** (from other predicted indications in the same dataset):
- A case report of zonisamide-induced mania (PMID 2109869).
- The tic disorder review above.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no registered trials or supporting publications, and the only related literature suggests antiseizure medications may provoke tics. The mechanistic argument is plausible but unproven.

**To proceed, the following is needed:**
- Mechanism of action data and a clearer mechanistic rationale for tic suppression
- A systematic literature search specific to zonisamide in Tourette syndrome and tic disorders, including any case series
- Review of the SmPC warnings and contraindications, which were not available in the data compiled
- Confirmation of the UK licence numbers, dosage forms, and approved indications
- Preclinical or small exploratory clinical data before any formal trial is considered

<!-- review:begin uk-lic-20261124c-zonisamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK licence number, dosage form, and approved indication" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-zonisamide-1 -->

**Other predictions to consider.** Several other predicted indications in the dataset have more supporting evidence, though none has registered trials supporting efficacy.
- **Absence epilepsy** (L3) has the strongest evidence. It has a clear T-type calcium channel rationale and zonisamide-specific reports (PMIDs 15847848 and 24907183), and these are likely small or retrospective studies.
- **Manic bipolar affective disorder** (L4) has indirect literature, including a pilot study in bipolar depression and a report of zonisamide-induced mania.
- **Fibromyalgia** (L4) has one withdrawn trial with zero enrolment.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zonegran (zonisamide) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d12de43e-3ac3-4335-bc85-70d7366a91eb) |
| 2026-11-24 | Corrected: "Confirmation of the UK licence number, dosage form, and approved indication" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Zonisamide is an antiseizure medication marketed in the UK, and its original use is in epilepsy." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 13 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

