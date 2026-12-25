---
layout: default
title: Probenecid
parent: Moderate Evidence (L3-L4)
nav_order: 521
evidence_level: L4
indication_count: 3
last_modified_at: 2026-11-20
monitor_inn: "Probenecid"
predicted_indications: ["hypouricemia, renal", "Lesch-Nyhan syndrome", "hypoxanthine guanine phosphoribosyltransferase partial deficiency"]
description: "Probenecid: predicted new indication Hypouricemia, renal (evidence level L4). In the UK: 6 NHSBSA BNF presentation codes"
---

# Probenecid
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **3** 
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

## Probenecid: Hypouricemia, renal
{: .text-alpha }

## One-Sentence Summary

Probenecid is a uricosuric drug originally used to treat gout and hyperuricaemia.
The TxGNN model predicts it may be relevant to **renal hypouricaemia**, but the data compiled for this report show **0 clinical trials** and **20 publications**, none of which evaluates probenecid as a treatment. The prediction appears to reflect shared urate-transport biology rather than a therapeutic relationship.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypouricemia, renal |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L4 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for probenecid: "Probenecid is a uricosuric and renal tubular blocking agent." ([DailyMed: probenecid prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=65b4888c-d49a-433f-9bfd-17880ae40069), label version 2026-11-06; accessed 2026-11-19.) Probenecid is, however, a known uricosuric. It inhibits the renal urate transporter URAT1 (SLC22A12) and the organic anion transporters OAT1 and OAT3. This reduces urate reabsorption in the kidney and lowers serum urate, which is why it is used in gout.

The predicted indication is mechanistically problematic. Hereditary renal hypouricaemia is caused by loss-of-function variants in URAT1 (SLC22A12) or GLUT9 (SLC2A9). These variants already cause excessive urinary urate loss. Probenecid would be expected to **worsen** this defect rather than correct it. It could increase urate wasting and the risk of exercise-induced acute kidney injury and urolithiasis.

The high TxGNN score probably reflects network proximity through urate-transport biology, not a therapeutic relationship. A more plausible role for probenecid is as a pharmacological probe. Several of the retrieved case reports used the uricosuric response to probenecid, alongside pyrazinamide, to characterise the tubular defect.

Two lower-ranked predictions were also generated. **Lesch-Nyhan syndrome** (score 0.9939, L5) and **partial HGPRT deficiency** (score 0.9937, L5) both involve purine overproduction. In both, increasing urinary urate load may raise the risk of urate stones and nephropathy, and xanthine oxidase inhibition (for example allopurinol) is the standard of care. Neither has clinical trials. Lesch-Nyhan syndrome has two retrieved publications, a computational modelling study and a 1976 biochemical overview of Tourette syndrome. Partial HGPRT deficiency has none.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Twenty publications were retrieved for renal hypouricaemia. They are reviews, case reports, and cohort or mechanistic studies of the disease. **None evaluates probenecid as a treatment.** Ten of the most relevant are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14694169](https://pubmed.ncbi.nlm.nih.gov/14694169/) | 2004 | Cohort (genetic analysis) | J Am Soc Nephrol | SLC22A12 (URAT1) sequenced in 32 patients with idiopathic renal hypouricaemia; links genotype to urinary urate excretion |
| [16678460](https://pubmed.ncbi.nlm.nih.gov/16678460/) | 2006 | Review | Mol Genet Metab | Hereditary renal hypouricaemia is mostly due to loss-of-function mutations in URAT1 |
| [31650389](https://pubmed.ncbi.nlm.nih.gov/31650389/) | 2020 | Review | Clin Rheumatol | Narrative update on the causes and clinical approach to hypouricaemia |
| [7771493](https://pubmed.ncbi.nlm.nih.gov/7771493/) | 1995 | Review/Case report | Am J Kidney Dis | Prevention of exercise-induced acute renal failure in renal hypouricaemia |
| [854144](https://pubmed.ncbi.nlm.nih.gov/854144/) | 1977 | Case report | Nephron | Attenuated uric acid clearance response to probenecid and pyrazinamide, suggesting a proximal tubular reabsorption defect |
| [8533596](https://pubmed.ncbi.nlm.nih.gov/8533596/) | 1995 | Case report | Acta Paediatr Jpn | Acute renal failure after exercise in a child; probenecid and pyrazinamide tests showed a total defect of uric acid transport |
| [2709741](https://pubmed.ncbi.nlm.nih.gov/2709741/) | 1989 | Case report | Klin Wochenschr | Uric acid nephropathy with acute renal failure; probenecid enhanced fractional urate excretion |
| [8302413](https://pubmed.ncbi.nlm.nih.gov/8302413/) | 1993 | Case report | Nephron | Hypouricaemia with urolithiasis; probenecid increased urate clearance; urolithiasis treated by urine alkalinisation |
| [14747372](https://pubmed.ncbi.nlm.nih.gov/14747372/) | 2004 | Mechanistic (mouse) | J Am Soc Nephrol | Function and localisation of the mouse URAT1 homologue in kidney |
| [1944743](https://pubmed.ncbi.nlm.nih.gov/1944743/) | 1991 | Observational | Nephron | Renal hypouricaemia with high urate clearance in 14 patients with type 1 diabetes |

---

<!-- review:begin uk-lt-20261225-probenecid-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Probenecid as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00002437](https://clinicaltrials.gov/study/NCT00002437) | The Safety and Effectiveness of Cidofovir in the Treatment of Cytomegalovirus (CMV) of the Eyes in Patients With AIDS | Phase 2 | Completed | 48 | Charing Cross and Westminster Med School | – |
| [NCT05082909](https://clinicaltrials.gov/study/NCT05082909) | Addition of Probenecid to Penicillin-V Therapy | Phase 1/2 | Completed | 21 | Imperial Clinical Research Facility | 2021-12-21 – 2022-07-07 |
| [NCT01937026](https://clinicaltrials.gov/study/NCT01937026) | A Study of Baricitinib and Probenecid in Healthy Participants | Phase 1 | Completed | 18 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2013-09 – 2013-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-probenecid-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001040K0AAADAD | Probenecid 250mg tablets | Probenecid |
| 1001040K0AAAFAF | Probenecid 300mg tablets | Probenecid |
| 1001040K0AAAAAA | Probenecid 500mg tablets | Probenecid |
| 1001040K0BFAAAA | Benemid 500mg tablets (Imported) | Probenecid |
| 1001040K0BBAAAA | Benemid 500mg tablets (Merck Sharp & Dohme Ltd) | Probenecid |
| 1001040K0BCAAAA | Benuryl 500mg tablets | Probenecid |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please verify the authorisation details against the MHRA register.

<!-- review:begin uk-lic-20261106-probenecid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only authorisation in the compiled data, and the identifier does not follow the usual PL number format. Please verify the authorisation details against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-probenecid-1 -->

---

<!-- review:begin uk-lf-20261225-probenecid-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Probenecid the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 6 |
| Single ingredient or combination | Single ingredient | 3 |
| Single ingredient or combination | Combination product | 3 |
| BNF product | Probenecid | 3 |
| BNF product | Benemid (Imported) | 1 |
| BNF product | Benemid (MSD) | 1 |
| BNF product | Benuryl | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-probenecid-1 -->

## Safety Considerations

**Contraindications flagged in the knowledge graph.** These come from drug-disease contraindication links in the TxGNN knowledge graph, not from label text:
- Liver failure, kidney disease and impaired renal function
- Haematological disorders, including thrombocytopenia, leukopenia, agranulocytosis and neutropenia (including congenital forms)
- Peptic ulcer disease
- Muscle disorders, including myopathy and rhabdomyolysis
- Gastrointestinal conditions, including diarrhoeal disease and *Clostridium difficile* colitis

These links are directly relevant to this report. Renal impairment and rhabdomyolysis overlap with the main risk in renal hypouricaemia, which is exercise-induced acute kidney injury.

**Drug interactions (71 recorded; selected examples):**
- **Major:** phenylbutyric acid; glycerol phenylbutyrate
- **Moderate:** aspirin (acetylsalicylic acid); sulfonylureas and related antidiabetic drugs (chlorpropamide, glimepiride, glipizide, glyburide, tolbutamide, tolazamide, acetohexamide); meglitinides (repaglinide, nateglinide)
- **Minor:** famotidine, amoxicillin, levofloxacin, eluxadoline

For full warnings and contraindications, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism points in the wrong direction. A drug that increases renal urate excretion is unlikely to help conditions in which urate is already wasted through the kidney, and it may cause harm. No clinical trials exist, and none of the retrieved publications tests probenecid as a treatment. The same applies to Lesch-Nyhan syndrome and partial HGPRT deficiency, where uricosuric therapy is generally disfavoured.

**To proceed, the following is needed:**
- Mechanism of action data for probenecid, and licence label text covering indications, warnings and contraindications, so that the safety screen can be completed
- A clear case for a therapeutic (rather than diagnostic) rationale in renal hypouricaemia. Without one, repurposing is not recommended
- Mechanistic or preclinical studies showing benefit in any of the three predicted conditions, with particular attention to the risks of urolithiasis and acute kidney injury
- A review of whether the diagnostic use of probenecid in characterising tubular urate defects is of interest in its own right

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is the only authorisation in the compiled data, and the identifier does not follow the usual PL number format" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: probenecid prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=65b4888c-d49a-433f-9bfd-17880ae40069) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

