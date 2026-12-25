---
layout: default
title: Nepafenac
parent: High Evidence (L1-L2)
nav_order: 439
evidence_level: L1
indication_count: 10
last_modified_at: 2026-11-25
description: "Nepafenac: predicted new indication Eye disease (evidence level L1). Approved use: Not available in the UK BNF prescribing code data compiled for this report"
monitor_inn: "Nepafenac"
predicted_indications: ["eye disease", "optic papillitis", "hypotrichosis simplex of the scalp", "seborrheic keratosis", "von Hippel anomaly", "congenital hypotrichosis milia", "mcpherson robertson cammarano syndrome", "lagophthalmos", "vulvar inverted follicular keratosis", "vitreous detachment"]
---

# Nepafenac
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **10** 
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

## Nepafenac: From Ocular Inflammation Use to Eye Disease
{: .text-alpha }

## One-Sentence Summary

Nepafenac is a topical non-steroidal anti-inflammatory drug (NSAID) eye drop, listed in the UK BNF prescribing codes as eye drops in more than one strength, including 1 mg/ml.
The TxGNN model predicts it may be effective for **eye disease** (a broad category), with **40 clinical trials** and **19 publications** compiled for this direction.
Note that this is largely confirmation of an existing ocular use (post-cataract-surgery inflammation, pain and macular oedema) rather than true repurposing.

<!-- review:begin uk-lic-20261124b-nepafenac-1 -->

> **Review correction (2026-11-24)**: Originally stated: "marketed in the UK as a 1 mg/ml eye drop." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-nepafenac-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the UK BNF prescribing code data compiled for this report |
| Predicted New Indication | Eye disease |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L1 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Proceed with Guardrails |

<!-- review:begin uk-lic-20261124c-nepafenac-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not available in the UK licence data compiled for this report" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-nepafenac-2 -->

---

## Why is This Prediction Reasonable?

Nepafenac is a prodrug. Ocular tissue hydrolases convert it to amfenac, which inhibits both COX-1 and COX-2. This reduces prostaglandin synthesis, and so lowers ocular inflammation, pain and breakdown of the blood-retinal barrier. According to the Mechanism of Action section of the US FDA-approved prescribing information for nepafenac: "After topical ocular dosing, nepafenac penetrates the cornea and is converted by ocular tissue hydrolases to amfenac, a NSAID. Nepafenac and amfenac are thought to inhibit the action of prostaglandin H synthase (cyclooxygenase), an enzyme required for prostaglandin production." ([DailyMed: Ilevro (nepafenac) prescribing information, Harrow Eye, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10f411d3-a81e-074a-e063-6294a90ab547), label version 2026-04-01; accessed 2026-11-19.) This mechanism is well described in the literature compiled for this report.

The predicted indication "eye disease" is very broad. The trial and literature evidence centres on post-cataract-surgery inflammation and pain, and on prevention of macular oedema (including in diabetic patients). The mechanism fits these conditions directly. Smaller studies extend to retinal surgery, photorefractive keratectomy (PRK) pain and laser iridotomy.

The other nine predictions in the data are much weaker. Optic papillitis has only indirect evidence (a rabbit retinal oedema study and one cataract-surgery trial), and vitreous detachment has one biomarker trial in a related condition (retinal detachment). The remaining seven (for example seborrheic keratosis and lagophthalmos) have no trials or literature and no plausible mechanism; they are computational predictions only and are not recommended for further pursuit.

---

## Clinical Trial Evidence

Forty trials were compiled. The most relevant are listed below (selected by relevance and size).

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01109173](https://clinicaltrials.gov/study/NCT01109173) | Phase 3 | Completed | 2120 | Nepafenac 0.3% for prevention and treatment of inflammation and pain after cataract surgery |
| [NCT01853072](https://clinicaltrials.gov/study/NCT01853072) | Phase 3 | Completed | 881 | Nepafenac 0.3% vs vehicle for clinical outcomes in diabetic patients after cataract surgery |
| [NCT01872611](https://clinicaltrials.gov/study/NCT01872611) | Phase 3 | Completed | 819 | Replicate of the above diabetic cataract-surgery study; once-daily nepafenac 0.3% vs vehicle |
| [NCT01318499](https://clinicaltrials.gov/study/NCT01318499) | Phase 2 | Completed | 1342 | Nepafenac 0.3% vs 0.1% vs vehicle for inflammation and pain after cataract surgery |
| [NCT03025945](https://clinicaltrials.gov/study/NCT03025945) | N/A | Completed | 662 | Once-daily nepafenac 0.3% vs placebo for prevention of pseudophakic cystoid macular oedema |
| [NCT00782717](https://clinicaltrials.gov/study/NCT00782717) | Phase 2 | Completed | 263 | NEVANAC 0.1% vs vehicle for macular oedema after cataract surgery in diabetic retinopathy |
| [NCT00405730](https://clinicaltrials.gov/study/NCT00405730) | Phase 3 | Completed | 227 | European study: nepafenac 0.1% vs ketorolac 0.5% vs placebo after cataract surgery |
| [NCT01426854](https://clinicaltrials.gov/study/NCT01426854) | Phase 3 | Completed | 260 | Nepafenac 0.1% vs vehicle in Chinese adults after cataract surgery |
| [NCT00939276](https://clinicaltrials.gov/study/NCT00939276) | Phase 3 | Terminated | 175 | NEVANAC for macular oedema in diabetic retinopathy within 90 days of cataract surgery |
| [NCT07736690](https://clinicaltrials.gov/study/NCT07736690) | Phase 4 | Completed | 60 | Perioperative topical nepafenac and early recovery after epiretinal membrane surgery |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39095467](https://pubmed.ncbi.nlm.nih.gov/39095467/) | 2024 | Systematic review / network meta-analysis | Eye (London) | Compared topical NSAIDs for macular oedema and visual outcome after phacoemulsification |
| [25686158](https://pubmed.ncbi.nlm.nih.gov/25686158/) | 2015 | Cochrane review | Cochrane Database Syst Rev | Topical NSAIDs for diabetic cystoid macular oedema |
| [34210237](https://pubmed.ncbi.nlm.nih.gov/34210237/) | 2022 | Review | Clin Exp Optom | Nepafenac in cataract surgery: high ocular penetration, reduces inflammation, pain and macular oedema risk |
| [34120417](https://pubmed.ncbi.nlm.nih.gov/34120417/) | 2021 | RCT | Korean J Ophthalmol | 0.1% nepafenac vs 1% prednisolone after micro-incisional cataract surgery |
| [32672612](https://pubmed.ncbi.nlm.nih.gov/32672612/) | 2020 | RCT | Ophthalmology Glaucoma | 0.1% nepafenac vs 1% prednisolone acetate after laser peripheral iridotomy |
| [41039316](https://pubmed.ncbi.nlm.nih.gov/41039316/) | 2025 | Comparative study | BMC Ophthalmol | Analgesic efficacy of seven topical NSAIDs in panretinal photocoagulation pain |
| [26502088](https://pubmed.ncbi.nlm.nih.gov/26502088/) | 2016 | Review | Dev Ophthalmol | NSAIDs in retinal diseases |
| [26474497](https://pubmed.ncbi.nlm.nih.gov/26474497/) | 2016 | Preclinical PK study | Exp Eye Res | Topical nepafenac and amfenac reach the posterior segment of the eye |
| [17964407](https://pubmed.ncbi.nlm.nih.gov/17964407/) | 2007 | Case report | J Cataract Refract Surg | Corneal melt associated with nepafenac after cataract surgery (safety signal) |
| [17259381](https://pubmed.ncbi.nlm.nih.gov/17259381/) | 2007 | Preclinical (rat) | Diabetes | Topical nepafenac inhibited early diabetic retinal microvascular disease |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1108020AFAAAAAA | Nepafenac 1mg/ml eye drops | Nepafenac |
| 1108020AFAAABAB | Nepafenac 3mg/ml eye drops | Nepafenac |
| 1108020AFBBAAAA | Nevanac 1mg/ml eye drops | Nepafenac |
| 1108020AFBBABAB | Nevanac 3mg/ml eye drops | Nepafenac |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text were not available in the compiled data, so please check the SmPC and the relevant NICE guidance.

<!-- review:begin uk-lic-20261106-nepafenac-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. Dosage form and indication text were not available in the compiled data, so please check the SmPC and the relevant NICE guidance." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nepafenac-1 -->

---

<!-- review:begin uk-lf-20261225-nepafenac-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nepafenac the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Eye | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Nepafenac | 2 |
| BNF product | Nevanac | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nepafenac-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** rheumatoid arthritis, diabetes mellitus, diabetic ketoacidosis, blood coagulation disease, keratitis, keratoconjunctivitis, dry eye syndrome, xerophthalmia and corneal ulcer. These are model-derived associations and should be checked against the SmPC.
- **Corneal safety:** a published case report describes corneal melt with nepafenac in a patient with graft-versus-host disease after cataract surgery, consistent with the known class concern of topical NSAIDs and corneal healing problems.
- **Drug interactions:** no interaction data were found in the compiled data.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
For the core ocular inflammation, pain and macular oedema setting, multiple completed Phase 3 trials (including large studies of 800 to 2,000 participants) support efficacy, and the drug is already listed in the UK BNF prescribing codes. However, "eye disease" is a very broad prediction, and the other predicted indications (optic papillitis, vitreous detachment and the dermatological or rare-disease predictions) lack meaningful evidence and should be held.

<!-- review:begin uk-lic-20261125-nepafenac-1 -->

> **Review correction (2026-11-25)**: Originally stated: "For the core ocular inflammation, pain and macular oedema setting, multiple completed Phase 3 trials (including large studies of 800 to 2,000 participants) support efficacy, and the drug is already marketed in the UK." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-nepafenac-1 -->

**To proceed, the following is needed:**
- Confirmation of the licensed UK indications, dosage form and warnings from the SmPC and BNF
- A defined, specific target indication (for example diabetic macular oedema prevention or vitreoretinal surgery) rather than "eye disease"
- Review of corneal safety risk in patients with keratitis, dry eye, corneal ulceration, diabetes or rheumatoid arthritis
- Mechanism-of-action data from DrugBank to complete the record
- Further controlled evidence before considering any of the lower-ranked predictions (optic papillitis, vitreous detachment)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism-of-action data were not available in the source database, but t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ilevro (nepafenac) prescribing information, Harrow Eye, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10f411d3-a81e-074a-e063-6294a90ab547) |
| 2026-11-24 | Corrected: "marketed in the UK as a 1 mg/ml eye drop." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Approved use: Not available in the UK licence data compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not available in the UK licence data compiled for this report &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-25 | Corrected: "For the core ocular inflammation, pain and macular oedema setting, multiple completed Phase 3 trials (including large studies of 800 to 2,000 participants) support efficacy, and the drug is already marketed in the UK." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

