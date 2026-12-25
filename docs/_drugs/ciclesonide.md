---
layout: default
title: Ciclesonide
parent: Model Prediction Only (L5)
nav_order: 163
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Ciclesonide: predicted new indication Atopic eczema (evidence level L5). Approved use: Asthma, intrinsic asthma, allergic asthma, allergic rhinitis…"
monitor_inn: "Ciclesonide"
predicted_indications: ["atopic eczema", "2-hydroxyethyl methacrylate sensitization", "dermatitis, atopic", "bronchitis", "contact dermatitis"]
---

# Ciclesonide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Ciclesonide: From Asthma and Allergic Rhinitis to Atopic Eczema
{: .text-alpha }

## One-Sentence Summary

Ciclesonide is an inhaled corticosteroid prodrug, originally used for asthma and allergic rhinitis.
The TxGNN model predicts it may be effective for **atopic eczema**, but this rests on a model prediction alone, with **no clinical trials** and **no publications** currently supporting this specific direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Asthma, intrinsic asthma, allergic asthma, allergic rhinitis, vasomotor rhinitis (the UK BNF presentation code records held no indication text) |
| Predicted New Indication | Atopic eczema |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-ciclesonide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Asthma, intrinsic asthma, allergic asthma, allergic rhinitis, vasomotor rhinitis (the licence record held no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-ciclesonide-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ciclesonide: "Ciclesonide is a prodrug that is enzymatically hydrolyzed to a pharmacologically active metabolite, C21-desisobutyryl-ciclesonide (des-ciclesonide or RM1) following oral inhalation. Des-ciclesonide has anti-inflammatory activity with affinity for glucocorticoid receptors that is 120 times greater than the parent compound and 12 times greater than dexamethasone." ([DailyMed: Alvesco (ciclesonide) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9f6112fb-78ef-43cf-8ae3-36370eb45468), label version 2025-02-28; accessed 2026-11-19.) Based on known pharmacology, ciclesonide is an inhaled corticosteroid prodrug. Esterases activate it to des-ciclesonide, a glucocorticoid receptor agonist with anti-inflammatory activity.

Atopic eczema is a Th2-driven inflammatory skin disease, and topical corticosteroids are an established treatment. A glucocorticoid mechanism is therefore biologically plausible. Asthma and allergic rhinitis are also Th2-type allergic conditions, which gives the original and predicted indications a shared inflammatory basis.

There are important limits. The score is a prediction only. Ciclesonide is formulated for inhalation or intranasal delivery, not for the skin, and route compatibility has not yet been assessed. "Dermatitis, atopic" (rank 3) is a synonym of atopic eczema, so the two entries should be merged to avoid double-counting.

### Other Predicted Indications

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|------|
| 2 | 2-Hydroxyethyl methacrylate sensitisation | 0.9976 | L5 | Contact allergy. Corticosteroids only control symptoms, and there is no supporting evidence. |
| 3 | Dermatitis, atopic | 0.9973 | L5 | Duplicate of atopic eczema. |
| 4 | Bronchitis | 0.9970 | L5 | Only indirect support from a COPD guideline. |
| 5 | Contact dermatitis | 0.9925 | L5 | The only publication is a safety signal, not evidence of benefit. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publications were found for atopic eczema. The publications below relate to other predicted indications.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25515181](https://pubmed.ncbi.nlm.nih.gov/25515181/) | 2015 | Review (guideline) | Basic & Clinical Pharmacology & Toxicology | Finnish national guideline on diagnosis and pharmacotherapy of stable COPD. This is indirect evidence for bronchitis and does not show ciclesonide efficacy. |
| [22957490](https://pubmed.ncbi.nlm.nih.gov/22957490/) | 2012 | Case report | Contact Dermatitis | Systemic allergic dermatitis caused by inhaled budesonide, with patch-test cross-reactivity to ciclesonide. This is a safety signal rather than evidence of benefit. |

<!-- review:begin uk-lt-20261225-ciclesonide-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ciclesonide as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01171365](https://clinicaltrials.gov/study/NCT01171365) | Small Particle Steroids in Refractory Asthma | Phase 4 | Completed | 30 | University Hospitals of Leicester NHS Trust · Nottingham University Hospitals NHS Trust | 2010-01 – 2013-12 |
| [NCT04870333](https://clinicaltrials.gov/study/NCT04870333) | PROphylaxis for paTiEnts at Risk of COVID-19 infecTion -V | Phase 2/3 | Completed | 2240 | Cambridge University Hospitals NHS Foundation Trust · NHS Lanarkshire - University Hospital Monklands · University Hospitals Birmingham NHS Foundation Trust and 42 more site(s) | 2021-02-19 – 2025-04-16 |
| [NCT00163319](https://clinicaltrials.gov/study/NCT00163319) | Efficacy of Ciclesonide and Fluticasone Propionate in Adult Patients With Moderate and Severe Persistent Asthma (18 to 75 y) (BY9010/IT-101) | Phase 3 | Completed | 500 | Altana Pharma/Nycomed | 2004-11 – 2005-11 |
| [NCT00546520](https://clinicaltrials.gov/study/NCT00546520) | Effect of Inhaled Ciclesonide in Adult Patients With Asthma (BY9010/M1-125) | Phase 3 | Completed | 21 | "Altana Pharma/Nycomed" | 2002-04 – 2002-06 |
| [NCT01371786](https://clinicaltrials.gov/study/NCT01371786) | A Phase 1 Scintigraphy Study to Assess Nasal Deposition of Ciclesonide. Using a Novel Nasal Metered Dose Inhaler | Phase 1 | Completed | 14 | Quotient Clinical | 2011-06 – 2011-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ciclesonide-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0302000U0AAABAB | Ciclesonide 160micrograms/dose inhaler CFC free | Ciclesonide |
| 0302000U0AAAAAA | Ciclesonide 80micrograms/dose inhaler CFC free | Ciclesonide |
| 0302000U0BBABAB | Alvesco 160 inhaler | Ciclesonide |
| 0302000U0BBAAAA | Alvesco 80 inhaler | Ciclesonide |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The reference number follows a BNF-style code (British National Formulary section 3, respiratory system) rather than a standard PL number.

<!-- review:begin uk-lic-20261106-ciclesonide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The reference number follows a BNF-style code (British National Formulary section 3, respiratory system) rather than a standard PL number. One authorisation is recorded, and it is a single-ingredient product." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ciclesonide-1 -->

<!-- review:begin uk-lf-20261225-ciclesonide-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ciclesonide the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Respiratory System | 4 |
| Single ingredient or combination | Single ingredient | 2 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Ciclesonide | 2 |
| BNF product | Alvesco | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ciclesonide-1 -->

## Safety Considerations

- **Drug Interactions**: 63 interactions were identified. Those listed below are examples from the first 20 returned, and the full list should be checked in the BNF.
  - **Major**: cladribine.
  - **Moderate**: clarithromycin, miconazole, cobicistat, atazanavir, fosamprenavir, amprenavir, boceprevir, ceritinib, conivaptan, fostamatinib, inhaled insulin, topical abametapir. Several of these are CYP3A4 inhibitors that may raise corticosteroid exposure.
  - **Minor**: formoterol, salbutamol, arformoterol.
  - **Unknown severity**: omeprazole, lansoprazole, famotidine, prednisolone.
- **Disease associations flagged in the knowledge graph** (not label text): herpes simplex keratitis, adrenocortical insufficiency, Addison disease, osteoporosis, postmenopausal osteoporosis, fungal infection, dermatophytosis, ocular hypertension, glaucoma and parasitic infection. These should be verified against the SmPC.
- **Specific caution for the contact dermatitis prediction**: corticosteroids can themselves cause contact allergy, and cross-reactivity with budesonide has been reported.

Please refer to the SmPC and BNF for full warnings and contraindications. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All predicted indications rest on model scores with no supporting trials. Atopic eczema has established corticosteroid therapy, but ciclesonide is formulated for inhalation or intranasal use and has no published evidence in this setting. The only dermatological publication points to a safety concern.

**To proceed, the following is needed:**
- Mechanism of action data, and SmPC warnings and contraindications for formal safety screening
- Route and formulation compatibility assessment, since no dermal formulation is available
- Merging of the duplicate atopic eczema and atopic dermatitis entries
- Preclinical or early clinical evidence of benefit in atopic eczema
- Comparison with existing topical corticosteroids and a review of the contact allergy cross-reactivity risk
- The dosage form, manufacturer and approved indication text of the UK products

<!-- review:begin uk-lic-20261124d-ciclesonide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Completion of the licence record, including dosage form, manufacturer and approved indication text" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-ciclesonide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One authorisation is recorded, and it is a single-ingredient product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Alvesco (ciclesonide) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9f6112fb-78ef-43cf-8ae3-36370eb45468) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Asthma, intrinsic asthma, allergic asthma, allergic rhinitis, vasomotor rhinitis (the licence record held no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Completion of the licence record, including dosage form, manufacturer and approved indication text" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

