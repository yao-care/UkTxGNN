---
layout: default
title: Amantadine Hcl
parent: Model Prediction Only (L5)
nav_order: 45
evidence_level: L5
indication_count: 4
drugbank_id: DB00915
monitor_inn: "Amantadine"
predicted_indications: ["Rasmussen subacute encephalitis", "transaldolase deficiency", "myelitis", "PLA2G6-associated neurodegeneration"]
last_modified_at: 2026-12-22
description: "Amantadine Hcl: predicted new indication Rasmussen subacute encephalitis (evidence level L5). In the UK: 7 NHSBSA BNF presentation codes"
---

# Amantadine Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Amantadine Hcl: Rasmussen subacute encephalitis
{: .text-alpha }

---

## One-Sentence Summary

Amantadine hydrochloride is a well-established agent with dual antiviral and anti-Parkinsonian properties, used clinically for influenza A prophylaxis and Parkinson's disease management. The current Evidence Pack contains critical data gaps — the TxGNN prediction pipeline returned no output, UK regulatory data appears to be missing or erroneous, and all safety fields are absent — meaning a full repurposing evaluation cannot be completed at this stage. **A Hold decision is recommended pending data remediation.**

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rasmussen subacute encephalitis |
| TxGNN Prediction Score | 0.9948 |
| Evidence Level | Not assessable |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (7 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 7 |
| Number of Marketing Authorisations | 7 |
| Recommended Decision | **Hold** |

> **Note on Original Indication:** The Evidence Pack's `original_indications` array is empty and `drugbank_id` is null, preventing automated retrieval.

<!-- review:begin uk-lic-20261106-amantadine_hcl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "> **Note on Original Indication:** The Evidence Pack's `original_indications` array is empty and `drugbank_id` is null, preventing automated retrieval. From established pharmaceutical knowledge, amantadine is licensed in the UK (Symmetrel, Alliance Pharmaceuticals) for Parkinson's disease, drug-induced extrapyramidal reactions, and influenza A prophylaxis/treatment, and is listed in BNF section 4.9.1." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-amantadine_hcl-1 -->

---

## Why This Prediction Cannot Currently Be Assessed

The Evidence Pack for amantadine HCL is missing several components required for a repurposing evaluation:

**Missing TxGNN predictions.** The `predicted_indications` array is empty. Without model output, no candidate new indication can be evaluated, and this report cannot proceed beyond a preliminary assessment. This is the primary blocker.

**Absent mechanism of action data.** The DrugBank ID is null, preventing automated MOA retrieval. From general pharmaceutical knowledge, amantadine acts as an uncompetitive NMDA receptor antagonist and also promotes presynaptic dopamine release — a dual mechanism that underpins both its antiparkinsonian and antiviral activity, and which has historically generated interest in neurological repurposing (e.g. MS-related fatigue, traumatic brain injury recovery, levodopa-induced dyskinesia). This context cannot be formally cited from the current Evidence Pack but provides useful background for the remediation team.

The MHRA Product Licence database and the BNF should be consulted to correct this.

---

## Clinical Trial Evidence

Currently no related clinical trial evidence is available in this Evidence Pack.

> *This section will be populated once TxGNN predictions are generated and the evidence collection pipeline is re-run against ClinicalTrials.gov, ISRCTN, and the EU Clinical Trials Register.*

---

## Literature Evidence

Currently no related literature is available in this Evidence Pack.

> *This section will be populated following successful evidence collection via PubMed and other sources once a predicted indication is available.*

---

## UK Market Information

This is inconsistent with known pharmaceutical data.

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0409010B0AAAAAA | Amantadine 100mg capsules | Amantadine hydrochloride |
| 0503040C0AAABAB | Amantadine 100mg tablets | Amantadine hydrochloride |
| 0409010B0AAABAB | Amantadine 50mg/5ml oral solution sugar free | Amantadine hydrochloride |
| 0503040C0BBAAAA | Lysovir 100mg capsules | Amantadine hydrochloride |
| 0409010B0BBAAAA | Symmetrel 100mg capsules | Amantadine hydrochloride |
| 0409010B0BBABAB | Symmetrel 50mg/5ml syrup | Amantadine hydrochloride |
| 0409010B0BCAAAB | Trilasym 50mg/5ml oral solution | Amantadine hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

> The MHRA Product Licence database and BNF section 4.9.1 should be consulted to formally populate this table. Any NICE technology appraisals relevant to amantadine should also be checked.

---

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

> All safety fields in the Evidence Pack — including key warnings, contraindications, and drug–drug interactions — are absent. Known safety considerations for amantadine (e.g. CNS toxicity, renal dose adjustment, live attenuated influenza vaccine interaction, teratogenicity risk) cannot be formally reported from the current data. The SmPC available from the MHRA website should be reviewed before any clinical use is considered.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Evidence Pack for amantadine HCL is critically incomplete. No TxGNN predictions have been generated, UK regulatory data is absent or erroneous, and all safety and MOA fields are missing. A meaningful repurposing evaluation cannot be conducted until these gaps are resolved.

**To proceed, the following is needed:**

- **Re-run TxGNN prediction pipeline** for amantadine HCL — this is the primary blocker; without a predicted indication the report cannot advance beyond this stage
- **Retrieve DrugBank ID** (amantadine is DB00915 in DrugBank) to populate MOA, drug category, and safety fields
- **Correct UK regulatory data collection** — cross-reference the MHRA Product Licence register and BNF section 4.9.1 to capture all current UK marketing authorisations for amantadine
- **Obtain SmPC from MHRA** to populate warnings, contraindications, and drug interaction fields; confirm whether NICE has issued relevant guidance
- **Determine antineoplastic status** — once DrugBank categories are retrieved, confirm whether the Cytotoxicity section is required (currently assessed as unlikely, given the known drug class)
- **Re-generate the Evidence Pack** once the above remediation steps are complete, then proceed to full evaluation

---

*This report is generated for research purposes only and does not constitute medical advice. All drug repurposing candidates require clinical validation before application. Suspected adverse reactions should be reported via the MHRA Yellow Card Scheme at [yellowcard.mhra.gov.uk](https://yellowcard.mhra.gov.uk).*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "From established pharmaceutical knowledge, amantadine is licensed in the UK (Symmetrel, Alliance Pharmaceuticals) for Parkinson's disease, d" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

