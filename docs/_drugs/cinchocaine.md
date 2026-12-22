---
layout: default
title: Cinchocaine
parent: Model Prediction Only (L5)
nav_order: 169
drugbank_id: DB00527
evidence_level: L5
indication_count: 7
monitor_inn: "Cinchocaine"
predicted_indications: ["bronchitis", "acrodermatitis chronica atrophicans", "neonatal dermatomyositis", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease", "acne keloid", "hydroa vacciniforme, familial", "amyopathic dermatomyositis"]
last_modified_at: 2026-11-25
description: "Cinchocaine: predicted new indication Bronchitis (evidence level L5). In the UK: 12 NHSBSA BNF presentation codes"
---

# Cinchocaine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Cinchocaine: Amide-type local anaesthetic (sodium channel blocker) → Bronchitis
{: .text-alpha }

## One-Sentence Summary

Cinchocaine (dibucaine) is an amide-type local anaesthetic that blocks voltage-gated sodium channels.
The TxGNN model predicts it may be relevant to **bronchitis**, but there are currently **no clinical trials** and **no publications** supporting this direction, so the prediction rests on the computational score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available in the data compiled for this report. Cinchocaine is known as an amide-type local anaesthetic, a class that blocks voltage-gated sodium channels and so dampens nerve signalling at the site of application.

A local anaesthetic effect could plausibly reduce airway irritation or the cough reflex. However, there is no evidence that it treats the infectious or inflammatory process underlying bronchitis. The TxGNN score of 0.9977 is a computational output only, and no trials or literature were found to support it. The mechanistic link should therefore be regarded as speculative.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin uk-lic-20261106-cinchocaine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The single record is a single-ingredient product with valid status. The record is from the BNF-coded listing and does not include a PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-cinchocaine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0107010G0AAAAAA | Cinchocaine 1.1% ointment | Cinchocaine hydrochloride |
| 0107020J0AAAEAE | Cinchocaine 0.5% / Hydrocortisone 0.5% ointment | Hydrocortisone |
| 0107020P0AAACAC | Cinchocaine 0.5% / Prednisolone 0.19% ointment | Prednisolone |
| 0107020P0AAADAD | Cinchocaine 1mg / Prednisolone hexanoate 1.3mg suppositories | Prednisolone |
| 0107020J0AAAFAF | Cinchocaine 5mg / Hydrocortisone 5mg suppositories | Hydrocortisone |
| 0107010G0BBAAAA | Nupercainal 1.1% ointment | Cinchocaine hydrochloride |
| 0107020J0BEAAAE | Proctosedyl ointment | Hydrocortisone |
| 0107020J0BEABAF | Proctosedyl suppositories | Hydrocortisone |
| 0107020P0BCAAAC | Scheriproct ointment | Prednisolone |
| 0107020P0BCABAD | Scheriproct suppositories | Prednisolone |
| 0107020J0BFACAE | Uniroid HC ointment | Hydrocortisone |
| 0107020J0BFADAF | Uniroid HC suppositories | Hydrocortisone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

No drug interactions were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for bronchitis is supported only by a model score, with no clinical trials or publications and no established mechanistic link. The UK BNF-listed products are anorectal ointments and suppositories, whose route does not match a respiratory condition.

<!-- review:begin uk-lic-20261125-cinchocaine-2 -->

> **Review correction (2026-11-25)**: Originally stated: "The product available in the UK is a topical ointment, whose route does not match a respiratory condition." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-cinchocaine-2 -->

**To proceed, the following is needed:**
- Mechanism of action data to assess a plausible link to airway disease
- Preclinical or clinical studies that directly examine bronchitis
- Assessment of route compatibility, since the UK BNF-listed products are anorectal ointments and suppositories
- Full safety information from the SmPC and BNF, including warnings and contraindications

<!-- review:begin uk-lic-20261125-cinchocaine-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Assessment of route compatibility, since the marketed product is topical" Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-cinchocaine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The single record is a single-ingredient product with valid status. The record is from the BNF-coded listing and does not include a PL numbe" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "Assessment of route compatibility, since the marketed product is topical" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "The product available in the UK is a topical ointment, whose route does not match a respiratory condition." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

