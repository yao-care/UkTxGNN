---
layout: default
title: Sulfadiazine
parent: Model Prediction Only (L5)
nav_order: 580
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Sulfadiazine"
predicted_indications: ["pneumocystosis", "punctate epithelial keratoconjunctivitis"]
description: "Sulfadiazine: predicted new indication Pneumocystosis (evidence level L5). In the UK: 4 NHSBSA BNF presentation codes"
---

# Sulfadiazine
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

## Sulfadiazine: Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Sulfadiazine is a sulfonamide antibacterial and antiprotozoal agent, originally used for toxoplasmosis and related conditions.
The TxGNN model predicts it may be effective for **pneumocystosis**,
but there are currently **no registered clinical trials** and only indirect literature (**19 publications**, mostly reviews and case reports) supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9939 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (4 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 4 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for sulfadiazine: "The systemic sulfonamides are bacteriostatic agents having a similar spectrum of activity. Sulfonamides competitively inhibit bacterial synthesis of folic acid (pteroylglutamic acid) from aminobenzoic acid. Resistant strains are capable of utilizing folic acid precursors or preformed folic acid." ([DailyMed: sulfadiazine prescribing information, Chartwell RX, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6032d6f7-cbce-4e5d-841c-a1e24b616f91), label version 2024-09-24; accessed 2026-11-19.) Based on known pharmacology, sulfadiazine is a sulfonamide that inhibits dihydropteroate synthase (DHPS) in the folate synthesis pathway. *Pneumocystis jirovecii* depends on the same pathway.

Sulfonamides combined with dihydrofolate reductase (DHFR) inhibitors are established therapy for Pneumocystis pneumonia; the best-known regimen is trimethoprim-sulfamethoxazole. Sulfadiazine is already used with pyrimethamine for toxoplasmosis, an infection that often occurs alongside pneumocystosis in immunocompromised patients. This shared mechanism makes the high TxGNN score plausible.

However, the evidence for pneumocystosis is indirect. The retrieved literature mainly covers opportunistic infections in AIDS and protozoan infection therapy, where sulfadiazine is discussed chiefly for toxoplasmosis. Sulfadiazine is not a standard first-line agent for this indication.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No randomised controlled trials were identified. The publications below are reviews, case reports and observational reports, listed in priority order.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2121456](https://pubmed.ncbi.nlm.nih.gov/2121456/) | 1990 | Review | Drugs | Summarises therapy and prophylaxis for Pneumocystis carinii, Toxoplasma gondii, Leishmania and trypanosome infections |
| [7355683](https://pubmed.ncbi.nlm.nih.gov/7355683/) | 1980 | Review | American Family Physician | Antiparasitic drugs of choice; trimethoprim-sulfamethoxazole is listed for pneumocystis pneumonia, with sulfadiazine combinations for other protozoa |
| [2996829](https://pubmed.ncbi.nlm.nih.gov/2996829/) | 1985 | Review | Clinical Pharmacy | Treatment of infectious complications of AIDS, including Pneumocystis pneumonia and toxoplasmosis |
| [7909657](https://pubmed.ncbi.nlm.nih.gov/7909657/) | 1994 | Review | Annals of Internal Medicine | Advances in managing AIDS-related opportunistic infections |
| [29604970](https://pubmed.ncbi.nlm.nih.gov/29604970/) | 2018 | Review | Handbook of Clinical Neurology | CNS Toxoplasma infection in HIV patients |
| [2645082](https://pubmed.ncbi.nlm.nih.gov/2645082/) | 1989 | Clinical report | Clinical Pharmacy | Pyrimethamine-sulfadiazine for Pneumocystis carinii pneumonia and toxoplasmosis in AIDS (no abstract available) |
| [2060528](https://pubmed.ncbi.nlm.nih.gov/2060528/) | 1991 | Observational | Eur J Clin Microbiol Infect Dis | Chart review of 35 AIDS patients on toxoplasmosis maintenance therapy; relapses of both toxoplasmosis and pneumocystosis occurred |
| [15673759](https://pubmed.ncbi.nlm.nih.gov/15673759/) | 2005 | Laboratory study | Antimicrob Agents Chemother | DHPS mutations in *P. jirovecii* confer cross-resistance to sulfa drugs |
| [34941194](https://pubmed.ncbi.nlm.nih.gov/34941194/) | 2021 | Case report | Medicine | Pulmonary toxoplasmosis exacerbation during corticosteroid therapy |
| [9122147](https://pubmed.ncbi.nlm.nih.gov/9122147/) | 1997 | Review | Presse Medicale | Prevention of parasitic opportunistic infections in HIV; trimethoprim-sulfamethoxazole is the agent of choice for pneumocystis prophylaxis |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501080J0AAAFAF | Sulfadiazine 150mg/5ml oral suspension | Sulfadiazine |
| 0501080J0AAAHAH | Sulfadiazine 250mg/5ml oral suspension | Sulfadiazine |
| 0501080J0AAABAB | Sulfadiazine 500mg tablets | Sulfadiazine |
| 0501080J0AAAGAG | Sulfadiazine 500mg/5ml oral suspension | Sulfadiazine |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

---

<!-- review:begin uk-lf-20261225-sulfadiazine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Sulfadiazine the data hold 4 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 4 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Sulfadiazine | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 4 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-sulfadiazine-1 -->

## Safety Considerations

- **Contraindications and conditions of concern** (from knowledge graph drug-disease contraindication links, not label text): porphyria (including inherited forms), kidney disease, urinary tract obstruction, liver disease, gallbladder disease, G6PD deficiency, slow acetylator status, asthma, and blood disorders (anaemia including macrocytic, folic acid deficiency and aplastic anaemia, leukopenia, neutropenia, agranulocytosis, thrombocytopenia). Other listed conditions are glycogen storage disease, cystinuria and galactosemia.
- **Drug interactions**: 82 interactions were identified, all of those listed being of moderate severity. The main groups are:
  - Antidiabetic agents, with a risk of enhanced hypoglycaemic effect: sulfonylureas (chlorpropamide, glimepiride, glipizide, glyburide, tolazamide), meglitinides (repaglinide, nateglinide) and multiple insulins.
  - Others: balsalazide, picosulfuric acid and naltrexone.
- A published case report describes acute renal failure with topical silver sulfadiazine, which is consistent with the renal and crystalluria concerns of the sulfonamide class.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is plausible, since sulfonamides inhibit DHPS and are established in Pneumocystis pneumonia. However, there are no registered trials, and the literature is indirect and mostly historical. Trimethoprim-sulfamethoxazole remains the standard, and *P. jirovecii* DHPS mutations may confer cross-resistance to sulfa drugs. The evidence level is L4, with safety data incomplete.

**To proceed, the following is needed:**
- Detailed mechanism of action data and a direct comparison of sulfadiazine with trimethoprim-sulfamethoxazole against *P. jirovecii*
- Preclinical or clinical data specifically for sulfadiazine in pneumocystosis, for example in patients who cannot tolerate trimethoprim-sulfamethoxazole
- Full SmPC and BNF safety information (warnings and contraindications), and the approved indication text for the UK products
- A monitoring plan for haematological, renal and hepatic parameters, and for G6PD deficiency screening

<!-- review:begin uk-lic-20261124c-sulfadiazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Full SmPC and BNF safety information (warnings and contraindications), and the approved indication text for the UK licence" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-sulfadiazine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: sulfadiazine prescribing information, Chartwell RX, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6032d6f7-cbce-4e5d-841c-a1e24b616f91) |
| 2026-11-24 | Corrected: "Full SmPC and BNF safety information (warnings and contraindications), and the approved indication text for the UK licence" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 4 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

