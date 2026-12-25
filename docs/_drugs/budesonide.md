---
layout: default
title: Budesonide
parent: Model Prediction Only (L5)
nav_order: 113
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Budesonide: predicted new indication Atopic eczema (evidence level L5). Approved use: Crohn's disease, inflammatory bowel disease, asthma, allergic rhinitis"
monitor_inn: "Budesonide"
predicted_indications: ["atopic eczema", "bronchitis", "dermatitis, atopic", "polyp of vocal cord", "polyp of middle ear", "epulis", "fibroepithelial polyp", "uterine polyp", "polyp of frontal sinus", "polyp of external auditory canal"]
---

# Budesonide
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

## Budesonide: From Crohn's Disease and Asthma to Atopic Eczema
{: .text-alpha }

## One-Sentence Summary

Budesonide is a glucocorticoid originally used for Crohn's disease, inflammatory bowel disease, asthma and allergic rhinitis.
The TxGNN model predicts it may be effective for **atopic eczema**, but **no clinical trials** are registered for this indication, and the only directly relevant publication is a **preclinical formulation study**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Crohn's disease, inflammatory bowel disease, asthma, allergic rhinitis (UK licence indication text not available) |
| Predicted New Indication | Atopic eczema |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (79 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 79 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for budesonide: "Budesonide is an anti-inflammatory corticosteroid that exhibits potent glucocorticoid activity and weak mineralocorticoid activity. In standard in vitro and animal models, budesonide has approximately a 200-fold higher affinity for the glucocorticoid receptor and a 1000-fold higher topical anti-inflammatory potency than cortisol (rat croton oil ear edema assay)." ([DailyMed: Budesonide Inhalation Suspension (budesonide) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c52c5382-1400-44b9-95be-a30e1cf706da), label version 2026-06-10; accessed 2026-11-19.) Based on known pharmacology, budesonide is a glucocorticoid with broad anti-inflammatory and immunosuppressive activity. Its efficacy in inflammatory conditions of the gut and airways is established.

Atopic eczema is a Th2-driven inflammatory skin disease. Corticosteroids are a mainstay of treatment for it, so a mechanistic link is plausible. However, the data compiled for this report do not show direct clinical evidence for budesonide in this condition.

Note that the model also lists "dermatitis, atopic", which is the same disease and has been merged into this assessment. The second-ranked prediction, **bronchitis** (score 0.9981, Phase 2 and 4 trials, evidence level L2), has considerably stronger supporting evidence. It may be a more productive repurposing direction and is worth evaluating separately.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for atopic eczema.

---

## Literature Evidence

No randomised or clinical efficacy studies of budesonide in human atopic eczema were found. The most relevant items are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38275852](https://pubmed.ncbi.nlm.nih.gov/38275852/) | 2024 | Preclinical formulation study | Gels | Budesonide-loaded pH-sensitive nanoparticles in hydrogels developed for local therapy of paediatric atopic dermatitis; formulation work only |
| [9496795](https://pubmed.ncbi.nlm.nih.gov/9496795/) | 1998 | Clinical study (safety) | Pediatric Dermatology | Knemometry in 14 children with atopic dermatitis treated with topical budesonide, assessing short-term growth effects |
| [16428071](https://pubmed.ncbi.nlm.nih.gov/16428071/) | 2006 | Laboratory study | Int Immunopharmacol | Budesonide, unlike tacrolimus, affected immune functions of normal human keratinocytes |
| [19571596](https://pubmed.ncbi.nlm.nih.gov/19571596/) | 2009 | Review (safety) | Neuroimmunomodulation | Intranasal corticosteroids and adrenal suppression |
| [14616123](https://pubmed.ncbi.nlm.nih.gov/14616123/) | 2003 | Review | Allergy | Corticosteroid allergy in patients with asthma |
| [33931866](https://pubmed.ncbi.nlm.nih.gov/33931866/) | 2021 | Patch-test study | Contact Dermatitis | Budesonide is a marker for corticosteroid hypersensitivity; allergy trend decreasing |
| [37927648](https://pubmed.ncbi.nlm.nih.gov/37927648/) | 2023 | Case report | Cureus | Steroid-induced angioedema and urticaria in a patient with atopic dermatitis |

Most other retrieved papers concern contact sensitisation, eosinophilic oesophagitis or veterinary dermatology, and do not support efficacy in this indication.

---

<!-- review:begin uk-lt-20261225-budesonide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Budesonide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00463866](https://clinicaltrials.gov/study/NCT00463866) | Local Phase 4 Pan-European SMART Study | Phase 4 | Completed | 8424 | Research Site | 2007-03 – 2008-12 |
| [NCT00479739](https://clinicaltrials.gov/study/NCT00479739) | CONCEPT: A 1-Year Comparison Of A Stable Dose Of SERETIDE® Inhaler With An Adjustable Maintenance Dose Of SYMBICORT® Inhaler. SERETIDE® Inhaler is a T… | Phase 4 | Completed | 700 | GSK Investigational Site | 2002-11 – 2004-07 |
| [NCT00542880](https://clinicaltrials.gov/study/NCT00542880) | Evaluation of Onset of Effect in Patients With Severe Chronic Obstructive Pulmonary Disease (COPD) Treated With Symbicort® Compared to Seretide® | Phase 4 | Completed | 442 | Research Site | 2007-09 – 2008-08 |
| [NCT02972476](https://clinicaltrials.gov/study/NCT02972476) | Microbiome Use to Stratify Use of Inhaled Corticosteroids: MUSIC Trial | Phase 4 | Completed | 158 | NHS Tayside · Blackpool Teaching Hospital NHS Foundation Trust · NHS Lothian and 3 more site(s) | 2016-12 – 2019-07-22 |
| [NCT06334575](https://clinicaltrials.gov/study/NCT06334575) | Molecular Signatures Associated With Response to ICS Treatment in Patients With COPD Stratified by Eosinophil Levels | Phase 4 | Recruiting | 135 | University of Leicester · Imperial College London | 2025-02-12 – 2027-12 |
| [NCT07073950](https://clinicaltrials.gov/study/NCT07073950) | A Study to Investigate the Effect of Budesonide/Glycopyrronium/Formoterol Fumarate Metered Dose Inhaler (BGF MDI) Compared With Placebo MDI on Heart a… | Phase 4 | Recruiting | 56 | Research Site | 2025-11-24 – 2027-05-31 |
| [NCT00379028](https://clinicaltrials.gov/study/NCT00379028) | Airway Clearance Study | Phase 4 | Completed | 54 | Research Site | 2006-09 – 2007-07 |
| [NCT00996697](https://clinicaltrials.gov/study/NCT00996697) | Differential Trough Effects of 'Triple Therapy' on Pulmonary Function in Chronic Obstructive Pulmonary Disease (COPD) | Phase 4 | Completed | 23 | Asthma and Allergy Research Group, Ninewells Hospital and Medical School | 2006-10 – 2008-09 |
| [NCT01186653](https://clinicaltrials.gov/study/NCT01186653) | Effect on Adrenal Function of Budesonide Versus Fluticasone in Chronic Obstructive Pulmonary Disease (COPD) | Phase 4 | Completed | 22 | Respiratory Medicine, Castgle Hill Hospital | 2007-10 – 2010-05 |
| [NCT00661973](https://clinicaltrials.gov/study/NCT00661973) | Inhaled Corticosteroids on Airway Smooth Muscle in Asthma | Phase 4 | Withdrawn | 0 | Asthma lab, Royal Brompton Hospital, Sydney Street | 2008-04 – 2011-03 |
| [NCT01444430](https://clinicaltrials.gov/study/NCT01444430) | A 6 Month Safety Study Comparing Symbicort With Inhaled Corticosteroid Only in Asthmatic Adults and Adolescents | Phase 3 | Completed | 12460 | Research Site | 2011-12 – 2015-10 |
| [NCT02149199](https://clinicaltrials.gov/study/NCT02149199) | A Clinical Study to Evaluate Symbicort Turbuhaler Used 'as Needed' in Adults and Adolescents With Asthma. | Phase 3 | Completed | 3850 | Research Site | 2014-07-07 – 2017-08-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 36 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-budesonide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0302000K0AAAKAK | Budesonide 100micrograms/dose dry powder inhaler | Budesonide |
| 0302000K0AAAZAZ | Budesonide 100micrograms/dose inhaler CFC free | Budesonide |
| 1202010I0AAACAC | Budesonide 100micrograms/dose nasal spray | Budesonide |
| 0105020A0AAAGAG | Budesonide 1mg orodispersible tablets sugar free | Budesonide |
| 0302000K0AAAIAI | Budesonide 1mg/2ml nebuliser liquid unit dose vials | Budesonide |
| 0302000K0AABEBE | Budesonide 1mg/2ml nebuliser suspension unit dose ampoules | Budesonide |
| 0302000K0BEAAAR | Budesonide 200 Cyclocaps | Budesonide |
| 0302000K0AAARAR | Budesonide 200microgram inhalation powder capsules | Budesonide |
| 0302000K0AAAWAW | Budesonide 200micrograms/dose dry pdr inhalation cartridge | Budesonide |
| 0302000K0AAAGAG | Budesonide 200micrograms/dose dry powder inhaler | Budesonide |
| 0302000K0AAADAD | Budesonide 200micrograms/dose inhaler | Budesonide |
| 0302000K0AABABA | Budesonide 200micrograms/dose inhaler CFC free | Budesonide |
| 0105020A0AAABAB | Budesonide 2mg/100ml enema | Budesonide |
| 0105020A0AAACAC | Budesonide 3mg gastro-resistant capsules | Budesonide |
| 0105020A0AAAAAA | Budesonide 3mg gastro-resistant modified-release capsules | Budesonide |
| 0302000K0BEABAS | Budesonide 400 Cyclocaps | Budesonide |
| 0302000K0AAASAS | Budesonide 400microgram inhalation powder capsules | Budesonide |
| 0302000K0AAAHAH | Budesonide 400micrograms/dose dry powder inhaler | Budesonide |
| 0105020A0AAAIAI | Budesonide 4mg suppositories | Budesonide |
| 0105020A0AAAHAH | Budesonide 500microgram orodispersible tablets sugar free | Budesonide |

Showing 20 of 79 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The product is in the BNF gastrointestinal chapter, consistent with its use in inflammatory bowel disease. No topical formulation for atopic eczema appears in the data.

---

<!-- review:begin uk-lf-20261225-budesonide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Budesonide the data hold 79 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 54 |
| BNF chapter | Gastro-Intestinal System | 18 |
| BNF chapter | Ear, Nose and Oropharynx | 7 |
| Single ingredient or combination | Combination product | 53 |
| Single ingredient or combination | Single ingredient | 26 |
| BNF product | Budesonide (Inhalation) | 21 |
| BNF product | Pulmicort | 10 |
| BNF product | Budesonide (Systemic) | 9 |
| BNF product | Symbicort | 5 |
| BNF product | Budenofalk | 4 |
| BNF product | Easyhaler (Budesonide) | 3 |
| BNF product | 16 further value(s) | 27 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 79 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-budesonide-1 -->

## Safety Considerations

**Contraindications (TxGNN model associations, not label text):** The TxGNN model (deep learning) links budesonide with the following conditions. These links may reflect similarities the model learned between related diseases, not biological evidence, and should be checked against the SmPC:
- Cardiovascular and metabolic: hypertension, congestive heart failure, hyperglycaemia
- Hepatobiliary: liver disease, gallbladder disease
- Neurological: epilepsy
- Infection: measles, herpes simplex virus keratitis
- Endocrine: hypopituitarism and related pituitary deficiency disorders, growth hormone deficiency, hypogonadotropic hypogonadism, Kallmann syndrome, Sheehan syndrome
- Metabolic: urea cycle disorders (carbamoyl phosphate synthetase I deficiency, citrullinaemia, hyperargininaemia)

**Drug Interactions:** 100 interactions were identified. Examples:
- **Major:** adalimumab, fosamprenavir
- **Moderate:** zidovudine, isotretinoin, acebutolol, ketorolac, nifedipine, ibuprofen, ethinylestradiol, fluvoxamine, alemtuzumab, aldesleukin
- **Minor:** formoterol, salbutamol

**Topical use concerns from the literature:**
- Growth and bone turnover effects in children treated with topical corticosteroids
- Adrenal suppression
- Contact allergy to corticosteroids, for which budesonide is a recognised marker

Report suspected adverse reactions via the Yellow Card Scheme. Please refer to the SmPC and BNF for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The TxGNN score is very high (0.9996), but the evidence is limited to model prediction, a plausible glucocorticoid mechanism and one preclinical formulation paper. There are no registered clinical trials, and many established topical corticosteroids already exist for atopic eczema.

**To proceed, the following is needed:**
- A systematic search for clinical studies of topical budesonide in atopic eczema, including in children
- Mechanism of action data and UK licence indication text
- Confirmation of an available topical formulation
- A comparison against existing standard topical corticosteroids, with a safety plan covering growth, adrenal suppression and contact allergy
- Consideration of prioritising the **bronchitis** prediction, where Phase 2 and 4 trial data already exist

<!-- review:begin uk-lic-20261124b-budesonide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of an available topical formulation, as the only UK product identified is an oral enteric-coated capsule" Removed or corrected only the premise that the UK data list a single product or dosage form; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in other dosage forms. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-budesonide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Budesonide Inhalation Suspension (budesonide) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c52c5382-1400-44b9-95be-a30e1cf706da) |
| 2026-11-24 | Corrected: "- Confirmation of an available topical formulation, as the only UK product identified is an oral enteric-coated capsule" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 79 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

