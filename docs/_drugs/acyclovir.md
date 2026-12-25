---
layout: default
title: Acyclovir
parent: Model Prediction Only (L5)
nav_order: 24
evidence_level: L5
indication_count: 10
monitor_inn: "acyclovir"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "common wart", "post-infectious neuralgia", "hepatitis C induced liver cirrhosis", "eosinophilic pustular folliculitis", "sequela of COVID-19", "vulvovaginal candidiasis", "papular urticaria", "disease of orbital region", "epidemic keratoconjunctivitis"]
last_modified_at: 2026-11-25
description: "Acyclovir: predicted new indication punctate epithelial keratoconjunctivitis (evidence level L5). In the UK: 45 NHSBSA BNF presentation codes"
---

# Acyclovir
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

## Aciclovir: nucleoside analogue antiviral → Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Aciclovir is an antiviral nucleoside analogue that is listed in the UK BNF prescribing codes in several forms, including oral suspension and topical cream products.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**, with a score of 0.9967.
No clinical trials are registered for this disease, and the two retrieved publications are case series on unrelated conditions, so the evidence is **model prediction only**.

<!-- review:begin uk-lic-20261125-acyclovir-1 -->

> **Review correction (2026-11-25)**: Originally stated: "Aciclovir is an antiviral nucleoside analogue that is marketed in the UK in oral suspension and topical cream products." Corrected wording only: the text said the drug or product is marketed, available or sold in the UK. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902): a BNF presentation code shows that an NHS prescribing code exists, not that the product is currently marketed or on sale, and MHRA licence status is not included. The wording was changed to the UK BNF prescribing codes (or the unsupported premise was removed); forms named are those in the BNF code list, and the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261125-acyclovir-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (45 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 45 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for acyclovir: "Acyclovir is a synthetic purine nucleoside analogue with in vitro and in vivo inhibitory activity against herpes simplex virus types 1 (HSV-1), 2 (HSV-2), and varicella-zoster virus (VZV). The inhibitory activity of acyclovir is highly selective due to its affinity for the enzyme thymidine kinase (TK) encoded by HSV and VZV." ([DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4), label version 2026-06-26; accessed 2026-11-19.) Aciclovir is a guanosine analogue antiviral that is generally understood to act against herpesviruses by being activated by viral thymidine kinase and inhibiting viral DNA synthesis.

A mechanistic link is plausible only if the keratoconjunctivitis in question is herpesvirus-related. The two retrieved papers concern microsporidial keratoconjunctivitis and drug-induced corneal lipidosis in AIDS. Neither condition is expected to respond to aciclovir. The high TxGNN score is therefore not supported by clinical data, and the prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21934222](https://pubmed.ncbi.nlm.nih.gov/21934222/) | 2011 | Case series | Indian J Pathol Microbiol | Characteristics of microsporidial keratoconjunctivitis in an eastern Indian cohort; a different cause from herpesvirus disease and not a study of aciclovir |
| [7825685](https://pubmed.ncbi.nlm.nih.gov/7825685/) | 1995 | Case series | Am J Ophthalmol | Drug-induced corneal lipidosis in two patients with AIDS treated for opportunistic infections; not a study of aciclovir efficacy |

<!-- review:begin uk-lt-20261225-acyclovir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Acyclovir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00769314](https://clinicaltrials.gov/study/NCT00769314) | Phase 3 Clinical Study for the Treatment of Cold Sore | Phase 3 | Completed | 1727 | Cossington House Surgery · School of Dentistry, Cardiff University · Sidley Surgery and 2 more site(s) | 2007-05 – 2009-08 |
| [NCT00001038](https://clinicaltrials.gov/study/NCT00001038) | A Study of Valacyclovir Hydrochloride in the Prevention of Life-Threatening Cytomegalovirus Disease in HIV-Infected Patients | Phase 3 | Completed | 1200 | Royal Free Hosp · Westminster Hosp | – |
| [NCT03443869](https://clinicaltrials.gov/study/NCT03443869) | Letermovir Versus Valganciclovir to Prevent Human Cytomegalovirus Disease in Kidney Transplant Recipients (MK-8228-002) | Phase 3 | Completed | 601 | St Georges University Hospitals NHS Foundation Trust. ( Site 0136) · Queen Elizabeth Hospital ( Site 0356) | 2018-05-03 – 2022-04-05 |
| [NCT03368664](https://clinicaltrials.gov/study/NCT03368664) | A Study to Evaluate Efficacy, Safety, and Tolerability of Alemtuzumab in Pediatric Patients With RRMS With Disease Activity on Prior DMT | Phase 3 | Terminated | 16 | Investigational Site Number : 8260002 | 2017-10-23 – 2025-09-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-acyclovir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503021C0AAAKAK | Aciclovir 1g/40ml solution for infusion vials | Aciclovir |
| 0503021C0AAAGAG | Aciclovir 200mg dispersible tablets | Aciclovir |
| 0503021C0AAABAB | Aciclovir 200mg tablets | Aciclovir |
| 0503021C0AAAAAA | Aciclovir 200mg/5ml oral suspension sugar free | Aciclovir |
| 0503021B0AAAAAA | Aciclovir 250mg powder for solution for infusion vials | Aciclovir sodium |
| 0503021C0AAAIAI | Aciclovir 250mg/10ml solution for infusion vials | Aciclovir |
| 1103030C0AAAAAA | Aciclovir 30mg/g eye ointment | Aciclovir |
| 0503021C0AAAHAH | Aciclovir 400mg dispersible tablets | Aciclovir |
| 0503021C0AAACAC | Aciclovir 400mg tablets | Aciclovir |
| 0503021C0AAAFAF | Aciclovir 400mg/5ml oral suspension sugar free | Aciclovir |
| 1310030C0AAAAAA | Aciclovir 5% cream | Aciclovir |
| 0503021B0AAABAB | Aciclovir 500mg powder for solution for infusion vials | Aciclovir sodium |
| 0503021C0AAAJAJ | Aciclovir 500mg/20ml solution for infusion vials | Aciclovir |
| 0503021C0AAAEAE | Aciclovir 800mg dispersible tablets | Aciclovir |
| 0503021C0AAADAD | Aciclovir 800mg tablets | Aciclovir |
| 1310030C0BIAAAA | Aviral 5% cream | Aciclovir |
| 1310030C0BHAAAA | Clearsore 5% cream | Aciclovir |
| 1310030C0BNAAAA | Cymex Ultra 5% cream | Aciclovir |
| 0503021C0BDAAAE | Duvimex 800mg dispersible tablets | Aciclovir |
| 1310030C0BJAAAA | Galpharm Cold Sore 5% cream | Aciclovir |

Showing 20 of 45 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

<!-- review:begin uk-lf-20261225-acyclovir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Acyclovir the data hold 45 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 27 |
| BNF chapter | Skin | 16 |
| BNF chapter | Eye | 2 |
| Single ingredient or combination | Combination product | 30 |
| Single ingredient or combination | Single ingredient | 15 |
| BNF product | Aciclovir (Systemic) | 11 |
| BNF product | Zovirax (Systemic) | 5 |
| BNF product | Ranovir | 3 |
| BNF product | Virovir | 3 |
| BNF product | Aciclovir sodium | 2 |
| BNF product | Zovirax (Topical) | 2 |
| BNF product | 18 further value(s) | 19 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 45 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-acyclovir-1 -->

## Safety Considerations

- **Drug Interactions**: 454 potential interactions are recorded. Those graded Moderate are balsalazide, mesalazine, olsalazine, sulfasalazine and trospium. Several others (for example amphotericin B, metformin, morphine and omeprazole) are recorded with an unknown severity grade.

For warnings and contraindications, please refer to the SmPC and BNF. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no supporting clinical trials or relevant publications for this disease. The retrieved papers concern conditions that are not expected to respond to aciclovir, so the evidence level is L5.

**To proceed, the following is needed:**
- Clarification of whether the target condition is herpesvirus-related, and any clinical or laboratory evidence that supports aciclovir use in it
- Detailed mechanism of action data
- Review of ophthalmic route and formulation options, as the UK products identified are an oral suspension and topical creams
- Warnings and contraindications from the SmPC and BNF

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4) |
| 2026-11-25 | Corrected: "Aciclovir is an antiviral nucleoside analogue that is marketed in the UK in oral suspension and topical cream products." | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 45 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

