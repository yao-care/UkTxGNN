---
layout: default
title: Trimethoprim
parent: Model Prediction Only (L5)
nav_order: 644
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Trimethoprim: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Urinary tract infection"
monitor_inn: "Trimethoprim"
predicted_indications: ["punctate epithelial keratoconjunctivitis"]
---

# Trimethoprim
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Trimethoprim: From Urinary Tract Infection to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Trimethoprim is an antibacterial originally used for urinary tract infections and several other bacterial infections, including eye infections such as conjunctivitis.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**,
but there are currently **no clinical trials** and **no publications** supporting this specific prediction, so the evidence is model-based only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection (the UK BNF presentation code records have no indication text, so this comes from the drug's recorded indications, which also include infectious otitis media, pneumocystosis, shigellosis and bacterial conjunctivitis/blepharoconjunctivitis) |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (31 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 31 |
| Recommended Decision | Hold |

<!-- review:begin uk-lic-20261124c-trimethoprim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Original Indication / Urinary tract infection (the UK licence record has no indication text, so this comes from the drug's recorded indications, which also include infectious otitis media, pneumocystosis, shigellosis and bacterial conjunctivitis/blepharoconjunctivitis)" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-trimethoprim-1 -->

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for trimethoprim: "Trimethoprim blocks the production of tetrahydrofolic acid from dihydrofolic acid by binding to and reversibly inhibiting the required enzyme, dihydrofolate reductase. This binding is very much stronger for the bacterial enzyme than for the corresponding mammalian enzyme." ([DailyMed: trimethoprim prescribing information, SQUARE PHARMACEUTICALS PLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e53ccf1b-315f-4454-824e-f69769908597), label version 2026-11-15; accessed 2026-11-19.) Based on known information, trimethoprim is a bacterial dihydrofolate reductase inhibitor. Its efficacy in bacterial infections, including ocular surface infections (often as a topical combination with polymyxin B), is established.

The high score most likely reflects network proximity to its known eye indications (conjunctivitis, acute contagious conjunctivitis, blepharoconjunctivitis) rather than independent evidence. Punctate epithelial keratoconjunctivitis is frequently viral or immune-mediated, for example adenoviral disease or Thygeson's superficial punctate keratitis. An antibacterial agent would not be expected to treat the underlying cause. The mechanistic link is therefore weak. It may apply only where a bacterial component or secondary infection is present, and that has not been verified.

The model also lists conjunctivitis as a prediction. That condition is already an original indication for trimethoprim, so it is not true repurposing.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for punctate epithelial keratoconjunctivitis.

The literature found for the broader condition of conjunctivitis (for example, trials of trimethoprim-polymyxin B eye drops in bacterial conjunctivitis) relates to the existing indication, not to this prediction.

---

<!-- review:begin uk-lt-20261225-trimethoprim-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Trimethoprim as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT02145338](https://clinicaltrials.gov/study/NCT02145338) | Antibiotic Prophylaxis for Clean Intermittent Catheterisation | Phase 4 | Completed | 404 | Institute of Cellular Medicine, Newcastle University | 2013-09 – 2017-02-22 |
| [NCT04368559](https://clinicaltrials.gov/study/NCT04368559) | Study of Rezafungin Compared to Standard Antimicrobial Regimen for Prevention of Invasive Fungal Diseases in Adults Undergoing Allogeneic Blood and Ma… | Phase 3 | Completed | 602 | Addenbrookes Hospital · University Hospital of Wales · Kings College Hospital NHS Foundation Trust and 2 more site(s) | 2020-05-11 – 2026-01-29 |
| [NCT01792804](https://clinicaltrials.gov/study/NCT01792804) | Staphylococcus Aureus Bacteremia Antibiotic Treatment Options | Phase 3 | Completed | 215 | Nottingham | 2013-12 – 2020-03-26 |
| [NCT00000655](https://clinicaltrials.gov/study/NCT00000655) | A Randomized, Double-Blind Study of 566C80 Versus Septra (Sulfamethoxazole/Trimethoprim) for the Treatment of Pneumocystis Carinii Pneumonia in AIDS P… | Phase 2 | Completed | 300 | Kobler Centre / Saint Stephen's Hosp · Saint Mary's Hosp | – |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-trimethoprim-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0501080W0AAADAD | Trimethoprim 100mg tablets | Trimethoprim |
| 0501080W0AAAAAA | Trimethoprim 100mg/5ml solution for injection ampoules | Trimethoprim |
| 0501080W0AAAEAE | Trimethoprim 200mg tablets | Trimethoprim |
| 0501080W0AAAMAM | Trimethoprim 200mg/5ml oral liquid | Trimethoprim |
| 0501080W0AAANAN | Trimethoprim 20mg/5ml oral liquid | Trimethoprim |
| 0501080W0AAAPAP | Trimethoprim 240mg/5ml oral liquid | Trimethoprim |
| 0501080W0AAAIAI | Trimethoprim 50mg/5ml oral suspension sugar free | Trimethoprim |
| 0501080W0AAAQAQ | Trimethoprim 7mg/5ml oral liquid | Trimethoprim |
| 0501080D0AAAJAJ | Co-trimoxazole 160mg/800mg tablets | Co-trimoxazole(Trimethoprim/sulfamethoxazole) |
| 0501080D0AAATAT | Co-trimoxazole 160mg/800mg/10ml inf ampoules | Co-trimoxazole(Trimethoprim/sulfamethoxazole) |
| 0501080D0AAACAC | Co-trimoxazole 40mg/200mg/5ml oral suspension sugar free | Co-trimoxazole(Trimethoprim/sulfamethoxazole) |
| 0501080D0AAAHAH | Co-trimoxazole 80mg/400mg tablets | Co-trimoxazole(Trimethoprim/sulfamethoxazole) |
| 0501080D0AAAEAE | Co-trimoxazole 80mg/400mg/5ml oral suspension | Co-trimoxazole(Trimethoprim/sulfamethoxazole) |
| 0501080D0AAABAB | Co-trimoxazole 80mg/400mg/5ml solution for infusion ampoules | Co-trimoxazole(Trimethoprim/sulfamethoxazole) |
| 0501080W0BCAAAD | Monotrim 100mg tablets | Trimethoprim |
| 0501080W0BCADAA | Monotrim 100mg/5ml solution for injection ampoules | Trimethoprim |
| 0501080W0BCABAE | Monotrim 200mg tablets | Trimethoprim |
| 0501080W0BCACAI | Monotrim 50mg/5ml oral suspension | Trimethoprim |
| 1103010Q0AAACAC | Polymyxin B 10,000units/g / Trimethoprim 5mg/g eye ointment | Polymyxin B sulphate |
| 1103010Q0AAABAB | Polymyxin B 10,000units/ml / Trimethoprim 1mg/ml eye drops | Polymyxin B sulphate |

Showing 20 of 31 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

It is an oral tablet, so no topical ophthalmic route is documented. Route compatibility with the predicted eye indication has not been assessed. Check the BNF and current MHRA/NICE sources for authorised indications.

<!-- review:begin uk-lic-20261106-trimethoprim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is recorded, and it is valid. It is an oral tablet, so no topical ophthalmic route is documented." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-trimethoprim-1 -->

---

<!-- review:begin uk-lf-20261225-trimethoprim-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Trimethoprim the data hold 31 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 27 |
| BNF chapter | Eye | 4 |
| Single ingredient or combination | Combination product | 23 |
| Single ingredient or combination | Single ingredient | 8 |
| BNF product | Trimethoprim | 8 |
| BNF product | Co-trimoxazole | 6 |
| BNF product | Septrin | 5 |
| BNF product | Monotrim | 4 |
| BNF product | Generic eye ointment | 2 |
| BNF product | Polytrim | 2 |
| BNF product | 2 further value(s) | 4 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 31 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-trimethoprim-1 -->

## Safety Considerations

- **Contraindications and conditions of concern (from the knowledge graph, not label text):** inherited porphyria and other porphyrias, kidney disease, liver disease, gallbladder disease, thrombocytopenia, neutropenia, agranulocytosis, *Clostridium difficile* colitis, perinatal necrotizing enterocolitis, G6PD deficiency, glycogen storage disease, cystinuria, galactosemia, folic acid deficiency anaemia, and pyoureter.
- **Drug interactions:** 100 interactions were recorded, and the first 20 are summarised here.
  - *Major:* potassium citrate, potassium bicarbonate, potassium chloride and potassium gluconate. The usual concern with potassium-containing products is additive hyperkalaemia.
  - *Moderate:* metformin, pioglitazone, rosiglitazone, repaglinide, balsalazide, picosulfuric acid and sapropterin.
  - *Unspecified severity:* pantoprazole, omeprazole, doxycycline, clotrimazole, morphine, sucralfate, vancomycin, lactulose and simvastatin.

Label warnings are not available in the data compiled for this report. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but there are no trials or publications for this indication. The predicted condition is often viral or immune-mediated, so an antibacterial is unlikely to address its cause. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- Mechanism of action data and a clear rationale for a role in non-bacterial or immune-mediated keratoconjunctivitis
- A literature search specific to punctate epithelial keratoconjunctivitis and trimethoprim, including any bacterial-aetiology subgroups
- An assessment of route compatibility
- Label-based warnings and contraindications from the SmPC and BNF

<!-- review:begin uk-lic-20261124b-trimethoprim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "An assessment of route compatibility, since the only recorded UK product is an oral tablet" Removed or corrected only the premise that the UK data list a single product or dosage form; the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902) lists presentations of this drug in other dosage forms. The suggested next step itself is unchanged. See the Quick Overview and the BNF code table under UK Market Information. These are NHS prescribing codes, not MHRA licences. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124b-trimethoprim-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is recorded, and it is valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: trimethoprim prescribing information, SQUARE PHARMACEUTICALS PLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e53ccf1b-315f-4454-824e-f69769908597) |
| 2026-11-24 | Corrected: "- An assessment of route compatibility, since the only recorded UK product is an oral tablet" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Corrected: "&#124; Original Indication &#124; Urinary tract infection (the UK licence record has no indication text, so this comes from the drug's recorded indications, which also include infectious otitis media, pneumocystosis, shigellosis and bacterial conjunctivitis/blepharoconjunctivitis) &#124;" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 31 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

