---
layout: default
title: Ethambutol Hcl
parent: Model Prediction Only (L5)
nav_order: 278
evidence_level: L5
indication_count: 5
drugbank_id: DB00330
monitor_inn: "Ethambutol"
predicted_indications: ["epiglottitis", "laryngitis", "meningococcal infection", "peritonitis", "infectious otitis media"]
last_modified_at: 2026-12-22
description: "Ethambutol Hcl: predicted new indication Epiglottitis (evidence level L5). In the UK: 19 NHSBSA BNF presentation codes"
---

# Ethambutol Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Ethambutol Hcl: Epiglottitis
{: .text-alpha }

## One-Sentence Summary

Ethambutol hydrochloride is an oral antimycobacterial medicine that is currently marketed in the UK.
The TxGNN model predicts it may be relevant to **epiglottitis**, but there are **no registered clinical trials** and only **1 publication**, a case series of laryngeal tuberculosis that does not study epiglottitis itself.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Epiglottitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (19 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 19 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of ethambutol hcl as: Arabinosyltransferase A inhibitor ([ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361), CC BY-SA 3.0; accessed 2026-12-21.) Ethambutol is an antimycobacterial (antituberculosis) medicine, so any link to epiglottitis would have to rest on activity against a specific infecting organism. No mechanistic analysis of such a link has been completed.

The only related publication describes tuberculosis of the larynx, in which the epiglottis was one of the affected sites and ethambutol was part of the treatment regimen. This is tuberculous involvement of the upper airway. It is not the same as epiglottitis, which is usually an acute, often bacterial, infection of the epiglottis. The prediction score therefore reflects a computational association, not demonstrated clinical benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2806495](https://pubmed.ncbi.nlm.nih.gov/2806495/) | 1989 | Case series | The European Respiratory Journal | 41 cases of laryngeal tuberculosis observed over 1975–1985. The epiglottis was among the affected sites, after the true vocal cords. Patients were usually treated with isoniazid, rifampicin and ethambutol. The study addresses tuberculous laryngitis, not epiglottitis. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501090H0AAABAB | Ethambutol 100mg tablets | Ethambutol hydrochloride |
| 0501090H0AABDBD | Ethambutol 100mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABFBF | Ethambutol 125mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABCBC | Ethambutol 150mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABHBH | Ethambutol 150mg/5ml oral suspension | Ethambutol hydrochloride |
| 0501090H0AAAVAV | Ethambutol 200mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABABA | Ethambutol 250mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AAAWAW | Ethambutol 25mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAAZAZ | Ethambutol 300mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AAAYAY | Ethambutol 350mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAATAT | Ethambutol 375mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAACAC | Ethambutol 400mg tablets | Ethambutol hydrochloride |
| 0501090H0AAASAS | Ethambutol 400mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABBBB | Ethambutol 450mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAARAR | Ethambutol 500mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABGBG | Ethambutol 50mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AAAXAX | Ethambutol 600mg/5ml oral liquid | Ethambutol hydrochloride |
| 0501090H0AABEBE | Ethambutol 700mg/5ml oral solution | Ethambutol hydrochloride |
| 0501090H0AABIBI | Ethambutol 700mg/5ml oral suspension | Ethambutol hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Ethambutol hydrochloride is currently marketed in the UK. Products are available as tablets and as oral solutions, liquids and suspensions in a range of strengths. Please consult the BNF (antituberculosis drugs section) and the relevant SmPCs for product-specific details.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No clinical trial or publication directly studies ethambutol in epiglottitis, so the evidence level is L5. The single related paper concerns tuberculous laryngeal disease, which is a different clinical entity.

**To proceed, the following is needed:**
- Mechanism of action data, to assess whether any plausible link to epiglottitis exists
- Clarification of whether the prediction reflects tuberculous involvement of the epiglottis or typical (usually bacterial) epiglottitis
- Studies or clinical reports that directly address ethambutol in epiglottitis
- A review of safety information from the SmPC and BNF, including ocular toxicity and renal dosing, before any further consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-21 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

