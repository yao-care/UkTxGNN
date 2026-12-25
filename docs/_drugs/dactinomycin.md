---
layout: default
title: Dactinomycin
parent: Model Prediction Only (L5)
nav_order: 202
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Dactinomycin: predicted new indication Relapsing-remitting multiple sclerosis (evidence level L5). Approved use: Ewing sarcoma, testicular germ cell tumours…"
monitor_inn: "Dactinomycin"
predicted_indications: ["relapsing-remitting multiple sclerosis", "liver sarcoma", "upper aerodigestive tract neoplasm", "head and neck cancer"]
---

# Dactinomycin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Dactinomycin: From Ewing Sarcoma and Other Paediatric and Germ Cell Tumours to Relapsing-Remitting Multiple Sclerosis
{: .text-alpha }

## One-Sentence Summary

Dactinomycin is a cytotoxic antibiotic originally used for Ewing sarcoma, rhabdomyosarcoma, Wilms tumour, gestational trophoblastic neoplasm and testicular germ cell tumours.
The TxGNN model's top-ranked prediction is **relapsing-remitting multiple sclerosis**, but there are **no clinical trials and no publications** supporting it. The better-supported predictions are rhabdomyosarcoma-family and soft tissue sarcoma sites, which largely fall within existing indications.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Ewing sarcoma, testicular germ cell tumours, gestational trophoblastic neoplasm, rhabdomyosarcoma, Wilms tumour (the MHRA indication text is not available in the data compiled for this report) |
| Predicted New Indication | Relapsing-remitting multiple sclerosis (top-ranked prediction) |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 (top prediction); L3 for the rhabdomyosarcoma-related predictions |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (2 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 2 |
| Recommended Decision | Hold (for relapsing-remitting multiple sclerosis) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for dactinomycin: "Dactinomycin is a cytotoxic actinomycin that binds DNA and inhibits RNA synthesis. The cytotoxic activity of dactinomycin has been demonstrated in animal models of different human cancers." ([DailyMed: dactinomycin prescribing information, Eugia US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5da55538-2602-4704-a9da-603c9f7ff7dc), label version 2024-06-18; accessed 2026-11-19.) Dactinomycin is known to be a DNA-intercalating, transcription-inhibiting cytotoxic agent. Its efficacy in rhabdomyosarcoma, Ewing sarcoma and Wilms tumour is well established, mainly within multi-agent regimens such as VAC (vincristine, dactinomycin, cyclophosphamide).

**Relapsing-remitting multiple sclerosis (rank 1):** No plausible immunomodulatory rationale is supported by the supplied data. Dactinomycin is strongly myelosuppressive and hepatotoxic. The very high score is a purely computational output and cannot be checked against a known mechanism.

**Rhabdomyosarcoma-family predictions (ranks 2–6):** These are biologically coherent because dactinomycin is a backbone agent in rhabdomyosarcoma. The predicted entities (vaginal botryoid-type, extrahepatic bile duct, parameningeal and prostate embryonal rhabdomyosarcoma) are anatomical or histological subtypes of an existing indication rather than genuinely new uses.

**Liver sarcoma, upper aerodigestive tract neoplasm and head and neck cancer (ranks 7–9):** The linked literature mainly concerns paediatric sarcomas (for example, undifferentiated embryonal sarcoma of the liver and head and neck rhabdomyosarcoma). The signal does not extend to epithelial carcinomas such as squamous cell carcinoma of the head and neck.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for any of the predicted indications.

---

## Literature Evidence

No literature was linked to the top-ranked prediction (relapsing-remitting multiple sclerosis). The table below shows the most relevant publications for the best-supported predictions, prioritising cooperative-group studies and those directly addressing dactinomycin-containing regimens. Several retrieved items are indirect and are not listed.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19770373](https://pubmed.ncbi.nlm.nih.gov/19770373/) | 2009 | Clinical trial (COG D9803) | J Clin Oncol | Compared standard VAC with VAC alternating with vincristine, topotecan and cyclophosphamide in intermediate-risk rhabdomyosarcoma (parameningeal prediction) |
| [11408506](https://pubmed.ncbi.nlm.nih.gov/11408506/) | 2001 | Cooperative-group trial results | J Clin Oncol | Intergroup Rhabdomyosarcoma Study IV: risk-based surgery, radiotherapy and chemotherapy in non-metastatic disease |
| [39058728](https://pubmed.ncbi.nlm.nih.gov/39058728/) | 2024 | Cooperative-group trial results | Cancer | EpSSG RMS 2005: reduced-dose alkylator chemotherapy plus radiotherapy in standard-risk non-alveolar rhabdomyosarcoma |
| [33567392](https://pubmed.ncbi.nlm.nih.gov/33567392/) | 2021 | Prospective cohort | Eur J Cancer | EpSSG RMS2005: reduced chemotherapy in completely resected embryonal rhabdomyosarcoma |
| [12586800](https://pubmed.ncbi.nlm.nih.gov/12586800/) | 2003 | Cohort | J Clin Oncol | Outcomes of non-orbital, non-parameningeal head and neck rhabdomyosarcoma in IRS-III and IV |
| [22104356](https://pubmed.ncbi.nlm.nih.gov/22104356/) | 2012 | Cohort | Int J Radiat Oncol Biol Phys | Reduced-dose radiotherapy and local control in low-risk rhabdomyosarcoma (COG D9602) |
| [21671362](https://pubmed.ncbi.nlm.nih.gov/21671362/) | 2011 | Retrospective cohort | Pediatr Blood Cancer | Toxicity of dactinomycin and vincristine in childhood cancer; evidence-based dosing guidance is lacking |
| [15143082](https://pubmed.ncbi.nlm.nih.gov/15143082/) | 2004 | Retrospective cohort | J Clin Oncol | Age is a risk factor for hepatopathy with VAC therapy in rhabdomyosarcoma |
| [37814737](https://pubmed.ncbi.nlm.nih.gov/37814737/) | 2023 | Case series/Review | Cureus | Paediatric undifferentiated embryonal sarcoma of the liver treated with neoadjuvant multi-agent chemotherapy including dactinomycin |
| [34900598](https://pubmed.ncbi.nlm.nih.gov/34900598/) | 2022 | Case report and review | Urol Case Rep | Adult prostate embryonal rhabdomyosarcoma treated with dactinomycin, vincristine and cyclophosphamide; the patient died of the disease |

---

<!-- review:begin uk-lt-20261225-dactinomycin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Dactinomycin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00379457](https://clinicaltrials.gov/study/NCT00379457) | Combination Chemotherapy in Treating Young Patients With Nonmetastatic Rhabdomyosarcoma | Phase 3 | Unknown | 600 | Birmingham Children's Hospital · Institute of Child Health at University of Bristol · Addenbrooke's Hospital and 16 more site(s) | 2006-06 |
| [NCT00002898](https://clinicaltrials.gov/study/NCT00002898) | Surgery Followed by Chemotherapy in Treating Young Patients With Soft Tissue Sarcoma | Phase 3 | Completed | 400 | Institute of Child Health | 1995-01 – 2009-12 |
| [NCT00047138](https://clinicaltrials.gov/study/NCT00047138) | Chemotherapy Before and After Surgery in Treating Children With Wilm's Tumor | Phase 3 | Unknown | 350 | Royal Marsden - Surrey | 2001-01 |
| [NCT01535053](https://clinicaltrials.gov/study/NCT01535053) | Dactinomycin or Methotrexate in Treating Patients With Low-Risk Gestational Trophoblastic Neoplasia | Phase 3 | Completed | 57 | Weston Park Hospital | 2012-06-18 – 2020-07-17 |
| [NCT00002516](https://clinicaltrials.gov/study/NCT00002516) | Combination Chemotherapy Plus Surgery and Radiation Therapy in Treating Patients With Ewing's Sarcoma | Phase 3 | Unknown | – | Royal Victoria Infirmary | 1992-07 |
| [NCT04625907](https://clinicaltrials.gov/study/NCT04625907) | FaR-RMS: An Overarching Study for Children and Adults With Frontline and Relapsed RhabdoMyoSarcoma | Phase 1/2 | Recruiting | 1672 | Royal Marsden Hospital · Royal Aberdeen Children's Hospital · Belfast City Hospital and 28 more site(s) | 2020-09-17 – 2030-06 |
| [NCT00025103](https://clinicaltrials.gov/study/NCT00025103) | Chemotherapy Followed by Surgery and Radiation Therapy With or Without Stem Cell Transplant in Treating Patients With Relapsed or Refractory Wilms' Tu… | Phase 2 | Unknown | 75 | Birmingham Children's Hospital · Bristol Royal Hospital for Children · Addenbrooke's Hospital and 16 more site(s) | 2001-05 |
| [NCT06309732](https://clinicaltrials.gov/study/NCT06309732) | GAMEC-II, Risk-adapted Protocol for Relapsed Germ Cell Tumours (GCT) | Phase 2 | Completed | 36 | Barts and the London NHS Trust | 2006-07 – 2014-01 |
| [NCT00025441](https://clinicaltrials.gov/study/NCT00025441) | Combination Chemotherapy in Treating Children With Metastatic Rhabdomyosarcoma or Other Malignant Mesenchymal Tumors | Phase 2 | Completed | – | Birmingham Children's Hospital · Bristol Royal Hospital for Children · Addenbrooke's Hospital at Cambridge University Hospitals NHS Foundation Trust and 16 more site(s) | 1998-11 – 2010-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-dactinomycin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0801020D0AAAAAA | Dactinomycin 500microgram inj vials | Dactinomycin |
| 0801020D0BBAAAA | Cosmegen Lyovac 500microgram inj vials | Dactinomycin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

BNF section 8.1.2 (cytotoxic antibiotics) is the relevant classification for this product. The number above is a BNF product code rather than a PL number.

---

<!-- review:begin uk-lf-20261225-dactinomycin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Dactinomycin the data hold 2 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Malignant Disease and Immunosuppression | 2 |
| Single ingredient or combination | Single ingredient | 1 |
| Single ingredient or combination | Combination product | 1 |
| BNF product | Dactinomycin | 1 |
| BNF product | Cosmegen Lyovac | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 2 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-dactinomycin-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antitumour antibiotic, DNA intercalator) |
| Myelosuppression Risk | High (leucopenia, neutropenia, thrombocytopenia and anaemia appear among the contraindication signals) |
| Emetogenicity Classification | High to moderate; please refer to the SmPC |
| Monitoring Items | FBC with differential, liver function (hepatopathy and hepatic veno-occlusive disease risk) and renal function |
| Handling Protection | Must follow local cytotoxic drug handling regulations; it is also a severe tissue irritant if extravasated |

---

## Safety Considerations

- **Contraindication and warning signals (knowledge graph, not label text):** liver disease, gallbladder disease, thrombocytopenia, neutropenia, agranulocytosis, leukopenia, anaemia (including macrocytic and aplastic anaemia), varicella zoster infection and herpes zoster, hepatic vein thrombosis and Budd-Chiari syndrome.
- **Hepatotoxicity:** Age is a risk factor for hepatopathy with VAC regimens (PMID 15143082), which is relevant to the liver sarcoma prediction.
- **Drug interactions:** 100 interactions were identified. Those graded **Major** are deferiprone and samarium (153Sm) lexidronam (both likely to add to myelosuppression). Those graded **Moderate** include palifermin, strontium chloride Sr-89, fostamatinib, mercaptopurine, roflumilast and chloramphenicol. Levofloxacin is graded Minor. Several others (for example, ondansetron, granisetron, metoclopramide, dexamethasone, leucovorin and folic acid) are of unknown severity.

Label-based warnings and contraindications were not available. Please refer to the SmPC and BNF, and report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold** (relapsing-remitting multiple sclerosis and the other L5 predictions). Rhabdomyosarcoma-family and sarcoma-site predictions are **Research Questions** at L3.

**Rationale:**
- The top-ranked prediction, multiple sclerosis, has no trials or publications and no plausible mechanism, and dactinomycin carries significant myelosuppressive and hepatotoxic risk. It should not be pursued on the current data.
- The L3 predictions mostly reflect existing rhabdomyosarcoma practice rather than true repurposing. The head and neck and upper aerodigestive tract signals come from sarcomas, not carcinomas, and should not be generalised.

**To proceed, the following is needed:**
- Mechanism of action data and a mechanistic assessment for any immune-mediated indication
- The MHRA SmPC indication text, warnings and contraindications to confirm which predicted sarcoma sites are already covered
- Dactinomycin-specific outcome data, as distinct from combination-regimen data, for the sarcoma subtypes
- A hepatic and haematological monitoring plan, especially for liver involvement and adult patients
- Confirmation of the UK product details, including the PL number and dosage form

<!-- review:begin uk-lic-20261124d-dactinomycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the licence record, including the PL number and dosage form" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-dactinomycin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: dactinomycin prescribing information, Eugia US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5da55538-2602-4704-a9da-603c9f7ff7dc) |
| 2026-11-24 | Corrected: "Confirmation of the licence record, including the PL number and dosage form" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 2 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

