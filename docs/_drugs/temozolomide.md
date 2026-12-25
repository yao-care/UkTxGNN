---
layout: default
title: Temozolomide
parent: Model Prediction Only (L5)
nav_order: 602
evidence_level: L5
indication_count: 1
monitor_inn: "Temozolomide"
predicted_indications: ["cauda equina neoplasm"]
last_modified_at: 2026-11-24
description: "Temozolomide: predicted new indication Cauda equina neoplasm (evidence level L5). In the UK: 18 NHSBSA BNF presentation codes"
---

# Temozolomide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Temozolomide: Cauda equina neoplasm
{: .text-alpha }

## One-Sentence Summary

Temozolomide is an oral alkylating chemotherapy agent, with relations recorded in the knowledge graph for anaplastic astrocytoma, astrocytoma (excluding glioblastoma) and brain glioblastoma.
The TxGNN model predicts it may be effective for **cauda equina neoplasm**, but there are **no registered clinical trials** and only **3 publications** (all case reports, one directly relevant), so the evidence is very limited.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina neoplasm |
| TxGNN Prediction Score | 0.9930 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Temozolomide is an oral alkylating agent. It methylates DNA (at O6-guanine, N7-guanine and N3-adenine), producing cytotoxic lesions and apoptosis in dividing cells. Its activity is greatest in tumours with MGMT promoter silencing. This description is based on general pharmacological knowledge. According to the Mechanism of Action section of the US FDA-approved prescribing information for temozolomide: "Temozolomide is not directly active but undergoes rapid nonenzymatic conversion at physiologic pH to the reactive compound 5-(3-methyltriazen-1-yl)-imidazole-4-carboxamide (MTIC). The cytotoxicity of MTIC is thought to be primarily due to DNA alkylation, mainly at the O 6 and N 7 positions of guanine, which causes DNA double strand breaks and results in programmed cell death." ([DailyMed: Temodar (temozolomide) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046a9011-3911-4d3f-a15f-fbb56d5aad56), label version 2026-02-20; accessed 2026-11-19.)

Cauda equina neoplasms are mostly myxopapillary ependymomas. These are glial tumours of the central nervous system. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The MGMT status of these tumours is not established in the data compiled, and the TxGNN score is a computational prediction, not clinical evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29270703](https://pubmed.ncbi.nlm.nih.gov/29270703/) | 2018 | Case report | European Spine Journal | Remarkable response to temozolomide in a relapsed spinal myxopapillary ependymoma with multiple recurrence and cerebrospinal dissemination |
| [42760727](https://pubmed.ncbi.nlm.nih.gov/42760727/) | 2026 | Case report | Medicine | Nasal NUT carcinoma with repeated responses during multimodal treatment including radiotherapy; not a cauda equina tumour |
| [18706663](https://pubmed.ncbi.nlm.nih.gov/18706663/) | 2009 | Case report | Neuro-Chirurgie | Neuromeningeal cryptococcosis in an immunocompromised child treated for pontine glioma; not relevant to efficacy in cauda equina tumours |

Only one report (a single case of spinal myxopapillary ependymoma) is close to the predicted disease, and it does not constitute a study of cauda equina neoplasm as a group.

---

<!-- review:begin uk-lt-20261225-temozolomide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Temozolomide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00943826](https://clinicaltrials.gov/study/NCT00943826) | A Study of Bevacizumab (Avastin®) in Combination With Temozolomide and Radiotherapy in Participants With Newly Diagnosed Glioblastoma | Phase 3 | Completed | 921 | Queen Elizabeth Medical Centre; Neurosurgery · Bristol Haematology and Oncology Centre · The Royal Marsden NHS Foundation Trust; Oncology and 6 more site(s) | 2009-06-29 – 2015-09-09 |
| [NCT04221035](https://clinicaltrials.gov/study/NCT04221035) | High-Risk Neuroblastoma Study 2 of SIOP-Europa-Neuroblastoma (SIOPEN) | Phase 3 | Recruiting | 800 | Royal Aberdeen Children's Hospital · Royal Belfast Hospital for Sick Children · Birmingham children's Hospital and 15 more site(s) | 2019-11-05 – 2032-11 |
| [NCT00626990](https://clinicaltrials.gov/study/NCT00626990) | Phase III Trial of Anaplastic Glioma Without 1p/19q Loss of Heterozygosity (LOH) | Phase 3 | Active Not Recruiting | 751 | University Hospitals Bristol NHS Foundation Trust - Bristol Haematology And Oncology Centre · Addenbrookes Hospital · Cheltenham General Hospital and 9 more site(s) | 2007-12 – 2029-12 |
| [NCT03345095](https://clinicaltrials.gov/study/NCT03345095) | A Phase III Trial of With Marizomib in Patients With Newly Diagnosed Glioblastoma | Phase 3 | Completed | 749 | NHS Lothian - Western General Hospital · Guy's and St Thomas' NHS - Guy s and St Thomas' NHS - Guy's Hospital · Sheffield Teaching Hospitals NHS Foundation Trust - Weston Park Hospital | 2018-07-26 – 2023-06-30 |
| [NCT01480479](https://clinicaltrials.gov/study/NCT01480479) | Phase III Study of Rindopepimut/GM-CSF in Patients With Newly Diagnosed Glioblastoma | Phase 3 | Completed | 745 | Royal Marsden NHS Foundation Trust · The Bristol Haematology and Oncology Centre · Edinburgh Cancer Centre Western General Hospital and 3 more site(s) | 2011-11 – 2016-11 |
| [NCT06556563](https://clinicaltrials.gov/study/NCT06556563) | EF-41/KEYNOTE D58: Phase 3 Study of Optune Concomitant With Temozolomide Plus Pembrolizumab in Newly Diagnosed Glioblastoma | Phase 3 | Active Not Recruiting | 741 | Charing Cross Hospital · Mount Vernon Cancer Centre · Queen Elizabeth and 8 more site(s) | 2025-02-03 – 2029-04 |
| [NCT02667587](https://clinicaltrials.gov/study/NCT02667587) | An Investigational Immuno-therapy Study of Temozolomide Plus Radiation Therapy With Nivolumab or Placebo, for Newly Diagnosed Patients With Glioblasto… | Phase 3 | Completed | 716 | Local Institution - 0066 · Local Institution - 0119 · Local Institution - 0068 and 1 more site(s) | 2016-05-09 – 2024-04-09 |
| [NCT00182819](https://clinicaltrials.gov/study/NCT00182819) | Radiation Therapy or Temozolomide in Treating Patients With Gliomas | Phase 3 | Completed | 709 | University Hospitals Bristol NHS Foundation Trust - Bristol Haematology And Oncology Centre · Clatterbridge Centre for Oncology · Addenbrooke's Hospital and 12 more site(s) | 2005-07 – 2014-05 |
| [NCT02573324](https://clinicaltrials.gov/study/NCT02573324) | A Study of ABT-414 in Participants With Newly Diagnosed Glioblastoma (GBM) With Epidermal Growth Factor Receptor (EGFR) Amplification | Phase 3 | Completed | 691 | Guys and St Thomas NHS Foundation Trust /ID# 142652 · University Hospitals Birmingham NHS Foundation Trust /ID# 154592 · Velindre University NHS Trust /ID# 141996 and 6 more site(s) | 2015-01-04 – 2022-04-04 |
| [NCT00257205](https://clinicaltrials.gov/study/NCT00257205) | CP-675,206 Versus Either Dacarbazine Or Temozolomide In Patients Without Prior Therapy | Phase 3 | Completed | 655 | Research Site | 2006-03 – 2010-08 |
| [NCT02617589](https://clinicaltrials.gov/study/NCT02617589) | An Investigational Immuno-therapy Study of Nivolumab Compared to Temozolomide, Each Given With Radiation Therapy, for Newly-diagnosed Patients With Gl… | Phase 3 | Completed | 560 | University College Hospital · Christie Hospital Nhs Found. Trust · Royal Marsden Hospital and 1 more site(s) | 2016-03-01 – 2022-03-04 |
| [NCT00052455](https://clinicaltrials.gov/study/NCT00052455) | Temozolomide Compared to Procarbazine, Lomustine, and Vincristine in Treating Patients With Recurrent Malignant Glioma | Phase 3 | Completed | 500 | Medical Research Council Clinical Trials Unit | 2002-10 – 2010-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 65 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-temozolomide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801050Y0AAAAAA | Temozolomide 100mg capsules | Temozolomide |
| 0801050Y0AAAEAE | Temozolomide 140mg capsules | Temozolomide |
| 0801050Y0AAAFAF | Temozolomide 180mg capsules | Temozolomide |
| 0801050Y0AAADAD | Temozolomide 20mg capsules | Temozolomide |
| 0801050Y0AAABAB | Temozolomide 250mg capsules | Temozolomide |
| 0801050Y0AAACAC | Temozolomide 5mg capsules | Temozolomide |
| 0801050Y0BBAAAA | Temodal 100mg capsules | Temozolomide |
| 0801050Y0BBAEAE | Temodal 140mg capsules | Temozolomide |
| 0801050Y0BBAFAF | Temodal 180mg capsules | Temozolomide |
| 0801050Y0BBADAD | Temodal 20mg capsules | Temozolomide |
| 0801050Y0BBABAB | Temodal 250mg capsules | Temozolomide |
| 0801050Y0BBACAC | Temodal 5mg capsules | Temozolomide |
| 0801050Y0BCACAA | Temomedac 100mg capsules | Temozolomide |
| 0801050Y0BCADAE | Temomedac 140mg capsules | Temozolomide |
| 0801050Y0BCAEAF | Temomedac 180mg capsules | Temozolomide |
| 0801050Y0BCABAD | Temomedac 20mg capsules | Temozolomide |
| 0801050Y0BCAFAB | Temomedac 250mg capsules | Temozolomide |
| 0801050Y0BCAAAC | Temomedac 5mg capsules | Temozolomide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

No approved indication text is available in the data compiled, so the original indications above are not confirmed licence wording.

<!-- review:begin uk-lic-20261106-temozolomide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The list contains one single-ingredient authorisation record, and it is complete. No approved indication text is available in the data compiled, so the original indications above are not confirmed licence wording." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-temozolomide-1 -->

---

<!-- review:begin uk-lf-20261225-temozolomide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Temozolomide the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 18 |
| Single ingredient or combination | Combination product | 12 |
| Single ingredient or combination | Single ingredient | 6 |
| BNF product | Temozolomide | 6 |
| BNF product | Temodal | 6 |
| BNF product | Temomedac | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-temozolomide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent) |
| Myelosuppression Risk | Please refer to the SmPC warnings and precautions. Knowledge-graph contraindication relations include thrombocytopenia, neutropenia, pancytopenia and aplastic anaemia, indicating haematological toxicity is a key concern |
| Emetogenicity Classification | Please refer to the SmPC warnings and precautions |
| Handling Protection | Follow local cytotoxic drug handling regulations |

---

## Safety Considerations

- **Contraindication relations recorded in the knowledge graph (not label text):** liver failure, thrombocytopenia, neutropenia, agranulocytosis, anaemia, macrocytic anaemia, pneumocystosis, pancytopenia, lymphopenia, myelodysplastic syndrome, idiopathic aplastic anaemia and aplastic anaemia.
- **Drug interactions:** 100 interactions were found in the interaction database. Of those shown, naltrexone is rated Moderate and levofloxacin Minor. The remainder shown (for example pantoprazole, omeprazole, lansoprazole, metformin, morphine, prednisone, hydrocortisone and doxycycline) have no assigned severity level.

Please refer to the SmPC and BNF for authoritative safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trials are registered, and the only directly relevant publication is a single case report in spinal myxopapillary ependymoma. The prediction therefore rests on model output and mechanistic reasoning, which places it at evidence level L5. The product has an established UK presence, but its safety profile includes significant haematological toxicity.

**To proceed, the following is needed:**
- Case series, registry data or prospective studies of temozolomide in myxopapillary ependymoma and other cauda equina tumours
- MGMT promoter status data for these tumours
- Detailed mechanism of action data
- Licence indication text and SmPC warnings and contraindications for the UK products
- A haematological monitoring and safety plan for use outside the current indications

<!-- review:begin uk-lic-20261124c-temozolomide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Licence indication text and SmPC warnings and contraindications for the UK product" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-temozolomide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The list contains one single-ingredient authorisation record, and it is complete" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism of action data are not available in the data compiled for this report, so this description is based on general pharmacological knowledge" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Temodar (temozolomide) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046a9011-3911-4d3f-a15f-fbb56d5aad56) |
| 2026-11-24 | Corrected: "Licence indication text and SmPC warnings and contraindications for the UK product" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

