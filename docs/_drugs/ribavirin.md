---
layout: default
title: Ribavirin
parent: High Evidence (L1-L2)
nav_order: 539
evidence_level: L1
indication_count: 9
monitor_inn: "Ribavirin"
predicted_indications: ["chronic hepatitis B virus infection", "primitive portal vein thrombosis", "hepatoportal sclerosis", "early-onset familial noncirrhotic portal hypertension", "hepatopulmonary syndrome", "hepatic porphyria", "IgG4-related pachymeningitis", "eosinophilic angiocentric fibrosis", "IgG4-related mesenteritis"]
last_modified_at: 2026-11-24
description: "Ribavirin: predicted new indication Chronic hepatitis B virus infection (evidence level L1). Approved use: Chronic hepatitis C virus infection"
---

# Ribavirin
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **9** 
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

## Ribavirin: From Chronic Hepatitis C Virus Infection to Chronic Hepatitis B Virus Infection
{: .text-alpha }

## One-Sentence Summary

Ribavirin is an antiviral medicine whose known indications are chronic hepatitis C virus infection and respiratory syncytial virus infection.
The TxGNN model predicts it may be effective for **chronic hepatitis B virus infection**, but the supporting evidence is largely indirect: of the **15 clinical trials** and **20 publications** retrieved, only a few examine hepatitis B, and none isolates ribavirin's own contribution.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis C virus infection (relation recorded in the knowledge graph; the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Chronic hepatitis B virus infection |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L1 (see note below) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-ribavirin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Chronic hepatitis C virus infection (relation recorded in the knowledge graph; the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-ribavirin-1 -->

*Note on evidence level:* NCT00114361 is a completed Phase 3 trial directly in HBeAg-negative chronic hepatitis B, and NCT03759782 is a Phase 3 trial of ribavirin in HBV, but its status is unknown. Only one directly relevant Phase 3 trial has a completed status, which on a strict reading falls short of the L1 criterion (two or more completed Phase 3 RCTs). That trial tests peginterferon plus ribavirin, so ribavirin's separate effect is not isolated. The level is therefore best treated as provisional and weaker than "L1" suggests.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for ribavirin: "Ribavirin is an antiviral drug. […] The mechanism by which ribavirin contributes to its antiviral efficacy in the clinic is not fully understood. Ribavirin has direct antiviral activity in tissue culture against many RNA viruses. Ribavirin increases the mutation frequency in the genomes of several RNA viruses and ribavirin triphosphate inhibits HCV polymerase in a biochemical reaction." ([DailyMed: ribavirin prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eee304d0-c2ea-44f4-97d9-92a414d31b6c), label version 2024-02-06; accessed 2026-11-19.) Ribavirin is a guanosine nucleoside analogue with broad activity against RNA viruses such as hepatitis C. Its proposed actions include inhibiting IMPDH, depleting the GTP pool and modulating the immune response.

Hepatitis B is a DNA virus, so direct antiviral activity is mechanistically weak. Any benefit is more plausibly immunomodulatory, for example as an add-on to interferon-based therapy by shifting the immune response towards Th1 and enhancing interferon signalling. Much of the retrieved clinical context also involves HBV/HCV co-infection, where ribavirin acts on the hepatitis C component.

The very high TxGNN score is a network-based prediction. It does not confirm efficacy against HBV specifically.

---

## Clinical Trial Evidence

Many of the 15 retrieved trials are hepatitis C studies in which ribavirin is a background agent. The table lists those most relevant to hepatitis B.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00114361](https://clinicaltrials.gov/study/NCT00114361) | Phase 3 | Completed | 138 | Peginterferon alfa-2a plus ribavirin versus peginterferon monotherapy in HBeAg-negative chronic HBV; ribavirin's separate contribution is not clear from the available data |
| [NCT00275938](https://clinicaltrials.gov/study/NCT00275938) | Phase 2/3 | Completed | 120 | Pilot study of interferon alpha-2b plus ribavirin in chronic hepatitis B; small and exploratory |
| [NCT03759782](https://clinicaltrials.gov/study/NCT03759782) | Phase 3 | Unknown | 24 | Pilot study of ribavirin added to nucleoside analogue therapy to boost HBV antiviral activity |
| [NCT00154869](https://clinicaltrials.gov/study/NCT00154869) | Phase 3 | Unknown | 320 | Peginterferon alfa-2a plus ribavirin in HCV/HBV co-infection and chronic hepatitis C |
| [NCT00117533](https://clinicaltrials.gov/study/NCT00117533) | Phase 4 | Unknown | 20 | Pilot of pegylated interferon alfa-2b plus ribavirin in dual hepatitis B and D infection |
| [NCT02219477](https://clinicaltrials.gov/study/NCT02219477) | Phase 3 | Completed | 36 | Direct-acting antivirals plus ribavirin in HCV with decompensated cirrhosis; ribavirin is a backbone agent, so no HBV efficacy is shown |
| [NCT01447420](https://clinicaltrials.gov/study/NCT01447420) | Phase 4 | Completed | 129 | Peginterferon plus ribavirin and IL-28B expression in HCV genotype 1; little bearing on HBV |
| [NCT01425970](https://clinicaltrials.gov/study/NCT01425970) | Phase 2 | Terminated | 210 | INX-08189 with peginterferon and ribavirin in HCV; terminated early |

The remaining retrieved trials (for example NCT01795911, NCT01309932, NCT00911963, NCT01195181, NCT03186313, NCT02483156, NCT01001754 and NCT01830127) are hepatitis C studies with ribavirin as a background agent and are not HBV evidence.

---

## Literature Evidence

The retrieved publications are almost entirely reviews. None is a randomised trial of ribavirin in hepatitis B.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32664198](https://pubmed.ncbi.nlm.nih.gov/32664198/) | 2020 | Review | Viruses | HCV/HBV co-infection; peginterferon plus ribavirin was previously recommended for co-infected patients with positive HCV RNA |
| [24659886](https://pubmed.ncbi.nlm.nih.gov/24659886/) | 2014 | Review | World J Gastroenterol | Treatment and outcomes of dual HCV/HBV infection, which carries a higher risk of disease progression |
| [25048716](https://pubmed.ncbi.nlm.nih.gov/25048716/) | 2015 | Review | Hepatology | Immunological aspects of antiviral therapy in chronic HBV and HCV |
| [26284971](https://pubmed.ncbi.nlm.nih.gov/26284971/) | 2015 | Review | Curr Opin Virol | Effect of IL28B genotype on treatment response in HBV and HCV |
| [25232239](https://pubmed.ncbi.nlm.nih.gov/25232239/) | 2014 | Review | World J Gastroenterol | IL28B polymorphism and outcomes in HBV infection |
| [11160766](https://pubmed.ncbi.nlm.nih.gov/11160766/) | 2001 | Review | Annu Rev Med | Treatment strategies for chronic hepatitis B and C |
| [17009938](https://pubmed.ncbi.nlm.nih.gov/17009938/) | 2006 | Review | Expert Rev Anti Infect Ther | Treatment options for chronic hepatitis B and C in children |
| [24379612](https://pubmed.ncbi.nlm.nih.gov/24379612/) | 2013 | Review | World J Gastroenterol | Prevention of hepatocellular carcinoma in chronic HBV and HCV |

---

<!-- review:begin uk-lt-20261225-ribavirin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ribavirin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00394277](https://clinicaltrials.gov/study/NCT00394277) | A Study of Induction Dosing With PEGASYS (Peginterferon Alfa-2a [40KD]) Plus Copegus in Treatment-Naive Patients With Chronic Hepatitis C | Phase 4 | Completed | 1175 | London · Newcastle upon Tyne · Plymouth and 1 more site(s) | 2007-02 – 2009-04 |
| [NCT00087646](https://clinicaltrials.gov/study/NCT00087646) | REPEAT Study - A Study of PEGASYS (Peginterferon Alfa-2a (40KD)) Therapy in Combination With COPEGUS (Ribavirin) in Patients With Chronic Hepatitis C… | Phase 4 | Completed | 948 | Birmingham | 2003-09 – 2008-05 |
| [NCT01364090](https://clinicaltrials.gov/study/NCT01364090) | A Collaborative Trial in Injectors of Individualized Treatment for Genotype 2/3 | Phase 4 | Completed | 93 | East London Foundation NHS Trust · Nottingham University Hospitals NHS Trust | 2012-06 – 2015-10 |
| [NCT00152581](https://clinicaltrials.gov/study/NCT00152581) | Analysis of the Duration of Combination Therapy That is Necessary for HCV Genotype 1 Eradication | Phase 4 | Completed | 40 | Hepatitis Clinic | 2002-04 |
| [NCT02087111](https://clinicaltrials.gov/study/NCT02087111) | Telaprevir in Genotype 3 HCV | Phase 4 | Completed | 14 | Bradford Teaching Hospitals NHS Foundation Trust · Barts Health NHS Trust · Ste Georges Healthcare NHS Trust and 1 more site(s) | 2014-04 – 2016-11-01 |
| [NCT02219490](https://clinicaltrials.gov/study/NCT02219490) | A Study to Evaluate Long-term Outcomes Following Treatment With ABT-450/Ritonavir/ABT-267 (ABT-450/r/ABT-267) and ABT-333 With or Without Ribavirin (R… | Phase 3 | Completed | 1596 | Duplicate_University Hospitals Dorset NHS Foundation Trust /ID# 132306 · University Hospital Southampton NHS Foundation Trust /ID# 131161 · Barts Health NHS Trust /ID# 132302 and 12 more site(s) | 2014-10-30 – 2021-05-13 |
| [NCT00402428](https://clinicaltrials.gov/study/NCT00402428) | Efficacy of Albumin Interferon Alfa-2b With Ribavirin Compared With Peg-IFN Alfa-2a With Ribavirin in IFN Naive Patients | Phase 3 | Completed | 1331 | Queen Elizabeth Medical Centre · Royal London Hospital · Imperial College London St Mary's Hospital Campus and 2 more site(s) | 2006-12 – 2009-02 |
| [NCT00627926](https://clinicaltrials.gov/study/NCT00627926) | A Phase 3 Study of Telaprevir in Combination With Pegasys® and Copegus® in Treatment-Naive Subjects With Genotype 1 Hepatitis C Virus (HCV) | Phase 3 | Completed | 1095 | Glasgow · Hampstead · London | 2008-03 – 2010-05 |
| [NCT01318694](https://clinicaltrials.gov/study/NCT01318694) | Efficacy and Safety of Alisporivir Triple Therapy in Chronic Hepatitis C Genotype 1 Treatment-naïve Participants | Phase 3 | Completed | 1081 | Novartis Investigative Site | 2011-03 – 2013-08 |
| [NCT00411385](https://clinicaltrials.gov/study/NCT00411385) | Efficacy of Albumin Interferon Alfa-2b With Ribavirin Compared to Peg-IFN Alfa-2a With Ribavirin in IFN Naive Patients Geno2/3 | Phase 3 | Completed | 933 | Barts and the London NHS Trust | 2007-02 – 2008-10 |
| [NCT00093093](https://clinicaltrials.gov/study/NCT00093093) | Study of Viramidine to Ribavirin in Patients With Chronic Hepatitis C Who Are Treatment Naive | Phase 3 | Completed | 900 | Liver and Hepatobiliary Unit, Queen Elizabeth Hospital · Liver Unit, Royal Infirmary of Edinburgh | 2004-06 – 2006-05 |
| [NCT01598090](https://clinicaltrials.gov/study/NCT01598090) | Phase 3 Efficacy and Safety Study of Peginterferon Lambda-1a and Ribavirin With Telaprevir | Phase 3 | Completed | 881 | Local Institution | 2012-06-14 – 2015-05-15 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 59 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ribavirin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503050B0AAAIAI | Ribavirin 1.2g/12ml solution for injection vials | Ribavirin |
| 0503050B0AAABAB | Ribavirin 200mg capsules | Ribavirin |
| 0503050B0AAAEAE | Ribavirin 200mg tablets | Ribavirin |
| 0503050B0AAAGAG | Ribavirin 400mg tablets | Ribavirin |
| 0503050B0AAAHAH | Ribavirin 40mg/ml oral solution | Ribavirin |
| 0503050B0AAAAAA | Ribavirin 6g powder for nebuliser solution vials | Ribavirin |
| 0503050B0BFAAAE | Copegus 200mg tablets | Ribavirin |
| 0503050B0BFABAG | Copegus 400mg tablets | Ribavirin |
| 0503050B0BEAAAB | Rebetol 200mg capsules | Ribavirin |
| 0503050B0BEABAH | Rebetol 40mg/ml oral solution | Ribavirin |
| 0503050B0BCACAI | Virazole 1.2g/12ml solution for injection vials | Ribavirin |
| 0503050B0BCABAA | Virazole 6g powder for nebuliser solution vials | Ribavirin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

It carries no indication text, so the UK approved indication cannot be stated from the data compiled for this report. The identifier looks like a BNF-style product code rather than a "PL" number, so check it against the MHRA record.

<!-- review:begin uk-lic-20261106-ribavirin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is one valid single-ingredient record. It carries no indication text, so the UK approved indication cannot be stated from the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ribavirin-1 -->

---

<!-- review:begin uk-lf-20261225-ribavirin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ribavirin the data hold 12 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 12 |
| Single ingredient or combination | Single ingredient | 6 |
| Single ingredient or combination | Combination product | 6 |
| BNF product | Ribavirin | 6 |
| BNF product | Copegus | 2 |
| BNF product | Rebetol | 2 |
| BNF product | Virazole | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 12 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ribavirin-1 -->

## Safety Considerations

**Relations recorded in the knowledge graph (not label text):** the knowledge graph records contraindication relations between ribavirin and the following conditions. They are not confirmed by SmPC text:
- Respiratory: chronic obstructive pulmonary disease, asthma (including intrinsic and allergic), interstitial lung disease, sarcoidosis
- Liver and pancreas: cirrhosis of liver, autoimmune hepatitis, pancreatitis
- Blood: anaemia (including macrocytic and haemolytic), sickle cell anaemia, haemoglobinopathy, pancytopenia, inherited aplastic anaemia
- Cardiovascular: myocardial infarction, coronary artery disease, atherosclerosis, myocardial ischaemia
- Other: impaired renal function, periodontitis

**Drug interactions:** 100 interactions were found in the DDInter database, but the severity level for each is recorded as "Unknown". Examples include pantoprazole, omeprazole, lansoprazole, metformin, glimepiride, morphine, prednisone and doxycycline. Their clinical significance cannot be judged from these data.

**Other signals in the retrieved literature:** the paper on hepatopulmonary syndrome reports interferon-alpha-induced pulmonary granulomatosis, and several case reports describe porphyria cutanea tarda arising during peginterferon/ribavirin therapy. These are reports of possible adverse events, not evidence of benefit.

Please refer to the SmPC and BNF for authoritative warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Other Predicted Indications (Briefly)

The other eight predictions have no supporting clinical trials, and their evidence level is L5: primitive portal vein thrombosis, hepatoportal sclerosis, early-onset familial noncirrhotic portal hypertension, hepatopulmonary syndrome, hepatic porphyria, IgG4-related pachymeningitis, eosinophilic angiocentric fibrosis and IgG4-related mesenteritis. None has an identifiable mechanistic rationale, and the scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The hepatic porphyria and hepatopulmonary syndrome literature mainly describes adverse events or disease associations, not benefit.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The only completed Phase 3 trial in hepatitis B tests ribavirin together with peginterferon and cannot isolate ribavirin's own effect. HBV is a DNA virus, so the mechanistic basis is weak. Ribavirin also has a substantial haematological safety burden, particularly haemolytic anaemia. The strong TxGNN score is not backed by HBV-specific efficacy evidence.

**To proceed, the following is needed:**
- A ribavirin-controlled comparison in HBV (with versus without ribavirin on a common backbone), with the results of NCT00114361 and NCT03759782 reviewed
- Mechanism of action data and a clear immunomodulatory rationale for HBV
- UK licence indication text, dosage form and SmPC warnings and contraindications
- Severity grading of the listed drug interactions
- A safety plan covering anaemia, pulmonary and cardiovascular risks, and pregnancy precautions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is one valid single-ingredient record" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: ribavirin prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eee304d0-c2ea-44f4-97d9-92a414d31b6c) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Chronic hepatitis C virus infection (relation recorded in the knowledge graph; the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 12 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

