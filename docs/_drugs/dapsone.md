---
layout: default
title: Dapsone
parent: High Evidence (L1-L2)
nav_order: 206
evidence_level: L1
indication_count: 1
last_modified_at: 2026-11-24
description: "Dapsone: predicted new indication Pneumocystosis (evidence level L1). Approved use: Dermatitis herpetiformis, acne, leprosy"
monitor_inn: "Dapsone"
predicted_indications: ["pneumocystosis"]
---

# Dapsone
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **1** 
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

## Dapsone: From Dermatitis Herpetiformis to Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Dapsone is a sulfone antimicrobial, originally used for dermatitis herpetiformis, leprosy and acne.
The TxGNN model predicts it may be effective for **pneumocystosis** (*Pneumocystis jirovecii* infection), with **10 clinical trials** and **20 publications** currently supporting this direction, including four completed Phase 3 trials.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Dermatitis herpetiformis, acne, leprosy (the UK BNF presentation code records contain no indication text) |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L1 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (9 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 9 |
| Recommended Decision | Proceed with Guardrails |

<!-- review:begin uk-lic-20261124c-dapsone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Dermatitis herpetiformis, acne, leprosy (the UK licence record contains no indication text)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-dapsone-1 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for dapsone: "The mechanism of action in Dermatitis herpetiformis has not been established. By the kinetic method in mice, Dapsone is bactericidal as well as bacteriostatic against Mycobacterium leprae." ([DailyMed: dapsone prescribing information, Proficient Rx LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=347c753b-8daa-40f8-9391-0339c9d6679c), label version 2026-10-01; accessed 2026-11-19.) Based on general pharmacological knowledge, dapsone inhibits dihydropteroate synthase in the folate synthesis pathway, the same target as sulfonamides such as sulfamethoxazole. A published review (PMID 9675476) describes the same mechanism and reports strong anti-*Pneumocystis* activity in laboratory studies, animal studies and clinical trials.

Dapsone's established uses are antimicrobial (leprosy) and anti-inflammatory (dermatitis herpetiformis, acne). *Pneumocystis jirovecii* depends on folate synthesis, so an antimicrobial that blocks this pathway is a plausible treatment or prophylactic agent. The very high TxGNN score is consistent with this. In practice, dapsone is already used for prophylaxis in patients who cannot take trimethoprim-sulfamethoxazole (co-trimoxazole).

<!-- review:begin uk-lic-20261106-dapsone-1 -->

> **Review correction (2026-11-24)**: Originally stated: "This is a single-ingredient product with a valid status. The record carries a product code rather than a standard PL number, so check the MHRA register for the authorisation details." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-dapsone-1 -->

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00000802](https://clinicaltrials.gov/study/NCT00000802) | Phase 3 | Completed | 700 | Daily dapsone vs daily atovaquone for PCP prophylaxis in HIV patients intolerant of trimethoprim and/or sulfonamides |
| [NCT00000991](https://clinicaltrials.gov/study/NCT00000991) | Phase 3 | Completed | 600 | Three anti-Pneumocystis regimens plus zidovudine for primary prevention in advanced HIV; dapsone among the agents |
| [NCT00001028](https://clinicaltrials.gov/study/NCT00001028) | Phase 3 | Completed | 400 | Monthly aerosolised pentamidine vs thrice-weekly dapsone for prophylaxis in patients intolerant of trimethoprim and/or sulfonamides |
| [NCT00000640](https://clinicaltrials.gov/study/NCT00000640) | Phase 3 | Completed | 290 | Dapsone/trimethoprim and clindamycin/primaquine vs trimethoprim-sulfamethoxazole for mild-to-moderate PCP in AIDS |
| [NCT00000739](https://clinicaltrials.gov/study/NCT00000739) | Phase 1 | Completed | 96 | Daily vs weekly dapsone for PCP prophylaxis in HIV-infected children; toxicity and pharmacokinetics |
| [NCT00002120](https://clinicaltrials.gov/study/NCT00002120) | Phase 1 | Completed | 20 | Trimetrexate with leucovorin plus dapsone vs trimethoprim-sulfamethoxazole for moderately severe PCP; safety and pharmacokinetics |
| [NCT00002283](https://clinicaltrials.gov/study/NCT00002283) | NA | Completed | Not reported | Dapsone plus trimethoprim vs trimethoprim-sulfamethoxazole for first-episode PCP in AIDS; effectiveness and adverse effects |
| [NCT00002043](https://clinicaltrials.gov/study/NCT00002043) | NA | Completed | Not reported | Dapsone 100 mg vs 50 mg for primary PCP prophylaxis; informs dosing |
| [NCT02550080](https://clinicaltrials.gov/study/NCT02550080) | Phase 4 | Unknown | 3130 | HLA-B*1301 screening to prevent dapsone hypersensitivity syndrome; relevance to PCP is indirect |
| [NCT00636935](https://clinicaltrials.gov/study/NCT00636935) | Phase 4 | Withdrawn | 0 | Corticosteroids in mild PCP; not a dapsone efficacy study and yielded no data |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38583518](https://pubmed.ncbi.nlm.nih.gov/38583518/) | 2024 | Systematic review / network meta-analysis | Clin Microbiol Infect | Compares PCP prophylaxis regimens in people living with HIV, including dapsone-based regimens, co-trimoxazole, aerosolised pentamidine and atovaquone |
| [39732393](https://pubmed.ncbi.nlm.nih.gov/39732393/) | 2025 | Systematic review / network meta-analysis | Clin Microbiol Infect | Compares treatment regimens for PCP in people living with HIV; co-trimoxazole remains the primary treatment |
| [27550992](https://pubmed.ncbi.nlm.nih.gov/27550992/) | 2016 | Guideline | J Antimicrob Chemother | ECIL guidelines for PCP prophylaxis in haematological malignancy and stem cell transplant; co-trimoxazole is the drug of choice |
| [9675476](https://pubmed.ncbi.nlm.nih.gov/9675476/) | 1998 | Review | Clin Infect Dis | Dapsone has strong anti-*Pneumocystis* activity via dihydropteroate synthetase inhibition, with supporting clinical trial data |
| [33870843](https://pubmed.ncbi.nlm.nih.gov/33870843/) | 2021 | Review | Expert Opin Pharmacother | Review of *P. jirovecii* with a focus on prevention and treatment |
| [11155588](https://pubmed.ncbi.nlm.nih.gov/11155588/) | 2001 | Review | Dermatol Clin | Dapsone is the main drug for leprosy and dermatitis herpetiformis, and is useful for PCP prophylaxis in HIV |
| [21246536](https://pubmed.ncbi.nlm.nih.gov/21246536/) | 2011 | Observational study | Cancer | Dose-related risk factors for dapsone-associated methaemoglobinaemia in paediatric oncology patients receiving PCP prophylaxis |
| [33280223](https://pubmed.ncbi.nlm.nih.gov/33280223/) | 2021 | Retrospective chart review | Pediatr Transplant | Burden of methaemoglobinaemia with dapsone PCP prophylaxis in paediatric kidney transplant recipients |
| [9606476](https://pubmed.ncbi.nlm.nih.gov/9606476/) | 1998 | Case report | Ann Pharmacother | Methaemoglobinaemia in a patient on dapsone for PCP prophylaxis |
| [32714715](https://pubmed.ncbi.nlm.nih.gov/32714715/) | 2020 | Case report | Cureus | Hypoxia caused by dapsone-induced methaemoglobinaemia |

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501100H0AAAHAH | Dapsone 100mg tablets | Dapsone |
| 0501100H0AAAPAP | Dapsone 20mg/5ml oral suspension | Dapsone |
| 0501100H0AAAMAM | Dapsone 40mg/5ml oral suspension | Dapsone |
| 0501100H0AAAFAF | Dapsone 50mg tablets | Dapsone |
| 0501100H0AAALAL | Dapsone 50mg/5ml oral suspension | Dapsone |
| 0501100H0AAAKAK | Dapsone 5mg/5ml oral liquid | Dapsone |
| 0501100H0AAANAN | Dapsone 75mg/5ml oral suspension | Dapsone |
| 0504010Q0AAAAAA | Dapsone 100mg / Pyrimethamine 12.5mg tablets | Pyrimethamine with dapsone |
| 0504010Q0BBAAAA | Maloprim tablets | Pyrimethamine with dapsone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-dapsone-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Dapsone the data hold 9 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 9 |
| Single ingredient or combination | Single ingredient | 7 |
| Single ingredient or combination | Combination product | 2 |
| BNF product | Dapsone | 7 |
| BNF product | Pyrimethamine/dapsone | 1 |
| BNF product | Maloprim | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 9 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-dapsone-1 -->

## Safety Considerations

- **Contraindications and conditions of concern (from the knowledge graph, not label text):** G6PD deficiency, liver disease, gallbladder disease, anaemia (including macrocytic anaemia), methaemoglobinaemia due to methaemoglobin reductase deficiency, glycogen storage disease, cystinuria, galactosaemia and pyruvate dehydrogenase E3 deficiency.
- **Key risks from the literature:** Dose-related haemolysis and methaemoglobinaemia are well documented, including in HIV, transplant and paediatric patients (PMIDs 9606476, 32714715, 8757424, 9346728). Hepatic complications (PMID 31631707) and acute pancreatitis (PMID 14519046) have also been reported. Screening for G6PD deficiency before use is advised.
- **Hypersensitivity:** Dapsone hypersensitivity syndrome is a recognised risk. An HLA-B*1301 screening trial (NCT02550080) has been registered.
- **Drug interactions:** 100 interactions were recorded. The moderate-level ones include:
  - metronidazole and tinidazole
  - aprepitant
  - nateglinide
  - nitisinone
  - rosuvastatin and simvastatin
  - picosulfuric acid
  - activated charcoal
  - troglitazone

  Further interactions of unknown severity include pantoprazole, omeprazole, lansoprazole, metformin, glimepiride, rosiglitazone, morphine, sucralfate, calcitriol and vancomycin.

Please also refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Four completed Phase 3 trials (NCT00000802, NCT00000991, NCT00001028, NCT00000640) and systematic reviews support dapsone-containing regimens for PCP prophylaxis and treatment. Co-trimoxazole remains first choice, so dapsone is best positioned as an alternative for patients intolerant of it. Haemolysis and methaemoglobinaemia require active risk management.

**To proceed, the following is needed:**
- Confirmation of the UK licensed indications and current SmPC.
- Mechanism of action data from a primary source (currently a data gap).
- A G6PD screening and methaemoglobin monitoring plan.
- A review of the interaction list, particularly agents that may add to haemolytic or methaemoglobin-forming risk.
- Comparison with current UK guidelines for patients intolerant of co-trimoxazole.
- Clarification of the NCT00000991 and NCT00000640 results for dapsone-specific outcomes, as these trials involve combination regimens.

<!-- review:begin uk-lic-20261106-dapsone-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the UK licensed indications and current SmPC. The record has no indication text, so it is unclear whether PCP is within the licence." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-dapsone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "This is a single-ingredient product with a valid status. The record carries a product code rather than a standard PL number, so check the MH" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "The record has no indication text, so it is unclear whether PCP is within the licence" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: dapsone prescribing information, Proficient Rx LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=347c753b-8daa-40f8-9391-0339c9d6679c) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Dermatitis herpetiformis, acne, leprosy (the UK licence record contains no indication text) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 9 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

