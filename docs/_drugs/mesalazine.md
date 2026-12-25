---
layout: default
title: Mesalazine
parent: Model Prediction Only (L5)
nav_order: 396
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Mesalazine: predicted new indication Congenital hypotrichosis with juvenile macular dystrophy (evidence level L5). Approved use: Ulcerative colitis, inflammatory bowel disease…"
monitor_inn: "Mesalazine"
predicted_indications: ["congenital hypotrichosis with juvenile macular dystrophy", "osteoarthritis", "rheumatoid arthritis", "seborrheic keratosis", "vulvar inverted follicular keratosis", "pseudoachondroplasia"]
---

# Mesalazine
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

## Mesalazine: From Ulcerative Colitis to Congenital Hypotrichosis with Juvenile Macular Dystrophy
{: .text-alpha }

## One-Sentence Summary

Mesalazine (5-aminosalicylic acid) is an anti-inflammatory drug originally used to treat ulcerative colitis and other inflammatory bowel conditions.
The TxGNN model predicts it may be effective for **congenital hypotrichosis with juvenile macular dystrophy**, but **no clinical trials and no publications** currently support this prediction. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Ulcerative colitis, inflammatory bowel disease, ulcerative proctosigmoiditis (the UK BNF presentation code records held no indication text) |
| Predicted New Indication | Congenital hypotrichosis with juvenile macular dystrophy |
| TxGNN Prediction Score | 0.9965 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (59 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 59 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-mesalazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Ulcerative colitis, inflammatory bowel disease, ulcerative proctosigmoiditis (the licence record held no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-mesalazine-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mesalazine: "The mechanism of action of mesalamine is not fully understood, but it appears to have a topical anti-inflammatory effect on the colonic epithelial cells. Mucosal production of arachidonic acid metabolites, both through the cyclooxygenase and lipoxygenase pathways, is increased in patients with ulcerative colitis, and it is possible that mesalamine diminishes inflammation by blocking cyclooxygenase and inhibiting prostaglandin production in the colon." ([DailyMed: Lialda (mesalamine) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3098a080-be86-4265-9818-7fc4beab77b7), label version 2026-10-26; accessed 2026-11-19.) Based on known information, mesalazine is an aminosalicylate with anti-inflammatory activity (COX/LOX inhibition, PPAR-gamma activation and NF-kB modulation). Its efficacy in ulcerative colitis is well established.

The predicted indication is an ultra-rare genetic disorder caused by CDH3 (cadherin-3) mutations, affecting hair follicle and retinal development. It is a structural defect, not an inflammatory disease. We could identify no plausible mechanistic link between mesalazine's anti-inflammatory action and this condition.

The high score (0.9965) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. For context, the other top-ranked predictions are also weakly supported:

- **Osteoarthritis (rank 2):** only a computational target-identification paper, with no clinical data. Oral mesalazine acts mostly locally in the colon, with low systemic exposure.
- **Rheumatoid arthritis (rank 3):** indirect evidence from sulfasalazine, which releases mesalazine. Its antirheumatic effect is generally attributed to the sulfapyridine moiety or the intact parent compound, not mesalazine. Mesalazine alone has not been shown to work in rheumatoid arthritis.
- **Seborrheic keratosis, osteoarthritis susceptibility, vulvar inverted follicular keratosis and pseudoachondroplasia (ranks 4-7):** no trials, no literature and no plausible mechanism.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for the predicted indication.

---

<!-- review:begin uk-lt-20261225-mesalazine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Mesalazine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01124149](https://clinicaltrials.gov/study/NCT01124149) | Ability to Maintain or Achieve Clinical and Endoscopic Remission With MMX Mesalamine Once Daily in Adults With Ulcerative Colitis | Phase 4 | Completed | 759 | St Mark's Hospital · John Radcliffe Hospital | 2010-06-29 – 2012-12-07 |
| [NCT01316718](https://clinicaltrials.gov/study/NCT01316718) | Mesalazine for the Treatment of Diarrhoea-predominant Irritable Bowel Syndrome (IBS-D) | Phase 4 | Completed | 108 | Queen's Medical Centre | 2011-03 – 2013-09 |
| [NCT00151892](https://clinicaltrials.gov/study/NCT00151892) | Efficacy and Safety of SPD476 in Maintaining Remission in Patients With Ulcerative Colitis | Phase 3 | Completed | 829 | St. Mark's Hospital · Addenbrookes Hospital Department of Gastroenterology · Imperial College School of Medicine and 2 more site(s) | 2005-04-08 – 2009-09-07 |
| [NCT00708656](https://clinicaltrials.gov/study/NCT00708656) | The Colitis Once Daily Asacol Study | Phase 3 | Completed | 213 | Barnsley District General Hospital · North Hampshire Hospital · Birmingham Heartlands Hospital and 42 more site(s) | 2006-10 – 2010-09 |
| [NCT00737789](https://clinicaltrials.gov/study/NCT00737789) | Mesalazine 4g Once Daily Versus 4g in Two Divided Doses in Active Ulcerative Colitis. | Phase 3 | Completed | 206 | Bristol Royal Infirmary · Addenbrooke's Hospital · Royal Victoria Infirmary | 2008-11 – 2010-06 |
| [NCT02093663](https://clinicaltrials.gov/study/NCT02093663) | Safety and Efficacy of MMX Mesalamine/Mesalazine in Pediatric Subjects With Mild to Moderate Ulcerative Colitis | Phase 3 | Completed | 107 | Alder Hey Children's Hospital · Barts Health NHS Trust, Royal London Hospital · King's College Hospital and 1 more site(s) | 2014-12-12 – 2018-11-28 |
| [NCT00862121](https://clinicaltrials.gov/study/NCT00862121) | A Study With Pentasa in Patients With Active Crohn's Disease | Phase 3 | Terminated | 20 | Addenbrookes Hospital | 2009-04 – 2010-10 |
| [NCT00663247](https://clinicaltrials.gov/study/NCT00663247) | Mechanistic Randomized Controlled Trial (RCT) of Mesalazine in Symptomatic Diverticular Disease | N/A | Completed | 40 | NIHR Biomedical Research Unit, Nottingham University Hospital | 2008-04 – 2011-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-mesalazine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0105010B0AAARAR | Mesalazine 1.2g gastro-resistant modified-release tablets | Mesalazine (Systemic) |
| 0105010B0AAAUAU | Mesalazine 1.5g gast res MR gran sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AABDBD | Mesalazine 1.6g gastro-resistant tablets | Mesalazine (Systemic) |
| 0105010B0AAAXAX | Mesalazine 1g gast res MR gran sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AABCBC | Mesalazine 1g gastro-resistant tablets | Mesalazine (Systemic) |
| 0105010B0AAANAN | Mesalazine 1g modified-release granules sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AAAYAY | Mesalazine 1g modified-release tablets | Mesalazine (Systemic) |
| 0105010B0AAAJAJ | Mesalazine 1g suppositories | Mesalazine (Systemic) |
| 0105010B0AAACAC | Mesalazine 1g/100ml enema | Mesalazine (Systemic) |
| 0105010B0AAAHAH | Mesalazine 250mg gastro-resistant tablets | Mesalazine (Systemic) |
| 0105010B0AAAGAG | Mesalazine 250mg suppositories | Mesalazine (Systemic) |
| 0105010B0AAATAT | Mesalazine 2g modified-release granules sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AAALAL | Mesalazine 2g/59ml enema | Mesalazine (Systemic) |
| 0105010B0AABBBB | Mesalazine 300mg/5ml oral suspension | Mesalazine (Systemic) |
| 0105010B0AAAZAZ | Mesalazine 3g gast res MR gran sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AAAAAA | Mesalazine 400mg gastro-resistant tablets | Mesalazine (Systemic) |
| 0105010B0AAAMAM | Mesalazine 400mg/5ml oral liquid | Mesalazine (Systemic) |
| 0105010B0AABABA | Mesalazine 4g modified-release granules sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AAAPAP | Mesalazine 500mg gast res MR gran sachets sugar free | Mesalazine (Systemic) |
| 0105010B0AAAWAW | Mesalazine 500mg gastro-resistant tablets | Mesalazine (Systemic) |

Showing 20 of 59 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Mesalazine sits in BNF chapter 1.5 (aminosalicylates for inflammatory bowel disease). The identifier above appears to be a BNF-style product code rather than a standard MHRA PL number, so the PL number should be confirmed against the MHRA register.

---

<!-- review:begin uk-lf-20261225-mesalazine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Mesalazine the data hold 59 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Gastro-Intestinal System | 59 |
| Single ingredient or combination | Combination product | 35 |
| Single ingredient or combination | Single ingredient | 24 |
| BNF product | Mesalazine | 25 |
| BNF product | Salofalk | 11 |
| BNF product | Pentasa | 7 |
| BNF product | Asacol | 5 |
| BNF product | Octasa | 4 |
| BNF product | Salcrozine | 2 |
| BNF product | 5 further value(s) | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 59 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-mesalazine-1 -->

## Safety Considerations

- **Contraindications and warnings from the labelling:** not available in the data compiled for this report. Please refer to the SmPC and BNF.
- **Conditions linked to mesalazine by the knowledge graph (not label text):** kidney disease, pyoureter, liver disease, gallbladder disease, neutropenia, agranulocytosis, anaemia (including macrocytic anaemia), pyloric stenosis, lipoid nephrosis and interstitial nephritis. These indicate a need for caution, especially around renal, hepatic and haematological monitoring, and should be verified against the SmPC.
- **Drug interactions (100 recorded; examples):**
  - **Major:** cidofovir; human botulinum neurotoxin A/B immune globulin.
  - **Moderate:** NSAIDs (ketorolac, ibuprofen, celecoxib, bromfenac); nephrotoxic agents (acyclovir, amphotericin B and its lipid formulations, amikacin, bacitracin, capreomycin, cisplatin); azathioprine; sulfonylureas (acetohexamide, chlorpropamide); anisindione.
  - Many of these relate to additive nephrotoxicity or myelosuppression.
- **Pharmacovigilance literature on 5-ASA:** case reports describe 5-ASA-induced colitis and DRESS syndrome with acute renal failure.

Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or publications, and no plausible mechanism links mesalazine to a CDH3-related genetic disorder of hair and retina. The evidence level is L5.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis, supported by preclinical data (for example, cell or animal models of CDH3 deficiency)
- Mechanism of action data for mesalazine
- Complete SmPC warnings and contraindications, and confirmation of the MHRA licence details and approved indication
- Clinical or case-level evidence in the target population, given that the condition is ultra-rare
- If repurposing is pursued, prioritise predictions with clinical rationale, such as inflammatory joint disease, over this lower-plausibility candidate

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lialda (mesalamine) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3098a080-be86-4265-9818-7fc4beab77b7) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Ulcerative colitis, inflammatory bowel disease, ulcerative proctosigmoiditis (the licence record held no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 59 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

