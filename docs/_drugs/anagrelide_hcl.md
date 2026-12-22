---
layout: default
title: Anagrelide Hcl
parent: Model Prediction Only (L5)
nav_order: 64
evidence_level: L5
indication_count: 2
drugbank_id: DB00261
monitor_inn: "Anagrelide"
predicted_indications: ["reactive thrombocytosis", "inverse Klippel-Trenaunay syndrome"]
last_modified_at: 2026-12-23
description: "Anagrelide Hcl: predicted new indication Reactive thrombocytosis (evidence level L5). In the UK: 2 NHSBSA BNF presentation codes"
---

# Anagrelide Hcl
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

## Anagrelide Hcl: Reactive thrombocytosis
{: .text-alpha }

## One-Sentence Summary

Anagrelide is a platelet-lowering medicine that acts on megakaryocyte maturation.
The TxGNN model predicts it may be effective for **reactive thrombocytosis**, but there are **no registered clinical trials** for this condition and the **10 publications** retrieved mostly concern essential thrombocythaemia (a clonal disorder), not reactive thrombocytosis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Reactive thrombocytosis |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Number of Marketing Authorisations | 2 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for anagrelide hcl: "The precise mechanism by which anagrelide reduces blood platelet count is unknown. In cell culture studies, anagrelide suppressed expression of transcription factors including GATA-1 and FOG-1 required for megakaryocytopoiesis, ultimately leading to reduced platelet production." ([DailyMed: Agrylin (anagrelide hydrochloride) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb960074-99c1-4a73-941f-f0644a7ec219), label version 2026-04-08; accessed 2026-12-22.) From the published literature, anagrelide lowers platelet counts by inhibiting megakaryocyte maturation and differentiation, and phosphodiesterase 3 (PDE3) inhibition has been reported as part of its activity. This is an established mechanism in clonal thrombocytosis such as essential thrombocythaemia.

Reactive (secondary) thrombocytosis is different. It is driven by an underlying cause such as inflammation, infection, iron deficiency or splenectomy, and is generally managed by treating that cause. Thrombotic risk is usually low, so platelet-lowering therapy is not normally indicated. The high TxGNN score most likely reflects the close disease-ontology proximity to essential thrombocythaemia rather than a distinct therapeutic rationale. The retrieved publications support anagrelide for essential thrombocythaemia and related myeloproliferative disorders, not for reactive thrombocytosis itself.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the publications below studies anagrelide in reactive thrombocytosis. They are reviews, case reports and one retrospective series, mostly on essential thrombocythaemia.

| PMID | Year | Type | Journal | Key Findings |
|------|------|------|------|---------|
| [16019501](https://pubmed.ncbi.nlm.nih.gov/16019501/) | 2005 | Review | Leukemia & Lymphoma | Critical review of anagrelide in essential thrombocythaemia and related disorders; clonal thrombocytosis may need cytoreduction, while reactive forms are often inconsequential |
| [15270658](https://pubmed.ncbi.nlm.nih.gov/15270658/) | 2004 | Review | Expert Review of Anticancer Therapy | Drug profile of anagrelide's mechanisms and therapeutic potential; reactive thrombocytosis does not require therapy |
| [10494240](https://pubmed.ncbi.nlm.nih.gov/10494240/) | 1999 | Review | Medical Journal of Australia | Essential thrombocythaemia: diagnosis requires exclusion of reactive thrombocytosis; platelet-lowering therapy advised when counts exceed 1000 x 10⁹/L |
| [28380402](https://pubmed.ncbi.nlm.nih.gov/28380402/) | 2017 | Review | Leukemia Research | Case-based review of thrombocytapheresis for extreme thrombocytosis in myeloproliferative neoplasms |
| [7783354](https://pubmed.ncbi.nlm.nih.gov/7783354/) | 1995 | Review | Rinsho Ketsueki | Diagnosis and treatment of essential thrombocythaemia, including anagrelide; differential diagnosis from reactive thrombocytosis |
| [1994734](https://pubmed.ncbi.nlm.nih.gov/1994734/) | 1991 | Review | American Journal of the Medical Sciences | Clinical spectrum of thrombocytosis and thrombocythaemia |
| [17171694](https://pubmed.ncbi.nlm.nih.gov/17171694/) | 2007 | Retrospective cohort | Pediatric Blood & Cancer | Twelve children with essential versus reactive thrombocythaemia; clinical and molecular comparison |
| [38455691](https://pubmed.ncbi.nlm.nih.gov/38455691/) | 2024 | Case report | European Journal of Case Reports in Internal Medicine | Myocardial infarction in a patient with essential thrombocythaemia treated with anagrelide |
| [27276864](https://pubmed.ncbi.nlm.nih.gov/27276864/) | 2016 | Case report | Srpski Arhiv za Celokupno Lekarstvo | Essential thrombocythaemia with ankylosing spondylitis treated with anagrelide, DMARDs and etanercept |
| [29851840](https://pubmed.ncbi.nlm.nih.gov/29851840/) | 2018 | Case report | Medicine | Digit replantation in a patient with thrombocytosis after splenectomy |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0901040A0AAAAAA | Anagrelide 500microgram capsules | Anagrelide hydrochloride |
| 0901040A0BDAAAA | Xagrid 500microgram capsules | Anagrelide hydrochloride |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifiers above are BNF-style product codes, not PL numbers. Indication text is not recorded in the local data.

## Cytotoxicity

Anagrelide is not a conventional cytotoxic chemotherapy agent, but it is used in myeloproliferative neoplasms. Please refer to the SmPC warnings and precautions for haematological monitoring and handling advice.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but no trial or publication directly studies anagrelide in reactive thrombocytosis, so the evidence level is L5. Reactive thrombocytosis is normally managed by treating the underlying cause, and the high score likely reflects similarity to essential thrombocythaemia.

**To proceed, the following is needed:**
- Evidence that platelet-lowering therapy is clinically needed in a defined reactive thrombocytosis population
- Mechanism of action data
- Safety information (warnings, contraindications, interactions) from the SmPC and BNF
- Licensed indication text for the UK products

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Agrylin (anagrelide hydrochloride) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb960074-99c1-4a73-941f-f0644a7ec219) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

