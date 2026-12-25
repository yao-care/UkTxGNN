---
layout: default
title: Prilocaine
parent: Model Prediction Only (L5)
nav_order: 517
drugbank_id: DB00750
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Prilocaine"
predicted_indications: ["papillary conjunctivitis", "manic bipolar affective disorder", "bronchitis", "migraine disorder", "neuralgia", "migraine with brainstem aura", "atopic eczema", "allergic asthma", "rhinitis", "rosacea conjunctivitis"]
description: "Prilocaine: predicted new indication Papillary conjunctivitis (evidence level L5). In the UK: 21 NHSBSA BNF presentation codes"
---

# Prilocaine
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

## Prilocaine: Papillary conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Prilocaine is an amide local anaesthetic with original indications of premature ejaculation and psychologic dyspareunia.
The TxGNN model predicts it may be useful for **neuralgia** (the highest-evidence prediction among the top 10 candidates), with **2 clinical trials** and **14 publications** currently supporting this direction.
The evidence is mostly small, old or uncontrolled, and is largely based on the lidocaine/prilocaine (EMLA) combination rather than prilocaine alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Papillary conjunctivitis |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (21 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 21 |
| Recommended Decision | Hold (research question; see Conclusion) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for prilocaine: "Prilocaine stabilizes the neuronal membrane by inhibiting the ionic fluxes required for the initiation and conduction of impulses, thereby effecting local anesthetic action." ([DailyMed: Citanest Plain (prilocaine hydrochloride) prescribing information, Dentsply Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=db23a56f-1e41-4843-9220-1b2e3059db41), label version 2021-11-10; accessed 2026-11-19.) Based on known pharmacology, prilocaine is an amide local anaesthetic that blocks voltage-gated sodium channels in nerve fibres, reducing the generation and conduction of pain signals. Its original indications (premature ejaculation, psychologic dyspareunia) fit a topical or local desensitising effect.

Neuralgia, particularly postherpetic neuralgia, involves abnormal firing of peripheral nociceptive fibres. Blocking sodium channels in these fibres is a plausible way to reduce pain, and topical local anaesthetics are already used in neuropathic pain care. Early reports from 1989 describe lidocaine/prilocaine (EMLA) cream in postherpetic neuralgia, with efficacy and pharmacokinetic data.

Important caveat: most evidence concerns the EMLA eutectic mixture (lidocaine 2.5% plus prilocaine 2.5%), so benefit cannot be attributed to prilocaine alone.

Other top-10 predictions (for example papillary conjunctivitis, manic bipolar disorder, bronchitis, rosacea conjunctivitis) rest on model score only. Others, such as atopic eczema and allergic asthma, are linked to literature that describes safety or allergy problems rather than benefit. These are not recommended for further work at this stage.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00916942](https://clinicaltrials.gov/study/NCT00916942) | Phase 2 | Completed | 20 | Open-label study of lidocaine 2.5%/prilocaine 2.5% cream as pre-treatment before the capsaicin 8% patch (NGX-4010) in postherpetic neuralgia. Primarily a procedural tolerability study, not a test of neuralgia efficacy. |
| [NCT06899438](https://clinicaltrials.gov/study/NCT06899438) | N/A | Completed | 38 | Compared botulinum toxin type A with prilocaine injection in myofascial pain syndrome. Only tangentially related to neuralgia. |

Trials for other predicted indications (also weakly relevant): [NCT02403687](https://clinicaltrials.gov/study/NCT02403687) (migraine; N/A phase, completed, n=300), a 24-week observational study of topical analgesic compounds. It gives no clear evidence on prilocaine in migraine.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2616182](https://pubmed.ncbi.nlm.nih.gov/2616182/) | 1989 | Clinical study | Pain | EMLA 5% cream in 12 patients with refractory postherpetic neuralgia; pain scores significantly improved 6 hours after application. |
| [2493878](https://pubmed.ncbi.nlm.nih.gov/2493878/) | 1989 | Clinical study | BMJ | Lignocaine-prilocaine cream in postherpetic neuralgia. |
| [22182397](https://pubmed.ncbi.nlm.nih.gov/22182397/) | 2011 | Clinical study | BMC Anesthesiology | Tolerability of the capsaicin 8% patch after lidocaine/prilocaine cream pretreatment in postherpetic neuralgia. |
| [8695081](https://pubmed.ncbi.nlm.nih.gov/8695081/) | 1996 | Case report | J Clin Anesth | Successful EMLA treatment of postherpetic neuralgia resistant to other therapies. |
| [1430539](https://pubmed.ncbi.nlm.nih.gov/1430539/) | 1992 | Review | J Dermatol Surg Oncol | EMLA gives effective, safe analgesia on normal and diseased skin; postherpetic neuralgia is among other reported uses. |
| [41777672](https://pubmed.ncbi.nlm.nih.gov/41777672/) | 2026 | Retrospective cohort | Front Aging Neurosci | EMLA alone versus paravertebral block plus EMLA to improve tolerability of capsaicin patch application in thoracic postherpetic neuralgia. |
| [10342425](https://pubmed.ncbi.nlm.nih.gov/10342425/) | 1999 | Experimental study | Pain | Negative result: EMLA pre-treatment did not reduce pain from 1% topical capsaicin in 9 healthy subjects. |
| [7897165](https://pubmed.ncbi.nlm.nih.gov/7897165/) | 1995 | Case report | J Allergy Clin Immunol | EMLA-induced allergic contact dermatitis, with prilocaine implicated as an immunogen. |
| [12378018](https://pubmed.ncbi.nlm.nih.gov/12378018/) | 2002 | Cohort | J Korean Med Sci | Prognostic factors of postherpetic neuralgia (background; not about prilocaine efficacy). |
| [23314014](https://pubmed.ncbi.nlm.nih.gov/23314014/) | 2013 | Review | Curr Opin Support Palliat Care | Evidence-based approach to persistent wound-related pain (background). |

---

<!-- review:begin uk-lt-20261225-prilocaine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Prilocaine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04394533](https://clinicaltrials.gov/study/NCT04394533) | Hyperbaric Prilocaine Compared With Hyperbaric Bupivacaine in Cervical Cerclage? | Phase 4 | Completed | 129 | Guy's and St Thomas' NHS Foundation Trust | 2021-08-27 – 2025-08-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-prilocaine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1502010S0AAACAC | Prilocaine 200mg/20ml solution for injection vials | Prilocaine hydrochloride |
| 1502010S0AAADAD | Prilocaine 500mg/50ml solution for injection vials | Prilocaine hydrochloride |
| 1502010S0BBACAC | Citanest 1% solution for injection 20ml vials | Prilocaine hydrochloride |
| 1502010S0BBADAD | Citanest 1% solution for injection 50ml vials | Prilocaine hydrochloride |
| 1502010S0BBAHAI | Citanest 3% with Octapressin Dental 0.054units/1.8ml inj | Prilocaine hydrochloride |
| 1502010S0BBAJAJ | Citanest 3% with Octapressin Dental 0.066units/2.2ml inj | Prilocaine hydrochloride |
| 1502010S0BBAKAK | Citanest 3% with Octapressin Dental 1.19microg/2.2ml inj | Prilocaine hydrochloride |
| 1502010J0BUAABY | Denela 5% cream | Lidocaine hydrochloride |
| 1502010J0BEAABY | Emla 5% cream | Lidocaine hydrochloride |
| 0704060B0BBAAAA | Fortacin 150mg/ml / 50mg/ml cutaneous spray (Plethora) | Lidocaine/prilocaine (Premature Ejaculation) |
| 0704060B0BCAAAA | Fortacin 150mg/ml / 50mg/ml cutaneous spray (Recorati) | Lidocaine/prilocaine (Premature Ejaculation) |
| 0704060B0AAAAAA | Lidocaine 150mg/ml / Prilocaine 50mg/ml cutaneous spy | Lidocaine/prilocaine (Premature Ejaculation) |
| 1502010J0AABYBY | Lidocaine 2.5% / Prilocaine 2.5% cream | Lidocaine hydrochloride |
| 1502010I0AAAJAJ | Lidocaine 25mg/Prilocaine 25mg/g gel 1.7g with applicator SF | Lidocaine |
| 1502010I0AAAIAI | Lidocaine 25mg/Prilocaine 25mg/g periodontal gel 1.7g SF | Lidocaine |
| 1502010J0BXAABY | Nulbia 5% cream | Lidocaine hydrochloride |
| 1502010I0BFABAJ | Oraqix 25mg/25mg/g periodontal gel 1.7g cart with dispenser | Lidocaine |
| 1502010I0BFAAAI | Oraqix 25mg/25mg/g periodontal gel 1.7g cartridges | Lidocaine |
| 1502010S0AAAIAI | Prilocaine 54mg/Felypressin 0.054units/1.8ml inj | Prilocaine hydrochloride |
| 1502010S0AAAJAJ | Prilocaine 66mg/Felypressin 0.066units/2.2ml inj | Prilocaine hydrochloride |

Showing 20 of 21 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register. NICE appraisal information and the BNF classification were not available in the data compiled for this report.

<!-- review:begin uk-lic-20261106-prilocaine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product with valid status. The authorisation number shown is as recorded in the compiled data and is not in the standard MHRA "PL" format, so it should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-prilocaine-1 -->

---

<!-- review:begin uk-lf-20261225-prilocaine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Prilocaine the data hold 21 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Anaesthesia | 18 |
| BNF chapter | Obstetrics, Gynaecology and Urinary-Tract Disorders | 3 |
| Single ingredient or combination | Combination product | 19 |
| Single ingredient or combination | Single ingredient | 2 |
| BNF product | Prilocaine hydrochloride | 5 |
| BNF product | Citanest | 5 |
| BNF product | Lidocaine (Local Anaesthesia) | 2 |
| BNF product | Oraqix | 2 |
| BNF product | Denela | 1 |
| BNF product | Emla | 1 |
| BNF product | 5 further value(s) | 5 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 21 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-prilocaine-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (derived from drug-disease links, not from label text): hypertension, epilepsy, kidney disease, liver disease, diabetes mellitus and diabetic ketoacidosis, coronary artery disease and myocardial infarction, heart conduction disease and atrioventricular block, sudden cardiac arrest, respiratory failure, angle-closure glaucoma, myasthenia gravis and other neuromuscular junction disease, butyrylcholinesterase deficiency, hyperthyroidism/thyrotoxicosis, hemoglobinopathy, and gallbladder disease. These must be confirmed against the SmPC.
- **Drug interactions:** 22 interactions were recorded, most rated Major. Examples of Major interactions include:
  - Other local anaesthetics: lidocaine (including topical), benzocaine (topical) and cinchocaine (topical)
  - Agents associated with methaemoglobinaemia: dapsone (including topical), primaquine, tafenoquine, chloroquine, quinine, rasburicase, sulfasalazine, amyl nitrite, nitric oxide, nitrous acid, silver nitrate (topical) and silver sulfadiazine (topical)
  - Metoclopramide
  
  Moderate: liposomal morphine. Minor: hyaluronidase.
- **Safety signals in the literature:** a case of seizures and methaemoglobinaemia after topical EMLA in a 3.5-year-old child with atopic dermatitis (PMID 27397059); increased systemic absorption through barrier-compromised skin (PMID 40519459); allergic contact dermatitis and purpura after EMLA (PMIDs 7897165, 16354264); and delayed-type hypersensitivity to prilocaine (PMID 21507228).

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Neuralgia is the best-supported prediction (evidence level L3), but the evidence is small, mostly from 1989 to 1996, often uncontrolled, and confounded because it concerns the lidocaine/prilocaine combination. The only registered trial (NCT00916942) tested procedural pre-treatment, not neuralgia efficacy. The other nine top predictions have no direct supporting evidence or show safety concerns. The marketing authorisation on record is an injection and does not match the topical cream used in the neuralgia literature.

**To proceed, the following is needed:**
- Mechanism of action data, and the SmPC warnings and contraindications for the UK products (the safety data gap is currently blocking)
- Verification of the UK product records, including the approved indication, dosage form and route
- Route compatibility assessment: the evidence concerns topical EMLA cream, whereas the listed product is an injection
- A controlled trial or systematic review of topical lidocaine/prilocaine in postherpetic or other neuralgia, ideally separating the contribution of prilocaine
- A safety plan covering methaemoglobinaemia risk, use in children, and barrier-compromised skin

<!-- review:begin uk-lic-20261124c-prilocaine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Mechanism of action data, and the SmPC warnings and contraindications for the UK product (the safety data gap is currently blocking)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-prilocaine-1 -->

<!-- review:begin uk-lic-20261124c-prilocaine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Verification of the UK authorisation record, including the approved indication, dosage form and route" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-prilocaine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient product with valid status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Citanest Plain (prilocaine hydrochloride) prescribing information, Dentsply Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=db23a56f-1e41-4843-9220-1b2e3059db41) |
| 2026-11-24 | Corrected: "Mechanism of action data, and the SmPC warnings and contraindications for the UK product (the safety data gap is currently blocking)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Verification of the UK authorisation record, including the approved indication, dosage form and route" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 21 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

