---
layout: default
title: Nitrofurantoin
parent: Model Prediction Only (L5)
nav_order: 451
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Nitrofurantoin: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: Not recorded in the UK BNF prescribing code data (nitrofurantoin is a urinary antibac…"
monitor_inn: "Nitrofurantoin"
predicted_indications: ["rheumatoid arthritis", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "brain small vessel disease 1 with or without ocular anomalies", "diabetic nephropathy", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "sclerosing cholangitis", "methemoglobinemia, alpha type", "gout", "methemoglobinemia"]
---

# Nitrofurantoin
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

## Nitrofurantoin: From Urinary Tract Infection to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Nitrofurantoin is an antibacterial agent used for urinary tract infections, although no approved indication text is recorded in the data compiled for this report.
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but there are **no registered clinical trials** and the **9 publications** retrieved mostly describe toxicity or co-occurrence rather than benefit.
This prediction should be treated as a model output only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the UK BNF prescribing code data (nitrofurantoin is a urinary antibacterial) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (57 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 57 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-nitrofurantoin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not recorded in the licence data (nitrofurantoin is a urinary antibacterial)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-nitrofurantoin-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for nitrofurantoin: "Nitrofurantoin is an antibacterial drug. […] Nitrofurantoin is reduced by a wide range of enzymes including bacterial flavoproteins to reactive intermediates which are damaging to macromolecules such as DNA and proteins." ([DailyMed: nitrofurantoin prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd99ba40-edff-47c3-9ee4-7e5b7774e5b5), label version 2026-01-22; accessed 2026-11-19.) Nitrofurantoin is a nitrofuran antibacterial whose efficacy in urinary tract infection is well established. No anti-inflammatory or immunomodulatory mechanism relevant to rheumatoid arthritis has been established.

The high TxGNN score (0.9989) appears to reflect network associations rather than a therapeutic rationale. The retrieved papers describe nitrofurantoin-associated pulmonary toxicity, including a case where a methotrexate-nitrofurantoin interaction caused irreversible pulmonary fibrosis in a patient with rheumatoid arthritis. They also include a UK self-controlled case series examining antibiotic exposure and rheumatoid arthritis flares. These point to co-occurrence and possible harm, not treatment benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31222078](https://pubmed.ncbi.nlm.nih.gov/31222078/) | 2019 | Cohort (self-controlled case series) | Scientific Reports | UK CPRD GOLD analysis of antibiotic use and rheumatoid arthritis flares in 31,992 newly diagnosed patients; examines association, not treatment effect |
| [15195196](https://pubmed.ncbi.nlm.nih.gov/15195196/) | 2004 | Review | Saudi Medical Journal | Drug-induced pulmonary fibrosis; lists nitrofurantoin as a cause and rheumatoid arthritis as a predisposing disease |
| [25362778](https://pubmed.ncbi.nlm.nih.gov/25362778/) | 2014 | Review | La Revue du Praticien | Drug-induced interstitial lung diseases; nitrofurantoin among implicated antibiotics |
| [35145797](https://pubmed.ncbi.nlm.nih.gov/35145797/) | 2022 | Case report | Cureus | Methotrexate plus nitrofurantoin caused irreversible pulmonary fibrosis in a 94-year-old woman with rheumatoid arthritis |
| [3335140](https://pubmed.ncbi.nlm.nih.gov/3335140/) | 1988 | Cohort | Chest | Poor prognosis in rheumatoid arthritis patients hospitalised with interstitial lung fibrosis; not specific to nitrofurantoin |
| [41635325](https://pubmed.ncbi.nlm.nih.gov/41635325/) | 2026 | Case report | Cureus | Autoimmune hepatitis versus drug-induced liver injury; nitrofurantoin listed among drugs to exclude |
| [8104358](https://pubmed.ncbi.nlm.nih.gov/8104358/) | 1993 | Case report | Revue de Pneumologie Clinique | Gold salt-induced pneumonitis in rheumatoid disease context; not about nitrofurantoin therapy |
| [11937933](https://pubmed.ncbi.nlm.nih.gov/11937933/) | 2002 | Case report | Annales de Dermatologie et de Vénéréologie | Phenylbutazone-induced sialadenitis; nitrofurantoin mentioned as a rare cause |

None of these publications shows a therapeutic benefit of nitrofurantoin in rheumatoid arthritis.

<!-- review:begin uk-lt-20261225-nitrofurantoin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nitrofurantoin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02145338](https://clinicaltrials.gov/study/NCT02145338) | Antibiotic Prophylaxis for Clean Intermittent Catheterisation | Phase 4 | Completed | 404 | Institute of Cellular Medicine, Newcastle University | 2013-09 – 2017-02-22 |
| [NCT04020341](https://clinicaltrials.gov/study/NCT04020341) | A Study to Evaluate Efficacy and Safety of Gepotidacin in the Treatment of Uncomplicated Urinary Tract Infection (UTI) | Phase 3 | Completed | 1531 | GSK Investigational Site | 2019-10-17 – 2022-11-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-nitrofurantoin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501130R0AAABAB | Nitrofurantoin 100mg capsules | Nitrofurantoin |
| 0501130R0AAAGAG | Nitrofurantoin 100mg modified-release capsules | Nitrofurantoin |
| 0501130R0AAAEAE | Nitrofurantoin 100mg tablets | Nitrofurantoin |
| 0501130R0AAAJAJ | Nitrofurantoin 100mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AAATAT | Nitrofurantoin 10mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AACGCG | Nitrofurantoin 11mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABEBE | Nitrofurantoin 12.5mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABSBS | Nitrofurantoin 125mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AAAUAU | Nitrofurantoin 12mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AACECE | Nitrofurantoin 13.5mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AAASAS | Nitrofurantoin 13mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABWBW | Nitrofurantoin 14mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AAALAL | Nitrofurantoin 15mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABJBJ | Nitrofurantoin 16mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AACICI | Nitrofurantoin 17.5mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABIBI | Nitrofurantoin 17mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABQBQ | Nitrofurantoin 18.75mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AAAQAQ | Nitrofurantoin 18mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AACDCD | Nitrofurantoin 1mg/5ml oral liquid | Nitrofurantoin |
| 0501130R0AABDBD | Nitrofurantoin 2.5mg/5ml oral liquid | Nitrofurantoin |

Showing 20 of 57 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-nitrofurantoin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nitrofurantoin the data hold 57 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 57 |
| Single ingredient or combination | Single ingredient | 47 |
| Single ingredient or combination | Combination product | 10 |
| BNF product | Nitrofurantoin | 47 |
| BNF product | Furadantin | 3 |
| BNF product | Genfura | 2 |
| BNF product | Macrodantin | 2 |
| BNF product | Urantoin | 2 |
| BNF product | Macrobid | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 57 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nitrofurantoin-1 -->

## Safety Considerations

- **Conditions flagged as contraindications or cautions in the knowledge graph** (these come from a knowledge graph, not from label text, and should be checked against the SmPC): impaired renal function, anuria, G6PD deficiency, interstitial lung disease, pulmonary fibrosis, peripheral neuropathy, optic neuritis, drug-induced liver injury, hepatitis, biliary tract disease, obstructive jaundice, vitamin B12 deficiency, vitamin B deficiency, diabetes mellitus, diabetic ketoacidosis, *Clostridium difficile* colitis, cystinuria, galactosemia and glycogen storage disease.
- **Safety signals in the retrieved literature**: pulmonary fibrosis and interstitial lung disease (including with methotrexate co-use in rheumatoid arthritis), hepatotoxicity including autoimmune-like hepatitis, and haemolytic anaemia and methemoglobinaemia, particularly in G6PD deficiency.
- **Drug interactions**: 100 interactions were identified. Those listed in the data include moderate interactions with balsalazide, metronidazole, picosulfuric acid, naltrexone, rosuvastatin and simvastatin. Minor interactions include antimuscarinics (atropine, hyoscyamine, glycopyrronium, dicyclomine, scopolamine and others) and magnesium-containing antacids.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no clinical trials, the literature shows toxicity and co-occurrence rather than benefit, and the safety profile (pulmonary, hepatic and haematological) is unfavourable in a population often treated with methotrexate.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible biological rationale for rheumatoid arthritis
- Preclinical evidence of anti-inflammatory or immunomodulatory activity
- Complete licence details (approved indication and dosage form) and SmPC warnings and contraindications
- A formal safety assessment, including interaction with methotrexate and long-term pulmonary and hepatic risk

**Other predicted indications:** None of the other nine predictions (including diabetic nephropathy, sclerosing cholangitis, methemoglobinemia and gout) has trial evidence or a supportive mechanism. For methemoglobinemia, sclerosing cholangitis and the ocular anomaly signal, the literature indicates adverse drug effects rather than therapeutic opportunity. All are also recommended as Hold.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nitrofurantoin prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd99ba40-edff-47c3-9ee4-7e5b7774e5b5) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not recorded in the licence data (nitrofurantoin is a urinary antibacterial) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "Not recorded in the licence data" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 57 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

