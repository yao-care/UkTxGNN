---
layout: default
title: Nalidixic Acid
parent: Model Prediction Only (L5)
nav_order: 432
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Nalidixic Acid: predicted new indication Conjunctivitis (evidence level L5). Approved use: Not recorded in the compiled data (the BNF presentation code records have no ind…"
monitor_inn: "Nalidixic acid"
predicted_indications: ["conjunctivitis", "sclerosing cholangitis", "rheumatoid arthritis", "infectious otitis media"]
---

# Nalidixic Acid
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

## Nalidixic Acid: From Bacterial Infection (Original Indication Not Recorded) to Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Nalidixic acid is a first-generation quinolone antibacterial. It is listed in the UK BNF prescribing codes in several oral forms, including an oral suspension, but the data compiled for this report do not record its approved indication.
The TxGNN model predicts it may be effective for **conjunctivitis**, but there are **no registered clinical trials** and only **5 publications**, none of which studies nalidixic acid in eye infection.

<!-- review:begin uk-lic-20261124b-nalidixic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "It is marketed in the UK as an oral suspension," Corrected: the sentence described the drug as having a single UK form, strength or product, based on the older evidence pack; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in more than one dosage form or strength. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-nalidixic_acid-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the compiled data (the UK BNF presentation code records have no indication text) |
| Predicted New Indication | Conjunctivitis |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (8 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 8 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124d-nalidixic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Not recorded in the compiled data (the authorisation entry has no indication text)" Corrected wording only: the text described this site's UK market data as MHRA licences, marketing authorisations, licence numbers or licence records, or rested on a UK licence status. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): these are NHS prescribing codes, not MHRA licences, they carry no indication text, and MHRA licence status is not included. The wording was changed to BNF prescribing codes (or the unsupported premise was removed); the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124d-nalidixic_acid-1 -->

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of nalidixic acid as: Bacterial DNA gyrase inhibitor ([ChEMBL CHEMBL5 (nalidixic acid): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL5), CC BY-SA 3.0; accessed 2026-11-19.) Based on general pharmacology, nalidixic acid is a quinolone antibacterial that inhibits bacterial DNA gyrase (topoisomerase II) and topoisomerase IV. Bacterial conjunctivitis is, in principle, susceptible to antibacterial activity, which is the likely basis for the model's prediction.

However, the prediction is weakly supported. The retrieved literature concerns *Shigella* and *Yersinia* serotyping, plasmids and antibiotic resistance in diarrhoeal disease, not ocular infection. Nalidixic acid is also a first-generation quinolone with a narrow spectrum (mainly Gram-negative Enterobacteriaceae) and limited potency. Later fluoroquinolones and other topical agents are the established ocular options. The high TxGNN score is therefore not backed by disease-specific clinical evidence.

Other predictions in the data are weaker still:
- **Sclerosing cholangitis** (score 0.9963): no trials or literature, purely computational (L5). Hepatic and CNS toxicity are concerns in a hepatobiliary disease.
- **Rheumatoid arthritis** (score 0.9941): one observational study of oral *Staphylococcus* colonisation, not drug-specific (L5).
- **Infectious otitis media** (score 0.9904): the only paper evaluates ofloxacin, a different quinolone. Nalidixic acid is poorly suited to the usual otitis pathogens (L4).

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17446289](https://pubmed.ncbi.nlm.nih.gov/17446289/) | 2007 | Microbiological characterisation | J Med Microbiol | Novel *Shigella dysenteriae* serovar identified in patients with diarrhoea in Bangladesh; no ocular relevance |
| [16914657](https://pubmed.ncbi.nlm.nih.gov/16914657/) | 2006 | Microbiological surveillance | J Med Microbiol | Over 60% of *Shigella sonnei* isolates in Bangladesh were resistant to nalidixic acid; no ocular relevance |
| [15824427](https://pubmed.ncbi.nlm.nih.gov/15824427/) | 2005 | Microbiological characterisation | J Med Microbiol | Provisional *Shigella boydii* serovar E16553 isolated from diarrhoeal patients |
| [9442487](https://pubmed.ncbi.nlm.nih.gov/9442487/) | 1997 | Molecular/microbiological study | Microb Drug Resist | A 70-kb plasmid in epidemic *S. dysenteriae* type 1 linked to drug resistance and virulence |
| [3206956](https://pubmed.ncbi.nlm.nih.gov/3206956/) | 1988 | In vitro/experimental | Zh Mikrobiol Epidemiol Immunobiol | Invasiveness and cytotoxicity as criteria for *Yersinia* attenuation; nalidixic acid-resistant mutants used as a tool |

None of these papers evaluates nalidixic acid as a treatment for conjunctivitis.

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501120N0AAAAAA | Nalidixic acid 300mg/5ml oral suspension | Nalidixic acid |
| 0501120N0AAAFAF | Nalidixic acid 300mg/5ml oral suspension sugar free | Nalidixic acid |
| 0501120N0AAABAB | Nalidixic acid 500mg tablets | Nalidixic acid |
| 0501120N0AAACAC | Generic Mictral granules 7g sachets | Nalidixic acid |
| 0501120N0BDAAAC | Mictral granules 7g sachets | Nalidixic acid |
| 0501120N0BBABAF | Negram 300mg/5ml oral suspension | Nalidixic acid |
| 0501120N0BBAAAB | Negram 500mg tablets | Nalidixic acid |
| 0501120N0BCAAAA | Uriben 300mg/5ml oral suspension | Nalidixic acid |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text were not supplied beyond the product name, so this entry should be verified against the MHRA record and the current BNF.

<!-- review:begin uk-lic-20261106-nalidixic_acid-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The compiled data show one valid single-ingredient product. Dosage form and indication text were not supplied beyond the product name, so this entry should be verified against the MHRA record and the current BNF." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nalidixic_acid-2 -->

---

<!-- review:begin uk-lf-20261225-nalidixic_acid-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Nalidixic Acid the data hold 8 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 8 |
| Single ingredient or combination | Combination product | 5 |
| Single ingredient or combination | Single ingredient | 3 |
| BNF product | Nalidixic acid | 4 |
| BNF product | Negram | 2 |
| BNF product | Mictral | 1 |
| BNF product | Uriben | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 8 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-nalidixic_acid-1 -->

## Safety Considerations

**Contraindication-related conditions (from a drug-disease knowledge graph, not label text):**
The knowledge graph links nalidixic acid with contraindication to the following conditions, which should be checked against the SmPC:
- Neurological: epilepsy, central nervous system disease, peripheral neuropathy and other peripheral nervous system disease, nervous system disorder
- Metabolic: porphyria (including inherited porphyria), G6PD deficiency, glycogen storage disease, cystinuria, galactosaemia
- Hepatobiliary: liver disease, gallbladder disease
- Musculoskeletal: tendinitis, periarthritis, exostosis
- Gastrointestinal: *Clostridium difficile* colitis, perinatal necrotising enterocolitis
- Other: narcolepsy-cataplexy syndrome, Balo concentric sclerosis, X-linked adrenoleukodystrophy

**Drug Interactions:** The interaction screen returned 100 records. The sample reviewed includes:
- **Major:** hydrocortisone, dexamethasone, betamethasone, triamcinolone (corticosteroids), bupropion, chlorpropamide
- **Moderate:** antidiabetic agents (acarbose, albiglutide, alogliptin, canagliflozin, dapagliflozin, saxagliptin), aspirin, balsalazide, alosetron, and calcium, citrate and electrolyte-containing products

The corticosteroid interactions are consistent with the known quinolone-associated tendon risk. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a high model score and a plausible antibacterial mechanism only. No clinical trials exist, the literature is unrelated to ocular infection, and better-established agents are available for conjunctivitis. Label-level safety data and the approved indication are also missing from the compiled data.

**To proceed, the following is needed:**
- Confirmation of the current UK approved indication, dosage form and SmPC warnings and contraindications (the missing label data block safety screening)
- Detailed mechanism of action data (for example from DrugBank)
- Disease-specific evidence for nalidixic acid in conjunctivitis, such as in vitro susceptibility of ocular pathogens or comparative clinical studies
- A rationale for using nalidixic acid over established ocular antibacterials, including an assessment of an ophthalmic formulation

<!-- review:begin uk-lic-20261106-nalidixic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "A rationale for using nalidixic acid over established ocular antibacterials, including an assessment of an ophthalmic formulation, as only an oral suspension is currently authorised" Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-nalidixic_acid-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "as only an oral suspension is currently authorised" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "The compiled data show one valid single-ingredient product" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL5 (nalidixic acid): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL5) |
| 2026-11-24 | Corrected: "It is marketed in the UK as an oral suspension," | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Not recorded in the compiled data (the authorisation entry has no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "(the authorisation entry has no ind" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 8 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

