---
layout: default
title: Hydromorphone Hcl
parent: Model Prediction Only (L5)
nav_order: 351
evidence_level: L5
indication_count: 6
drugbank_id: DB00327
monitor_inn: "Hydromorphone"
predicted_indications: ["pharyngitis", "allergic urticaria", "nasal cavity disease", "acute laryngopharyngitis", "headache disorder", "trigeminal autonomic cephalalgia"]
last_modified_at: 2026-12-22
description: "Hydromorphone Hcl: predicted new indication Pharyngitis (evidence level L5). In the UK: 23 NHSBSA BNF presentation codes"
---

# Hydromorphone Hcl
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

## Hydromorphone Hcl: Pharyngitis
{: .text-alpha }

## One-Sentence Summary

Hydromorphone is an opioid analgesic that is marketed in the UK as oral, modified-release and injectable products.
The TxGNN model predicts it may be effective for **pharyngitis**, but the **3 clinical trials** listed for this prediction all concern pain after tonsillectomy in children, and **no publications** were found that study pharyngitis itself.
The prediction rests on model output alone, so the evidence level is **L5**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pharyngitis |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (23 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 23 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for hydromorphone hcl: "Hydromorphone is a full opioid agonist and is relatively selective for the mu-opioid receptor, although it can bind to other opioid receptors at higher doses. The principal therapeutic action of hydromorphone is analgesia." ([DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d), label version 2026-07-15; accessed 2026-12-21.) Hydromorphone is generally understood to be a mu-opioid receptor agonist that acts on central pain pathways, so any benefit in pharyngitis would be symptomatic pain relief only.

The link to pharyngitis is weak. The listed trials were run in children after tonsillectomy, which is a surgical pain setting rather than an infective or inflammatory throat condition. The high TxGNN score probably reflects model proximity between pain-related and tonsil-related concepts rather than a true disease-modifying effect. Opioids do not treat the cause of pharyngitis. In children, respiratory depression and postoperative nausea and vomiting are further concerns, and the risk-benefit balance for a usually self-limiting condition looks unfavourable.

## Clinical Trial Evidence

None of these trials studied pharyngitis. They are indirect evidence from a neighbouring anatomical site.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04230681](https://clinicaltrials.gov/study/NCT04230681) | Early Phase 1 | Completed | 189 | Randomised comparison of hydromorphone vs fentanyl for pain control in children after tonsillectomy or adenotonsillectomy. Endpoint is perioperative analgesia, not pharyngitis. |
| [NCT05244226](https://clinicaltrials.gov/study/NCT05244226) | Phase 2 | Completed | 66 | Double-blind pilot comparing short-acting opioids (fentanyl/hydromorphone) with long-acting methadone for paediatric post-tonsillectomy pain. |
| [NCT06576830](https://clinicaltrials.gov/study/NCT06576830) | Phase 4 | Recruiting | 440 | Single-dose intraoperative methadone vs short-acting opioids (fentanyl/hydromorphone) for paediatric post-tonsillectomy pain. No results yet. |

## Literature Evidence

Currently no related literature available.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 040702050AAAEAE | Hydromorphone 1.3mg capsules | Hydromorphone hydrochloride |
| 040702050AAANAN | Hydromorphone 10mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAAAAA | Hydromorphone 16mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAADAD | Hydromorphone 2.6mg capsules | Hydromorphone hydrochloride |
| 040702050AAAMAM | Hydromorphone 20mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAABAB | Hydromorphone 24mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAAFAF | Hydromorphone 2mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAALAL | Hydromorphone 2mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAAGAG | Hydromorphone 4mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050AAAPAP | Hydromorphone 50mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050AAAKAK | Hydromorphone 5mg/5ml oral solution | Hydromorphone hydrochloride |
| 040702050AAACAC | Hydromorphone 8mg modified-release capsules | Hydromorphone hydrochloride |
| 040702050BBAAAE | Palladone 1.3mg capsules | Hydromorphone hydrochloride |
| 040702050BBAJAN | Palladone 10mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBABAD | Palladone 2.6mg capsules | Hydromorphone hydrochloride |
| 040702050BBAIAM | Palladone 20mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBAHAL | Palladone 2mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBAKAP | Palladone 50mg/1ml solution for injection ampoules | Hydromorphone hydrochloride |
| 040702050BBAFAA | Palladone SR 16mg capsules | Hydromorphone hydrochloride |
| 040702050BBAGAB | Palladone SR 24mg capsules | Hydromorphone hydrochloride |

Showing 20 of 23 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No approved indication text is recorded locally, so the indications are not summarised here. Products include hydromorphone capsules, modified-release capsules, an oral solution and solutions for injection.

## Safety Considerations

Specific warnings, contraindications and interaction data are not available in the data compiled for this report. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

General concerns relevant to this prediction are respiratory depression and nausea and vomiting in children, together with the usual opioid risks of dependence and misuse.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only supporting studies address pain after tonsillectomy rather than pharyngitis. The high model score is not backed by direct clinical or mechanistic evidence, and the opioid risk profile is unfavourable for a mostly self-limiting condition.

**To proceed, the following is needed:**
- Studies that directly test hydromorphone in pharyngitis
- Mechanism of action data and SmPC safety information (warnings, contraindications, interactions)
- A justification for an opioid over standard symptomatic care (for example simple analgesics), including a paediatric risk assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

