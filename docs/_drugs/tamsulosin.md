---
layout: default
title: Tamsulosin
parent: Model Prediction Only (L5)
nav_order: 592
drugbank_id: DB00706
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Tamsulosin"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "alopecia", "migraine with brainstem aura"]
description: "Tamsulosin: predicted new indication Ambras type hypertrichosis universalis congenita (evidence level L5). In the UK: 42 NHSBSA BNF presentation codes"
---

# Tamsulosin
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

## Tamsulosin: Ambras type hypertrichosis universalis congenita
{: .text-alpha }

## One-Sentence Summary

Tamsulosin is an alpha-1A/1D adrenergic antagonist originally used to treat benign prostatic hyperplasia (BPH).
The TxGNN model predicts it may be effective for **Ambras type hypertrichosis universalis congenita**, but there are **0 clinical trials** and **0 supporting publications** for this indication, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ambras type hypertrichosis universalis congenita |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (42 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 42 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tamsulosin: "The symptoms associated with benign prostatic hyperplasia (BPH) are related to bladder outlet obstruction, which is comprised of two underlying components: static and dynamic. The static component is related to an increase in prostate size caused, in part, by a proliferation of smooth muscle cells in the prostatic stroma. […] Tamsulosin, an alpha 1 adrenoceptor blocking agent, exhibits selectivity for alpha 1 receptors in the human prostate." ([DailyMed: tamsulosin hydrochloride prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f6b6aeab-bedd-4254-8811-4f65cf8a351f), label version 2026-11-12; accessed 2026-11-19.) Tamsulosin is generally known as an alpha-1A/1D adrenoceptor antagonist. It relaxes smooth muscle in the prostate and bladder neck, which relieves urinary symptoms in BPH.

Ambras-type hypertrichosis is a rare developmental disorder. It is linked to chromosome 8q23 rearrangements that affect regulation of the *TRPS1* gene. No plausible mechanism connects alpha-1 adrenergic blockade to this condition, and the original mechanism data are missing, so the link cannot be cross-checked. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top-ranked predictions are mostly hair or congenital malformation conditions: hypertrichosis, hair shaft abnormalities, hypotrichosis, alopecia areata and migraine with brainstem aura. None has trial or literature support, and none has a recognised mechanistic basis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top-ranked predicted indication.

For context, the ninth-ranked prediction, alopecia, returned two publications. Neither supports tamsulosin as a treatment:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33175100](https://pubmed.ncbi.nlm.nih.gov/33175100/) | 2021 | Cohort / pharmacovigilance | JAMA Dermatology | Suicidality and psychological adverse events with finasteride, a different drug; not tamsulosin efficacy |
| [32826647](https://pubmed.ncbi.nlm.nih.gov/32826647/) | 2021 | Cross-sectional | Cornea | Meibomian gland changes in men with BPH; unrelated to hair loss |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0704010U0AAAEAE | Tamsulosin 200microgram oral powder sachets | Tamsulosin hydrochloride |
| 0704010U0AAAAAA | Tamsulosin 400microgram modified-release capsules | Tamsulosin hydrochloride |
| 0704010U0AAABAB | Tamsulosin 400microgram modified-release tablets | Tamsulosin hydrochloride |
| 0704010U0AAADAD | Tamsulosin 400microgram oral powder sachets | Tamsulosin hydrochloride |
| 0704010U0AAACAC | Tamsulosin 400micrograms/5ml oral solution | Tamsulosin hydrochloride |
| 0704010U0AAAFAF | Tamsulosin 400micrograms/5ml oral suspension | Tamsulosin hydrochloride |
| 0704010U0BNAAAA | Alphacard MR 400microgram capsules | Tamsulosin hydrochloride |
| 0704010U0BEAAAA | Bazetham MR 400microgram capsules | Tamsulosin hydrochloride |
| 0704010V0BBAAAA | Combodart 0.5mg/0.4mg capsules | Tamsulosin and dutasteride hydrochloride |
| 0704010U0BMABAA | Contiflo XL 400microgram capsules (NorthStar) | Tamsulosin hydrochloride |
| 0704010U0BMAAAA | Contiflo XL 400microgram capsules (Ranbaxy) | Tamsulosin hydrochloride |
| 0704010U0BTAAAB | Cositam XL 400microgram tablets (Consilient) | Tamsulosin hydrochloride |
| 0704010U0BJAAAA | Diffundox XL 400microgram capsules | Tamsulosin hydrochloride |
| 0704010V0BCAAAA | Dutrozen 0.5mg/0.4mg capsules | Tamsulosin and dutasteride hydrochloride |
| 0704010U0BVABAB | Faramsil 400microgram modified-release tablets (NorthStar) | Tamsulosin hydrochloride |
| 0704010U0BVAAAB | Faramsil 400microgram modified-release tablets (Sandoz) | Tamsulosin hydrochloride |
| 0704010U0BWAAAB | Flectone XL 400microgram tablets | Tamsulosin hydrochloride |
| 0704010U0BBAAAA | Flomax MR 400microgram capsules | Tamsulosin hydrochloride |
| 0704010U0BBABAA | Flomax Relief MR 400microgram capsules | Tamsulosin hydrochloride |
| 0704010U0BDAAAB | Flomaxtra XL 400microgram tablets | Tamsulosin hydrochloride |

Showing 20 of 42 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

- **Conditions flagged as contraindications or cautions in the knowledge graph** (these are graph associations, not label text): multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, liver disease, gallbladder disease, priapism and intraoperative floppy iris syndrome.
- **Drug Interactions**: 100 interactions were identified. One is rated Major: **clarithromycin**. Moderate-rated examples include bupropion, aprepitant, morphine, cimetidine, canagliflozin, dapagliflozin, empagliflozin, ertugliflozin, miconazole, clotrimazole, fenfluramine and opium.
- **Other considerations**: Tamsulosin can cause orthostatic hypotension and dizziness. This matters for any new population, including patients with migraine.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported by the model score only (L5). No trials or publications exist, and no plausible mechanism links alpha-1 blockade to Ambras-type hypertrichosis. Pursuing this indication is not justified on current data.

**To proceed, the following is needed:**
- Mechanism of action data for tamsulosin, to allow a proper mechanistic assessment
- Preclinical or mechanistic evidence linking alpha-1A/1D antagonism to hair follicle or *TRPS1* biology
- The licence's approved indication text and dosage form, and the full SmPC warnings and contraindications
- Review of the lower-ranked predictions for any with a stronger biological rationale

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: tamsulosin hydrochloride prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f6b6aeab-bedd-4254-8811-4f65cf8a351f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

