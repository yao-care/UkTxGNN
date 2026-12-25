---
layout: default
title: Colchicine
parent: Model Prediction Only (L5)
nav_order: 190
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Colchicine: predicted new indication Plasmodium falciparum malaria (evidence level L5). Approved use: Gout"
monitor_inn: "Colchicine"
predicted_indications: ["Plasmodium falciparum malaria", "dermatofibrosarcoma protuberans"]
---

# Colchicine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Colchicine: From Gout and Familial Mediterranean Fever to Plasmodium falciparum Malaria
{: .text-alpha }

## One-Sentence Summary

Colchicine is an established anti-inflammatory drug, originally used to treat gout and familial Mediterranean fever (FMF).
The TxGNN model predicts it may be effective for **Plasmodium falciparum malaria**, but there are **no registered clinical trials** and only **2 indirect laboratory publications**, neither of which tested colchicine against malaria. The prediction is therefore a computational hypothesis only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Gout; familial Mediterranean fever (the UK BNF prescribing code data compiled for this report contain no indication text) |
| Predicted New Indication | Plasmodium falciparum malaria |
| TxGNN Prediction Score | 0.9960 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-colchicine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Gout; familial Mediterranean fever (the UK authorisation data compiled for this report contain no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-colchicine-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for colchicine: "Colchicine’s effectiveness as a treatment for gout has been postulated to be due to its ability to block neutrophil-mediated inflammatory responses induced by monosodium urate crystals in synovial fluid. Colchicine disrupts the polymerization of β-tubulin into microtubules, thereby preventing the activation, degranulation, and migration of neutrophils to sites of inflammation." ([DailyMed: Mitigare (colchicine) prescribing information, Hikma Specialty USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb5f9d85-6b81-49f8-bcd6-17b7bfbc10f2), label version 2026-10-16; accessed 2026-11-19.) Based on known pharmacology, colchicine binds tubulin and disrupts microtubule polymerisation. Its anti-inflammatory effects in gout and FMF are linked to reduced neutrophil chemotaxis and activation.

Microtubules are essential to the cytoskeleton and cell division of *Plasmodium* parasites, so an antiparasitic effect is plausible in principle. However, this link is unproven. The two publications retrieved are indirect: one shows that **curcumin** (not colchicine) disrupts *P. falciparum* microtubules, and the other examines *pfmdr1* expression in mammalian cells and chloroquine susceptibility. Neither shows colchicine efficacy against malaria.

The high TxGNN score is a computational prediction only. Colchicine also has a narrow therapeutic index and substantial toxicity at antiproliferative doses. This weighs against its use in an infectious disease where effective alternatives already exist.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23505424](https://pubmed.ncbi.nlm.nih.gov/23505424/) | 2013 | In vitro study | PLoS One | Curcumin (not colchicine) disrupts microtubules in *P. falciparum*; relevant only as indirect support for microtubules as a target |
| [7511206](https://pubmed.ncbi.nlm.nih.gov/7511206/) | 1994 | In vitro study | Mol Cell Biol | Expression of the plasmodial *pfmdr1* gene in mammalian cells increased susceptibility to chloroquine; no colchicine efficacy data |

<!-- review:begin uk-lt-20261225-colchicine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Colchicine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT01994226](https://clinicaltrials.gov/study/NCT01994226) | Colchicine Or Naproxen Treatment for ACute gouT | Phase 4 | Completed | 399 | Keele University | 2014-01 – 2016-03 |
| [NCT04381936](https://clinicaltrials.gov/study/NCT04381936) | Randomised Evaluation of COVID-19 Therapy | Phase 3 | Recruiting | 70000 | Nuffield Department of Population Health, University of Oxford | 2020-03-19 – 2038-09-30 |
| [NCT03048825](https://clinicaltrials.gov/study/NCT03048825) | Colchicine and Spironolactone in Patients with MI / SYNERGY Stent Registry | Phase 3 | Completed | 7264 | University Hospitals Dorset NHS Foundation Trust · Castle Hill Hospital · Brighton & Sussex University Hospital NHS Trust and 10 more site(s) | 2018-02-01 – 2024-08-09 |
| [NCT04774159](https://clinicaltrials.gov/study/NCT04774159) | Low Dose ColchicinE in pAtients With Peripheral Artery DiseasE to Address Residual Vascular Risk | Phase 3 | Recruiting | 6150 | Royal Sussex County Hospital · Southmead Hospital · Kent and Canterbury Hospital and 16 more site(s) | 2021-05-06 – 2029-12 |
| [NCT02898610](https://clinicaltrials.gov/study/NCT02898610) | Colchicine for Prevention of Vascular Inflammation in Non-cardio Embolic Stroke | Phase 3 | Completed | 3154 | Bronglais General Hospital · Aintree University Hospital · Monklands Hospital and 56 more site(s) | 2016-12-12 – 2024-01-31 |
| [NCT00819585](https://clinicaltrials.gov/study/NCT00819585) | A Study of the Efficacy of Canakinumab in Prevention of Acute Flares in Chronic Gout Patients Initiating Allopurinol Therapy (Core Study) and a Long-t… | Phase 2 | Completed | 432 | Gables Medicentre · Flyde Coast Clinical Research Ltd | 2008-12 – 2010-08 |
| [NCT07762807](https://clinicaltrials.gov/study/NCT07762807) | Colchicine And Dialysis Patients; a Feasibility Study | N/A | Recruiting | 100 | Guy's and St Thomas' NHS Trust | 2025-04-10 – 2027-11 |
| [NCT04073797](https://clinicaltrials.gov/study/NCT04073797) | PET Imaging of Inflammation and Lipid Lowering Study | N/A | Completed | 60 | University of Cambridge | 2023-03-20 – 2026-05-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-colchicine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1001040G0AAAHAH | Colchicine 250micrograms/5ml oral solution | Colchicine |
| 1001040G0AAAKAK | Colchicine 250micrograms/ml oral solution sugar free | Colchicine |
| 1001040G0AAAIAI | Colchicine 400micrograms/5ml oral suspension | Colchicine |
| 1001040G0AAACAC | Colchicine 500microgram tablets | Colchicine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current MHRA authorisation and the BNF for the licensed indications.

<!-- review:begin uk-lic-20261106-colchicine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one authorisation record is available, and it carries no indication text or manufacturer. Please check the current MHRA authorisation and the BNF for the licensed indications." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-colchicine-1 -->

<!-- review:begin uk-lf-20261225-colchicine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Colchicine the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Musculoskeletal and Joint Diseases | 4 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Colchicine | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-colchicine-1 -->

## Cytotoxicity

Colchicine is an antimitotic (microtubule-disrupting) agent rather than a conventional anticancer drug, and it is not classed as antineoplastic here, so a formal cytotoxicity profile is not provided. Toxicity at higher doses is significant (see Safety Considerations). Please refer to the SmPC warnings and precautions.

## Safety Considerations

Label-derived warnings and contraindications are not available in the data compiled for this report. The following comes from knowledge-graph contraindication links (not label text) and from drug interaction data.

- **Contraindication links (knowledge graph):**
  - Liver failure and impaired renal function
  - Blood disorders, including thrombocytopenia, leukopenia, agranulocytosis, neutropenia (including congenital forms), aplastic anaemia and cyclic haematopoiesis
  - Muscle disorders, including myopathy and rhabdomyolysis
  - Peptic ulcer disease and diarrhoeal disease
  - Acute urate nephropathy
- **Drug interactions:** 100 interactions were identified; the 20 listed in the data include:
  - **Major:** aprepitant, clarithromycin, cobicistat, deferiprone, eliglustat, rolapitant, rosuvastatin, simvastatin
  - **Moderate:** chloroquine, cimetidine, metronidazole, miconazole, ticagrelor, and others

  Colchicine combined with strong CYP3A4/P-glycoprotein inhibitors (such as clarithromycin and cobicistat) is a recognised risk for serious toxicity. The statin interactions raise myopathy concerns. The chloroquine interaction is notable given the predicted malaria indication.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Other Predicted Indications (for context)

| Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|
| Dermatofibrosarcoma protuberans | 0.9937 | L5 | No trials or literature. Only a speculative antimitotic rationale, with no link to the COL1A1-PDGFB driver. Hold. |

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The malaria prediction rests on a model score and two indirect laboratory papers, with no trials and no evidence of colchicine activity against *P. falciparum*. Colchicine's narrow therapeutic index and interaction burden, together with the availability of effective antimalarials, argue against progressing without direct evidence.

**To proceed, the following is needed:**
- In vitro testing of colchicine against *P. falciparum* (including chloroquine-resistant strains), with selectivity versus human cell toxicity
- Detailed mechanism of action data and a comparison of parasite and human tubulin binding
- Label-derived warnings and contraindications from the SmPC and BNF
- Confirmation of the licensed indications for the UK BNF presentation code records
- A review of the chloroquine and other antimalarial interactions if the work progresses

<!-- review:begin uk-lic-20261124c-colchicine-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the licensed indications for the UK authorisation record" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-colchicine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one authorisation record is available, and it carries no indication text or manufacturer" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mitigare (colchicine) prescribing information, Hikma Specialty USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb5f9d85-6b81-49f8-bcd6-17b7bfbc10f2) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Gout; familial Mediterranean fever (the UK authorisation data compiled for this report contain no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Confirmation of the licensed indications for the UK authorisation record" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

