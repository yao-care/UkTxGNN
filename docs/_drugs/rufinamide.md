---
layout: default
title: Rufinamide
parent: Model Prediction Only (L5)
nav_order: 558
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
monitor_inn: "Rufinamide"
predicted_indications: ["perioral myoclonia with absences"]
description: "Rufinamide: predicted new indication Perioral myoclonia with absences (evidence level L5). In the UK: 8 NHSBSA BNF presentation codes"
---

# Rufinamide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Rufinamide: Perioral myoclonia with absences
{: .text-alpha }

## One-Sentence Summary

Rufinamide is an antiseizure medication, originally used as add-on treatment for seizures in Lennox-Gastaut syndrome.
but **no clinical trials and no publications** were found for this specific prediction, so it rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Perioral myoclonia with absences |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for rufinamide: "The precise mechanism(s) by which rufinamide exerts its antiepileptic effect is unknown. The results of in vitro studies suggest that the principal mechanism of action of rufinamide is modulation of the activity of sodium channels and, in particular, prolongation of the inactive state of the channel." ([DailyMed: Banzel (rufinamide) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a3fa925-1abd-458a-bd57-4ae780a1ef2d), label version 2022-12-15; accessed 2026-11-19.) Published reviews describe rufinamide as a triazole derivative thought to prolong the inactive state of voltage-gated sodium channels, which limits repetitive neuronal firing. Its efficacy in Lennox-Gastaut syndrome, a severe drug-resistant epileptic encephalopathy, is established.

FIRES is also a severe, drug-resistant epilepsy. It follows a febrile illness and causes frequent, prolonged seizures. A drug that suppresses seizure activity in refractory epileptic encephalopathies could plausibly help control FIRES seizures. This is the main basis for the prediction.

There are two important limits. First, FIRES is driven largely by neuroinflammation, which rufinamide does not address. At best it would offer symptomatic seizure control. Second, the link rests on the model score alone, with no direct clinical data.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010AFAAAAAA | Rufinamide 100mg tablets | Rufinamide |
| 0408010AFAAABAB | Rufinamide 200mg tablets | Rufinamide |
| 0408010AFAAACAC | Rufinamide 400mg tablets | Rufinamide |
| 0408010AFAAADAD | Rufinamide 40mg/ml oral suspension sugar free | Rufinamide |
| 0408010AFBBAAAA | Inovelon 100mg tablets | Rufinamide |
| 0408010AFBBABAB | Inovelon 200mg tablets | Rufinamide |
| 0408010AFBBACAC | Inovelon 400mg tablets | Rufinamide |
| 0408010AFBBADAD | Inovelon 40mg/ml oral suspension | Rufinamide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The licensed indication text, manufacturer and MHRA PL number were not available and should be checked against the current SmPC. The licensed UK indication is adjunctive treatment of seizures in Lennox-Gastaut syndrome. FIRES is not a licensed indication.

<!-- review:begin uk-lic-20261106-rufinamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation (single-ingredient, valid) was identified. The licensed indication text, manufacturer and MHRA PL number were not available and should be checked against the current SmPC." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-rufinamide-1 -->

---

<!-- review:begin uk-lf-20261225-rufinamide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Rufinamide the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 8 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Rufinamide | 4 |
| BNF product | Inovelon | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-rufinamide-1 -->

## Safety Considerations

- **Contraindication signals from the knowledge graph** (these come from drug-disease links in the model's knowledge graph, not from product label text): liver failure, liver disease, gallbladder disease, leukopenia, anxiety disorder, neurotic disorder and dysthymic disorder. Hepatic and haematological status, and psychiatric history, would need careful review in any repurposing study.
- **Drug interactions**: 100 interactions were identified, all at the level of Moderate among those listed. Examples include:
  - corticosteroids (hydrocortisone, prednisone, betamethasone, triamcinolone)
  - opioids and related agents (morphine, diphenoxylate, difenoxin)
  - bupropion, pioglitazone, metoclopramide and ondansetron
  - cannabinoids (dronabinol, nabilone)
  - vitamin D analogues (cholecalciferol, calcifediol, calcitriol)

  Corticosteroid interactions are especially relevant because immunotherapy is commonly used in FIRES.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but there are no trials or publications for FIRES, and the evidence level is L5 (model prediction only). Rufinamide does not target the immune-mediated pathology of FIRES.

**To proceed, the following is needed:**
- Case series, registry data or early-phase studies of rufinamide in FIRES
- Confirmed mechanism of action data
- Review of the licensed UK indication, dosing and safety against the current SmPC
- A safety plan covering hepatic and haematological monitoring, and interactions with corticosteroids and other antiseizure drugs

**Note on other predictions:** The other candidates in the list also lack trials, and several raise concerns. Perioral myoclonia with absences and atypical childhood epilepsy with centrotemporal spikes carry a risk that sodium channel blockers worsen seizures. "Childhood onset epileptic encephalopathy" has the most literature, but this largely reflects the already-licensed Lennox-Gastaut indication. The literature does not directly support extension to other encephalopathies. Small uncontrolled studies in non-LGS encephalopathies (PMIDs 20666837 and 32334364) could be reviewed as a more evidence-based lead than FIRES.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation (single-ingredient, valid) was identified" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Banzel (rufinamide) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a3fa925-1abd-458a-bd57-4ae780a1ef2d) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

