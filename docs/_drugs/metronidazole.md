---
layout: default
title: Metronidazole
parent: Model Prediction Only (L5)
nav_order: 409
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Metronidazole"
predicted_indications: ["pneumocystosis", "punctate epithelial keratoconjunctivitis", "ulcerative proctosigmoiditis", "nocardiosis", "postmenopausal atrophic vaginitis", "Cryptococcal meningitis", "papillary conjunctivitis", "myiasis", "cap polyposis", "ulceration of vulva"]
description: "Metronidazole: predicted new indication Pneumocystosis (evidence level L5). In the UK: 50 NHSBSA BNF presentation codes"
---

# Metronidazole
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

## Metronidazole: Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Metronidazole is a nitroimidazole antimicrobial, originally used for anaerobic bacterial infections, giardiasis, bacterial vaginosis and rosacea.
The TxGNN model predicts it may be effective for **pneumocystosis**, but there are **no registered clinical trials** and only **10 publications** (reviews and case reports that mention metronidazole incidentally), so the prediction is **not supported by the available evidence**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (50 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 50 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metronidazole: "Metronidazole, a nitroimidazole, exerts antibacterial effects in an anaerobic environment against most obligate anaerobes. Once metronidazole enters the organism by passive diffusion and activated in the cytoplasm of susceptible anaerobic bacteria, it is reduced; this process includes intra-cellular electron transport donors such as ferredoxin and transfer of an electron to the nitro group of the metronidazole leading to formation of a short-lived nitroso free radical." ([DailyMed: metronidazole prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49360d6f-c8b3-420e-af75-154cf7b05255), label version 2026-11-02; accessed 2026-11-19.) Metronidazole is a nitroimidazole that is generally understood to be activated in anaerobic bacteria and protozoa, which is the basis of its established uses.

The relationship between the original and predicted indications is weak. *Pneumocystis* is a fungus and, as far as the compiled assessment indicates, lacks the nitroreductase activation pathway on which metronidazole depends. The high TxGNN score therefore does not appear to be supported by a plausible mechanism. The retrieved literature consists of general antiparasitic reviews and HIV opportunistic infection papers that mention metronidazole only incidentally. The standard treatment for *Pneumocystis* pneumonia cited in these papers is trimethoprim-sulfamethoxazole, not metronidazole.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1545596](https://pubmed.ncbi.nlm.nih.gov/1545596/) | 1992 | Review | Mayo Clin Proc | General review of antiparasitic agents; no evidence of metronidazole activity against *Pneumocystis* |
| [7355683](https://pubmed.ncbi.nlm.nih.gov/7355683/) | 1980 | Review | Am Fam Physician | Lists metronidazole for amoebiasis and trichomoniasis; trimethoprim-sulfamethoxazole is the drug of choice for pneumocystis pneumonia |
| [1782741](https://pubmed.ncbi.nlm.nih.gov/1782741/) | 1991 | Review | Clin Pharmacokinet | Pharmacokinetic basis of antiprotozoal therapy; no *Pneumocystis* efficacy data for metronidazole |
| [2996829](https://pubmed.ncbi.nlm.nih.gov/2996829/) | 1985 | Review | Clin Pharm | Treatment of infectious complications of AIDS; *Pneumocystis* pneumonia discussed as the most common complication |
| [26518395](https://pubmed.ncbi.nlm.nih.gov/26518395/) | 2015 | Review | Top Antivir Med | HIV-related opportunistic infections; no evidence for metronidazole in pneumocystosis |
| [6771863](https://pubmed.ncbi.nlm.nih.gov/6771863/) | 1980 | Review | Rev Infect Dis | Critique of antimicrobial prophylaxis trials; not specific to pneumocystosis |
| [6282154](https://pubmed.ncbi.nlm.nih.gov/6282154/) | 1982 | Case report | Am Rev Respir Dis | *Pneumocystis* and CMV pneumonia in a patient previously given metronidazole and tetracycline for diarrhoea; metronidazole was not a treatment for the pneumonia |
| [2338506](https://pubmed.ncbi.nlm.nih.gov/2338506/) | 1990 | Case report | Kansenshogaku Zasshi | Two AIDS patients; metronidazole used for amoebic dysentery, not for pneumocystosis |
| [16496064](https://pubmed.ncbi.nlm.nih.gov/16496064/) | 2005 | Case report | J Formos Med Assoc | Colon perforation in an AIDS patient with amoebic colitis and CMV; unrelated to pneumocystosis |
| [42178576](https://pubmed.ncbi.nlm.nih.gov/42178576/) | 2026 | Case report | J Med Case Rep | Cerebellar abscess in sarcoidosis; unrelated to pneumocystosis |

---

<!-- review:begin uk-lt-20261225-metronidazole-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Metronidazole as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01506986](https://clinicaltrials.gov/study/NCT01506986) | Helicobacter Eradication Aspirin Trial | Phase 4 | Completed | 30024 | Queen's University · University of Birmingham · Durham University and 3 more site(s) | 2012-03 – 2022-03-16 |
| [NCT04161599](https://clinicaltrials.gov/study/NCT04161599) | Preoperative Oral Antibiotics With vs Without Mechanical Bowel Preparation to Reduce Surgical Site Infections Following Colonic Resection: an Internat… | Phase 4 | Unknown | 968 | Royal Marsden Hospital, Imperial College of London | 2022-03-01 – 2024-07 |
| [NCT00230971](https://clinicaltrials.gov/study/NCT00230971) | Study Comparing Tigecycline Versus Ceftriaxone Sodium Plus Metronidazole in Complicated Intra-abdominal Infection (cIAI) | Phase 4 | Completed | 473 | Stockport · Birmingham · Wigan | 2005-10 – 2008-09 |
| [NCT02018094](https://clinicaltrials.gov/study/NCT02018094) | The Amputation Surgical Site Infection Trial (ASSIT) | Phase 4 | Completed | 160 | Hull Royal Infirmary | 2013-10-08 – 2017-01-02 |
| [NCT01493947](https://clinicaltrials.gov/study/NCT01493947) | CD5024 1% [Ivermectin 1%] Cream Versus Metronidazole 0.75% Cream in Papulopustular Rosacea (PPR) Study | Phase 3 | Completed | 962 | Galderma Investigational Site | 2012-04 – 2013-12 |
| [NCT02236156](https://clinicaltrials.gov/study/NCT02236156) | Efficacy and Safety Study of SPL7013 Gel to Prevent the Recurrence of Bacterial Vaginosis (BV) | Phase 3 | Completed | 637 | Sites Various | 2014-10-03 – 2016-10-04 |
| [NCT00669955](https://clinicaltrials.gov/study/NCT00669955) | Efficacy and Safety of Quadruple Therapy in Eradication of H. Pylori: A Comparison to Triple Therapy | Phase 3 | Completed | 440 | Dr. I. Orpen | 2008-06 – 2009-08 |
| [NCT00509639](https://clinicaltrials.gov/study/NCT00509639) | Evaluation of Topical 10% Metronidazole Ointment for the Treatment of Active Perianal Crohn's Disease | Phase 3 | Completed | 74 | Derby City General Hospital · Leicester General Hospital · Monklands Hospital and 7 more site(s) | 2005-05 – 2008-02 |
| [NCT00774722](https://clinicaltrials.gov/study/NCT00774722) | A Randomised Controlled Trial of the Use of Topical Metronidazole (10%) to Reduce Pain After Haemorrhoidectomy | Phase 2/3 | Completed | 59 | Royal Sussex County Hospital, Eastern Road, · St Marks Hospital · North Middlesex University Hospital and 2 more site(s) | 2006-09 – 2008-03 |
| [NCT00003151](https://clinicaltrials.gov/study/NCT00003151) | Antibiotic Therapy in Treating Patients With Low Grade Gastric Lymphoma | Phase 2 | Completed | 96 | Royal United Hospital · University Birmingham N.H.S. Trust · Royal Free Hospital and 19 more site(s) | 1997-09 |
| [NCT01279252](https://clinicaltrials.gov/study/NCT01279252) | CLL Empirical Antibiotic Regimen | Phase 2 | Completed | 71 | King's College Hospital NHS Foundation Trust | 2011-07 – 2016-03 |
| [NCT06126731](https://clinicaltrials.gov/study/NCT06126731) | Combination Study of Antibiotics With Enzalutamide (PROMIZE) | Phase 1/2 | Recruiting | 39 | The Royal Marsden NHS Foundation Trust | 2023-11-02 – 2027-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 15 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-metronidazole-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1310012K0AAAXAX | Metronidazole 0.75% cream | Metronidazole |
| 1310012K0AAARAR | Metronidazole 0.75% gel | Metronidazole |
| 0702020X0AAAAAA | Metronidazole 0.75% vaginal gel | Metronidazole |
| 1310012K0AAAQAQ | Metronidazole 0.8% gel | Metronidazole |
| 1310012K0AABHBH | Metronidazole 0.85% gel | Metronidazole |
| 1310012K0AABJBJ | Metronidazole 1% cream | Metronidazole |
| 1310012K0AABIBI | Metronidazole 10% ointment | Metronidazole |
| 0501110C0AAADAD | Metronidazole 100mg/20ml solution for infusion ampoules | Metronidazole |
| 0501110C0AABLBL | Metronidazole 100mg/5ml oral liquid | Metronidazole |
| 0501110C0AABTBT | Metronidazole 100mg/5ml oral suspension | Metronidazole |
| 0501110C0AAAHAH | Metronidazole 1g suppositories | Metronidazole |
| 1310012K0AAAEAE | Metronidazole 2% cream | Metronidazole |
| 0501110C0AABJBJ | Metronidazole 200mg suppositories | Metronidazole |
| 0501110C0AAAIAI | Metronidazole 200mg tablets | Metronidazole |
| 0501110C0AABQBQ | Metronidazole 200mg/5ml oral solution | Metronidazole |
| 0501110C0AAAEAE | Metronidazole 200mg/5ml oral suspension | Metronidazole |
| 1203020J0AAAAAA | Metronidazole 25% oromucosal gel sugar free | Metronidazole |
| 0501110C0AAAJAJ | Metronidazole 400mg tablets | Metronidazole |
| 0501110C0AAAGAG | Metronidazole 500mg suppositories | Metronidazole |
| 0501110C0AABHBH | Metronidazole 500mg tablets | Metronidazole |

Showing 20 of 50 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register before being relied on. Indication text and NICE or BNF classification details are not available here.

<!-- review:begin uk-lic-20261106-metronidazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation record is available, and it is currently valid. The identifier does not follow the usual MHRA "PL" format, so it should be verified against the MHRA register before being relied on." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-metronidazole-1 -->

---

<!-- review:begin uk-lf-20261225-metronidazole-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Metronidazole the data hold 50 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 28 |
| BNF chapter | Skin | 18 |
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 2 |
| BNF chapter | Ear, Nose and Oropharynx | 2 |
| Single ingredient or combination | Single ingredient | 25 |
| Single ingredient or combination | Combination product | 25 |
| BNF product | Metronidazole (Systemic) | 17 |
| BNF product | Metronidazole (Topical) | 7 |
| BNF product | Flagyl | 7 |
| BNF product | Metrolyl | 2 |
| BNF product | Rozex | 2 |
| BNF product | Metronidazole (Vaginal) | 1 |
| BNF product | 14 further value(s) | 14 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 50 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-metronidazole-1 -->

## Safety Considerations

**Contraindication signals from the knowledge graph** (these are drug-disease associations, not label text): liver failure and liver disease, epilepsy and brain disease, kidney disease, haematological disease (including neutropenia, agranulocytosis and leukopenia), blood coagulation disease, peripheral neuropathy and peripheral nervous system disease, optic nerve and visual pathway disease, non-infectious meningitis, diabetes mellitus and diabetic ketoacidosis, congestive heart failure, gallbladder disease, gout, dermatitis, substance abuse/dependence and pyoureter.

**Drug Interactions** (100 interactions recorded; selected examples):
- **Major:** Ethanol (avoid alcohol during and after treatment)
- **Moderate:** Paclitaxel, adalimumab, trastuzumab emtansine, ethinylestradiol, estradiol, butalbital, amobarbital, amiodarone, celecoxib, loperamide
- **Minor:** Abiraterone, tramadol, famotidine, salbutamol, alfuzosin, amisulpride, amitriptyline, anagrelide, propofol

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Other Predicted Indications Reviewed

For context, the other top-ranked predictions have similarly limited support:

| Rank | Predicted Indication | Evidence Level | Assessment |
|---|---|---|---|
| 2 | Punctate epithelial keratoconjunctivitis | L5 | Prediction only; no data |
| 3 | Ulcerative proctosigmoiditis | L5 | Biologically plausible (gut microbiota) but only general IBD reviews |
| 4 | Nocardiosis | L5 | No established activity; first-line is trimethoprim-sulfamethoxazole |
| 5 | Postmenopausal atrophic vaginitis | L5 | Oestrogen-deficiency condition; retrieved paper does not test metronidazole |
| 6 | Cryptococcal meningitis | L5 | Fungal; no antifungal mechanism |
| 7 | Papillary conjunctivitis | L5 | Prediction only; no data |
| 8 | Myiasis | L4 | Adjunct in wound care only; ivermectin is effective treatment |
| 9 | Cap polyposis | L4 | Case reports and one hypothesis paper; no controlled data |
| 10 | Ulceration of vulva | L5 | Indirect evidence (vulvar Crohn's, cutaneous amoebiasis) |

Cap polyposis and vulvar ulceration have the most substantive, though still low-grade, supporting literature and may merit a closer look as research questions.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, pneumocystosis, has no clinical trials, no plausible mechanism and no literature showing efficacy, so it rests on the model score alone (L5). Established therapy for this condition is trimethoprim-sulfamethoxazole.

**To proceed, the following is needed:**
- Mechanism of action data to test whether any plausible link to *Pneumocystis* exists
- Preclinical or in vitro evidence of activity against *Pneumocystis*
- Complete UK licence details (indication text, dosage form, verified authorisation number) and SmPC warnings and contraindications
- If the programme is to be redirected, a structured review of cap polyposis and vulvar ulceration, where the existing literature is more relevant

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation record is available, and it is currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: metronidazole prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49360d6f-c8b3-420e-af75-154cf7b05255) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 50 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

