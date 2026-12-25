---
layout: default
title: Ketorolac
parent: High Evidence (L1-L2)
nav_order: 352
evidence_level: L1
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "ketorolac"
predicted_indications: ["headache disorder", "rosacea conjunctivitis", "trigeminal autonomic cephalalgia"]
description: "Ketorolac: predicted new indication Headache disorder (evidence level L1). In the UK: 8 NHSBSA BNF presentation codes"
---

# Ketorolac
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **3** 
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

## Ketorolac: Headache disorder
{: .text-alpha }

## One-Sentence Summary

Ketorolac is a non-steroidal anti-inflammatory drug (NSAID), originally associated with allergic and inflammatory conjunctival conditions (atopic, papillary and vernal conjunctivitis).
The TxGNN model predicts it may be effective for **headache disorder** (chiefly migraine and tension-type headache),
with **17 clinical trials** and **19 publications** currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Headache disorder |
| TxGNN Prediction Score | 0.9943 |
| Evidence Level | L1 (see note below) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Proceed with Guardrails |

*Note on evidence level:* Several completed Phase 3/4 trials and multiple systematic reviews and meta-analyses exist. However, most of the compiled trials are small, are paediatric or emergency-department studies, and use parenteral or intranasal ketorolac rather than the oral or ophthalmic products authorised here. The L1 grade should be read with that caveat.

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for ketorolac: "Ketorolac tromethamine is a nonsteroidal anti-inflammatory drug (NSAID) that exhibits analgesic activity in animal models. The mechanism of action of ketorolac, like that of other NSAIDs, is not completely understood but may be related to prostaglandin synthetase inhibition." ([DailyMed: Toronova Ii Suik (ketorolac tromethamine) prescribing information, Advanced Rx of Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49dd153c-10e8-505b-e063-6394a90a595f), label version 2026-11-13; accessed 2026-11-19.) Based on general pharmacology, ketorolac is a non-selective COX-1/COX-2 inhibitor. By reducing prostaglandin synthesis, it dampens peripheral and central sensitisation and neurogenic inflammation, both of which contribute to migraine and tension-type headache pain.

Its original conjunctival indications also rest on prostaglandin-driven inflammation, so the same anti-inflammatory action links the old and new indications. Parenteral ketorolac is already used in emergency department headache care, and this supports the biological plausibility of the prediction.

Two other predictions were generated, but they are much weaker:
- **Rosacea conjunctivitis** (score 0.9940): no trials or literature were found, so this remains speculative (Evidence Level L5, Hold).
- **Trigeminal autonomic cephalalgia** (score 0.9939): evidence is indirect, one related trial was withdrawn with no enrolment, and cluster headache generally responds poorly to standard NSAIDs (Evidence Level L4, Research Question).

## Clinical Trial Evidence

The table shows the 10 most relevant of the 17 trials, prioritising direct ketorolac studies that were completed.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01807234](https://clinicaltrials.gov/study/NCT01807234) | Phase 4 | Completed | 72 | Ketorolac nasal spray vs sumatriptan nasal spray vs placebo for acute migraine |
| [NCT00483717](https://clinicaltrials.gov/study/NCT00483717) | Phase 2 | Completed | 173 | Double-blind, placebo-controlled study of intranasal ketorolac for acute migraine |
| [NCT01267864](https://clinicaltrials.gov/study/NCT01267864) | Phase 4 | Completed | 330 | IV valproate vs IV metoclopramide vs IV ketorolac for acute migraine |
| [NCT01011673](https://clinicaltrials.gov/study/NCT01011673) | Phase 4 | Completed | 123 | Metoclopramide/diphenhydramine vs ketorolac alone for tension-type headache |
| [NCT01596166](https://clinicaltrials.gov/study/NCT01596166) | Phase 4 | Completed | 56 | IV ketorolac plus metoclopramide for paediatric migraine in the emergency department |
| [NCT02358681](https://clinicaltrials.gov/study/NCT02358681) | Phase 3 | Completed | 59 | Intranasal vs IV ketorolac for paediatric migraine (non-inferiority) |
| [NCT03221569](https://clinicaltrials.gov/study/NCT03221569) | Phase 4 | Unknown | 60 | Ketamine vs ketorolac for tension-type headache |
| [NCT06083571](https://clinicaltrials.gov/study/NCT06083571) | Phase 2 | Terminated | 41 | Intranasal ketorolac plus oral adjuncts vs IV ketorolac for paediatric migraine |
| [NCT03081416](https://clinicaltrials.gov/study/NCT03081416) | Phase 3 | Completed | 80 | Intranasal ketamine vs standard therapy for primary headache in the emergency department |
| [NCT02681211](https://clinicaltrials.gov/study/NCT02681211) | Not applicable | Unknown | 80 | Auricular acupuncture vs IV migraine medications for paediatric status migrainosus |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35138658](https://pubmed.ncbi.nlm.nih.gov/35138658/) | 2022 | Systematic review/meta-analysis | Acad Emerg Med | Efficacy of parenteral ketorolac in acute migraine |
| [37849443](https://pubmed.ncbi.nlm.nih.gov/37849443/) | 2024 | Systematic review/meta-analysis | Adv Clin Exp Med | IV ketorolac vs metoclopramide in adult migraine |
| [23298250](https://pubmed.ncbi.nlm.nih.gov/23298250/) | 2013 | Systematic review | Headache | Effectiveness of parenteral ketorolac in acute migraine; conflicting evidence noted |
| [41321235](https://pubmed.ncbi.nlm.nih.gov/41321235/) | 2026 | Guideline | Headache | 2025 American Headache Society update on parenteral treatments for acute migraine in the emergency department |
| [25600718](https://pubmed.ncbi.nlm.nih.gov/25600718/) | 2015 | Guideline/evidence assessment | Headache | American Headache Society assessment of acute migraine pharmacotherapies |
| [34822214](https://pubmed.ncbi.nlm.nih.gov/34822214/) | 2022 | RCT | Acad Emerg Med | Intranasal vs IV ketorolac for migraine in children |
| [35670115](https://pubmed.ncbi.nlm.nih.gov/35670115/) | 2022 | RCT | Headache | IV metoclopramide alone vs with added ketorolac in paediatric migraine |
| [30783794](https://pubmed.ncbi.nlm.nih.gov/30783794/) | 2019 | RCT | Neurol Sci | IV dexamethasone, metoclopramide, ketorolac and chlorpromazine compared for migraine pain relief |
| [24433525](https://pubmed.ncbi.nlm.nih.gov/24433525/) | 2014 | Systematic review | Headache | Parenteral treatment of episodic tension-type headache |
| [1514724](https://pubmed.ncbi.nlm.nih.gov/1514724/) | 1992 | RCT | Ann Emerg Med | IM ketorolac vs meperidine and hydroxyzine in acute migraine |

<!-- review:begin uk-lt-20261225-ketorolac-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ketorolac as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02642718](https://clinicaltrials.gov/study/NCT02642718) | Pre-operative Ketorolac Administration Has no Pre-emptive Analgesic Effect Following Total Abdominal Hysterectomy | Phase 4 | Completed | 48 | Oxford University Hospitals NHS Trust | 2001-04 – 2001-11 |
| [NCT01363063](https://clinicaltrials.gov/study/NCT01363063) | Study of the Tolerability of Ketorolac Tromethamine Following Intranasal Administration in Healthy Volunteers | Phase 1 | Completed | 40 | ICON Developmental Solutions | 2006-12 – 2007-06 |
| [NCT01365611](https://clinicaltrials.gov/study/NCT01365611) | Open Label Study to Assess the Pharmacokinetics of Intranasal Ketorolac Tromethamine Following Fluticasone Propionate in Healthy Subjects | Phase 1 | Completed | 36 | ICON Development Solutions | 2007-02 – 2008-03 |
| [NCT01363089](https://clinicaltrials.gov/study/NCT01363089) | Study to Assess the PK of Ketorolac Tromethamine Intranasal and to Assess the Effects of a Oxymetazoline Hydrochloride on the PK of Ketorolac Trometha… | Phase 1 | Completed | 21 | ICON Development Solutions | 2007-01 – 2008-02 |
| [NCT01355588](https://clinicaltrials.gov/study/NCT01355588) | Tolerability, Safety and Pharmacokinetics of Four Formulations of Ketorolac Tromethamine in Healthy Volunteers | Phase 1 | Completed | 16 | Medeval Ltd | 2005-08 – 2006-03 |
| [NCT01363050](https://clinicaltrials.gov/study/NCT01363050) | Study to Determine the Tolerability, Safety and Pharmacokinetics of Ketorolac Tromethamine by Intranasal Administration in Healthy Volunteers | Phase 1 | Completed | 15 | Medeval Limited | 2006-01 – 2006-09 |
| [NCT01356212](https://clinicaltrials.gov/study/NCT01356212) | Assessment of Nasal Deposition and Clearance of Ketorolac Solution Administered Using the Valois Nasal Spray Device | Phase 1 | Completed | 13 | Pharmaceutical Profiles, Ltd | 2002-09 – 2002-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ketorolac-1 -->

## UK Market Information

No dosage form, manufacturer or approved indication text is available for them, and the identifiers shown are not in the standard UK "PL" format, so they should be verified against the MHRA register.

<!-- review:begin uk-lic-20261106-ketorolac-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The three authorisations below are listed in the data compiled for this report. No dosage form, manufacturer or approved indication text is available for them, and the identifiers shown are not in the standard UK "PL" format, so they should be verified against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ketorolac-1 -->

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 110802070AAAAAA | Ketorolac 0.5% eye drops | Ketorolac trometamol |
| 1501042E0AAACAC | Ketorolac 10mg tablets | Ketorolac trometamol |
| 1501042E0AAABAB | Ketorolac 10mg/1ml solution for injection ampoules | Ketorolac trometamol |
| 1501042E0AAAAAA | Ketorolac 30mg/1ml solution for injection ampoules | Ketorolac trometamol |
| 110802070BBAAAA | Acular 5mg/ml eye drops | Ketorolac trometamol |
| 1501042E0BBACAC | Toradol 10mg tablets | Ketorolac trometamol |
| 1501042E0BBABAB | Toradol 10mg/1ml solution for injection ampoules | Ketorolac trometamol |
| 1501042E0BBAAAA | Toradol 30mg/1ml solution for injection ampoules | Ketorolac trometamol |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Most of the supporting headache evidence concerns parenteral and intranasal ketorolac. The authorised products listed here are oral and ophthalmic, so route compatibility with the predicted indication has not been established.

<!-- review:begin uk-lf-20261225-ketorolac-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ketorolac the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Anaesthesia | 6 |
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Single ingredient | 4 |
| Single ingredient or combination | Combination product | 4 |
| BNF product | Ketorolac trometamol (Systemic) | 3 |
| BNF product | Toradol | 3 |
| BNF product | Ketorolac trometamol (Eye) | 1 |
| BNF product | Acular | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ketorolac-1 -->

## Safety Considerations

**Contraindications suggested by the knowledge graph** (these come from drug-disease links, not from label text, so they must be confirmed against the SmPC):
- Cardiovascular and cerebrovascular: hypertension, heart disease and cardiovascular disease, myocardial infarction, coronary thrombosis, stroke, cerebral infarction
- Gastrointestinal: active peptic ulcer disease, gastric ulcer, inflammatory bowel disease
- Bleeding and haematological: blood coagulation disorders, haemophilia, anaemia, haemoglobinopathy
- Renal and hepatic: impaired renal function, liver disease, gallbladder disease
- Respiratory: asthma (including allergic and intrinsic asthma)
- Metabolic and other: diabetes mellitus, diabetic ketoacidosis, rheumatoid arthritis
- Ocular: dry eye syndrome

**Drug interactions:** 222 interactions are recorded. Examples of those listed:
- **Major:** acetylsalicylic acid
- **Moderate:** corticosteroids (betamethasone, budesonide, dexamethasone, hydrocortisone), sulfonylureas (chlorpropamide, glimepiride, glipizide, glyburide, acetohexamide), exenatide, levofloxacin, kanamycin, balsalazide, fenfluramine and dexfenfluramine
- **Minor:** H2 blockers (famotidine, ranitidine, cimetidine), linaclotide

A published case report also describes lithium toxicity when ketorolac was co-administered with lithium.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Multiple completed Phase 2 to 4 trials, systematic reviews and guideline assessments support parenteral and intranasal ketorolac in acute migraine and tension-type headache. However, the evidence concerns routes and settings that differ from the oral and ophthalmic products listed in the UK BNF prescribing codes, and the safety profile in this population needs careful control.

<!-- review:begin uk-lic-20261124d-ketorolac-1 -->

> **Review correction (2026-11-24)**: Originally stated: "However, the evidence concerns routes and settings that differ from the oral and ophthalmic products authorised in the UK, and the safety profile in this population needs careful control." Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-ketorolac-1 -->

**To proceed, the following is needed:**
- Confirmation of the approved indications and SmPC warnings and contraindications for the UK products, as these were not available for this report
- A decision on route and formulation, since the headache evidence is mainly for IV, IM and intranasal use
- Review of UK guidance (NICE and BNF) on NSAID use in migraine and tension-type headache
- Detailed mechanism of action data from DrugBank
- A safety monitoring plan covering gastrointestinal, renal and cardiovascular risks, bleeding risk and interacting medicines (especially aspirin, other NSAIDs, corticosteroids and lithium)
- Evidence for the lower-ranked predictions (rosacea conjunctivitis and trigeminal autonomic cephalalgia) before any further consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The three authorisations below are listed in the data compiled for this report" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Toronova Ii Suik (ketorolac tromethamine) prescribing information, Advanced Rx of Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49dd153c-10e8-505b-e063-6394a90a595f) |
| 2026-11-24 | Corrected: "However, the evidence concerns routes and settings that differ from the oral and ophthalmic products authorised in the UK, and the safety profile in this population needs careful control." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

