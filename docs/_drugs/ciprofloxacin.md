---
layout: default
title: Ciprofloxacin
parent: Model Prediction Only (L5)
nav_order: 173
drugbank_id: DB00537
evidence_level: L5
indication_count: 9
monitor_inn: "Ciprofloxacin"
predicted_indications: ["diffuse scleroderma", "hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia", "blood group incompatibility", "premalignant hematological system disease", "punctate epithelial keratoconjunctivitis", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy"]
last_modified_at: 2026-11-24
description: "Ciprofloxacin: predicted new indication diffuse scleroderma (evidence level L5). In the UK: 50 NHSBSA BNF presentation codes"
---

# Ciprofloxacin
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

## Ciprofloxacin: Fluoroquinolone DNA gyrase and topoisomerase IV inhibitor → diffuse scleroderma
{: .text-alpha }

## One-Sentence Summary

Ciprofloxacin is a fluoroquinolone antibiotic listed in the UK BNF prescribing codes in several forms, including oral tablets and eye drops.
The TxGNN model predicts it may be effective for **diffuse scleroderma**, but there are **no registered clinical trials** and only **2 publications** that touch on this direction, so the evidence is very limited.

<!-- review:begin uk-lic-20261124b-ciprofloxacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Ciprofloxacin is a fluoroquinolone antibiotic that is marketed in the United Kingdom as an oral tablet and as eye drops." Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-ciprofloxacin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | diffuse scleroderma |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (50 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 50 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for ciprofloxacin: "Ciprofloxacin is a member of the fluoroquinolone class of antibacterial agents. […] The bactericidal action of ciprofloxacin results from inhibition of the enzymes topoisomerase II (DNA gyrase) and topoisomerase IV (both Type II topoisomerases), which are required for bacterial DNA replication, transcription, repair, and recombination." ([DailyMed: Ciprofloxacin In Dextrose (ciprofloxacin) prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cbbbf939-3219-4515-a48e-ca264daa4d07), label version 2025-11-04; accessed 2026-11-19.) Ciprofloxacin belongs to the fluoroquinolone class, which is generally understood to inhibit bacterial DNA gyrase and topoisomerase IV. That is an antibacterial mechanism, and it does not directly explain an effect on scleroderma.

Two indirect links are suggested in the literature:

- A small study proposed that oral ciprofloxacin may have an antifibrotic effect on the skin of people with scleroderma. The mechanism is not established, and the abstract available to us does not report results.
- In systemic sclerosis, small bowel bacterial overgrowth can cause diarrhoea and malabsorption. An antibacterial agent may plausibly help these gut symptoms, which is a symptomatic effect rather than a treatment of the underlying disease.

Neither study directly demonstrates that ciprofloxacin treats diffuse scleroderma, so the prediction remains a hypothesis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

<!-- review:begin uk-lic-20261106-ciprofloxacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid and are single-ingredient products." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ciprofloxacin-1 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20507401](https://pubmed.ncbi.nlm.nih.gov/20507401/) | 2010 | Controlled, double-blind randomised trial reported (exploratory antifibrotic skin study) | The Journal of Dermatology | Assessed whether oral ciprofloxacin reduces scleroderma severity through an antifibrotic effect on the skin; outcome data are not shown in the available abstract |
| [7728404](https://pubmed.ncbi.nlm.nih.gov/7728404/) | 1995 | Observational | British Journal of Rheumatology | 24 systemic sclerosis patients with malabsorption symptoms investigated for small bowel bacterial overgrowth, including treatment outcome; 6 had the diffuse form |

<!-- review:begin uk-lt-20261225-ciprofloxacin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ciprofloxacin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00367913](https://clinicaltrials.gov/study/NCT00367913) | Clarithromycin v Ciprofloxacin Added to Rifampicin + Ethambutol, for Opportunist Mycobacterial Pulmonary Disease | Phase 4 | Completed | 400 | Llandough Hospital | 1995-03 – 2004-09 |
| [NCT02790138](https://clinicaltrials.gov/study/NCT02790138) | A Study to Evaluate the Efficacy and Safety of Vedolizumab in the Treatment of Chronic Pouchitis | Phase 4 | Completed | 102 | St. Mark's Hospital · Royal London Hospital · John Radcliffe Hospital | 2016-10-12 – 2021-02-02 |
| [NCT01764841](https://clinicaltrials.gov/study/NCT01764841) | Ciprofloxacin Dry Powder for Inhalation in Non-cystic Fibrosis Bronchiectasis (Non-CF BE) | Phase 3 | Completed | 416 | Cambridge · Exeter · Plymouth and 8 more site(s) | 2013-05-02 – 2016-03-09 |
| [NCT00445497](https://clinicaltrials.gov/study/NCT00445497) | Early Hospital Discharge or Standard Inpatient Care in Cancer Patients Receiving Antibiotics for Febrile Neutropenia | Phase 3 | Unknown | 400 | Gloucestershire Oncology Centre at Cheltenham General Hospital · Princess Royal Hospital at Hull and East Yorkshire NHS Trust · Leicester Royal Infirmary and 7 more site(s) | 2007-07 |
| [NCT02104245](https://clinicaltrials.gov/study/NCT02104245) | Phase 3 Study With Ciprofloxacin Dispersion for Inhalation in Non-CF Bronchiectasis (ORBIT-4) | Phase 3 | Completed | 304 | Stockton-on-Trees · Wigan · Cambridge and 9 more site(s) | 2014-05-28 – 2016-10 |
| [NCT01515007](https://clinicaltrials.gov/study/NCT01515007) | Phase 3 Study With Ciprofloxacin Dispersion for Inhalation in Non-CF Bronchiectasis (ORBIT-3) | Phase 3 | Completed | 278 | Glasgow · Birmingham · Bradford and 10 more site(s) | 2014-03-31 – 2016-10 |
| [NCT02300220](https://clinicaltrials.gov/study/NCT02300220) | Targeted Retreatment of COPD Exacerbations | Phase 3 | Completed | 144 | Aintree University Hospital NHS Foundation Trust · St Georges University Hospitals NHS Foundation Trust · Royal Brompton and Harefield Hospital NHS Foundation Trust and 1 more site(s) | 2014-05-05 – 2019-01-22 |
| [NCT00645788](https://clinicaltrials.gov/study/NCT00645788) | Study to Evaluate the Safety and Efficacy of Ciprofloxacin (Inhaled) in Patients With Cystic Fibrosis | Phase 2 | Completed | 288 | Cambridge · Southampton · Belfast and 1 more site(s) | 2008-05 – 2011-01 |
| [NCT00930982](https://clinicaltrials.gov/study/NCT00930982) | Evaluation of Cipro Inhale in Patients With Non-cystic Fibrosis Bronchiectasis | Phase 2 | Completed | 124 | Bristol · Cambridge · Liverpool and 4 more site(s) | 2009-06 – 2010-09 |
| [NCT00889967](https://clinicaltrials.gov/study/NCT00889967) | Safety and Efficacy Study of Ciprofloxacin for Inhalation in Patients With Non-Cystic Fibrosis Bronchiectasis "ORBIT-1" | Phase 2 | Completed | 95 | "Ground Floor, Tower Block, Lisburn Road · "1st Floor, Nuffield House, B15 2TH · "Duckworth Lane, and 9 more site(s) | 2010-02 – 2011-06 |
| [NCT01279252](https://clinicaltrials.gov/study/NCT01279252) | CLL Empirical Antibiotic Regimen | Phase 2 | Completed | 71 | King's College Hospital NHS Foundation Trust | 2011-07 – 2016-03 |
| [NCT01783106](https://clinicaltrials.gov/study/NCT01783106) | Antibiotics and Hydroxychloroquine in Crohn's | Phase 2 | Completed | 59 | Royal Liverpool and Broadgreen Unversity Hospitals Trust | 2014-02-01 – 2019-09-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 17 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ciprofloxacin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1103010B0AAAEAE | Ciprofloxacin 0.2% eye drops preservative free | Ciprofloxacin |
| 1201010ACAAAAAA | Ciprofloxacin 0.3% ear drops | Ciprofloxacin |
| 1103010B0AAAAAA | Ciprofloxacin 0.3% eye drops | Ciprofloxacin |
| 0501120L0AAAGAG | Ciprofloxacin 100mg tablets | Ciprofloxacin |
| 0501120L0AAABAB | Ciprofloxacin 100mg/50ml solution for infusion bottles | Ciprofloxacin |
| 0501120L0AABQBQ | Ciprofloxacin 100mg/50ml solution for infusion vials | Ciprofloxacin |
| 0501120L0AAAPAP | Ciprofloxacin 100mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AAATAT | Ciprofloxacin 125mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AABIBI | Ciprofloxacin 150mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AABJBJ | Ciprofloxacin 165mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AAAXAX | Ciprofloxacin 170mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AABCBC | Ciprofloxacin 175mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AABEBE | Ciprofloxacin 200mg/100ml infusion bags | Ciprofloxacin |
| 0501120L0AAADAD | Ciprofloxacin 200mg/100ml solution for infusion bottles | Ciprofloxacin |
| 0501120L0AABRBR | Ciprofloxacin 200mg/100ml solution for infusion vials | Ciprofloxacin |
| 0501120L0AABKBK | Ciprofloxacin 20mg/5ml oral suspension | Ciprofloxacin |
| 0501120L0AAAAAA | Ciprofloxacin 250mg tablets | Ciprofloxacin |
| 0501120L0AABGBG | Ciprofloxacin 250mg/5ml oral suspension | Ciprofloxacin |
| 1201010ACAAABAB | Ciprofloxacin 2mg/ml ear dps 0.25ml ud preservative free | Ciprofloxacin |
| 0501120L0AABBBB | Ciprofloxacin 375mg/5ml oral suspension | Ciprofloxacin |

Showing 20 of 50 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-ciprofloxacin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ciprofloxacin the data hold 50 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 38 |
| BNF chapter | Ear, Nose and Oropharynx | 7 |
| BNF chapter | Eye | 5 |
| Single ingredient or combination | Single ingredient | 33 |
| Single ingredient or combination | Combination product | 17 |
| BNF product | Ciprofloxacin (Systemic) | 28 |
| BNF product | Ciproxin | 10 |
| BNF product | Ciprofloxacin (Eye) | 3 |
| BNF product | Ciprofloxacin (Ear) | 2 |
| BNF product | Ciloxan | 2 |
| BNF product | Cetraxal (Ear) | 1 |
| BNF product | 4 further value(s) | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 50 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ciprofloxacin-1 -->

## Safety Considerations

- **Conditions of concern recorded for ciprofloxacin**: long QT syndrome (including familial), torsades de pointes, epilepsy, kidney disease, potassium deficiency, tendinitis and other tendon disorders (including Achilles bursitis, heel spur, periarthritis), peripheral neuropathy and other peripheral nervous system disease, myasthenia gravis and other neuromuscular junction disease, *Clostridium difficile* colitis, and necrotising enterocolitis in neonates. These come from database relations rather than label text, so check them against the SmPC.
- **Drug Interactions**: 100 interactions were identified; the examples listed below are only part of the list.
  - Major: corticosteroids (hydrocortisone, triamcinolone, dexamethasone, betamethasone) and bupropion.
  - Moderate: antidiabetic drugs (metformin, pioglitazone, acarbose, alogliptin, albiglutide), famotidine, loperamide, alosetron, aprepitant, acetylsalicylic acid, balsalazide, bisacodyl, calcium phosphate, budesonide.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No cited study directly shows that ciprofloxacin is effective for diffuse scleroderma, so the evidence level is L5 on model prediction alone. The related reports are small or indirect, and the safety profile includes tendon, neuropathy and QT-related concerns that matter in a chronic autoimmune population.

**To proceed, the following is needed:**
- Published outcome data from the 2010 antifibrotic study, with critical appraisal of its design and results
- Mechanism of action data and a biological rationale for antifibrotic activity
- A registered, adequately powered randomised trial specifically in diffuse scleroderma
- Safety assessment for long-term or repeated fluoroquinolone use in scleroderma, including tendon, neurological and cardiac risks
- Local licence indication text and SmPC warnings to complete the regulatory picture

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid and are single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ciprofloxacin In Dextrose (ciprofloxacin) prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cbbbf939-3219-4515-a48e-ca264daa4d07) |
| 2026-11-24 | Corrected: "Ciprofloxacin is a fluoroquinolone antibiotic that is marketed in the United Kingdom as an oral tablet and as eye drops." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 50 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

