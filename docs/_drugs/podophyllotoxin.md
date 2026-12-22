---
layout: default
title: Podophyllotoxin
parent: Model Prediction Only (L5)
nav_order: 563
evidence_level: L5
indication_count: 9
drugbank_id: DB01179
monitor_inn: "Podofilox"
predicted_indications: ["vulvovaginal candidiasis", "photosensitivity disease", "herpes zoster", "benign neoplasm of tongue", "benign neoplasm of hypopharynx", "cystic neoplasm", "mesenchymoma", "nasal cavity inverting papilloma", "tumor of testis and paratestis"]
last_modified_at: 2026-12-22
description: "Podophyllotoxin: predicted new indication Vulvovaginal candidiasis (evidence level L5). In the UK: 6 NHSBSA BNF presentation codes"
---

# Podophyllotoxin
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

## Podophyllotoxin: Vulvovaginal candidiasis
{: .text-alpha }

## One-Sentence Summary

Podophyllotoxin is a topical antimitotic agent that binds tubulin and is marketed in the UK as cream and solution products.
The TxGNN model predicts it may be relevant to **vulvovaginal candidiasis**, but **no clinical trials** and **only 1 general review** are linked to this prediction, so the evidence is very limited.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Vulvovaginal candidiasis |
| TxGNN Prediction Score | 0.9947 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Podophyllotoxin is an antimitotic agent. It binds tubulin and inhibits microtubule assembly, which stops dividing cells from completing mitosis. According to the Mechanism of Action section of the US FDA-approved prescribing information for podophyllotoxin: "Treatment of genital warts with podofilox results in necrosis of visible wart tissue. The exact mechanism of action is unknown." ([DailyMed: podofilox prescribing information, Padagis US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6af07697-5203-43e0-ba35-83683af851c3), label version 2023-02-28; accessed 2026-12-22.)

No antifungal mechanism is established for this compound. Vulvovaginal candidiasis is a fungal infection of the vulvovaginal mucosa. Tubulin inhibition in human epithelial cells is not a recognised way to treat it. The high model score most likely reflects the shared genital and sexually-transmitted-infection context in the literature, not a genuine therapeutic link. The prediction should be treated as a computational hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10537386](https://pubmed.ncbi.nlm.nih.gov/10537386/) | 1999 | Review | American Family Physician | Overview of 1998 CDC treatment guidelines for sexually transmitted diseases, including vaginal infections, pelvic inflammatory disease and genital warts. It does not appear to report podophyllotoxin as a treatment for candidiasis. |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1307000K0AAABAB | Podophyllotoxin 0.15% cream | Podophyllotoxin |
| 1307000K0AAAAAA | Podophyllotoxin 0.5% solution | Podophyllotoxin |
| 1307000K0BCAAAA | Condyline 0.5% solution | Podophyllotoxin |
| 1307000K0BBACAB | Warticon 0.15% cream | Podophyllotoxin |
| 1307000K0BBAAAA | Warticon 0.5% solution | Podophyllotoxin |
| 1307000K0BBABAA | Warticon Fem 0.5% solution | Podophyllotoxin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No licence evidence supports use in vulvovaginal candidiasis.

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trial or study examines podophyllotoxin in vulvovaginal candidiasis, and there is no plausible antifungal mechanism. The only linked publication is a general review that does not support this use.

**To proceed, the following is needed:**
- Mechanism of action data confirming or excluding any antifungal or anti-inflammatory activity relevant to candidiasis
- In vitro antifungal testing against *Candida* species
- Safety and tolerability data for application to vulvovaginal mucosa, where irritation is a concern
- SmPC warnings and contraindications for formal safety screening

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Detailed mechanism of action data are not otherwise available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: podofilox prescribing information, Padagis US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6af07697-5203-43e0-ba35-83683af851c3) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

