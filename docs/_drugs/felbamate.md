---
layout: default
title: Felbamate
parent: Model Prediction Only (L5)
nav_order: 277
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Felbamate: predicted new indication Trigeminal nerve neoplasm (evidence level L5). Approved use: Epilepsy, partial epilepsy, Lennox-Gastaut syndrome"
monitor_inn: "Felbamate"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia"]
---

# Felbamate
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

## Felbamate: From Epilepsy to Trigeminal Nerve Neoplasm (with Trigeminal Neuralgia as a Closer Alternative)
{: .text-alpha }

## One-Sentence Summary

Felbamate is an antiepileptic drug, originally used for epilepsy, including partial seizures and Lennox-Gastaut syndrome.
The TxGNN model predicts it may be effective for **trigeminal nerve neoplasm** (top-ranked prediction), but there are **no clinical trials and no publications** supporting this indication.
The second-ranked prediction, **trigeminal neuralgia**, has **4 publications** (one case report), which is far more plausible.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Epilepsy, partial epilepsy, Lennox-Gastaut syndrome (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Trigeminal nerve neoplasm (rank 1); trigeminal neuralgia (rank 2) |
| TxGNN Prediction Score | 0.9962 (trigeminal nerve neoplasm); 0.9918 (trigeminal neuralgia) |
| Evidence Level | L5 (trigeminal nerve neoplasm); L4 (trigeminal neuralgia) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Recommended Decision | Hold (trigeminal nerve neoplasm); trigeminal neuralgia remains a research question |

<!-- review:begin uk-lic-20261124c-felbamate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Epilepsy, partial epilepsy, Lennox-Gastaut syndrome (the UK authorisation record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-felbamate-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for felbamate: "The mechanism by which felbamate exerts its anticonvulsant activity is unknown, but in animal test systems designed to detect anticonvulsant activity, felbamate has properties in common with other marketed anticonvulsants. Felbamate is effective in mice and rats in the maximal electroshock test, the subcutaneous pentylenetetrazol seizure test, and the subcutaneous picrotoxin seizure test." ([DailyMed: Felbatol (felbamate) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2f522701-397a-11de-8a39-0800200c9a66), label version 2025-08-15; accessed 2026-11-19.) Based on general pharmacological knowledge, felbamate is thought to act through NMDA receptor (glycine site) antagonism and GABAergic potentiation, and may modulate sodium channels.

**Trigeminal nerve neoplasm:** These actions could relieve neuropathic symptoms linked to trigeminal nerve involvement, but they offer no plausible antitumour effect. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as trigeminal neuralgia and other nerve-related conditions, not biological evidence. The prediction should be regarded as a model-based result rather than a credible oncology signal.

**Trigeminal neuralgia:** This condition involves ectopic, hyperexcitable firing of trigeminal afferents, and first-line drugs (carbamazepine, oxcarbazepine) act on voltage-gated sodium channels. Felbamate's mechanisms give it a plausible basis for neuropathic pain, and the link to its original antiepileptic use is much stronger.

---

## Clinical Trial Evidence

Currently no related clinical trials registered, for either predicted indication.

---

## Literature Evidence

Literature for the top prediction (trigeminal nerve neoplasm): currently no related literature available.

Literature for trigeminal neuralgia (rank 2):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [7549170](https://pubmed.ncbi.nlm.nih.gov/7549170/) | 1995 | Case report | The Clinical Journal of Pain | Reports that felbamate relieved trigeminal neuralgia; the only direct clinical evidence |
| [23338129](https://pubmed.ncbi.nlm.nih.gov/23338129/) | 1997 | Review | CNS Drugs | Guide to drug choice in trigeminal neuralgia; carbamazepine is the drug of choice, with baclofen, phenytoin and sodium valproate also effective |
| [22022008](https://pubmed.ncbi.nlm.nih.gov/22022008/) | 2011 | Preclinical (animal) | Indian Journal of Pharmacology | Rat comparison of carbamazepine, gabapentin and lamotrigine in neuropathic pain; felbamate is mentioned only as an antiepileptic reported to be effective |
| [7633024](https://pubmed.ncbi.nlm.nih.gov/7633024/) | 1995 | Case report (safety) | The Annals of Pharmacotherapy | Delayed anaphylaxis associated with felbamate; relevant to safety rather than efficacy |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010AAAAAAAA | Felbamate 400mg tablets | Felbamate |
| 0408010AAAAABAB | Felbamate 600mg tablets | Felbamate |
| 0408010AAAAACAC | Felbamate 600mg/5ml oral suspension | Felbamate |
| 0408010AABBAAAA | Felbatol 400mg tablets | Felbamate |
| 0408010AABBABAB | Felbatol 600mg tablets | Felbamate |
| 0408010AABCAAAB | Taloxa 600mg tablets | Felbamate |
| 0408010AABCABAC | Taloxa 600mg/5ml oral suspension | Felbamate |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Felbamate sits in the BNF antiepileptic section (chapter 4, central nervous system).

<!-- review:begin uk-lic-20261106-felbamate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Felbamate sits in the BNF antiepileptic section (chapter 4, central nervous system). It has 1 valid single-ingredient authorisation record." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-felbamate-1 -->

---

<!-- review:begin uk-lf-20261225-felbamate-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Felbamate the data hold 7 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 7 |
| Single ingredient or combination | Combination product | 4 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Felbamate | 3 |
| BNF product | Felbatol | 2 |
| BNF product | Taloxa | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 7 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-felbamate-1 -->

## Safety Considerations

- **Contraindications and risk conditions (not label text):** long QT syndrome (including familial), torsades de pointes, liver failure and liver disease, gallbladder disease, kidney disease, haematologic disease, aplastic anaemia (including idiopathic), porphyria and other porphyrin metabolism diseases, anxiety disorder, neurotic disorder, dysthymic disorder, and pyoureter.
- **Key warnings:** Felbamate is associated with serious risks of aplastic anaemia and hepatic failure (boxed warnings), and a case report describes delayed anaphylaxis. Please confirm the details in the SmPC.
- **Drug interactions:** 100 interactions were identified in the compiled data. The 20 listed were all of Moderate severity. They include:
  - Opioids: morphine (including liposomal), opium
  - Vitamin D analogues: cholecalciferol, calcifediol, calcitriol, ergocalciferol, dihydrotachysterol
  - Antiemetics and related agents: aprepitant, rolapitant, metoclopramide, dronabinol, nabilone
  - Antidiabetic agents: saxagliptin, linagliptin, repaglinide
  - Others: eliglustat, naloxegol, naltrexone, nitisinone

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold** (trigeminal nerve neoplasm). Trigeminal neuralgia is a **research question** only, not yet ready for adoption.

**Rationale:**
- The trigeminal nerve neoplasm prediction has no supporting trials or literature and no plausible antitumour mechanism. The serious risks of aplastic anaemia and hepatic failure make speculative oncology use unjustified.
- For trigeminal neuralgia, the mechanism is plausible, but the direct evidence is a single 1995 case report. Safer alternatives with RCT support exist, so any use would be limited to refractory cases under strict haematological and liver monitoring.

**To proceed, the following is needed:**
- Confirmed mechanism of action data
- Full UK safety information, including the SmPC warnings and contraindications, and the licensed indication text and PL number
- Prospective, controlled evidence for trigeminal neuralgia in refractory patients, with a defined monitoring plan (FBC, liver function)
- A comparison against guideline-recommended therapy (carbamazepine, oxcarbazepine)
- No further work is recommended on the trigeminal nerve neoplasm indication unless independent biological evidence emerges

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "It has 1 valid single-ingredient authorisation record" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Felbatol (felbamate) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2f522701-397a-11de-8a39-0800200c9a66) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Epilepsy, partial epilepsy, Lennox-Gastaut syndrome (the UK authorisation record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 7 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

