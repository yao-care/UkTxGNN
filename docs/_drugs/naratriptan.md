---
layout: default
title: Naratriptan
parent: Model Prediction Only (L5)
nav_order: 435
drugbank_id: DB00952
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Naratriptan"
predicted_indications: ["atrophoderma vermiculata", "ulerythema ophryogenesis"]
description: "Naratriptan: predicted new indication Atrophoderma vermiculata (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Naratriptan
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

## Naratriptan: Atrophoderma vermiculata
{: .text-alpha }

## One-Sentence Summary

Naratriptan is a triptan (5-HT1B/1D receptor agonist) originally used to treat migraine.
but there are currently **no registered clinical trials** and only **indirect literature** (20 publications on migraine and naratriptan generally, none specific to this subtype).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Atrophoderma vermiculata |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for naratriptan: "Naratriptan binds with high affinity to human cloned 5-HT 1B/1D receptors. Migraines are likely due to local cranial vasodilatation and/or to the release of sensory neuropeptides (including substance P and calcitonin gene-related peptide) through nerve endings in the trigeminal system." ([DailyMed: naratriptan prescribing information, ASCLEMED USA INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=63ea356f-0895-4540-b242-8e611eacd938), label version 2026-08-07; accessed 2026-11-19.) Based on known class pharmacology, naratriptan is a selective 5-HT1B/1D receptor agonist. It is thought to act by constricting cranial blood vessels and inhibiting release of pain-related neuropeptides (such as CGRP) from trigeminal nerve endings.

Migraine with brainstem aura is a subtype of migraine, so it shares the underlying pathophysiology (trigeminovascular activation, CGRP release, cranial vasodilation). This makes a mechanistic link plausible.

However, the high TxGNN score largely reflects the parent-disease relationship with migraine and is not independent evidence for this subtype. Triptans are also traditionally used with caution, or avoided, in brainstem aura (formerly basilar-type migraine) because of a theoretical risk of vasoconstriction in the posterior circulation. This needs to be resolved before any recommendation is made.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the publications below studies brainstem aura directly. They concern naratriptan or triptans in migraine generally, and are the closest available evidence.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10972634](https://pubmed.ncbi.nlm.nih.gov/10972634/) | 2000 | RCT | Clinical Therapeutics | Randomised, double-blind crossover comparison of naratriptan and sumatriptan for headache recurrence in recurrence-prone migraine patients |
| [10961768](https://pubmed.ncbi.nlm.nih.gov/10961768/) | 2000 | RCT | Cephalalgia | Naratriptan given during the prodrome to assess prevention of migraine headache |
| [11264684](https://pubmed.ncbi.nlm.nih.gov/11264684/) | 2001 | Randomised, placebo-controlled study | Headache | Naratriptan 1 mg and 2.5 mg twice daily versus placebo as short-term prophylaxis of menstrually associated migraine |
| [25600718](https://pubmed.ncbi.nlm.nih.gov/25600718/) | 2015 | Review | Headache | American Headache Society updated evidence assessment of acute migraine pharmacotherapies |
| [25841032](https://pubmed.ncbi.nlm.nih.gov/25841032/) | 2015 | Cohort | Neurology | Sumatriptan was less effective in migraine with aura than without aura |
| [15926020](https://pubmed.ncbi.nlm.nih.gov/15926020/) | 2005 | Open-label pilot study | Neurological Sciences | Naratriptan for short-term prophylaxis of pure menstrual migraine |
| [14511276](https://pubmed.ncbi.nlm.nih.gov/14511276/) | 2003 | Review | Headache | Managing intractable migraine with naratriptan |
| [23877022](https://pubmed.ncbi.nlm.nih.gov/23877022/) | 2014 | Case report | Brain & Development | Naratriptan improved intractable migraine-like headaches in a patient with Sturge-Weber syndrome despite prior cerebral infarction |
| [21028917](https://pubmed.ncbi.nlm.nih.gov/21028917/) | 2010 | Review | Paediatric Drugs | Use of triptans for paediatric migraine |
| [22337860](https://pubmed.ncbi.nlm.nih.gov/22337860/) | 2013 | Review | Cephalalgia | Treatment during the premonitory phase of migraine as a management strategy |

## UK Market Information

<!-- review:begin uk-lic-20261106-naratriptan-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Marketing authorisation details recorded for this product are incomplete (no UK licence number, dosage form or approved indication text is available in the data compiled for this report). Only the following product entry is available:" Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-naratriptan-1 -->

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0407041M0AAAAAA | Naratriptan 2.5mg tablets | Naratriptan hydrochloride |
| 0407041M0BBAAAA | Naramig 2.5mg tablets | Naratriptan hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the MHRA product database and the BNF for licence numbers and current approved indications.

<!-- review:begin uk-lf-20261225-naratriptan-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Naratriptan the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Naratriptan hydrochloride | 1 |
| BNF product | Naramig | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-naratriptan-1 -->

## Safety Considerations

- **Disease-level contraindication signals (from the TxGNN knowledge graph, not product label text)**: These include hypertension, coronary artery disease, myocardial infarction, myocardial ischaemia, Prinzmetal angina, stroke and cerebrovascular disorders, transient ischaemic attack, peripheral vascular disease, vertebrobasilar insufficiency, liver failure, diabetes and diabetic ketoacidosis, obesity, haemoglobinopathy, and **familial or sporadic hemiplegic migraine**. The last item and vertebrobasilar insufficiency are particularly relevant to a brainstem aura indication.
- **Drug Interactions**: 39 interactions were recorded. Major-level interactions include:
  - Lorcaserin, fenfluramine, dexfenfluramine and sibutramine
  - 5-HT3 antagonists: ondansetron, granisetron, dolasetron and palonosetron
  - Methylene blue

  These are mainly serotonergic combinations, so serotonin syndrome is a concern. Moderate-level interactions include morphine (including liposomal morphine). Several others (e.g. omeprazole, clarithromycin, bupropion) are of unknown severity.

Please refer to the SmPC and BNF for the full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output and class pharmacology alone, with no trials and no subtype-specific literature. A recognised safety concern (posterior circulation vasoconstriction in brainstem aura) also remains unresolved.

**To proceed, the following is needed:**
- A full safety review of triptan use in brainstem aura and hemiplegic migraine, including the SmPC contraindications and the BNF
- Mechanism of action data for naratriptan
- Subtype-specific clinical or observational evidence in patients with brainstem aura
- Complete UK marketing authorisation details (licence number, dosage form, approved indication) from the MHRA
- Clarification of how much of the TxGNN score reflects the parent-disease (migraine) relationship rather than independent subtype evidence

*Other predicted indications (atrophoderma vermiculata and ulerythema ophryogenesis) have no identifiable mechanistic link, no trials and no literature, and are not recommended for further evaluation at this stage (Hold).*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Marketing authorisation details recorded for this product are incomplete (no UK licence number, dosage form or approved indication text is a" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: naratriptan prescribing information, ASCLEMED USA INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=63ea356f-0895-4540-b242-8e611eacd938) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

