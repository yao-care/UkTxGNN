---
layout: default
title: Imiquimod
parent: Model Prediction Only (L5)
nav_order: 335
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Imiquimod: predicted new indication Pre-malignant neoplasm (evidence level L5). Approved use: Common wart, anogenital human papillomavirus infection…"
monitor_inn: "Imiquimod"
predicted_indications: ["pre-malignant neoplasm", "benign neoplasm of buccal mucosa", "cervical neuroblastoma", "odontogenic cyst", "benign neoplasm of tongue", "nasopharyngeal teratoma", "cystic neoplasm", "inner ear neoplasm", "neoplasm of major salivary gland", "schwannoma of jugular foramen"]
---

# Imiquimod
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

## Imiquimod: From Common Wart to Pre-malignant Neoplasm
{: .text-alpha }

## One-Sentence Summary

Imiquimod is a topical immune response modifier, originally used for common warts, anogenital human papillomavirus infection, superficial multifocal basal cell carcinoma and actinic keratosis.
The TxGNN model predicts it may be effective for **pre-malignant neoplasm**, with **2 clinical trials** and **9 publications** currently supporting this direction. Evidence is mostly small trials, reviews and case reports.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Common wart, anogenital human papillomavirus infection, superficial multifocal basal cell carcinoma, actinic keratosis (approved indication text is not available in the UK BNF presentation code records) |
| Predicted New Indication | Pre-malignant neoplasm |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 (see note below) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (5 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 5 |
| Recommended Decision | Proceed with Guardrails |

<!-- review:begin uk-lic-20261124c-imiquimod-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Common wart, anogenital human papillomavirus infection, superficial multifocal basal cell carcinoma, actinic keratosis (approved indication text is not available in the UK licence record)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-imiquimod-1 -->

*Note on evidence level:* The compiled data assigns L1, but by the stated criteria this is not supported. The only completed Phase 3 trial is a 20-patient single-arm study, and the second Phase 3 trial was terminated after 9 participants. Neither meets the bar of two completed Phase 3 RCTs. The supporting evidence is a Cochrane systematic review and other reviews, so L3 is the more defensible grade.

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of imiquimod as: Toll-like receptor 7 agonist ([ChEMBL CHEMBL1282 (imiquimod): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1282), CC BY-SA 3.0; accessed 2026-12-01.) Based on known pharmacology, imiquimod is a Toll-like receptor 7 (TLR7) agonist. It induces local interferon-alpha, TNF-alpha and IL-12 production and promotes Th1-type cell-mediated immunity. This supports clearance of dysplastic and premalignant epithelium.

Actinic keratosis, a premalignant skin lesion, is already among imiquimod's established indications, so this prediction is largely consistent with existing use. Extension to other premalignant sites is biologically plausible. These include vulval, anal and cervical intraepithelial neoplasia, which are HPV-associated and covered by systematic reviews. The prediction is therefore best read as a broadening of an existing indication rather than a wholly new one.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00175643](https://clinicaltrials.gov/study/NCT00175643) | Phase 3 | Completed | 20 | Open-label, single-arm study of imiquimod 5% cream, 3 days per week in 1 or 2 cycles, for actinic keratoses on the head. It assessed duration of effect. Small, so supportive only. |
| [NCT02329171](https://clinicaltrials.gov/study/NCT02329171) | Phase 3 | Terminated | 9 | Randomised trial of topical imiquimod for high-grade cervical intraepithelial neoplasia, as an alternative to LLETZ excision. Terminated early with 9 participants, so it is underpowered and cannot support efficacy conclusions. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23235673](https://pubmed.ncbi.nlm.nih.gov/23235673/) | 2012 | Cochrane systematic review | Cochrane Database Syst Rev | Interventions for anal canal intraepithelial neoplasia, a premalignant HPV-associated condition. |
| [21491403](https://pubmed.ncbi.nlm.nih.gov/21491403/) | 2011 | Cochrane systematic review | Cochrane Database Syst Rev | Medical interventions for high-grade vulval intraepithelial neoplasia, where surgery has high morbidity and relapse. |
| [26516853](https://pubmed.ncbi.nlm.nih.gov/26516853/) | 2015 | Review | Int J Mol Sci | Combined treatments with photodynamic therapy for non-melanoma skin cancer. |
| [20505896](https://pubmed.ncbi.nlm.nih.gov/20505896/) | 2010 | Review | Skin Therapy Lett | Current management of actinic keratoses, including topical field therapies. |
| [15584683](https://pubmed.ncbi.nlm.nih.gov/15584683/) | 2004 | Review | Semin Cutan Med Surg | Topical strategies for non-melanoma skin cancer and precursor lesions, including imiquimod, fluorouracil and diclofenac. |
| [30284955](https://pubmed.ncbi.nlm.nih.gov/30284955/) | 2019 | Case report | Int J STD AIDS | Successful treatment of high-grade vulval intra-epithelial neoplasia with imiquimod 5% in a renal transplant recipient. |
| [15601490](https://pubmed.ncbi.nlm.nih.gov/15601490/) | 2004 | Case report | Int J STD AIDS | Clearance of penile bowenoid papulosis with imiquimod 5% cream, well tolerated. |
| [29500135](https://pubmed.ncbi.nlm.nih.gov/29500135/) | 2018 | Preclinical (rat) | Urol Oncol | Pharmacokinetics of TLR7 agonists given intravesically, under investigation for bladder cancer. |

<!-- review:begin uk-lt-20261225-imiquimod-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Imiquimod as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01926496](https://clinicaltrials.gov/study/NCT01926496) | Risk of Squamous Cell Carcinoma on Skin Areas Treated With Ingenol Mebutate Gel, 0.015% and Imiquimod Cream, 5% | Phase 4 | Completed | 485 | Ninewells Hospital · Cumberland Infirmary · Heavitree Hospital and 13 more site(s) | 2013-09-11 – 2019-07-11 |
| [NCT01161888](https://clinicaltrials.gov/study/NCT01161888) | Effect of Topical Imiquimod on Lentigo Maligna | Phase 4 | Completed | 30 | Dr J Marsden | 2010-06 – 2012-03 |
| [NCT00066872](https://clinicaltrials.gov/study/NCT00066872) | Topical Imiquimod Compared With Surgery in Treating Patients With Basal Cell Skin Cancer | Phase 3 | Completed | 500 | Chesterfield Royal Hospital · Queen's Medical Centre · Solihull Hospital | 2002-10 – 2010-04 |
| [NCT00785122](https://clinicaltrials.gov/study/NCT00785122) | IMA910 Plus GM-CSF With Low-dose Cyclophosphamide Pre-treatment in Advanced Colorectal Carcinoma Patients Following a Successful 12 Week First-line Tr… | Phase 1/2 | Completed | 92 | The Royal Sussex County Hospital, CIR-Unit · University of Cambridge, Department of Oncology · Velindre Cancer Centre and 4 more site(s) | 2008-06 – 2013-05 |
| [NCT00596336](https://clinicaltrials.gov/study/NCT00596336) | Study of Immune Responses to Influenza Vaccination With or Without Imiquimod Application in Untreated CLL Patients | Phase 2 | Terminated | 24 | Royal Bournemouth hospital | 2007-10 – 2017-03-15 |
| [NCT00463359](https://clinicaltrials.gov/study/NCT00463359) | A Pilot Study of the Treatment of Facial Nodular and Nodulocystic Basal Cell Carcinoma With Double Curettage and Cautery Followed by Application of Im… | N/A | Unknown | 50 | Dermatology Department, Western Infirmary | – |
| [NCT02052687](https://clinicaltrials.gov/study/NCT02052687) | A First-in-human Study to Evaluate the Safety, Tolerability and Pharmacokinetics of LFX453 | Phase 1 | Completed | 41 | Novartis Investigative Site | 2014-01 – 2014-06 |
| [NCT07925996](https://clinicaltrials.gov/study/NCT07925996) | Dermal Priming in Enhancing Vaccine Immunogenicity | N/A | Recruiting | 28 | Cambridge University Hospitals NHS Foundation Trust | 2025-12-15 – 2027-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-imiquimod-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1307000V0AAABAB | Imiquimod 3.75% cream 250mg sachets | Imiquimod |
| 1307000V0AAAAAA | Imiquimod 5% cream 250mg sachets | Imiquimod |
| 1307000V0BBAAAA | Aldara 5% cream 250mg sachets | Imiquimod |
| 1307000V0BDAAAA | Bascellex 50mg/g cream 250mg sachets | Imiquimod |
| 1307000V0BCAAAB | Zyclara 3.75% cream 250mg sachets | Imiquimod |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier does not follow the usual MHRA "PL" format, so please verify it against the MHRA record. NICE appraisal and BNF classification details were not available.

<!-- review:begin uk-lic-20261106-imiquimod-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is the only authorisation in the data compiled for this report. The identifier does not follow the usual MHRA "PL" format, so please verify it against the MHRA record." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-imiquimod-1 -->

<!-- review:begin uk-lf-20261225-imiquimod-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Imiquimod the data hold 5 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Skin | 5 |
| Single ingredient or combination | Combination product | 3 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Imiquimod | 2 |
| BNF product | Aldara | 1 |
| BNF product | Bascellex | 1 |
| BNF product | Zyclara | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 5 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-imiquimod-1 -->

## Cytotoxicity

Imiquimod is an immune response modifier rather than a conventional cytotoxic, and it is applied topically. Cytotoxic handling requirements are therefore not expected to apply. Please refer to the SmPC warnings and precautions.

## Safety Considerations

- **Contraindications (TxGNN model (deep learning) associations, not label text; they may reflect similarities the model learned between related diseases, not biological evidence):** photoparoxysmal response, photosensitivity disease, autoimmune disease, graft versus host disease and sunburn.
- **Drug Interactions:** 59 potential interactions were identified, all with an unspecified severity level. Examples include warfarin, clopidogrel, prednisolone, prednisone, budesonide, hydroxychloroquine and ibuprofen. These need clinical review before any conclusions are drawn.
- **Literature safety signals:** case reports describe malignant conversion of oral papillomatosis during imiquimod treatment, erythema multiforme, lichen planopilaris, and a mucinous carcinoma arising during treatment of extramammary Paget disease. These are isolated reports, but they support careful lesion monitoring.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
The prediction overlaps with an established use (actinic keratosis) and has a plausible TLR7-mediated mechanism. Systematic reviews support use in HPV-related intraepithelial neoplasia. However, the trials are small or terminated, so confirmatory evidence is lacking.

**To proceed, the following is needed:**
- Adequately powered RCTs in specific premalignant sites, particularly cervical, vulval and anal intraepithelial neoplasia
- Verified UK licence details, including approved indications, dosage form and the MHRA reference
- SmPC warnings, contraindications and mechanism of action data (currently missing)
- Review of the interaction data and a monitoring plan for autoimmune, immunosuppressed and photosensitive patients

*Other predicted indications (ranks 2–10) are not covered in detail here. They rest on L3–L5 evidence at most, such as scoping reviews, animal models and case reports, and are not recommended for progression at this stage.*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is the only authorisation in the data compiled for this report" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-12-01; earlier version kept in the record) | [ChEMBL CHEMBL1282 (imiquimod): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1282) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Common wart, anogenital human papillomavirus infection, superficial multifocal basal cell carcinoma, actinic keratosis (approved indication text is not available in the UK licence record) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 5 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

