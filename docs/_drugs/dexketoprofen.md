---
layout: default
title: Dexketoprofen
parent: Model Prediction Only (L5)
nav_order: 218
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-25
description: "Dexketoprofen: predicted new indication Tendinitis (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Dexketoprofen"
predicted_indications: ["tendinitis", "fibromyalgia", "idiopathic granulomatous myositis", "myositis fibrosa", "rheumatoid arthritis", "migraine disorder", "headache disorder", "migraine with brainstem aura", "exostosis", "congenital hypotrichosis milia"]
---

# Dexketoprofen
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

## Dexketoprofen: From Pain Management (Indication Not Recorded) to Tendinitis
{: .text-alpha }

## One-Sentence Summary

Dexketoprofen is a non-steroidal anti-inflammatory drug (NSAID) listed in the UK BNF prescribing codes as 25 mg tablets.
The TxGNN model's top-ranked prediction is **tendinitis**, but this is supported by **no registered clinical trials** and only **1 indirect publication** (an emergency department study in non-specific musculoskeletal pain).
Among the other predictions, **migraine disorder** has by far the strongest evidence (**5 clinical trials** and **20 publications**), and is discussed below as the more actionable direction.

<!-- review:begin uk-lic-20261125-dexketoprofen-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Dexketoprofen is a non-steroidal anti-inflammatory drug (NSAID) marketed in the UK as a 25 mg tablet." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-dexketoprofen-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Tendinitis (rank 1); migraine disorder (rank 6) has the strongest evidence |
| TxGNN Prediction Score | 0.9990 (tendinitis); 0.9987 (migraine disorder) |
| Evidence Level | L5 (tendinitis); L1 (migraine disorder) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold (tendinitis); Proceed with Guardrails (migraine disorder) |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of dexketoprofen as: Cyclooxygenase inhibitor ([ChEMBL CHEMBL75435 (dexketoprofen): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL75435), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, dexketoprofen is the active (S)-enantiomer of ketoprofen and belongs to the NSAID class, which inhibits cyclo-oxygenase (COX-1 and COX-2) enzymes and so reduces prostaglandin production. Its efficacy in acute pain has been established, and mechanistically it may be applicable to inflammatory and pain conditions.

**Tendinitis.** Prostaglandin-mediated inflammation and pain are plausible drivers of tendon disorders, so an NSAID is a reasonable candidate. However, the only supporting evidence is a single emergency department trial in non-traumatic musculoskeletal pain, which mentions tendinitis only as one possible cause. It is indirect and not specific to tendinitis.

**Migraine disorder.** COX inhibition reduces prostaglandin-driven neurogenic inflammation and trigeminovascular pain signalling during acute attacks. This is supported by placebo-controlled and active-comparator randomised trials and a meta-analysis. The evidence relates to acute treatment only.

**Other predictions.** Rheumatoid arthritis (symptomatic relief only), headache disorder (evidence derived from the migraine studies), and migraine with brainstem aura (extrapolated from general migraine) have partial or indirect rationale. Fibromyalgia, idiopathic granulomatous myositis, myositis fibrosa, exostosis and congenital hypotrichosis milia are model predictions only, with weak or no mechanistic support and no clinical evidence.

---

## Clinical Trial Evidence

No clinical trials are registered for the top-ranked prediction, tendinitis. Currently no related clinical trials registered.

For reference, the following trials relate to the best-supported prediction, **migraine disorder**:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02159547](https://clinicaltrials.gov/study/NCT02159547) | Phase 4 | Completed | 224 | IV dexketoprofen versus placebo in acute migraine attack in the emergency department |
| [NCT04252521](https://clinicaltrials.gov/study/NCT04252521) | Not applicable | Completed | 150 | IV metoclopramide versus dexketoprofen trometamol versus the combination in acute migraine |
| [NCT01730326](https://clinicaltrials.gov/study/NCT01730326) | Phase 4 | Completed | 200 | IV dexketoprofen versus paracetamol for headache from acute migraine attack |
| [NCT04533568](https://clinicaltrials.gov/study/NCT04533568) | Phase 4 | Completed | 160 | IV ibuprofen versus IV dexketoprofen for migraine-related headache |
| [NCT04372264](https://clinicaltrials.gov/study/NCT04372264) | Phase 4 | Unknown | 210 | IV paracetamol, dexketoprofen and ibuprofen compared on pain scores in acute migraine |

---

## Literature Evidence

For tendinitis, one publication is available:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30744914](https://pubmed.ncbi.nlm.nih.gov/30744914/) | 2019 | RCT | Am J Emerg Med | IV dexketoprofen versus paracetamol in non-traumatic musculoskeletal pain in the emergency department (indirect; not tendinitis-specific) |

For reference, key publications for **migraine disorder**:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25944813](https://pubmed.ncbi.nlm.nih.gov/25944813/) | 2016 | RCT | Cephalalgia | IV dexketoprofen versus placebo for migraine attack in the emergency department |
| [31725614](https://pubmed.ncbi.nlm.nih.gov/31725614/) | 2019 | Meta-analysis | Medicine | Efficacy of dexketoprofen versus placebo for pain control in migraine attack across randomised studies |
| [32359776](https://pubmed.ncbi.nlm.nih.gov/32359776/) | 2020 | RCT | Am J Emerg Med | IV metoclopramide versus dexketoprofen trometamol versus the combination in acute migraine |
| [24412801](https://pubmed.ncbi.nlm.nih.gov/24412801/) | 2014 | RCT (Phase II) | J Pain | Dose-optimisation, placebo-controlled crossover study of 25 mg and 50 mg dexketoprofen trometamol in migraine |
| [24394884](https://pubmed.ncbi.nlm.nih.gov/24394884/) | 2014 | RCT | Emerg Med J | IV paracetamol versus dexketoprofen in acute migraine in the emergency department |
| [24363238](https://pubmed.ncbi.nlm.nih.gov/24363238/) | 2014 | RCT | Cephalalgia | Frovatriptan plus dexketoprofen versus frovatriptan alone in migraine with or without aura |
| [41321235](https://pubmed.ncbi.nlm.nih.gov/41321235/) | 2026 | Guideline | Headache | American Headache Society update on parenteral treatments for migraine in the emergency department |

---

<!-- review:begin uk-lt-20261225-dexketoprofen-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Dexketoprofen as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02777970](https://clinicaltrials.gov/study/NCT02777970) | Tramadol Hydrochloride and Dexketoprofen Trometamol for the Oral Treatment of Moderate to Severe Acute Pain Following Removal of Impacted Lower Third… | Phase 4 | Completed | 654 | Birmingham Community Healthcare NHS Foundation Trust · University Hospital of Wales · University of Manchester and 1 more site(s) | 2016-04 – 2017-02-14 |
| [NCT01307020](https://clinicaltrials.gov/study/NCT01307020) | Analgesic Effect of Different Combinations of Dexketoprofen Trometamol With Tramadol Hydrochloride in a Model of Moderate to Severe Pain | Phase 2 | Completed | 745 | The School of Dentistry, College of Medical and Dental Sciences, University of Birmingham · University Dental School Manchester · University Dental Hospital | 2011-02 – 2011-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-dexketoprofen-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001010AEAAAAAA | Dexketoprofen 25mg tablets | Dexketoprofen |
| 1001010AEBBAAAA | Keral 25mg tablets | Dexketoprofen |
| 040702040BXAABD | Skudexa 75mg/25mg tablets | Tramadol hydrochloride |
| 040702040AABDBD | Tramadol 75mg / Dexketoprofen 25mg tablets | Tramadol hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The BNF classifies dexketoprofen among the non-steroidal anti-inflammatory drugs. Please check the current SmPC and BNF for the licensed indications. Dexketoprofen is not listed here under a NICE-appraised indication in the data compiled for this report.

---

<!-- review:begin uk-lf-20261225-dexketoprofen-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Dexketoprofen the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 2 |
| BNF chapter | Central Nervous System | 2 |
| Single ingredient or combination | Combination product | 3 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Dexketoprofen | 1 |
| BNF product | Keral | 1 |
| BNF product | Skudexa | 1 |
| BNF product | Tramadol hydrochloride | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-dexketoprofen-1 -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

Class-level cautions relevant to any repurposing work include gastrointestinal, renal and cardiovascular risks of NSAIDs, and the risk of medication-overuse headache with frequent analgesic use in headache disorders.

---

## Conclusion and Next Steps

**Decision: Hold (tendinitis, the top-ranked prediction). Proceed with Guardrails for migraine disorder as a separate, better-evidenced direction.**

**Rationale:**
- Tendinitis has a high model score but only one indirect trial, and no registered trials, so it remains at L4 and should not progress on current evidence.
- Migraine disorder is supported by multiple randomised trials, including a placebo-controlled study, and a meta-analysis (L1). Guardrails should limit use to acute treatment in adults, with attention to NSAID gastrointestinal, renal and cardiovascular risks. No prophylaxis evidence was provided.

**To proceed, the following is needed:**
- Original licensed indication text from the MHRA/SmPC
- Warnings, contraindications and interaction data from the SmPC and BNF (the safety screen cannot be completed without these)
- Mechanism of action data from DrugBank
- For tendinitis: tendon-specific randomised trials, ideally against another NSAID or placebo
- For migraine disorder: assessment of evidence in UK primary-care settings and oral formulations, since most trials used IV dexketoprofen in Turkish emergency departments, and confirmation of the formulation and route available in the UK
- For headache disorder and migraine with brainstem aura: subtype-specific studies before any extension beyond migraine

<!-- review:begin uk-lic-20261106-dexketoprofen-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original licensed indication text from the MHRA/SmPC, as the authorisation record is incomplete" Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-dexketoprofen-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "as the authorisation record is incomplete" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL75435 (dexketoprofen): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL75435) |
| 2026-11-25 | Corrected: "Dexketoprofen is a non-steroidal anti-inflammatory drug (NSAID) marketed in the UK as a 25 mg tablet." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

