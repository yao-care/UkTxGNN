---
layout: default
title: Tinidazole
parent: Model Prediction Only (L5)
nav_order: 618
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Tinidazole: predicted new indication Postmenopausal atrophic vaginitis (evidence level L5). Approved use: Giardiasis, bacterial vaginosis, vaginitis, vulvitis, vulvovaginitis…"
monitor_inn: "Tinidazole"
predicted_indications: ["postmenopausal atrophic vaginitis", "ulceration of vulva", "vulvar neoplasm", "breast fibrocystic disease", "AIDS", "blunt duct adenosis of breast", "apocrine adenosis of breast", "congenital human immunodeficiency virus", "AIDS related complex", "benign mammary dysplasia"]
---

# Tinidazole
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

## Tinidazole: From Giardiasis and Vaginal Infections to Postmenopausal Atrophic Vaginitis
{: .text-alpha }

## One-Sentence Summary

Tinidazole is a 5-nitroimidazole antimicrobial, originally used for giardiasis, bacterial vaginosis, trichomoniasis and amoebiasis.
The TxGNN model predicts it may be effective for **postmenopausal atrophic vaginitis**, but **no clinical trials and no publications** currently support this specific prediction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Giardiasis, bacterial vaginosis, vaginitis, vulvitis, vulvovaginitis, amoebiasis (Entamoeba histolytica) and trichomoniasis (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Postmenopausal atrophic vaginitis |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-tinidazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Giardiasis, bacterial vaginosis, vaginitis, vulvitis, vulvovaginitis, amoebiasis (Entamoeba histolytica) and trichomoniasis (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-tinidazole-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for tinidazole: "Tinidazole is an antiprotozoal, antibacterial agent.. […] Tinidazole is an antiprotozoal, antibacterial agent. The nitro- group of tinidazole is reduced by cell extracts of Trichomonas. The free nitro radical generated as a result of this reduction may be responsible for the antiprotozoal activity." ([DailyMed: Tindazole (tinidazole) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=45fa3ebd-52da-4987-82a1-4a64f99785a7), label version 2026-08-18; accessed 2026-11-19.) Based on known information, tinidazole is a 5-nitroimidazole antimicrobial with established activity against protozoa and anaerobic bacteria, and its efficacy in vaginal infections such as bacterial vaginosis and trichomoniasis is recognised.

The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between this indication and related approved vaginitis indications, not biological evidence. Atrophic vaginitis, however, is caused by oestrogen deficiency after the menopause, not by infection. An antimicrobial mechanism therefore has no clear rationale here, and the high score should be read as a likely model artefact rather than a biologically grounded signal.

Other predictions in the same list (for example vulvar ulceration, vulvar neoplasm and benign breast conditions) also lack a credible mechanism or supporting evidence. A plausible link exists only for ulceration of an infectious or anaerobe-associated origin.

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for postmenopausal atrophic vaginitis.

---

## Literature Evidence

Currently no related literature is available for postmenopausal atrophic vaginitis.

Some literature was retrieved for the fifth-ranked prediction (AIDS). It concerns tinidazole's approved antiprotozoal uses (for example trichomoniasis and amoebiasis) in people with or at risk of HIV. It does not show that tinidazole treats HIV or AIDS, and it is not evidence for the predicted indication above.

---

<!-- review:begin uk-lt-20261225-tinidazole-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tinidazole as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00003617](https://clinicaltrials.gov/study/NCT00003617) | Chlorambucil Compared With No Further Therapy Following Anti-Helicobacter Therapy in Treating Patients With Low-Grade Lymphoma of the Stomach | Phase 3 | Unknown | 200 | Stoke Mandeville Hospital · Bradford Hospitals NHS Trust · Kent and Canterbury Hospital and 23 more site(s) | 1995-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-tinidazole-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501110G0AAABAB | Tinidazole 500mg tablets | Tinidazole |
| 0501110G0BBAAAB | Fasigyn 500mg tablets | Tinidazole |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form, manufacturer and indication text are missing, so the MHRA and BNF entries should be checked directly.

<!-- review:begin uk-lic-20261106-tinidazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The record lists one valid single-ingredient authorisation. Dosage form, manufacturer and indication text are missing, so the MHRA and BNF entries should be checked directly." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-tinidazole-1 -->

---

<!-- review:begin uk-lf-20261225-tinidazole-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Tinidazole the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Tinidazole | 1 |
| BNF product | Fasigyn | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-tinidazole-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): epilepsy, neutropenia, agranulocytosis, peripheral nervous system disease and peripheral neuropathy.
- **Drug interactions**: 100 interactions were identified, and the entries reviewed were all rated Moderate. Examples include ethanol, paclitaxel, capecitabine, amiodarone, ethinylestradiol, estradiol, atorvastatin, bortezomib, levodopa and several barbiturates (amobarbital, butalbital). Many of these involve cytotoxic or oncology agents.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5). There are no trials or publications, and the biology of oestrogen-deficiency vaginitis does not fit an antimicrobial. There is no case for repurposing tinidazole in this setting.

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis, for example whether a secondary infection or dysbiosis is involved in atrophic vaginitis
- Clinical or preclinical evidence in postmenopausal atrophic vaginitis, with comparison against established treatments such as vaginal oestrogen
- Mechanism of action data and full SmPC and BNF safety information, including the missing indication and dosage form for the UK products
- A review of the neuropathy, neutropenia and epilepsy signals and of the alcohol interaction
- Route compatibility assessment (currently pending)

<!-- review:begin uk-lic-20261124c-tinidazole-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data and full SmPC and BNF safety information, including the missing indication and dosage form for the UK authorisation" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-tinidazole-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The record lists one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tindazole (tinidazole) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=45fa3ebd-52da-4987-82a1-4a64f99785a7) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Giardiasis, bacterial vaginosis, vaginitis, vulvitis, vulvovaginitis, amoebiasis (Entamoeba histolytica) and trichomoniasis (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Mechanism of action data and full SmPC and BNF safety information, including the missing indication and dosage form for the UK authorisation" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

