---
layout: default
title: Ofloxacin
parent: Model Prediction Only (L5)
nav_order: 458
evidence_level: L5
indication_count: 10
monitor_inn: "Ofloxacin"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "septicemic plague", "congenital hematological disorder", "punctate epithelial keratoconjunctivitis"]
last_modified_at: 2026-11-20
description: "Ofloxacin: predicted new indication Polyclonal hyperviscosity syndrome (evidence level L5). In the UK: 11 NHSBSA BNF presentation codes"
---

# Ofloxacin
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

## Ofloxacin: Polyclonal hyperviscosity syndrome
{: .text-alpha }

## One-Sentence Summary

Ofloxacin is a fluoroquinolone antibacterial.
The TxGNN model predicts it may be useful for **septicaemic plague**. The supporting evidence is **11 publications** (mostly animal and laboratory studies) and **no registered clinical trials**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (11 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 11 |
| Recommended Decision | Hold |

The evidence level is L5 because no cited study directly examines septicaemic plague in humans. The retrieved publications are animal and in vitro studies of *Yersinia pestis* (the cause of plague). The pipeline's own preliminary grading was L4, but under the ceiling rule L5 applies.

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for ofloxacin: "Ofloxacin exerts its antibacterial activity by inhibiting DNA gyrase, a bacterial topoisomerase. DNA gyrase is an essential enzyme which controls DNA topology and assists in DNA replication, repair, deactivation, and transcription." ([DailyMed: Ofloxacin Otic (ofloxacin) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=42366170-e536-46a1-9735-d76e5820a9de), label version 2026-10-23; accessed 2026-11-19.) Ofloxacin is a fluoroquinolone, a class that inhibits bacterial DNA gyrase and topoisomerase IV, enzymes needed for bacterial DNA replication. This is general class knowledge rather than data from the compiled record.

The relationship to the original uses is straightforward. Ofloxacin is already used against a range of bacterial infections, and plague is also a bacterial infection. *Yersinia pestis* is susceptible to fluoroquinolones in laboratory testing. Plague is therefore a biologically plausible target, unlike the other high-scoring predictions for this drug (such as hyperviscosity syndrome or congenital analbuminemia), which have no credible mechanism.

An important caveat is that the support is indirect. Other fluoroquinolones, such as ciprofloxacin and levofloxacin, are better characterised for plague. Ofloxacin would need to be positioned relative to them.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Eleven publications were retrieved for plague. The most relevant are listed below (animal studies first, then in vitro studies). No human trials or RCTs were found.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16127904](https://pubmed.ncbi.nlm.nih.gov/16127904/) | 2002 | Animal study | Antibiotiki i khimioterapiia | Ofloxacin in experimental plague in mice. In vitro MIC was 0.08 mg/L, and it was more active than pefloxacin and nalidixic acid. Prophylaxis efficacy was lower against strains lacking fraction I and mouse toxin |
| [8203841](https://pubmed.ncbi.nlm.nih.gov/8203841/) | 1994 | Animal study | Antimicrob Agents Chemother | Ofloxacin was active in vitro and was compared with beta-lactams, aminoglycosides and doxycycline in a mouse model of systemic *Y. pestis* infection |
| [9517950](https://pubmed.ncbi.nlm.nih.gov/9517950/) | 1998 | Animal study | Antimicrob Agents Chemother | Mouse model of pneumonic plague comparing streptomycin with antibiotics that have little or no clinical experience |
| [10987101](https://pubmed.ncbi.nlm.nih.gov/10987101/) | 2000 | Animal study | Antibiotiki i khimioterapiia | Fluoroquinolones including ofloxacin interfered with post-vaccination immunity in mice. A quinolone-resistant vaccine strain avoided this |
| [11871319](https://pubmed.ncbi.nlm.nih.gov/11871319/) | 2001 | Animal study | Antibiotiki i khimioterapiia | Experimental bubonic plague model in baboons for assessing new antibacterials |
| [8540736](https://pubmed.ncbi.nlm.nih.gov/8540736/) | 1995 | In vitro | Antimicrob Agents Chemother | 78 *Y. pestis* strains. Ceftriaxone and ciprofloxacin were most active, followed by ofloxacin and ampicillin |
| [8913481](https://pubmed.ncbi.nlm.nih.gov/8913481/) | 1996 | In vitro | Antimicrob Agents Chemother | 100 human isolates from southern Africa. Ofloxacin and levofloxacin were highly active (MIC90 below 0.03 µg/mL) |
| [18644132](https://pubmed.ncbi.nlm.nih.gov/18644132/) | 2008 | In vitro / molecular | BMC Microbiol | Screening for antibiotic resistance determinants in *Y. pestis* |
| [13677133](https://pubmed.ncbi.nlm.nih.gov/13677133/) | 2003 | In vitro / microbiology | Antibiotiki i khimioterapiia | Plague mutants resistant to rifampicin and nalidixic acid arose at low frequency |

Two further retrieved papers concern *Burkholderia* and *Vibrio cholerae* rather than plague and are not relevant to this prediction.

---

<!-- review:begin uk-lt-20261225-ofloxacin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ofloxacin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Basildon Hospital · Basingstoke and North Hampshire Hospital · Royal United Hospital, Bath and 150 more site(s) | 2016-04-11 – 2029-02 |
| [NCT00683865](https://clinicaltrials.gov/study/NCT00683865) | Uncomplicated Pelvic Inflammatory Disease. Treatment With Moxifloxacin. | Phase 3 | Completed | 749 | Bristol · London · Southampton and 2 more site(s) | 2003-04 – 2004-10 |
| [NCT00431678](https://clinicaltrials.gov/study/NCT00431678) | Efficacy and Safety of Sequential IV/PO Moxifloxacin in Comparison to IV Levofloxacin Plus IV Ceftriaxone Followed by PO Levofloxacin, in the Treatmen… | Phase 3 | Completed | 738 | Middlesbrough · Dumfries · Hull and 4 more site(s) | 2004-01 – 2005-07 |
| [NCT00644449](https://clinicaltrials.gov/study/NCT00644449) | A Multicenter, Randomized, Double-Blind, Double-Dummy Trial of Azithromycin SR Compared With Levofloxacin for the Treatment of Acute Symptoms of Chron… | Phase 3 | Completed | 551 | Pfizer Investigational Site | 2003-01 – 2004-03 |
| [NCT01270347](https://clinicaltrials.gov/study/NCT01270347) | Trial of Aeroquin Versus Tobramycin Inhalation Solution (TIS) in Cystic Fibrosis (CF) Patients | Phase 3 | Completed | 282 | Belfast City Hospital · Birmingham Heartlands Hospital · Castle Hill Hospital and 3 more site(s) | 2011-01 – 2013-06 |
| [NCT00005590](https://clinicaltrials.gov/study/NCT00005590) | Levofloxacin to Prevent Infection Following Chemotherapy in Treating Patients With Solid Tumors or Lymphoma | Phase 3 | Completed | – | University of Birmingham | 1999-08 – 2005-09 |
| [NCT00136344](https://clinicaltrials.gov/study/NCT00136344) | Study of Antibiotic Prophylaxis for Endophthalmitis Following Cataract Surgery | N/A | Completed | 35000 | Axminster Hospital · West of England Eye Unit, Royal Devon & Exeter Hospital (Wonford) · Ipswich Hospital and 5 more site(s) | 2003-09 – 2006-05 |
| [NCT02528123](https://clinicaltrials.gov/study/NCT02528123) | VisuMax Femtosecond Laser Small Incision Lenticule Extraction for the Correction of High Myopia | N/A | Completed | 114 | London Vision Clinic | 2016-04 – 2020-12-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ofloxacin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1201010ABAAAAAA | Ofloxacin 0.3% ear drops | Ofloxacin |
| 1103010Y0AAAAAA | Ofloxacin 0.3% eye drops | Ofloxacin |
| 0501120P0AAADAD | Ofloxacin 100mg/5ml oral liquid | Ofloxacin |
| 0501120P0AAAAAA | Ofloxacin 200mg tablets | Ofloxacin |
| 0501120P0AAACAC | Ofloxacin 200mg/100ml solution for infusion bottles | Ofloxacin |
| 0501120P0AAAEAE | Ofloxacin 250mg/5ml oral liquid | Ofloxacin |
| 0501120P0AAABAB | Ofloxacin 400mg tablets | Ofloxacin |
| 1103010Y0BBAAAA | Exocin 0.3% eye drops | Ofloxacin |
| 0501120P0BBAAAA | Tarivid 200mg tablets | Ofloxacin |
| 0501120P0BBADAC | Tarivid 200mg/100ml solution for infusion bottles | Ofloxacin |
| 0501120P0BBACAB | Tarivid 400mg tablets | Ofloxacin |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The listed number appears to be a product code rather than a standard PL number.

<!-- review:begin uk-lic-20261106-ofloxacin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product with a valid status. The listed number appears to be a product code rather than a standard PL number." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ofloxacin-1 -->

---

<!-- review:begin uk-lf-20261225-ofloxacin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ofloxacin the data hold 11 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| BNF chapter | Eye | 2 |
| BNF chapter | Ear, Nose and Oropharynx | 1 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Ofloxacin (Systemic) | 5 |
| BNF product | Tarivid | 3 |
| BNF product | Ofloxacin (Ear) | 1 |
| BNF product | Ofloxacin (Eye) | 1 |
| BNF product | Exocin | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 11 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ofloxacin-1 -->

## Safety Considerations

**Knowledge-graph contraindication relations** (not taken from label text) include:
- **Cardiac:** long QT syndrome, familial long QT syndrome, torsades de pointes
- **Neurological and neuromuscular:** epilepsy, myasthenia gravis, peripheral neuropathy
- **Musculoskeletal:** tendinitis, rhabdomyolysis
- **Hepatic and renal:** liver failure, liver disease, drug-induced liver injury, kidney disease, impaired renal function
- **Metabolic:** diabetes mellitus, diabetic ketoacidosis, potassium deficiency
- **Blood and gut:** thrombocytopenia, anaemia, leukopenia, *Clostridium difficile* colitis

**Drug interactions:** 100 interactions were found. Examples flagged as **Major** include corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone), bupropion and chlorpropamide. Many **Moderate** interactions involve antidiabetic drugs (metformin, pioglitazone, acarbose, alogliptin, canagliflozin), as well as famotidine, loperamide, aspirin, and calcium and potassium salts.

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Septicaemic plague is a biologically plausible target, but the evidence is limited to animal and laboratory studies, with no human trials. Better-characterised fluoroquinolones are available for plague. The other nine predictions have no credible mechanism or evidence and should also be held.

**To proceed, the following is needed:**
- Clinical data in human plague, or a rationale for choosing ofloxacin over ciprofloxacin or levofloxacin
- Mechanism of action data and the licensed indication text from the SmPC
- Label-based warnings and contraindications, with particular attention to QT prolongation, tendon, neuropathy and CNS risks
- Review of the interaction profile, notably with corticosteroids, and of dosing in renal impairment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient product with a valid status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ofloxacin Otic (ofloxacin) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=42366170-e536-46a1-9735-d76e5820a9de) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 11 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

