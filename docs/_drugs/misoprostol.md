---
layout: default
title: Misoprostol
parent: Model Prediction Only (L5)
nav_order: 420
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Misoprostol: predicted new indication amenorrhea (disease) (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Misoprostol"
predicted_indications: ["amenorrhea (disease)", "atypical coarctation of aorta"]
---

# Misoprostol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Misoprostol: From an Unspecified Original Indication to amenorrhea (disease)
{: .text-alpha }

## One-Sentence Summary

Misoprostol is a prostaglandin E1 analogue listed in the UK BNF prescribing codes in several forms, including 200 microgram tablets, but the data compiled for this report do not include its approved indication text.
The TxGNN model predicts it may be effective for **amenorrhoea**, but there are **no registered clinical trials** and only **7 publications**, none of which show that misoprostol treats amenorrhoea itself.
This prediction rests essentially on model output and is not supported by direct evidence.

<!-- review:begin uk-lic-20261124b-misoprostol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Misoprostol is a prostaglandin E1 analogue marketed in the UK as a 200 microgram tablet," Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-misoprostol-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Amenorrhoea |
| TxGNN Prediction Score | 0.9964 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for diclofenac sodium and misoprostol (a combination product containing misoprostol): "Misoprostol Misoprostol is a synthetic PGE1 analog with gastric antisecretory and mucosal protective properties. Misoprostol can increase bicarbonate and mucus production, but it has been shown at doses 200 mcg and above that are also antisecretory." ([DailyMed: diclofenac sodium and misoprostol prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a7701e8c-4e16-4165-8b83-de2c08d5ded3), label version 2026-08-31; accessed 2026-11-19.) Based on known information, misoprostol is a prostaglandin E1 analogue that induces uterine contraction and cervical ripening. It is used with mifepristone for early medical abortion and in the management of missed abortion.

The identified literature concerns pregnancy-related amenorrhoea, mainly early pregnancy termination, and not amenorrhoea as a disease. In those studies, "amenorrhoea" describes the duration of early pregnancy (for example, 35 days or less) and is not the condition being treated. No mechanism has been established by which misoprostol would restore menses in primary or secondary amenorrhoea.

The high TxGNN score is probably driven by network proximity to reproductive and endometrial conditions. It should be read as a computational association, not as evidence of benefit. Misoprostol could induce uterine evacuation in a pregnancy-related setting such as missed abortion or anembryonic pregnancy, but that is a different clinical problem.

A second prediction, atypical coarctation of the aorta (score 0.9930), has no supporting trials or literature. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; it may be linked to the use of PGE1 (alprostadil) to keep the ductus arteriosus open in neonates. Misoprostol is not an appropriate substitute and carries teratogenic and uterotonic risks.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [27678099](https://pubmed.ncbi.nlm.nih.gov/27678099/) | 2017 | RCT | Reprod Sci | 744 women with ultra-early pregnancy (amenorrhoea ≤35 days) received low-dose mifepristone with hospital-administered or self-administered misoprostol for medical abortion; efficacy, safety and acceptability assessed |
| [25394644](https://pubmed.ncbi.nlm.nih.gov/25394644/) | 2015 | RCT | Reprod Sci | Dose-ranging trial in 2,500 women with ultra-early pregnancy; oral mifepristone 50–150 mg followed by misoprostol 200 µg, with complete abortion without surgery as primary endpoint |
| [26405260](https://pubmed.ncbi.nlm.nih.gov/26405260/) | 2015 | Clinical study | Hum Reprod | Low-dose mifepristone plus misoprostol before expected menstruation for preventing unintended pregnancy |
| [29974571](https://pubmed.ncbi.nlm.nih.gov/29974571/) | 2018 | Clinical study | J Obstet Gynaecol Res | Safety and efficacy of low-dose mifepristone with self-administered misoprostol for early pregnancy termination |
| [1486304](https://pubmed.ncbi.nlm.nih.gov/1486304/) | 1992 | Review | BMJ | Medical management of missed abortion and anembryonic pregnancy |
| [26001691](https://pubmed.ncbi.nlm.nih.gov/26001691/) | 2015 | Review | J Obstet Gynaecol Can | Endometrial ablation for abnormal uterine bleeding; not directly related to misoprostol for amenorrhoea |
| [37113350](https://pubmed.ncbi.nlm.nih.gov/37113350/) | 2023 | Case report | Cureus | Acute fatty liver of pregnancy presenting with amenorrhoea; not a misoprostol efficacy study |

None of these publications evaluates misoprostol as a treatment for amenorrhoea.

---

<!-- review:begin uk-lt-20261225-misoprostol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Misoprostol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02202967](https://clinicaltrials.gov/study/NCT02202967) | Misoprostol for Small Bowel Ulcers and Obscure Bleeding Due to Aspirin or Nonsteroidal Antiinflammatory Drugs | Phase 3 | Completed | 104 | University Hospital Crosshouse | 2016-01-07 – 2017-10-11 |
| [NCT00346840](https://clinicaltrials.gov/study/NCT00346840) | Safety and Efficacy Study of Misoprostol Vaginal Insert for Induction of Labour | Phase 2 | Completed | 124 | Birmingham Women's Hospital · Princess Royal Maternity Hospital · King George Hospital and 3 more site(s) | 2003-06 – 2004-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-misoprostol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0103040M0AAAAAA | Misoprostol 200microgram tablets | Misoprostol |
| 0701010X0AAAAAA | Misoprostol 400microgram tablets | Misoprostol (Gynaecology) |
| 1001010C0BLAAAM | Arthrotec 50 gastro-resistant tablets | Diclofenac sodium |
| 1001010C0BLABAX | Arthrotec 75 gastro-resistant tablets | Diclofenac sodium |
| 0103040M0BBAAAA | Cytotec 200microgram tablets | Misoprostol |
| 1001010C0AAAMAM | Diclofenac sodium 50mg gast res / Misoprostol 200microg tab | Diclofenac sodium |
| 1001010C0AAAXAX | Diclofenac sodium 75mg gast res / Misoprostol 200microg tab | Diclofenac sodium |
| 1001010C0CPAAAM | Masidemen 50mg/200microgram gastro-resistant tablets | Diclofenac sodium |
| 1001010C0CPABAX | Masidemen 75mg/200microgram gastro-resistant tablets | Diclofenac sodium |
| 0701021A0BBAAAA | Medabon Combipack tablets | Mifepristone/misoprostol |
| 0701021A0AAAAAA | Mifepristone 200mg tab and Misoprostol 200microg vaginal tab | Mifepristone/misoprostol |
| 1001010C0CNAAAM | Misofen 50mg/200microgram gastro-resistant tablets | Diclofenac sodium |
| 1001010C0CNABAX | Misofen 75mg/200microgram gastro-resistant tablets | Diclofenac sodium |
| 0701010X0AAABAB | Misoprostol 7micrograms/hour vaginal delivery system | Misoprostol (Gynaecology) |
| 0701010X0BCAAAB | Mysodelle 200micrograms vaginal delivery system | Misoprostol (Gynaecology) |
| 1001010P0BKAAAL | Napratec OP tablets | Naproxen |
| 1001010P0AAALAL | Naproxen 500mg tablets and Misoprostol 200microgram tablets | Naproxen |
| 0701010X0BBAAAA | Topogyne 400microgram tablets | Misoprostol (Gynaecology) |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier shown is as recorded in the compiled data and is not in the usual MHRA PL number format. Manufacturer and approved indication text were not available. Please verify against the current SmPC and BNF.

---

<!-- review:begin uk-lf-20261225-misoprostol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Misoprostol the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 10 |
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 6 |
| BNF chapter | Gastro-Intestinal System | 2 |
| Single ingredient or combination | Combination product | 16 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Misoprostol (Gynaecology) | 2 |
| BNF product | Arthrotec | 2 |
| BNF product | Diclofenac sodium (Systemic) | 2 |
| BNF product | Masidemen | 2 |
| BNF product | Misofen | 2 |
| BNF product | Misoprostol | 1 |
| BNF product | 7 further value(s) | 7 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-misoprostol-1 -->

## Safety Considerations

**Contraindications suggested by the knowledge graph** (derived from TxGNN/PrimeKG drug-disease edges, not from label text, so they should be checked against the SmPC):
- Cardiovascular: hypertension, congestive heart failure, myocardial infarction, coronary thrombosis, stroke and cerebrovascular disorders, cerebral infarction, other heart and cardiovascular disease
- Hepatic: liver failure, liver disease, drug-induced liver injury, gallbladder disease
- Gastrointestinal: inflammatory bowel disease, active peptic ulcer disease
- Respiratory: asthma (including intrinsic and allergic forms)
- Haematological: blood coagulation disease, haemoglobinopathy, anaemia (including macrocytic anaemia)
- Other: substance abuse/dependence, non-infectious meningitis

**Drug Interactions** (100 interactions recorded; main ones shown):
- **Major:** dinoprostone (topical)
- **Moderate:** magnesium-containing antacids (magnesium oxide, carbonate, hydroxide; magaldrate) and quinapril
- **Minor:** sodium citrate, aluminium hydroxide, calcium carbonate, sodium bicarbonate and naproxen
- **Severity not classified:** goserelin, ciclosporin, cyanocobalamin, calcitriol, folic acid, pravastatin, valsartan, ramipril and lorazepam

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no registered trials, the literature addresses pregnancy termination rather than treatment of amenorrhoea, and no plausible mechanism has been established. The high TxGNN score reflects network proximity, not demonstrated benefit. The evidence level is L4 at best (L5 for the aortic coarctation prediction).

**To proceed, the following is needed:**
- Confirmation of the approved UK indication, dosage form and manufacturer from the MHRA record and SmPC
- Label warnings and contraindications from the SmPC and BNF
- Detailed mechanism of action data, and a rationale for how misoprostol could treat primary or secondary amenorrhoea
- Clinical evidence in non-pregnancy amenorrhoea, as the current literature concerns pregnancy termination
- A clear assessment of teratogenic and uterotonic risks in women of reproductive age

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: diclofenac sodium and misoprostol prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a7701e8c-4e16-4165-8b83-de2c08d5ded3) |
| 2026-11-24 | Corrected: "Misoprostol is a prostaglandin E1 analogue marketed in the UK as a 200 microgram tablet," | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

