---
layout: default
title: Baclofen
parent: Model Prediction Only (L5)
nav_order: 92
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Baclofen: predicted new indication Attention deficit-hyperactivity disorder (evidence level L5). Approved use: Muscle spasticity"
monitor_inn: "Baclofen"
predicted_indications: ["attention deficit-hyperactivity disorder", "nicotine dependence"]
---

# Baclofen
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

## Baclofen: From Spasticity to Attention Deficit-Hyperactivity Disorder
{: .text-alpha }

## One-Sentence Summary

Baclofen is a GABA-B receptor agonist, widely used to treat muscle spasticity. The TxGNN model predicts it may be useful for **attention deficit-hyperactivity disorder (ADHD)**, but **no clinical trials** and **no ADHD-specific publications** currently support this prediction. The evidence is a computational prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Muscle spasticity (the UK BNF presentation code records compiled for this report carry no indication text; this is taken from the literature) |
| Predicted New Indication | Attention deficit-hyperactivity disorder |
| TxGNN Prediction Score | 0.9932 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (20 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 20 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-baclofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Muscle spasticity (the MHRA record compiled for this report carries no indication text; this is taken from the literature)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-baclofen-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for baclofen: "The precise mechanism of action of baclofen is not fully understood. Baclofen inhibits both monosynaptic and polysynaptic reflexes at the spinal level, possibly by decreasing excitatory neurotransmitter release from afferent terminals, although actions at supraspinal sites may also occur and contribute to its clinical effect." ([DailyMed: Lyvispah (baclofen) prescribing information, Anvi Pharmaceuticals Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b13c40d-a109-f838-e063-6294a90aecf2), label version 2026-09-22; accessed 2026-11-19.) Baclofen is known to be a GABA-B receptor agonist. GABA is the brain's main inhibitory neurotransmitter, and baclofen's effect on spasticity comes from dampening excitatory signalling in the spinal cord.

A plausible link to ADHD is that GABA-B stimulation may modulate dopamine and glutamate signalling in frontostriatal circuits, which are involved in attention and impulse control. This is a hypothesis, not a demonstrated effect.

The supplied literature does not test baclofen in ADHD. The articles concern Tourette syndrome (where ADHD is a common comorbidity), rodent studies of impulsivity and decision-making, EEG work in a rat model, and methylphenidate prescribing in adults. The high TxGNN score is likely driven by network associations rather than direct clinical data.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

None of these publications tests baclofen in people with ADHD.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10342599](https://pubmed.ncbi.nlm.nih.gov/10342599/) | 1999 | Clinical report/Review | J Child Neurol | Baclofen with botulinum toxin A reported for tics in 450 patients with tic disorders or Tourette syndrome. Not an ADHD study. |
| [24295630](https://pubmed.ncbi.nlm.nih.gov/24295630/) | 2013 | Review | Int Rev Neurobiol | Emerging treatments for Tourette syndrome, with ADHD noted as a common comorbidity |
| [11393328](https://pubmed.ncbi.nlm.nih.gov/11393328/) | 2001 | Review | Paediatr Drugs | Clinical features and management of Tourette syndrome, including comorbid psychiatric conditions |
| [35345730](https://pubmed.ncbi.nlm.nih.gov/35345730/) | 2022 | Review/Meta-analysis | Cureus | Behavioural therapy, antipsychotics and alpha agonists for tics. Not specific to ADHD. |
| [30122296](https://pubmed.ncbi.nlm.nih.gov/30122296/) | 2019 | Observational | L'Encephale | Supervised off-label methylphenidate prescribing in adult ADHD. Baclofen not involved. |
| [21300040](https://pubmed.ncbi.nlm.nih.gov/21300040/) | 2011 | Preclinical | Brain Res | EEG responses to neurotransmitter agonists in a rat ADHD model |
| [24062084](https://pubmed.ncbi.nlm.nih.gov/24062084/) | 2014 | Preclinical | Psychopharmacology | Alpha-2A noradrenergic stimulation in the ventral hippocampus reduced impulsive decision-making in rodents |
| [24496320](https://pubmed.ncbi.nlm.nih.gov/24496320/) | 2014 | Preclinical | Neuropsychopharmacology | Brain regions involved in effort-based decision-making in rodents |
| [24103016](https://pubmed.ncbi.nlm.nih.gov/24103016/) | 2013 | Preclinical | Eur J Neurosci | Habenula function in social play behaviour in rats |

---

<!-- review:begin uk-lt-20261225-baclofen-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Baclofen as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01032239](https://clinicaltrials.gov/study/NCT01032239) | SISTERS: Spasticity In Stroke Study - Randomized Study | Phase 4 | Completed | 61 | St George's Hospital | 2009-11 – 2016-09 |
| [NCT05161351](https://clinicaltrials.gov/study/NCT05161351) | Evaluating the Safety of Acute Baclofen in Methadone-maintained Individuals With Opiate Dependence. | Phase 4 | Completed | 16 | Imperial College Healthcare Trust | 2021-07-23 – 2022-11-11 |
| [NCT01563224](https://clinicaltrials.gov/study/NCT01563224) | GABA-B Receptor Function in Healthy Volunteers | N/A | Completed | 8 | Neuropsychopharmacology, Imperial College | 2013-07 – 2014-09 |
| [NCT02001584](https://clinicaltrials.gov/study/NCT02001584) | A Study to Examine the, Safety, Tolerability and Pharmacokinetics Co-Administered Baclofen and Memantine in Obese and Lean, Otherwise Healthy Adults | Phase 1 | Completed | – | Quintiles Drug Research Unit at Guy's Hospital | 2014-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-baclofen-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1002020C0AAAIAI | Baclofen 10mg tablets | Baclofen |
| 1002020C0AAA4A4 | Baclofen 10mg/20ml solution for infusion ampoules | Baclofen |
| 1002020C0AABGBG | Baclofen 10mg/5ml oral solution sugar free | Baclofen |
| 1002020C0AAA3A3 | Baclofen 10mg/5ml solution for infusion ampoules | Baclofen |
| 1002020C0AABEBE | Baclofen 15mg/5ml oral liquid | Baclofen |
| 1002020C0AABHBH | Baclofen 20mg tablets | Baclofen |
| 1002020C0AABDBD | Baclofen 20mg/5ml oral liquid | Baclofen |
| 1002020C0AAA8A8 | Baclofen 2mg/5ml oral liquid | Baclofen |
| 1002020C0AABFBF | Baclofen 40mg/20ml solution for infusion ampoules | Baclofen |
| 1002020C0AAA2A2 | Baclofen 50micrograms/1ml solution for injection ampoules | Baclofen |
| 1002020C0AABIBI | Baclofen 5mg tablets | Baclofen |
| 1002020C0AAABAB | Baclofen 5mg/5ml oral solution sugar free | Baclofen |
| 1002020C0AAA1A1 | Baclofen 5mg/5ml oral suspension | Baclofen |
| 1002020C0BCAAAI | Baclospas 10mg tablets | Baclofen |
| 1002020C0BBAAAI | Lioresal 10mg tablets | Baclofen |
| 1002020C0BBABAB | Lioresal 5mg/5ml liquid | Baclofen |
| 1002020C0BBAGA4 | Lioresal Intrathecal 10mg/20ml inf ampoules | Baclofen |
| 1002020C0BBAFA3 | Lioresal Intrathecal 10mg/5ml solution for infusion ampoules | Baclofen |
| 1002020C0BBAEA2 | Lioresal Intrathecal 50micrograms/1ml inj ampoules | Baclofen |
| 1002020C0BEAAAB | Lyflex 5mg/5ml oral solution | Baclofen |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Check the current BNF entry and the SmPC for the licensed indications. No NICE appraisal of baclofen for ADHD is included in the data compiled for this report.

---

<!-- review:begin uk-lf-20261225-baclofen-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Baclofen the data hold 20 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 20 |
| Single ingredient or combination | Single ingredient | 13 |
| Single ingredient or combination | Combination product | 7 |
| BNF product | Baclofen | 13 |
| BNF product | Lioresal | 5 |
| BNF product | Baclospas-10 | 1 |
| BNF product | Lyflex | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 20 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-baclofen-1 -->

## Safety Considerations

**Knowledge-graph contraindication signals** (derived from drug-disease links in the TxGNN knowledge graph, not from product label text):
- Epilepsy
- Kidney disease
- Psychotic and related disorders (psychotic disorder, schizophrenia, schizophreniform disorder, schizoaffective disorder, mental disorder)
- Stroke and cerebrovascular disorders (including cerebral infarction)
- Autonomic nervous system disorders (including autonomic dysreflexia and Horner syndrome)
- Bladder-neck and urinary tract conditions (disease of neck of urinary bladder, pyoureter)

Epilepsy and psychotic disorders are the most relevant to an ADHD population, because both may co-occur with ADHD.

**Drug Interactions** (100 interactions recorded; main ones shown):
- **Major:** morphine, liposomal morphine
- **Moderate:** dronabinol, nabilone, metoclopramide, opium, sibutramine, difenoxin, diphenoxylate

Several of these are central nervous system depressants or opioids, so additive sedation and respiratory depression should be considered.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The ADHD prediction rests on a model score alone, with no registered trials and no ADHD-specific publications. Epilepsy and psychotic disorders are also relevant to this population.

**To proceed, the following is needed:**
- Direct preclinical or clinical evidence of baclofen in ADHD
- Detailed mechanism of action data linking GABA-B signalling to ADHD pathophysiology
- Review of the SmPC warnings and contraindications for paediatric and adult ADHD populations
- A safety plan covering sedation and co-prescribed medicines

**Note on the second-ranked prediction:** Baclofen is also predicted for **nicotine dependence** (score 0.9919, evidence level L2). Three Phase 2 trials exist (NCT01228994, NCT00257894, NCT01821560): two were terminated early and one was completed, and none reported results in the data compiled. Rodent studies also support an effect on nicotine reward and withdrawal. This is a more evidence-supported research question than ADHD and could be assessed in a separate report.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lyvispah (baclofen) prescribing information, Anvi Pharmaceuticals Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b13c40d-a109-f838-e063-6294a90aecf2) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Muscle spasticity (the MHRA record compiled for this report carries no indication text; this is taken from the literature) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 20 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

