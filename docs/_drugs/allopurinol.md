---
layout: default
title: Allopurinol
parent: Model Prediction Only (L5)
nav_order: 39
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Allopurinol: predicted new indication Hepatic porphyria (evidence level L5). Approved use: Gout"
monitor_inn: "Allopurinol"
predicted_indications: ["hepatic porphyria", "hepatoportal sclerosis", "primitive portal vein thrombosis", "idiopathic copper-associated cirrhosis", "hepatopulmonary syndrome", "early-onset familial noncirrhotic portal hypertension", "disorder of phenylalanine metabolism", "immune-mediated necrotizing myopathy", "antisynthetase syndrome", "inflammatory myopathy with abundant macrophages"]
---

# Allopurinol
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

## Allopurinol: From Gout to Hepatic Porphyria
{: .text-alpha }

## One-Sentence Summary

Allopurinol is a xanthine oxidase inhibitor, originally used to treat gout, hyperuricaemia and acute urate nephropathy.
The TxGNN model predicts it may be effective for **hepatic porphyria**, but there are currently **no registered clinical trials** and only **2 publications** (a hypothesis paper and a rat study), neither of which tests allopurinol in patients with porphyria.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Gout; hyperuricaemia; acute urate nephropathy |
| Predicted New Indication | Hepatic porphyria |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (25 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 25 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for allopurinol: "Allopurinol is a structural analogue of the natural purine base, hypoxanthine. Allopurinol and its oxypurinol metabolite inhibitor xanthine oxidase, the enzyme responsible for the conversion of hypoxanthine to xanthine and of xanthine to uric acid, the end product of purine metabolism in humans." ([DailyMed: Aloprim (allopurinol) prescribing information, Mylan Institutional LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10cc918f-aa44-415b-932d-2404695ac449), label version 2022-02-18; accessed 2026-11-19.) Based on known information, allopurinol is a xanthine oxidase inhibitor that lowers uric acid production, and its efficacy in gout and hyperuricaemia is well established.

The link to hepatic porphyria is indirect. Allopurinol has been reported to interact with haem biosynthesis, including degradation of hepatic cytochrome P450 haem and altered ALA synthase activity in animal studies. The retrieved literature consists of a hypothesis paper on metabolic targeting of 5-aminolevulinate synthase and a rat study on carbamazepine and haem metabolism. Neither tests allopurinol in people with porphyria.

The direction of effect is uncertain. Depending on the porphyria type, depleting haem could be harmful or beneficial, and some drugs that affect haem metabolism are known to be porphyrinogenic. The link is therefore plausible but unproven.

The other nine predictions (including idiopathic copper-associated cirrhosis, hepatopulmonary syndrome, and immune-mediated necrotizing myopathy) have scores of 0.9985 to 0.9994 but no clinical evidence, so they are not pursued here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31443750](https://pubmed.ncbi.nlm.nih.gov/31443750/) | 2019 | Hypothesis/Review | Medical Hypotheses | Proposes targeting liver 5-ALAS, via tryptophan or inhibition of tryptophan 2,3-dioxygenase, as a therapy for acute hepatic porphyrias; allopurinol is not tested |
| [1567472](https://pubmed.ncbi.nlm.nih.gov/1567472/) | 1992 | Animal study (rat) | Biochemical Pharmacology | Carbamazepine, at a very small dose, exacerbated porphyria by depleting haem in rat liver; not a study of allopurinol |

<!-- review:begin uk-lt-20261225-allopurinol-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Allopurinol as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02122718](https://clinicaltrials.gov/study/NCT02122718) | XILO-FIST, the Effect of Allopurinol on the Brain Heart and Blood Pressure After Stroke | Phase 4 | Completed | 464 | Altnagelvin Campus · Broomfield Hospital · Southend University Hospital and 18 more site(s) | 2014-05 – 2021-02 |
| [NCT01550107](https://clinicaltrials.gov/study/NCT01550107) | Allopurinol in Functional Impairment (ALFIE) Trial: 'Improving Muscle Strength' | Phase 4 | Completed | 124 | University of Dundee Medical School | 2015-02-01 – 2017-09-20 |
| [NCT01951404](https://clinicaltrials.gov/study/NCT01951404) | Does ALlopurinol Regress lefT Ventricular Hypertrophy in End Stage REnal Disease: The ALTERED Study | Phase 4 | Completed | 80 | NHS Greater Glasgow and Clyde · NHS Tayside · NHS Ayrshire and Arran | 2013-09 – 2016-08 |
| [NCT02237339](https://clinicaltrials.gov/study/NCT02237339) | Does Allopurinol Reduce Thickening of the Left Ventricle of the Heart in Patient With Treated Hypertension? | Phase 4 | Completed | 72 | University of Dundee, Ninewells Hospital | 2014-09 – 2017-06 |
| [NCT00688480](https://clinicaltrials.gov/study/NCT00688480) | Do Xanthine Oxidase Inhibitors Reduce Both Left Ventricular Hypertrophy and Endothelial Dysfunction in Cardiovascular Patients With Renal Dysfunction? | Phase 4 | Completed | 67 | Division of Medicine and Therapeutics, Ninewells Hospital & Medical School | 2008-01 – 2010-02 |
| [NCT01147705](https://clinicaltrials.gov/study/NCT01147705) | Allopurinol as a Possible Oxygen Sparing Agent During Exercise in Peripheral Arterial Disease | Phase 4 | Completed | 50 | Ninewells Hospital | 2011-02 – 2012-07 |
| [NCT00512057](https://clinicaltrials.gov/study/NCT00512057) | APEX Study: Effects of Allopurinol on Coronary and Peripheral Endothelial Function in Patients With Cardiac Syndrome X | Phase 4 | Completed | 40 | University of Dundee | 2008-06 – 2010-06 |
| [NCT01457820](https://clinicaltrials.gov/study/NCT01457820) | Allopurinol in Acute Coronary Syndrome | Phase 4 | Terminated | 26 | NHS Tayside | 2012-04 – 2015-03 |
| [NCT00997542](https://clinicaltrials.gov/study/NCT00997542) | Allopurinol in Chronic Heart Failure | Phase 4 | Completed | 16 | Royal Brompton Hospital | – |
| [NCT00819585](https://clinicaltrials.gov/study/NCT00819585) | A Study of the Efficacy of Canakinumab in Prevention of Acute Flares in Chronic Gout Patients Initiating Allopurinol Therapy (Core Study) and a Long-t… | Phase 2 | Completed | 432 | Gables Medicentre · Flyde Coast Clinical Research Ltd | 2008-12 – 2010-08 |
| [NCT01001338](https://clinicaltrials.gov/study/NCT01001338) | Allopurinol Combination Study | Phase 2 | Completed | 227 | Blackpool | 2009-10 – 2016-08 |
| [NCT02953509](https://clinicaltrials.gov/study/NCT02953509) | Trial of Magrolimab (Hu5F9-G4) in Combination With Rituximab or Rituximab + Chemotherapy in Participants With Relapsed/Refractory B-cell Non-Hodgkin's… | Phase 1/2 | Terminated | 178 | The Churchill Hospital | 2016-11-21 – 2024-03-25 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-allopurinol-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001040C0AAAAAA | Allopurinol 100mg tablets | Allopurinol |
| 1001040C0AAAPAP | Allopurinol 100mg/5ml oral solution | Allopurinol |
| 1001040C0AAAWAW | Allopurinol 100mg/5ml oral suspension | Allopurinol |
| 1001040C0AAARAR | Allopurinol 10mg/5ml oral liquid | Allopurinol |
| 1001040C0AAANAN | Allopurinol 150mg/5ml oral liquid | Allopurinol |
| 1001040C0AAAQAQ | Allopurinol 15mg/5ml oral liquid | Allopurinol |
| 1001040C0AAAZAZ | Allopurinol 2.5mg/5ml oral suspension | Allopurinol |
| 1001040C0AABABA | Allopurinol 200mg tablets | Allopurinol |
| 1001040C0AAASAS | Allopurinol 200mg/5ml oral liquid | Allopurinol |
| 1001040C0AAAKAK | Allopurinol 20mg/5ml oral liquid | Allopurinol |
| 1001040C0AAAYAY | Allopurinol 25mg/5ml oral suspension | Allopurinol |
| 1001040C0AAABAB | Allopurinol 300mg tablets | Allopurinol |
| 1001040C0AAALAL | Allopurinol 300mg/5ml oral solution | Allopurinol |
| 1001040C0AAAXAX | Allopurinol 300mg/5ml oral suspension | Allopurinol |
| 1001040C0AABBBB | Allopurinol 300mg/5ml oral suspension sugar free | Allopurinol |
| 1001040C0AAAMAM | Allopurinol 50mg/5ml oral liquid | Allopurinol |
| 1001040C0AAATAT | Allopurinol 5mg/5ml oral liquid | Allopurinol |
| 1001040C0BDAAAA | Caplenal 100mg tablets | Allopurinol |
| 1001040C0BDABAB | Caplenal 300mg tablets | Allopurinol |
| 1001040C0BLAAAA | Uricto 100mg tablets | Allopurinol |

Showing 20 of 25 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier is not in standard MHRA PL format, and the indication text is not available. Please check the current SmPC, the BNF classification and any relevant NICE guidance directly.

<!-- review:begin uk-lic-20261106-allopurinol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report list one valid single-ingredient authorisation. The identifier is not in standard MHRA PL format, and the indication text is not available." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-allopurinol-1 -->

<!-- review:begin uk-lf-20261225-allopurinol-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Allopurinol the data hold 25 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 25 |
| Single ingredient or combination | Single ingredient | 17 |
| Single ingredient or combination | Combination product | 8 |
| BNF product | Allopurinol (Systemic) | 17 |
| BNF product | Caplenal | 2 |
| BNF product | Uricto | 2 |
| BNF product | Xanthomax | 2 |
| BNF product | Zyloric | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 25 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-allopurinol-1 -->

## Safety Considerations

- **Contraindications and cautions from the knowledge graph** (these are model-derived associations, not label text): liver disease, gallbladder disease, impaired renal function, hypersensitivity vasculitis, cutaneous leukocytoclastic angiitis, allergic cutaneous vasculitis, and anti-glomerular basement membrane disease. Liver disease is directly relevant to the proposed hepatic indication.
- **Drug Interactions**: The interaction query returned 100 records, of which 20 are listed in the data compiled for this report.
  - Moderate: aluminium hydroxide, attapulgite, kaolin, magaldrate and sucralfate.
  - Minor: amoxicillin and chlorpropamide.
  - Unknown severity: calcitriol, vitamin A, pantoprazole, glimepiride, mesalazine, doxycycline, clotrimazole, acarbose, morphine, metformin, omeprazole, rosiglitazone and palonosetron.
- **Porphyria-specific concern**: Because some drugs that alter haem metabolism can precipitate porphyric attacks, any use in porphyria would need careful specialist assessment.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score is a model prediction only. There are no clinical trials, and the two publications are a hypothesis paper and a rat study of another drug. The mechanism is indirect and its direction of effect is uncertain, with a potential risk of worsening porphyria.

**To proceed, the following is needed:**
- Mechanism of action data, and a focused review of allopurinol's effects on haem biosynthesis and ALA synthase in porphyria models
- Preclinical studies testing allopurinol directly in acute and non-acute hepatic porphyria models
- A porphyrinogenicity assessment, using established drug safety databases for porphyria
- Full SmPC warnings and contraindications, which are currently missing from the data and would be needed before any safety screening
- Confirmation of the UK product details (licence number format, dosage form and approved indication)

<!-- review:begin uk-lic-20261124c-allopurinol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK authorisation details (licence number format, dosage form and approved indication)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-allopurinol-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report list one valid single-ingredient authorisation" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Aloprim (allopurinol) prescribing information, Mylan Institutional LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10cc918f-aa44-415b-932d-2404695ac449) |
| 2026-11-24 | Corrected: "Confirmation of the UK authorisation details (licence number format, dosage form and approved indication)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 25 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

