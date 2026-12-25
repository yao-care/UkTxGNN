---
layout: default
title: Lenalidomide
parent: High Evidence (L1-L2)
nav_order: 365
evidence_level: L2
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Lenalidomide"
predicted_indications: ["myeloid leukemia", "refractory cytopenia of childhood", "aregenerative anemia", "severe congenital hypochromic anemia with ringed sideroblasts"]
description: "Lenalidomide: predicted new indication Myeloid leukemia (evidence level L2). In the UK: 14 NHSBSA BNF presentation codes"
---

# Lenalidomide
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **4** 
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

## Lenalidomide: Myeloid leukemia
{: .text-alpha }

## One-Sentence Summary

Lenalidomide is an oral immunomodulatory drug, originally used for plasma cell myeloma, mantle cell lymphoma and myelodysplastic syndrome (MDS).
The TxGNN model predicts it may be effective for **myeloid leukaemia**,
with **45 clinical trials** (mostly Phase 1/2) and **19 publications** (mainly reviews) currently supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Myeloid leukemia |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L2 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (14 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 14 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

Lenalidomide is a cereblon E3 ligase modulator. It promotes degradation of the transcription factors IKZF1 and IKZF3, and of CK1α, which drives its activity in del(5q) MDS. It also activates natural killer (NK) and T cells and has anti-angiogenic effects. This description is based on the mechanistic rationale assessed for the prediction. According to the Mechanism of Action section of the US FDA-approved prescribing information for lenalidomide: "Lenalidomide is an analogue of thalidomide with immunomodulatory, antiangiogenic, and antineoplastic properties. Cellular activities of lenalidomide are mediated through its target cereblon, a component of a cullin ring E3 ubiquitin ligase enzyme complex." ([DailyMed: Revlimid (lenalidomide) prescribing information, Celgene Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5fa97bf5-28a2-48f1-8955-f56012d296be), label version 2023-03-24; accessed 2026-11-19.)

Myeloid leukaemia, including acute myeloid leukaemia (AML), is biologically close to MDS, where lenalidomide is already established. MDS frequently progresses to AML, and the same pathways (cereblon-mediated degradation, immune activation) could plausibly act in myeloid malignancies.

Activity in AML without del(5q) is likely to be modest. The most sensible approaches are combination with hypomethylating agents (such as azacitidine) or chemotherapy, or use as post-remission maintenance.

---

## Clinical Trial Evidence

The data include 45 registered trials for this prediction. The 10 most relevant are listed below. The only Phase 3 trials found are NCT00843882 (an MDS trial) and NCT04490707 (AML, status unknown). No completed Phase 3 trial specifically in myeloid leukaemia was identified.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02126553](https://clinicaltrials.gov/study/NCT02126553) | Phase 2 | Completed | 29 | Lenalidomide maintenance in high-risk AML in remission |
| [NCT00360672](https://clinicaltrials.gov/study/NCT00360672) | Phase 2 | Completed | 27 | Single-agent lenalidomide in relapsed/refractory AML or high-risk MDS with chromosome 5 abnormalities |
| [NCT00352001](https://clinicaltrials.gov/study/NCT00352001) | Phase 1/2 | Completed | 37 | Lenalidomide plus azacitidine in advanced MDS |
| [NCT00831766](https://clinicaltrials.gov/study/NCT00831766) | Phase 1/2 | Completed | 51 | Idarubicin and cytarabine followed by lenalidomide in RAEB-2 MDS or untreated AML; supports feasibility |
| [NCT01358734](https://clinicaltrials.gov/study/NCT01358734) | Phase 2 | Completed | 88 | Lenalidomide, sequential azacitidine plus lenalidomide, or azacitidine alone in older patients with newly diagnosed AML |
| [NCT01301820](https://clinicaltrials.gov/study/NCT01301820) | Phase 2 | Completed | 120 | Alternating lenalidomide and azacitidine maintenance in first remission in elderly AML |
| [NCT01522976](https://clinicaltrials.gov/study/NCT01522976) | Phase 2/3 | Active, not recruiting | 282 | Azacitidine with lenalidomide or vorinostat versus azacitidine alone in higher-risk MDS and CMML |
| [NCT00352365](https://clinicaltrials.gov/study/NCT00352365) | Phase 2 | Completed | 41 | Lenalidomide in older patients with untreated del(5q) AML who declined induction chemotherapy |
| [NCT04490707](https://clinicaltrials.gov/study/NCT04490707) | Phase 3 | Unknown | 60 | Azacitidine plus lenalidomide maintenance guided by MRD in elderly or unfit AML patients |
| [NCT01254578](https://clinicaltrials.gov/study/NCT01254578) | Phase 1 | Completed | 17 | Lenalidomide maintenance after allogeneic transplant in high-risk haematological malignancies |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32899586](https://pubmed.ncbi.nlm.nih.gov/32899586/) | 2020 | Review | Cancers | Immunomodulatory drugs in AML treatment |
| [23316859](https://pubmed.ncbi.nlm.nih.gov/23316859/) | 2013 | Review | Expert Opin Investig Drugs | Lenalidomide as a novel AML treatment; approved in del(5q) MDS, trials ongoing in higher-risk MDS and AML |
| [39881283](https://pubmed.ncbi.nlm.nih.gov/39881283/) | 2025 | Preclinical | Cell Mol Biol Lett | KDM5C stabilises cereblon and increases the sensitivity of AML cells to lenalidomide |
| [37288607](https://pubmed.ncbi.nlm.nih.gov/37288607/) | 2023 | Review | Am J Hematol | MDS update on diagnosis, risk stratification and management |
| [42400116](https://pubmed.ncbi.nlm.nih.gov/42400116/) | 2026 | Review | Am J Hematol | 2026 update on MDS diagnosis, risk stratification and management |
| [37874917](https://pubmed.ncbi.nlm.nih.gov/37874917/) | 2023 | Review | Blood | Clinical decision-making and treatment of MDS |
| [29795386](https://pubmed.ncbi.nlm.nih.gov/29795386/) | 2018 | Review | Blood Cancer J | Current MDS treatment algorithm |
| [24656536](https://pubmed.ncbi.nlm.nih.gov/24656536/) | 2014 | Review | Lancet | Overview of MDS, including progression to AML |
| [17488990](https://pubmed.ncbi.nlm.nih.gov/17488990/) | 2007 | Review | J Clin Oncol | AML and MDS in older patients |
| [22483153](https://pubmed.ncbi.nlm.nih.gov/22483153/) | 2012 | Review | Curr Cancer Drug Targets | Novel and emerging drugs for AML |

No randomised controlled trial publication specific to myeloid leukaemia was identified in the data compiled for this report.

---

<!-- review:begin uk-lt-20261225-lenalidomide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lenalidomide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01554852](https://clinicaltrials.gov/study/NCT01554852) | Use of Thalidomide, Lenalidomide, Carfilzomib, Bortezomib and Vorinostat in the Initial Treatment of Newly Diagnosed Multiple Myeloma Patients | Phase 3 | Unknown | 4420 | 112 sites UK wide | 2010-05 – 2022-12 |
| [NCT00689936](https://clinicaltrials.gov/study/NCT00689936) | Study to Determine Efficacy and Safety of Lenalidomide Plus Low-dose Dexamethasone Versus Melphalan, Prednisone, Thalidomide in Patients With Previous… | Phase 3 | Completed | 1623 | Gwynedd Hospital · Royal United Hospital · Belfast City Hospital Haematology Department and 14 more site(s) | 2008-08-21 – 2016-07-14 |
| [NCT05243797](https://clinicaltrials.gov/study/NCT05243797) | Phase 3 Study of Teclistamab in Combination With Lenalidomide and Teclistamab Alone Versus Lenalidomide Alone in Participants With Newly Diagnosed Mul… | Phase 3 | Active Not Recruiting | 1594 | Hammersmith Hospital - Imperial College NHS Healthcare Trust · University College London (UCL) · The Royal Marsden Hospital | 2022-09-08 – 2032-04 |
| [NCT05552222](https://clinicaltrials.gov/study/NCT05552222) | A Study of Teclistamab in Combination With Daratumumab and Lenalidomide (Tec-DR) and Talquetamab in Combination With Daratumumab and Lenalidomide (Tal… | Phase 3 | Recruiting | 1590 | University Hospitals Birmingham NHS Foundation Trust · Blackpool Victoria Hospital · Bristol NHS Foundation Trust and 6 more site(s) | 2022-10-25 – 2033-10-28 |
| [NCT05827016](https://clinicaltrials.gov/study/NCT05827016) | A Study to Compare Iberdomide Maintenance Versus Lenalidomide Maintenance Therapy Following Autologous Stem Cell Transplant in Participants With Newly… | Phase 3 | Active Not Recruiting | 1230 | Local Institution - 0173 · Local Institution - 0161 · Local Institution - 0156 and 6 more site(s) | 2023-06-22 – 2036-01-01 |
| [NCT07649525](https://clinicaltrials.gov/study/NCT07649525) | Personalising Treatment for Myeloma Patients Based on Initial Response to NHS Treatment and Their Overall Fitness Level | Phase 3 | Recruiting | 1226 | Bristol Haematology and Oncology Centre · Eastbourne District General Hospital · St James University Hospital and 2 more site(s) | 2026-07-03 – 2037-06 |
| [NCT06191744](https://clinicaltrials.gov/study/NCT06191744) | Study of Subcutaneous Epcoritamab in Combination With Intravenous Rituximab and Oral Lenalidomide (R2) to Assess Adverse Events and Change in Disease… | Phase 3 | Active Not Recruiting | 1095 | University Hospitals Plymouth NHS Trust /ID# 262671 · Hammersmith Hospital /ID# 261124 · Queen Alexandra Hospital /ID# 269708 and 3 more site(s) | 2024-02-05 – 2037-11 |
| [NCT05623020](https://clinicaltrials.gov/study/NCT05623020) | A Study to Learn About the Effects of the Combination of Elranatamab, Daratumumab and Lenalidomide Compared With Daratumumab, Bortezomib, Lenalidomide… | Phase 3 | Recruiting | 1060 | Leicester Royal Infirmary · Freeman Hospital · Guy's & St Thomas' NHS Foundation Trust and 8 more site(s) | 2022-11-10 – 2033-10-03 |
| [NCT00988208](https://clinicaltrials.gov/study/NCT00988208) | Study to Evaluate Safety and Effectiveness of Lenalidomide in Combination With Docetaxel and Prednisone for Patients With Castrate-Resistant Prostate… | Phase 3 | Completed | 1059 | Clatterbridge Centre for Oncology NHS Trust · Addenbrookes Hospital · Royal Surrey County Hospital and 6 more site(s) | 2009-11-11 – 2016-11-28 |
| [NCT07665450](https://clinicaltrials.gov/study/NCT07665450) | A Study of Ramantamig Plus Daratumumab Versus Daratumumab, Bortezomib, Lenalidomide, and Dexamethasone (DVRd) or Daratumumab, Lenalidomide, and Dexame… | Phase 3 | Recruiting | 1000 | University Hospitals Birmingham NHS Foundation Trust · Blackpool Victoria Hospital · Bristol NHS Foundation Trust and 6 more site(s) | 2026-09-09 – 2035-02-02 |
| [NCT04824092](https://clinicaltrials.gov/study/NCT04824092) | Tafasitamab + Lenalidomide + R-CHOP Versus R-CHOP in Newly Diagnosed High-intermediate and High Risk DLBCL Patients | Phase 3 | Active Not Recruiting | 899 | MorphoSys Research Site | 2021-05-11 – 2027-11-01 |
| [NCT05317416](https://clinicaltrials.gov/study/NCT05317416) | Study With Elranatamab Versus Lenalidomide in Patients With Newly Diagnosed Multiple Myeloma After Transplant | Phase 3 | Active Not Recruiting | 854 | Addenbrooke's Hospital · Queen Elizabeth Hospital Birmingham · Belfast City Hospital and 3 more site(s) | 2022-03-25 – 2029-10-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 88 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-lenalidomide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0802040Y0AAABAB | Lenalidomide 10mg capsules | Lenalidomide |
| 0802040Y0AAACAC | Lenalidomide 15mg capsules | Lenalidomide |
| 0802040Y0AAAEAE | Lenalidomide 2.5mg capsules | Lenalidomide |
| 0802040Y0AAAGAG | Lenalidomide 20mg capsules | Lenalidomide |
| 0802040Y0AAADAD | Lenalidomide 25mg capsules | Lenalidomide |
| 0802040Y0AAAAAA | Lenalidomide 5mg capsules | Lenalidomide |
| 0802040Y0AAAFAF | Lenalidomide 7.5mg capsules | Lenalidomide |
| 0802040Y0BBABAB | Revlimid 10mg capsules | Lenalidomide |
| 0802040Y0BBACAC | Revlimid 15mg capsules | Lenalidomide |
| 0802040Y0BBAEAE | Revlimid 2.5mg capsules | Lenalidomide |
| 0802040Y0BBAGAG | Revlimid 20mg capsules | Lenalidomide |
| 0802040Y0BBADAD | Revlimid 25mg capsules | Lenalidomide |
| 0802040Y0BBAAAA | Revlimid 5mg capsules | Lenalidomide |
| 0802040Y0BBAFAF | Revlimid 7.5mg capsules | Lenalidomide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Verify the PL number and indications against the MHRA record, the SmPC and NICE appraisals before use.

<!-- review:begin uk-lic-20261106-lenalidomide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is recorded as valid. The record carries a BNF-style code rather than a standard MHRA PL number, and no approved indication text or manufacturer is listed. Verify the PL number and indications against the MHRA record, the SmPC and NICE appraisals before use." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-lenalidomide-1 -->

---

<!-- review:begin uk-lf-20261225-lenalidomide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Lenalidomide the data hold 14 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 14 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 7 |
| BNF product | Lenalidomide | 7 |
| BNF product | Revlimid | 7 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 14 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-lenalidomide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Immunomodulatory agent (thalidomide analogue; not a conventional cytotoxic) |
| Myelosuppression Risk | High; neutropenia and thrombocytopenia are well-recognised (knowledge-graph contraindication data list thrombocytopenia, neutropenia and agranulocytosis) |
| Emetogenicity Classification | Low |
| Monitoring Items | Full blood count with differential, renal function; please refer to the SmPC warnings and precautions for the full schedule |
| Handling Protection | Please refer to the SmPC; lenalidomide is teratogenic, so pregnancy prevention requirements and careful capsule handling apply |

---

## Safety Considerations

Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the SmPC and BNF for these.

- **Knowledge-graph contraindication signals** (not label text): thrombocytopenia, neutropenia, agranulocytosis, pulmonary embolism, impaired renal function, cancer and embryoma.
- **Drug Interactions**: 100 potential interactions were identified. Those rated Major are **rosuvastatin** and **simvastatin**. Those rated Moderate are **eliglustat** and **naltrexone**. Many others (for example metformin, omeprazole, prednisone, morphine) have no severity grading.

Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Multiple completed Phase 2 trials, mostly combination or maintenance studies in AML and high-risk MDS, together with an established MDS indication, support biological plausibility (Evidence Level L2). However, the trials are small and largely single-arm, and activity outside del(5q) disease is likely modest, so use should stay within a research setting.

**To proceed, the following is needed:**
- Randomised, adequately powered trials in myeloid leukaemia, ideally in combination with azacitidine or as post-remission maintenance
- Confirmation of MHRA authorisation details and approved indications for the UK products
- Label-based warnings and contraindications from the SmPC, and a review of the statin interactions
- A haematological monitoring plan (myelosuppression) and adherence to pregnancy prevention requirements
- Detailed mechanism of action data

<!-- review:begin uk-lic-20261124c-lenalidomide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of MHRA authorisation details and approved indications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-lenalidomide-1 -->

---

### Note on Other Predictions

The other predicted indications are weaker and should not be prioritised:
- **Refractory cytopenia of childhood** (0.9935, L3): one Phase 1 paediatric safety study; research question.
- **Aregenerative anaemia** (0.9932, L3): indirect evidence only; research question.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is recorded as valid. The record carries a BNF-style code rather than a standard MHRA PL number, and no " | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism of action data were not available in the data compiled for this report, so this description is based on the mechanistic rationale assessed for the prediction" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Revlimid (lenalidomide) prescribing information, Celgene Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5fa97bf5-28a2-48f1-8955-f56012d296be) |
| 2026-11-24 | Corrected: "Confirmation of MHRA authorisation details and approved indications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 14 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

