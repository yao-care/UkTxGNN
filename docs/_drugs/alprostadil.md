---
layout: default
title: Alprostadil
parent: Model Prediction Only (L5)
nav_order: 42
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Alprostadil: predicted new indication Aortic malformation (evidence level L5). Approved use: Erectile dysfunction"
monitor_inn: "Alprostadil"
predicted_indications: ["aortic malformation", "congenital tricuspid stenosis", "congenital valvular dysplasia", "straddling or overriding tricuspid valve", "tricuspid valve prolapse (disease)", "anomaly of the tricuspid subvalvular apparatus", "double outlet right ventricle with atrioventricular septal defect, pulmonary stenosis, heterotaxy", "heart septal defect", "endemic goiter"]
---

# Alprostadil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Alprostadil: From Erectile Dysfunction and Ductal-Dependent Congenital Heart Disease to Aortic Malformation
{: .text-alpha }

## One-Sentence Summary

Alprostadil (prostaglandin E1) was originally used for erectile dysfunction and to keep the ductus arteriosus open in neonates with certain congenital heart defects.
The TxGNN model predicts it may be effective for **aortic malformation**, but this is largely a broader category of an existing indication (aortic coarctation), and the evidence is limited to **0 registered clinical trials** and **8 publications**, mostly case reports and perioperative studies.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Erectile dysfunction; congenital heart defects such as tricuspid atresia, aortic coarctation and tetralogy of Fallot (the UK BNF presentation code records have no indication text) |
| Predicted New Indication | Aortic malformation |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (37 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 37 |
| Recommended Decision | Hold (treat as a research question) |

<!-- review:begin uk-lic-20261124c-alprostadil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Erectile dysfunction; congenital heart defects such as tricuspid atresia, aortic coarctation and tetralogy of Fallot (the UK authorisation record has no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-alprostadil-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for alprostadil: "Alprostadil (PGE1) is a prostaglandin with a wide variety of pharmacological actions including vasodilation and inhibition of platelet aggregation. Alprostadil induces erection by relaxation of trabecular smooth muscle and by dilation of cavernosal arteries by binding to its receptors and increasing intracellular cyclic adenosine monophosphate (cAMP) levels via modulation of adenylate cyclase." ([DailyMed: Caverject (alprostadil) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a295fc1e-d82c-4f44-bc2d-a552bf594c98), label version 2024-05-13; accessed 2026-11-19.) Based on known pharmacology, alprostadil is a prostaglandin E1 analogue that relaxes the smooth muscle of the ductus arteriosus. Infusion keeps the ductus open in newborns whose circulation depends on it, which maintains pulmonary or systemic blood flow until surgery.

Aortic coarctation and interrupted aortic arch are already among alprostadil's original indications, so "aortic malformation" is largely a broader label for something already covered. The high TxGNN score is consistent with this overlap, and this is **not a truly novel repurposing signal**.

Separate perioperative and animal data suggest alprostadil may also have anti-inflammatory and cytoprotective effects. These include a reduced inflammatory response and lung injury after cardiopulmonary bypass in children with congenital heart disease, and attenuated ischaemia-reperfusion injury in rat skeletal muscle. None of these findings is specific to aortic malformation.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6763200](https://pubmed.ncbi.nlm.nih.gov/6763200/) | 1982 | Clinical evaluation/Review | Pharmacotherapy | Alprostadil infusion dilates the ductus, increases pulmonary blood flow and supports infants with congenital heart lesions that depend on a patent ductus |
| [19080093](https://pubmed.ncbi.nlm.nih.gov/19080093/) | 2008 | Clinical study (perioperative) | Zhonghua Yi Xue Za Zhi | Effects of alprostadil and ulinastatin on inflammatory response and lung injury after cardiopulmonary bypass in children with congenital heart disease |
| [15362549](https://pubmed.ncbi.nlm.nih.gov/15362549/) | 2004 | Review | Kyobu Geka | Transposition of the great arteries: the ductus is kept patent with alprostadil alfadex to prevent deterioration of left ventricular performance before arterial switch |
| [19068708](https://pubmed.ncbi.nlm.nih.gov/19068708/) | 2008 | Case report | Kyobu Geka | Neonate with interrupted aortic arch type B managed with alprostadil to keep the ductus open, then single-stage repair and continuous haemodiafiltration; survived |
| [30184041](https://pubmed.ncbi.nlm.nih.gov/30184041/) | 2018 | Case report | Braz J Cardiovasc Surg | Complex aortopulmonary window in a 9-year-old; milrinone and alprostadil used before surgery to counteract high lung pressure |
| [41167776](https://pubmed.ncbi.nlm.nih.gov/41167776/) | 2025 | Cohort | Zhonghua Fu Chan Ke Za Zhi | Retrospective review of delivery mode and timing in 123 fetuses with complex congenital heart disease |
| [42469655](https://pubmed.ncbi.nlm.nih.gov/42469655/) | 2026 | Cohort | BMC Pregnancy Childbirth | Retrospective study of pregnancy and perinatal management of complex fetal congenital heart disease |
| [20029353](https://pubmed.ncbi.nlm.nih.gov/20029353/) | 2009 | Preclinical animal study | Minerva Chir | Alprostadil tested for attenuating ischaemia-reperfusion injury in rat skeletal muscle |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0704050B0AAAWAW | Alprostadil 10microgram inj cartridges | Alprostadil |
| 0704050B0AABJBJ | Alprostadil 10microgram inj pre-filled disposable devices | Alprostadil |
| 0704050B0AAAIAI | Alprostadil 10microgram inj vials | Alprostadil |
| 0704050B0AAAYAY | Alprostadil 125microgram urethral sticks | Alprostadil |
| 0704050B0AABBBB | Alprostadil 1mg urethral sticks | Alprostadil |
| 0704050B0AAAVAV | Alprostadil 20microgram inj cartridges | Alprostadil |
| 0704050B0AABKBK | Alprostadil 20microgram inj pre-filled disposable devices | Alprostadil |
| 0704050B0AAAAAA | Alprostadil 20microgram inj vials | Alprostadil |
| 0704050B0AAAZAZ | Alprostadil 250microgram urethral sticks | Alprostadil |
| 0704050B0AABPBP | Alprostadil 3mg/g cream | Alprostadil |
| 0704050B0AABFBF | Alprostadil 40microgram inj cartridges | Alprostadil |
| 0704050B0AABDBD | Alprostadil 40microgram inj vials | Alprostadil |
| 0704050B0AABABA | Alprostadil 500microgram urethral sticks | Alprostadil |
| 0701011D0AAABAB | Alprostadil 500micrograms/1ml solution for infusion ampoules | Alprostadil |
| 0704050B0AAANAN | Alprostadil 5microgram inj vials | Alprostadil |
| 0704050B0AABMBM | Alprostadil 10microgram inj cartridges with device | Alprostadil |
| 0704050B0AABLBL | Alprostadil 20microgram inj cartridges with device | Alprostadil |
| 0704050B0AABNBN | Alprostadil 40microgram inj cartridges with device | Alprostadil |
| 0704050B0BBABAI | Caverject 10microgram inj vials | Alprostadil |
| 0704050B0BBAAAA | Caverject 20microgram inj vials | Alprostadil |

Showing 20 of 37 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-alprostadil-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Alprostadil the data hold 37 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 37 |
| Single ingredient or combination | Combination product | 22 |
| Single ingredient or combination | Single ingredient | 15 |
| BNF product | Alprostadil (Impotence) | 17 |
| BNF product | Caverject | 6 |
| BNF product | Viridal | 6 |
| BNF product | Muse | 4 |
| BNF product | Alprostadil (Neonatal) | 1 |
| BNF product | Neupedix | 1 |
| BNF product | 2 further value(s) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 37 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-alprostadil-1 -->

## Safety Considerations

**Contraindications suggested by the knowledge graph** (these come from drug-disease links in the TxGNN knowledge graph, not from label text, so check them against the SmPC):
- **Respiratory:** newborn respiratory distress syndrome, acute respiratory distress syndrome, lung disease
- **Haematological:** sickle cell anaemia and related haemoglobinopathies, blood coagulation disease, polycythaemia, thrombocytosis, plasma cell myeloma, leukaemias (lymphoid, acute lymphoblastic and myeloid)
- **Cardiovascular:** hypotensive disorder
- **Genitourinary (relevant to urethral use):** priapism, urethral stricture, Peyronie disease and penile fibromatosis, balanitis, balanoposthitis, balanitis xerotica obliterans, urethritis
- **Gastrointestinal:** pyloric stenosis

<!-- review:begin uk-lic-20261106-alprostadil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation record was found. It is a BNF classification code rather than a standard MHRA PL number, and the manufacturer and indication text are not recorded." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-alprostadil-1 -->

**Safety signals in the literature:**
- Prolonged prostaglandin E1 infusion in neonates has been linked to gastric outlet obstruction (antral foveolar hyperplasia and hypertrophic pyloric stenosis).
- Iatrogenic pseudo-Bartter syndrome has been reported during prostaglandin infusion.

**Drug interactions:** The interaction search returned 59 records. Six are rated Moderate: canagliflozin, dapagliflozin, empagliflozin, ertugliflozin, lorcaserin and sapropterin. Many others have no assigned severity, including morphine, metformin, simvastatin, prednisolone, atropine, vancomycin, amphotericin B, potassium chloride and the proton pump inhibitors omeprazole, lansoprazole and pantoprazole.

For label warnings and contraindications, refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
The predicted "aortic malformation" overlaps heavily with alprostadil's established use in ductal-dependent lesions, so it is not a genuinely new indication. There are no registered trials, and the supporting literature consists of case reports, perioperative studies and one preclinical study. The other nine predictions (congenital tricuspid and valvular disorders, heart septal defect, endemic goitre) rest on model scores alone or on weak evidence. Endemic goitre in particular has no plausible mechanism and is likely a TxGNN model (deep learning) artefact.

**To proceed, the following is needed:**
- Mechanism of action data, to support the mechanistic-link analysis
- SmPC and BNF warnings and contraindications for the UK products, which are required before safety screening
- The PL number, dosage form and approved indication of the UK products from the MHRA register and SmPC (the UK BNF prescribing codes include a 500 microgram/1 ml solution for infusion as well as urethral sticks, cream and injections for erectile dysfunction)
- A defined, narrower target population within ductal-dependent lesions, with prospective or well-designed observational data
- A safety monitoring plan for prolonged neonatal infusion (gastric outlet obstruction, apnoea, electrolyte disturbance)

<!-- review:begin uk-lic-20261124d-alprostadil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "A clear UK authorisation record, including the PL number, dosage form and approved indication (the current urethral stick record is unlikely to cover neonatal ductal-dependent use)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-alprostadil-1 -->

<!-- review:begin uk-lic-20261124d-alprostadil-2 -->

> **Review correction (2026-11-24)**: Originally stated: "SmPC and BNF warnings and contraindications for the UK-licensed product, which are required before safety screening" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-alprostadil-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation record was found. It is a BNF classification code rather than a standard MHRA PL number, and the manufacturer and ind" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Caverject (alprostadil) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a295fc1e-d82c-4f44-bc2d-a552bf594c98) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Erectile dysfunction; congenital heart defects such as tricuspid atresia, aortic coarctation and tetralogy of Fallot (the UK authorisation record has no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "A clear UK authorisation record, including the PL number, dosage form and approved indication (the current urethral stick record is unlikely to cover neonatal ductal-dependent use)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "SmPC and BNF warnings and contraindications for the UK-licensed product, which are required before safety screening" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 37 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

