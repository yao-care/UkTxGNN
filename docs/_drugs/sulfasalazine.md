---
layout: default
title: Sulfasalazine
parent: Model Prediction Only (L5)
nav_order: 583
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
description: "Sulfasalazine: predicted new indication Brachydactyly-syndactyly syndrome (evidence level L5). Approved use: Rheumatoid arthritis"
monitor_inn: "Sulfasalazine"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "congenital hypotrichosis with juvenile macular dystrophy", "osteoarthritis", "WHIM syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis"]
---

# Sulfasalazine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Sulfasalazine: From Rheumatoid Arthritis and Inflammatory Bowel Disease to Brachydactyly-Syndactyly Syndrome
{: .text-alpha }

## One-Sentence Summary

Sulfasalazine is an anti-inflammatory drug originally used for rheumatoid arthritis, ulcerative colitis and other inflammatory bowel and joint conditions.
The TxGNN model's top-ranked prediction is **brachydactyly-syndactyly syndrome**, a congenital limb malformation, but **no clinical trials and no publications** support it.
A lower-ranked prediction, **osteoarthritis**, has preclinical support only (see the note under Literature Evidence).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Rheumatoid arthritis; ulcerative colitis; inflammatory bowel disease; juvenile idiopathic arthritis; spondyloarthropathy |
| Predicted New Indication | Brachydactyly-syndactyly syndrome |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (17 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 17 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for sulfasalazine: "The mode of action of sulfasalazine (SSZ) or its metabolites, 5-aminosalicylic acid (5-ASA) and sulfapyridine (SP), may be related to the anti-inflammatory and/or immunomodulatory properties that have been observed in animal and in vitro models, to its affinity for connective tissue, and/or to the relatively high concentration it reaches in serous fluids, the liver and intestinal walls, as demonstrated in autoradiographic studies in animals. In ulcerative colitis, clinical studies utilizing rectal administration of SSZ, SP and 5-ASA have indicated that the major therapeutic action may reside in the 5-ASA moiety." ([DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1), label version 2026-10-27; accessed 2026-11-19.) Sulfasalazine is an anti-inflammatory disease-modifying drug, and its efficacy in inflammatory arthritis and inflammatory bowel disease is established. Its activity is generally linked to inhibition of NF-kB and of inflammatory mediators.

For brachydactyly-syndactyly syndrome, **no plausible mechanistic link has been identified**. This is a congenital limb malformation, and an anti-inflammatory agent is unlikely to alter a developmental disorder. The high score of 0.9994 comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should be read as a hypothesis-generating signal, not as evidence of benefit.

The other top-10 predictions are similar. Most are rare hereditary or developmental conditions with no supporting studies. Two are exceptions:

- **Osteoarthritis** (rank 5, score 0.9964) has plausible preclinical biology. Sulfasalazine blocked proteoglycan and collagen release from cytokine-stimulated cartilage, reduced cartilage destruction in animal models, and affected prostaglandin and leukotriene release. All of this evidence is in vitro or in animals.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for brachydactyly-syndactyly syndrome. None were found for osteoarthritis either.

---

## Literature Evidence

Currently no related literature available for brachydactyly-syndactyly syndrome.

**Note on the best-supported alternative (osteoarthritis):** the most relevant publications are preclinical.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29548914](https://pubmed.ncbi.nlm.nih.gov/29548914/) | 2018 | Animal study | Int J Biol Macromol | Sulfasalazine-containing hyaluronic acid reduced inflammation and cartilage degradation in a rat osteoarthritis model |
| [26466556](https://pubmed.ncbi.nlm.nih.gov/26466556/) | 2016 | Animal study | J Orthop Res | Sulfasalazine attenuated cartilage destruction after ACL transection and meniscectomy, via cystine/glutamate antiporter inhibition |
| [19690126](https://pubmed.ncbi.nlm.nih.gov/19690126/) | 2009 | In vitro | Rheumatology (Oxford) | Blocked proteoglycan and collagen release from cytokine-stimulated cartilage and down-regulated metalloproteinases |
| [24329131](https://pubmed.ncbi.nlm.nih.gov/24329131/) | 2014 | In vitro | Mod Rheumatol | Altered the protein profile of articular chondrocytes |
| [1673814](https://pubmed.ncbi.nlm.nih.gov/1673814/) | 1991 | In vitro | Wien Klin Wochenschr | Sulfasalazine and its metabolites affected prostaglandin and leukotriene release from human synovial tissue |

No human osteoarthritis trials were identified. Several other retrieved papers concern inflammatory arthritis generally or are unrelated.

---

<!-- review:begin uk-lt-20261225-sulfasalazine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sulfasalazine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT03739853](https://clinicaltrials.gov/study/NCT03739853) | Severe Psoriatic Arthritis - Early intervEntion to Control Disease: the SPEED Trial | Phase 4 | Completed | 192 | Oxford University Hospitals NHS Trust | 2019-05-14 – 2024-10-31 |
| [NCT02433184](https://clinicaltrials.gov/study/NCT02433184) | Very Early Versus Delayed Etanercept in Patients With RA | Phase 4 | Completed | 120 | Institute of Rheumatic & Musculoskeletal Medicine, Chapel Allerton Hospital | 2011-07 – 2019-07 |
| [NCT03813771](https://clinicaltrials.gov/study/NCT03813771) | Targeted Treatment Early With Etanercept + Methotrexate vs.T2T Care for DMARD-naïve Early RA Patients Based on naïve T-cell Stratification | Phase 4 | Unknown | 106 | Institute of Rheumatic & Musculoskeletal Medicine, Chapel Allerton Hospital | 2019-03 – 2023-02 |
| [NCT03797872](https://clinicaltrials.gov/study/NCT03797872) | Psoriatic Oligoarthritis Intervention With Symptomatic thErapy | Phase 4 | Completed | 1 | Oxford University Hospitals NHS Trust | 2019-04-17 – 2020-07-16 |
| [NCT01768572](https://clinicaltrials.gov/study/NCT01768572) | To Evaluate The Safety of SAR153191 (REGN88) and Tocilizumab Added to Other RA Drugs in Patients With RA Who Are Not Responding to or Intolerant of An… | Phase 3 | Completed | 202 | Investigational Site Number 826004 · Investigational Site Number 826006 · Investigational Site Number 826001 and 3 more site(s) | 2013-03 – 2014-10 |
| [NCT04268394](https://clinicaltrials.gov/study/NCT04268394) | A Study to Evaluate Potential Cytochrome P450 and Transporter Protein Interactions With CC-99677 | Phase 1 | Completed | 48 | Richmond Pharmacology Limited | 2020-03-13 – 2021-06-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-sulfasalazine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0105010E0AAANAN | Sulfasalazine 100mg/5ml oral suspension | Sulfasalazine |
| 0105010E0AAAKAK | Sulfasalazine 125mg/5ml oral suspension | Sulfasalazine |
| 0105010E0AAALAL | Sulfasalazine 200mg/5ml oral suspension | Sulfasalazine |
| 0105010E0AAAEAE | Sulfasalazine 250mg/5ml oral suspension | Sulfasalazine |
| 0105010E0AAAPAP | Sulfasalazine 250mg/5ml oral suspension sugar free | Sulfasalazine |
| 0105010E0AAADAD | Sulfasalazine 3g/100ml retention enema | Sulfasalazine |
| 0105010E0AAABAB | Sulfasalazine 500mg gastro-resistant tablets | Sulfasalazine |
| 0105010E0AAACAC | Sulfasalazine 500mg suppositories | Sulfasalazine |
| 0105010E0AAAAAA | Sulfasalazine 500mg tablets | Sulfasalazine |
| 0105010E0AAAJAJ | Sulfasalazine 500mg/5ml oral suspension | Sulfasalazine |
| 0105010E0BBAEAE | Salazopyrin 250mg/5ml oral suspension | Sulfasalazine |
| 0105010E0BBADAD | Salazopyrin 3g/100ml enema | Sulfasalazine |
| 0105010E0BBACAC | Salazopyrin 500mg suppositories | Sulfasalazine |
| 0105010E0BBAAAA | Salazopyrin 500mg tablets | Sulfasalazine |
| 0105010E0BBABAB | Salazopyrin EN-Tabs 500mg | Sulfasalazine |
| 0105010E0BCABAB | Sulazine EC 500mg tablets (Genesis Pharm) | Sulfasalazine |
| 0105010E0BCACAB | Sulazine EC 500mg tablets (Teva) | Sulfasalazine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Please check the current SmPC, the BNF and any relevant NICE guidance for authorised indications.

<!-- review:begin uk-lic-20261106-sulfasalazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. Please check the current SmPC, the BNF and any relevant NICE guidance for authorised indications." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-sulfasalazine-1 -->

---

<!-- review:begin uk-lf-20261225-sulfasalazine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sulfasalazine the data hold 17 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Gastro-Intestinal System | 17 |
| Single ingredient or combination | Single ingredient | 10 |
| Single ingredient or combination | Combination product | 7 |
| BNF product | Sulfasalazine | 10 |
| BNF product | Salazopyrin | 5 |
| BNF product | Sulazine | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 17 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sulfasalazine-1 -->

## Safety Considerations

- **Contraindications and cautions** (from knowledge-graph drug-disease associations, not label text):
  - Blood disorders: neutropenia, agranulocytosis, aplastic anaemia
  - Metabolic and enzyme conditions: G6PD deficiency, slow acetylator status, porphyria (including inherited porphyria and other porphyrin metabolism disorders), galactosemia, glycogen storage disease, cystinuria
  - Organ conditions: kidney disease, liver disease, gallbladder disease, urinary tract obstruction, pyoureter
  - Respiratory conditions: asthma (including intrinsic and allergic asthma)
- **Drug Interactions** (100 interactions recorded; the 20 reviewed are summarised here):
  - **Major:** methenamine, human immunoglobulin G (intravenous), prilocaine (topical)
  - **Moderate:** NSAIDs (ketorolac, ibuprofen, celecoxib), azathioprine, aciclovir, oestrogens (ethinylestradiol, estradiol), alpelisib, apalutamide, amphotericin B, amikacin, bacitracin, asparaginase and aminolevulinic acid (topical)
  - **Minor:** folic acid

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction rests only on a TxGNN model (deep learning) score. It has no trials, no publications and no plausible mechanism, so it is not suitable for further development. Osteoarthritis is the only prediction with some biological support, but that support is limited to preclinical work and is indirect.

**To proceed, the following is needed:**
- Mechanism of action data for sulfasalazine
- For osteoarthritis, a formal review of the preclinical evidence, followed by an early-phase human study if the case holds up
- Label-based warnings and contraindications from the SmPC, to replace the TxGNN model (deep learning) predictions, whose scores may reflect similarities the model learned between related diseases, not biological evidence
- Confirmation of the UK product details (PL number, formulations and approved indications)

<!-- review:begin uk-lic-20261124c-sulfasalazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK marketing authorisation details (PL number, formulations and approved indications)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sulfasalazine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1) |
| 2026-11-24 | Corrected: "Confirmation of the UK marketing authorisation details (PL number, formulations and approved indications)" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 17 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

