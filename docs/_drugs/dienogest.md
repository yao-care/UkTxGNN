---
layout: default
title: Dienogest
parent: Model Prediction Only (L5)
nav_order: 222
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Dienogest: predicted new indication Amenorrhoea (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "dienogest"
predicted_indications: ["amenorrhea (disease)", "primary ovarian failure", "breast fibrocystic disease", "isolated growth hormone deficiency", "symptomatic form of fragile X syndrome in female carrier", "blepharophimosis-epicanthus inversus-ptosis", "hypogonadotropic hypogonadism with or without anosmia", "partial trisomy/tetrasomy of the short arm of chromosome 5", "blepharophimosis-epicanthus inversus-ptosis due to 3q23 rearrangement syndrome", "partial trisomy/tetrasomy of the short arm of chromosome 18"]
---

# Dienogest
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

## Dienogest: From Hormonal Contraception/Gynaecological Use to Amenorrhoea
{: .text-alpha }

## One-Sentence Summary

Dienogest is a progestin used in combination oral preparations (including estradiol valerate + dienogest), and the data compiled for this report do not list a specific original indication.
The TxGNN model predicts it may be relevant to **amenorrhoea**, but there are **no registered clinical trials** and only **7 publications**, none of which directly tests dienogest as a treatment for amenorrhoea.
Amenorrhoea is better understood as an expected pharmacological effect of dienogest than as an established treatment target.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the licence indication text is empty) |
| Predicted New Indication | Amenorrhoea |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 (preclinical/mechanistic and indirect literature only; no clinical trials) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (6 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 6 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of dienogest as: Unknown ([ChEMBL CHEMBL1201864 (dienogest): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201864), CC BY-SA 3.0; accessed 2026-11-19.) Based on known pharmacology, dienogest is a progestin with strong effects on the endometrium and mild antigonadotropic activity. It suppresses ovulation and endometrial proliferation, which commonly leads to amenorrhoea or a markedly altered bleeding pattern, as seen when it is used for endometriosis.

This explains why the model links dienogest to amenorrhoea. However, the link is largely circular: amenorrhoea is an expected effect or side effect of treatment, not a recognised disease target that dienogest is used to correct. In addition, dienogest lowers estradiol. In secondary amenorrhoea caused by oestrogen deficiency, this effect would be a concern rather than a benefit.

The other nine predictions (for example primary ovarian failure, hypogonadotropic hypogonadism, and several chromosomal or genetic syndromes) have no supporting evidence. Several are mechanistically counterproductive, because dienogest suppresses the hypothalamic-pituitary-gonadal axis and lowers oestrogen. They are most likely artefacts of network proximity to sex-hormone pathways.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39090694](https://pubmed.ncbi.nlm.nih.gov/39090694/) | 2024 | Systematic review / Bayesian meta-analysis | BMC Pharmacol Toxicol | Summarises adverse events and their prevalence during dienogest treatment for endometriosis and adenomyosis |
| [29161960](https://pubmed.ncbi.nlm.nih.gov/29161960/) | 2018 | Retrospective cohort (514 women) | Reprod Sci | Long-term (>12 months) dienogest 2 mg daily for ovarian endometrioma; assessed efficacy, safety and recurrence |
| [34405378](https://pubmed.ncbi.nlm.nih.gov/34405378/) | 2022 | Review | Rev Endocr Metab Disord | Endocrine background of hormonal treatments for endometriosis; amenorrhoea is a treatment aim in this context |
| [41329046](https://pubmed.ncbi.nlm.nih.gov/41329046/) | 2026 | Clinical/laboratory study | Eur J Contracept Reprod Health Care | Further evidence for dienogest 2 mg in endometriosis treatment |
| [42438810](https://pubmed.ncbi.nlm.nih.gov/42438810/) | 2026 | Case report | JCEM Case Rep | Primary hyperparathyroidism unmasked after dienogest-altered oestrogen dynamics, with implications for calcium homeostasis |

The data also include a case report of an ovarian granulosa cell tumour (PMID 34918698) and a review of imaging of Müllerian anomalies (PMID 40543564). Both are unrelated to dienogest therapy and are not summarised here.

---

<!-- review:begin uk-lt-20261225-dienogest-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Dienogest as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00307801](https://clinicaltrials.gov/study/NCT00307801) | Efficacy and Safety Study for the Treatment of Dysfunctional Uterine Bleeding | Phase 3 | Completed | 231 | Bridge House Medical Centre · Luton & Dunstable Hospital · MeDiNova Research | 2006-02 – 2008-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-dienogest-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0604012W0AAAAAA | Dienogest 2mg tablets | Dienogest |
| 0604012W0BCAAAA | Dimetrum 2mg tablets | Dienogest |
| 0703010R0AAAAAA | Generic Qlaira tablets | Estradiol valandestradiol valerate with dienogest |
| 0703010R0BBAAAA | Qlaira tablets | Estradiol valandestradiol valerate with dienogest |
| 0604012W0BDAAAA | Sawis 2mg tablets | Dienogest |
| 0604012W0BBAAAA | Zalkya 2mg tablets | Dienogest |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text are not recorded in the data compiled for this report. The identifiers shown above are as recorded and do not follow the standard MHRA PL number format, so they should be verified against the MHRA register and the BNF.

<!-- review:begin uk-lic-20261106-dienogest-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Both authorisations are valid. Dosage form and indication text are not recorded in the data compiled for this report." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-dienogest-1 -->

---

<!-- review:begin uk-lf-20261225-dienogest-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Dienogest the data hold 6 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Endocrine System | 4 |
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 2 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 1 |
| BNF product | Dienogest | 1 |
| BNF product | Dimetrum | 1 |
| BNF product | Estradiol valandestradiol valerate with dienogest | 1 |
| BNF product | Qlaira | 1 |
| BNF product | Sawis | 1 |
| BNF product | Zalkya | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 6 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-dienogest-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph (not label text):** The TxGNN knowledge graph links dienogest to the following conditions, which must be checked against the SmPC:
  - Cardiovascular and thrombotic: hypertension, thrombophlebitis
  - Hormone-sensitive malignancy: female breast carcinoma
  - Hepatic and biliary: liver disease, gallbladder disease
  - Renal: kidney disease
  - Metabolic and endocrine: diabetes mellitus and diabetic ketoacidosis, hypertriglyceridaemia, hypothyroidism, hypercalcaemia
  - Other: porphyria, epilepsy, asthma, systemic lupus erythematosus, anxiety and related mood disorders
- **Drug Interactions:** 37 interactions were identified. Those flagged as **Major** include sugammadex, griseofulvin, bexarotene, brigatinib, dabrafenib and encorafenib. Moderate interactions include linaclotide, metreleptin, prucalopride, miltefosine and several biologics (for example adalimumab, anakinra, canakinumab, certolizumab pegol).
- A case report (PMID 42438810) describes primary hyperparathyroidism emerging after dienogest-altered oestrogen dynamics, suggesting attention to calcium homeostasis.

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model score alone. Amenorrhoea is an expected pharmacological effect of dienogest rather than a validated therapeutic target, there are no clinical trials, and the supporting literature concerns endometriosis rather than amenorrhoea. Where amenorrhoea results from oestrogen deficiency, dienogest's oestradiol-lowering effect could be unhelpful.

**To proceed, the following is needed:**
- Label warnings and contraindications from the SmPC and BNF, which are currently missing and block safety screening
- Mechanism of action data (for example from DrugBank)
- Licence indication and dosage form details for the UK products
- A clear clinical question defining which type of amenorrhoea (if any) would be treated, and why a progestin that suppresses oestradiol would be appropriate
- Clinical or observational studies in the proposed population before any further development

<!-- review:begin uk-lic-20261124b-dienogest-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication and dosage form details for both authorisations" Removed the product count ("two" or "both"): the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists more presentations of this drug than that, and these are BNF codes rather than authorisations. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-dienogest-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Both authorisations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1201864 (dienogest): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201864) |
| 2026-11-24 | Corrected: "- Licence indication and dosage form details for both authorisations" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 6 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

