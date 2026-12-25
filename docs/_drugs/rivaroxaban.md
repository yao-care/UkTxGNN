---
layout: default
title: Rivaroxaban
parent: Model Prediction Only (L5)
nav_order: 548
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Rivaroxaban: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: Not stated in the UK BNF prescribing code data compiled for this report (the product…"
monitor_inn: "Rivaroxaban"
predicted_indications: ["rheumatoid arthritis", "gout", "HIV infectious disease", "brachydactyly-syndactyly syndrome"]
---

# Rivaroxaban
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

## Rivaroxaban: From Venous Thromboembolism Prophylaxis and Treatment to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Rivaroxaban is an oral direct Factor Xa inhibitor (anticoagulant). The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but this rests on the model score alone: **no clinical trials** and only **4 publications**, none of which tests rivaroxaban as a treatment for the condition, were found.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the UK BNF prescribing code data compiled for this report (the product is a 20 mg tablet, an anticoagulant) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (16 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 16 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-rivaroxaban-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not stated in the licence data compiled for this report (the product is a 20 mg tablet, an anticoagulant)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-rivaroxaban-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for rivaroxaban: "XARELTO is a selective inhibitor of FXa. It does not require a cofactor (such as Anti-thrombin III) for activity. Rivaroxaban inhibits free FXa and prothrombinase activity. Rivaroxaban has no direct effect on platelet aggregation, but indirectly inhibits platelet aggregation induced by thrombin." ([DailyMed: Xarelto (rivaroxaban) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10db92f9-2300-4a80-836b-673e1ae91610), label version 2026-09-10; accessed 2026-11-19.) Rivaroxaban is known to be a direct Factor Xa inhibitor used for anticoagulation, and this is the basis for the discussion below.

The link to rheumatoid arthritis (RA) is indirect. RA involves chronic inflammation with a prothrombotic state, and thrombin generation is altered in autoimmune disease (PMID 34175144). This could support a role in thromboprophylaxis for RA patients. It does not support disease-modifying activity. The very high TxGNN score is not backed by any clinical trial of rivaroxaban in RA.

Other predicted indications (gout, HIV infectious disease, sclerosing cholangitis, systemic mastocytosis and several rare syndromes) have even weaker support. Their evidence is either absent or concerns anticoagulation in patients who already have the condition, or drug interactions, rather than treatment of the condition itself.

## Clinical Trial Evidence

Currently no related clinical trials registered for rheumatoid arthritis.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33141212](https://pubmed.ncbi.nlm.nih.gov/33141212/) | 2020 | Review | JAMA | Review of lower extremity venous thromboembolism; DVT incidence is 88 to 112 per 100,000 person-years and rises with age. Not specific to RA. |
| [34175144](https://pubmed.ncbi.nlm.nih.gov/34175144/) | 2021 | Review | La Revue de medecine interne | Thrombin generation assay can assess hypercoagulability in autoimmune disease. Supports a thrombotic-risk rationale only. |
| [29621248](https://pubmed.ncbi.nlm.nih.gov/29621248/) | 2018 | Cohort | PloS one | Adherence to rivaroxaban versus apixaban in non-valvular atrial fibrillation. Not relevant to RA treatment. |
| [41918541](https://pubmed.ncbi.nlm.nih.gov/41918541/) | 2026 | Case report | Cureus | Embolic events despite anticoagulation in an 88-year-old woman with chronic kidney disease taking steroids for RA. Anecdotal. |

<!-- review:begin uk-lt-20261225-rivaroxaban-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Rivaroxaban as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT05735639](https://clinicaltrials.gov/study/NCT05735639) | THRomboprophylaxis in Individuals Undergoing Superficial endoVEnous Treatment (THRIVE) | Phase 4 | Recruiting | 3175 | Imperial College Hospital NHS Foundation Trust | 2024-01-22 – 2027-12-31 |
| [NCT03775746](https://clinicaltrials.gov/study/NCT03775746) | Can Very Low Dose Rivaroxaban in Addition to Dual Antiplatelet Therapy (DAPT) Improve Thrombotic Status in Acute Coronray Syndrome (ACS) ACS | Phase 4 | Unknown | 150 | East and North Hertfordshire NHS Trust | 2019-01-08 – 2021-12 |
| [NCT04990791](https://clinicaltrials.gov/study/NCT04990791) | WILL lOWer Dose Aspirin be Better With Rivaroxaban in Patients With Chronic Coronary Syndromes? | Phase 4 | Completed | 48 | Sheffield Teaching Hospitals NHS Foundation Trust | 2021-08-26 – 2023-12-01 |
| [NCT01776424](https://clinicaltrials.gov/study/NCT01776424) | Rivaroxaban for the Prevention of Major Cardiovascular Events in Coronary or Peripheral Artery Disease | Phase 3 | Completed | 27395 | Belfast · Londonderry Co. Londonderry · Basildon and 11 more site(s) | 2013-02-28 – 2021-06-15 |
| [NCT00809965](https://clinicaltrials.gov/study/NCT00809965) | An Efficacy and Safety Study for Rivaroxaban in Patients With Acute Coronary Syndrome | Phase 3 | Completed | 15526 | Birmingham · Blackpool · Bristol and 15 more site(s) | 2008-11 – 2011-09 |
| [NCT00403767](https://clinicaltrials.gov/study/NCT00403767) | An Efficacy and Safety Study of Rivaroxaban With Warfarin for the Prevention of Stroke and Non-Central Nervous System Systemic Embolism in Patients Wi… | Phase 3 | Completed | 14269 | Aberdeen · Belfast · Birmingham and 22 more site(s) | 2006-12 – 2010-09 |
| [NCT02111564](https://clinicaltrials.gov/study/NCT02111564) | A Study of Rivaroxaban (JNJ-39039039) on the Venous Thromboembolic Risk in Post-Hospital Discharge Patients | Phase 3 | Completed | 12024 | Angus · Cardiff · Craigavon and 5 more site(s) | 2014-01-07 – 2018-05-03 |
| [NCT06370273](https://clinicaltrials.gov/study/NCT06370273) | Thromboprophylaxis in Lower Limb Immobilisation | Phase 3 | Recruiting | 10044 | Epsom and St Helier University Hospitals NHS Trust · Hull Teaching Hospitals NHS Trust · Barts Health NHS Trust and 2 more site(s) | 2024-11-12 – 2028-08-31 |
| [NCT00571649](https://clinicaltrials.gov/study/NCT00571649) | Venous Thromboembolic Event (VTE) Prophylaxis in Medically Ill Patients | Phase 3 | Completed | 8101 | Middlesbrough · Dumfries · London and 6 more site(s) | 2007-12 – 2010-11 |
| [NCT02313909](https://clinicaltrials.gov/study/NCT02313909) | Rivaroxaban Versus Aspirin in Secondary Prevention of Stroke and Prevention of Systemic Embolism in Patients With Recent Embolic Stroke of Undetermine… | Phase 3 | Terminated | 7213 | High Wycombe · Milton Keynes · Cambridge and 27 more site(s) | 2014-12-23 – 2018-02-15 |
| [NCT07318610](https://clinicaltrials.gov/study/NCT07318610) | Reducing Adverse Vascular Outcomes With Factor XI Inhibition in Adult Participants With Peripheral Artery Disease | Phase 3 | Recruiting | 7050 | Manchester Royal Infirmary · Doncaster and Bassetlaw Teaching Hospitals NHS Foundation Trust · Leeds Vascular Institute and 2 more site(s) | 2026-07-10 – 2029-11-16 |
| [NCT02504216](https://clinicaltrials.gov/study/NCT02504216) | Efficacy and Safety of Rivaroxaban in Reducing the Risk of Major Thrombotic Vascular Events in Subjects With Symptomatic Peripheral Artery Disease Und… | Phase 3 | Completed | 6564 | Carlisle · Hull · Harrow and 10 more site(s) | 2015-08-18 – 2020-01-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 39 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-rivaroxaban-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0208020Y0AAAIAI | Rivaroxaban 10mg capsules | Rivaroxaban |
| 0208020Y0AAAAAA | Rivaroxaban 10mg tablets | Rivaroxaban |
| 0208020Y0AAAGAG | Rivaroxaban 15mg capsules | Rivaroxaban |
| 0208020Y0AAABAB | Rivaroxaban 15mg tablets | Rivaroxaban |
| 0208020Y0AAAEAE | Rivaroxaban 15mg tablets and Rivaroxaban 20mg tablets | Rivaroxaban |
| 0208020Y0AAAFAF | Rivaroxaban 1mg/ml granules for oral suspension sugar free | Rivaroxaban |
| 0208020Y0AAADAD | Rivaroxaban 2.5mg tablets | Rivaroxaban |
| 0208020Y0AAAHAH | Rivaroxaban 20mg capsules | Rivaroxaban |
| 0208020Y0AAACAC | Rivaroxaban 20mg tablets | Rivaroxaban |
| 0208020Y0AAAJAJ | Rivaroxaban 5mg/ml oral suspension sugar free | Rivaroxaban |
| 0208020Y0BBAAAA | Xarelto 10mg tablets | Rivaroxaban |
| 0208020Y0BBABAB | Xarelto 15mg tablets | Rivaroxaban |
| 0208020Y0BBAEAE | Xarelto 15mg/20mg treatment initiation pack | Rivaroxaban |
| 0208020Y0BBAFAF | Xarelto 1mg/ml granules for oral suspension | Rivaroxaban |
| 0208020Y0BBADAD | Xarelto 2.5mg tablets | Rivaroxaban |
| 0208020Y0BBACAC | Xarelto 20mg tablets | Rivaroxaban |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-rivaroxaban-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Rivaroxaban the data hold 16 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 16 |
| Single ingredient or combination | Single ingredient | 10 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Rivaroxaban | 10 |
| BNF product | Xarelto | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 16 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-rivaroxaban-1 -->

## Safety Considerations

- **Conditions flagged in the knowledge graph (not label text):** liver failure, kidney disease, pyoureter, liver disease, gallbladder disease and blood coagulation disease. These come from drug-disease contraindication links in the TxGNN knowledge graph and must be checked against the SmPC.
- **Drug Interactions:** 100 interactions were identified in total, and 20 are listed in the data compiled for this report. Major interactions include:
  - Acetylsalicylic acid
  - Cobicistat
  - Deferasirox
  - Ibritumomab tiuxetan
  - Tositumomab (I-131)

  Moderate interactions include aprepitant, dexamethasone, cimetidine, clarithromycin, eliglustat, miconazole, clotrimazole, dexfenfluramine, fenfluramine, rolapitant, sibutramine, troglitazone, iodide I-131, iodide I-123 and sugammadex.
- RA patients commonly take NSAIDs, aspirin and corticosteroids. The interactions with aspirin and dexamethasone are therefore directly relevant to this population, particularly for bleeding risk.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. No trials exist, and the available literature supports at most a thromboprophylaxis rationale rather than any effect on RA itself. RA patients often take drugs that interact with rivaroxaban.

<!-- review:begin uk-lic-20261106-rivaroxaban-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The licence data are also incomplete, and RA patients often take drugs that interact with rivaroxaban." Removed: it said licence data still had to be fetched from the MHRA or that licence records were incomplete; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which does not contain MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-rivaroxaban-1 -->

**To proceed, the following is needed:**
- Licence details for the UK products (PL number, dosage form, approved indications) and the SmPC warnings and contraindications
- Mechanism of action data
- Preclinical or clinical evidence that Factor Xa inhibition affects RA disease activity, or a clearly defined thromboprophylaxis question in RA
- A bleeding and drug-interaction risk assessment for RA patients taking NSAIDs, aspirin or corticosteroids

<!-- review:begin uk-lic-20261124c-rivaroxaban-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence details for the UK product (PL number, dosage form, approved indications) and the SmPC warnings and contraindications" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-rivaroxaban-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The licence data are also incomplete, and" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xarelto (rivaroxaban) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10db92f9-2300-4a80-836b-673e1ae91610) |
| 2026-11-24 | Corrected: "Licence details for the UK product (PL number, dosage form, approved indications) and the SmPC warnings and contraindications" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not stated in the licence data compiled for this report (the product is a 20 mg tablet, an anticoagulant) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not stated in the licence data compiled for this report" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 16 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

