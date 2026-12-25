---
layout: default
title: Etoricoxib
parent: Model Prediction Only (L5)
nav_order: 268
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Etoricoxib: predicted new indication Migraine disorder (evidence level L5). Approved use: Not available in the compiled data (the product's clinical use is gen…"
monitor_inn: "Etoricoxib"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "ulerythema ophryogenesis", "pulmonary hypertension", "benign prostatic hyperplasia (disease)", "kyphoscoliotic heart disease", "headache disorder", "trigeminal autonomic cephalalgia"]
---

# Etoricoxib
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

## Etoricoxib: From Musculoskeletal and Inflammatory Pain to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Etoricoxib is a selective COX-2 inhibitor listed in the UK BNF prescribing codes as tablets in several strengths, including 60 mg, and its original indication text is not available in the data compiled for this report. The TxGNN model predicts it may be useful for **migraine disorder**, with a very high score. However, **no clinical trials** and only **1 supporting publication** (a scoping review that is not specific to etoricoxib) back this prediction, so it rests on model prediction alone.

<!-- review:begin uk-lic-20261124b-etoricoxib-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Etoricoxib is a selective COX-2 inhibitor marketed in the UK as a 60 mg tablet," Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-etoricoxib-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data (the product's clinical use is generally rheumatoid arthritis, osteoarthritis, ankylosing spondylitis, gout and acute pain) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

**Other predictions of note.** Headache disorder (score 0.9931) and trigeminal autonomic cephalalgia (score 0.9915) are supported by small case-level literature (L4, "Research Question"). They are the most evidence-supported of the ten predictions, even though they rank lower by score.

---

## Why is This Prediction Reasonable?

Etoricoxib selectively inhibits COX-2, which reduces the synthesis of prostaglandin E2 (PGE2). PGE2 contributes to neurogenic inflammation and trigeminovascular sensitisation in migraine, so the mechanism is plausible. ChEMBL (EMBL-EBI) records the mechanism of action of etoricoxib as: Cyclooxygenase-2 inhibitor ([ChEMBL CHEMBL416146 (etoricoxib): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL416146), CC BY-SA 3.0; accessed 2026-11-19.)

A preclinical study (PMID 29209105) found that NSAIDs, including etoricoxib, affected the release of CGRP and PGE2 from rat trigeminal ganglia. Both molecules are implicated in migraine, which supports the biological rationale. This is not human clinical evidence.

The only literature item linked directly to the top prediction (PMID 42841395) is a scoping review of fasting-induced headache during Ramadan. It does not provide etoricoxib-specific efficacy data in migraine. The high TxGNN score should therefore be treated as a hypothesis only.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for migraine disorder.

---

## Literature Evidence

Publications for the top prediction (migraine disorder) and the closely related predictions are shown below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35277974](https://pubmed.ncbi.nlm.nih.gov/35277974/) | 2022 | Case series/Observational | Headache | Etoricoxib and celecoxib helped patients with indomethacin-responsive headaches (including some trigeminal autonomic cephalalgias) and may offer a better-tolerated alternative to indomethacin |
| [36893522](https://pubmed.ncbi.nlm.nih.gov/36893522/) | 2023 | Case report | Clinical Neurology and Neurosurgery | Two patients with secondary cough headache responded to etoricoxib |
| [18171381](https://pubmed.ncbi.nlm.nih.gov/18171381/) | 2008 | Case report | European Journal of Neurology | Primary stabbing headache was responsive to etoricoxib |
| [17883876](https://pubmed.ncbi.nlm.nih.gov/17883876/) | 2007 | Case report | Journal of Medical Case Reports | Etoricoxib used to treat an idiopathic stabbing headache |
| [29209105](https://pubmed.ncbi.nlm.nih.gov/29209105/) | 2017 | Preclinical (rat) | Mediators of Inflammation | Nimesulide, etoricoxib and ketoprofen affected CGRP and PGE2 release from rat trigeminal ganglia |
| [42841395](https://pubmed.ncbi.nlm.nih.gov/42841395/) | 2026 | Review | Pain Management | Scoping review of fasting-induced headache in Ramadan; not specific to etoricoxib |
| [25229174](https://pubmed.ncbi.nlm.nih.gov/25229174/) | 2014 | Case report (adverse event) | Clinical Neuropharmacology | Reversible cerebral vasoconstriction syndrome possibly induced by etoricoxib (safety signal) |

None of these is a controlled trial in migraine. The evidence is anecdotal or indirect.

---

<!-- review:begin uk-lt-20261225-etoricoxib-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Etoricoxib as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01264237](https://clinicaltrials.gov/study/NCT01264237) | Evaluation of the Efficacy, Tolerability and Safety of Etoricoxib (Arcoxia) in Patients With Neuropathic Pain | Phase 4 | Unknown | 120 | MAC (UK) Neruoscience Ltd · MAC (UK) Neuroscience Ltd | 2011-03 – 2012-04 |
| [NCT01067430](https://clinicaltrials.gov/study/NCT01067430) | Comparison of the Effect of Etoricoxib and Diclofenac on Early Morning Activity in Rheumatoid Arthritis (RA) | Phase 4 | Withdrawn | 0 | Northumbria Healthcare NHS Foundation Trust | 2010-04 – 2011-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-etoricoxib-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001010AJAAACAC | Etoricoxib 120mg tablets | Etoricoxib |
| 1001010AJAAADAD | Etoricoxib 30mg tablets | Etoricoxib |
| 1001010AJAAAAAA | Etoricoxib 60mg tablets | Etoricoxib |
| 1001010AJAAABAB | Etoricoxib 90mg tablets | Etoricoxib |
| 1001010AJBBACAC | Arcoxia 120mg tablets | Etoricoxib |
| 1001010AJBBADAD | Arcoxia 30mg tablets | Etoricoxib |
| 1001010AJBBAAAA | Arcoxia 60mg tablets | Etoricoxib |
| 1001010AJBBABAB | Arcoxia 90mg tablets | Etoricoxib |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA record and the BNF for the full licensed indications and the product's formal licence (PL) number.

<!-- review:begin uk-lic-20261106-etoricoxib-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. Please check the current MHRA record and the BNF for the full licensed indications and the product's formal licence (PL) number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-etoricoxib-1 -->

---

<!-- review:begin uk-lf-20261225-etoricoxib-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Etoricoxib the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 8 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Etoricoxib | 4 |
| BNF product | Arcoxia | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-etoricoxib-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query completed, but it returned only pharmacology target information (COX-2 / PTGS2) and no specific interacting drugs.
- **Safety signals from the literature**: A case report describes life-threatening hyperkalaemia and acute kidney dysfunction with etoricoxib in a patient taking telmisartan on a potassium-rich low-sodium diet (PMID 21373319). Another describes possible reversible cerebral vasoconstriction syndrome (PMID 25229174). Selective COX-2 inhibitors are also associated with cardiovascular risk, fluid retention and blood pressure elevation.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The migraine prediction rests on a model score and a plausible COX-2/prostaglandin mechanism, with no clinical trials and no etoricoxib-specific migraine literature (L5). Case-level reports for other primary headaches (stabbing headache, indomethacin-responsive headaches) are more encouraging, but they are not enough for a recommendation.

**To proceed, the following is needed:**
- Systematic review of existing randomised evidence on COX-2 inhibitors and NSAIDs in acute and preventive migraine treatment
- Confirmation of the licensed UK indications and the SmPC safety information for the authorised product
- Detailed mechanism-of-action data
- A cardiovascular, renal and blood-pressure risk assessment for the intended population
- If pursued, prioritising indomethacin-responsive headaches and trigeminal autonomic cephalalgias as the better-supported research question, ideally through a prospective controlled study

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism-of-action data were not available in the compiled data beyond COX-2 (PTGS2) as the target" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL416146 (etoricoxib): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL416146) |
| 2026-11-24 | Corrected: "Etoricoxib is a selective COX-2 inhibitor marketed in the UK as a 60 mg tablet," | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

