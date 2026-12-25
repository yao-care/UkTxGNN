---
layout: default
title: Ritonavir
parent: Moderate Evidence (L3-L4)
nav_order: 546
evidence_level: L4
indication_count: 3
last_modified_at: 2026-11-20
monitor_inn: "Ritonavir"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
description: "Ritonavir: predicted new indication Simian immunodeficiency virus infection (evidence level L4). In the UK: 20 NHSBSA BNF presentation codes"
---

# Ritonavir
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **3** 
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

## Ritonavir: Simian immunodeficiency virus infection
{: .text-alpha }

## One-Sentence Summary

Ritonavir is an HIV protease inhibitor, originally used to treat HIV infection/AIDS and hepatitis C virus infection (as a pharmacokinetic booster).
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**,
but there are **no registered clinical trials** and the **10 publications** identified are almost entirely animal or in vitro studies. SIV is a non-human primate disease, so this is not a genuine human repurposing opportunity.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L4 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (20 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 20 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for ritonavir: "Ritonavir is an antiretroviral drug. […] Ritonavir is a peptidomimetic inhibitor of the HIV-1 protease. Inhibition of HIV protease renders the enzyme incapable of processing the Gag-Pol polyprotein precursor which leads to production of non-infectious immature HIV particles." ([DailyMed: Norvir (ritonavir) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2849298e-de6e-47bb-8194-56e075b33fc3), label version 2026-07-23; accessed 2026-11-19.) Based on known information, ritonavir is an HIV-1 protease inhibitor and a strong CYP3A4 inhibitor, widely used at low doses to boost the exposure of other antiretrovirals.

SIV is a close lentiviral relative of HIV, and its protease is structurally and functionally similar to HIV-1 protease. In vitro work supports this: ritonavir inhibited SIVmac239 with a 50% effective concentration of about 13 nM, compared with about 25 nM for HIV-1 (PMID 12709355).

However, the high TxGNN score most likely reflects the similarity of SIV to the already established HIV indication. SIV infection is a research model in non-human primates, not a human clinical condition. This should be regarded as supporting preclinical modelling rather than a true repurposing opportunity.

The other two predictions are weaker. Feline acquired immunodeficiency syndrome (score 0.9992, L5) is a veterinary disease with no supporting literature or trials. A rare neurodevelopmental disorder with ataxic gait, absent speech and decreased cortical white matter (score 0.9992, L5) has no identifiable mechanistic link to ritonavir and is likely a TxGNN model (deep learning) artefact.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12709355](https://pubmed.ncbi.nlm.nih.gov/12709355/) | 2003 | In vitro | Antimicrob Agents Chemother | SIVmac239 inhibited by ritonavir (EC50 about 13 nM), comparable to HIV-1 (about 25 nM) |
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro | Antivir Ther | Susceptibility of HIV-2, SIV and SHIV to 16 approved anti-HIV-1 drugs, relevant to treatment and post-exposure prophylaxis |
| [12951220](https://pubmed.ncbi.nlm.nih.gov/12951220/) | 2003 | Animal (macaque) | J Virol Methods | Oral HAART including lopinavir/ritonavir given to SHIV-infected rhesus macaques; effect on the CD8 subset assessed |
| [22737073](https://pubmed.ncbi.nlm.nih.gov/22737073/) | 2012 | Animal (macaque) | PLoS Pathog | Highly intensified multidrug ART produced long-term viral suppression and limited the viral reservoir in a simian AIDS model |
| [25033210](https://pubmed.ncbi.nlm.nih.gov/25033210/) | 2014 | Animal (macaque) | PLoS One | Suppressive combination ART plus the HDAC inhibitor SAHA in SIV-infected Chinese rhesus macaques, studying viral reservoirs |
| [16973590](https://pubmed.ncbi.nlm.nih.gov/16973590/) | 2006 | Animal (macaque) | J Virol | Rapid viral decay in SIV-infected macaques given quadruple antiretroviral therapy |
| [34903055](https://pubmed.ncbi.nlm.nih.gov/34903055/) | 2021 | Animal (macaque) | mBio | Lentiviral infection persisted in the brain despite effective ART |
| [17350308](https://pubmed.ncbi.nlm.nih.gov/17350308/) | 2007 | Animal model development | Microbes Infect | Novel SHIV carrying an HIV-1 protease gene, developed as a tool for testing protease inhibitors in vivo |

Several of these studies concern antiretroviral regimens generally rather than ritonavir specifically. No human clinical studies in SIV were identified, as expected for a non-human disease.

<!-- review:begin uk-lt-20261225-ritonavir-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ritonavir as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00931463](https://clinicaltrials.gov/study/NCT00931463) | A Trial of 2 Options for Second Line Combination Antiretroviral Therapy Following Virological Failure of a Standard Non-nucleoside Reverse Transcripta… | Phase 4 | Completed | 558 | Chelsea and Westminster Hospital | 2009-09 – 2013-08 |
| [NCT00207142](https://clinicaltrials.gov/study/NCT00207142) | Induction-Maintenance With Atazanavir in HIV Naïve Patients (The INDUMA Study) | Phase 4 | Completed | 252 | Local Institution | 2005-11 – 2008-01 |
| [NCT00135356](https://clinicaltrials.gov/study/NCT00135356) | Study of Reyataz in HIV-infected Patients With Lipodystrophy Syndrome | Phase 4 | Completed | 219 | Local Institution | 2005-07 – 2008-06 |
| [NCT01332227](https://clinicaltrials.gov/study/NCT01332227) | Atazanavir/Ritonavir, Once Daily + Raltegravir, Twice Daily, Switch Study in HIV-1-Infected Patients | Phase 4 | Completed | 132 | Local Institution | 2011-10 – 2014-02 |
| [NCT00438152](https://clinicaltrials.gov/study/NCT00438152) | Lopinavir Capsules to Kaletra or Invirase Tablets | Phase 4 | Completed | 53 | Royal Free Hampstead NHS Trust | 2006-09 – 2009-02 |
| [NCT00122226](https://clinicaltrials.gov/study/NCT00122226) | MEDICLAS Study (Metabolic Effects of Different Classes of AntiretroviralS) | Phase 4 | Unknown | 50 | Royal Free Hospital | 2003-01 – 2008-07 |
| [NCT00384904](https://clinicaltrials.gov/study/NCT00384904) | Drug Interaction Study of Famotidine and Atazanavir With Ritonavir in HIV-Infected Patients | Phase 4 | Completed | 40 | Local Institution | 2006-12 – 2007-12 |
| [NCT01736761](https://clinicaltrials.gov/study/NCT01736761) | A Phase IV, Open-label Single-arm Study Investigating the Pharmacokinetics and Pharmacodynamics of the Antiretroviral Combination of Rilpivirine and R… | Phase 4 | Completed | 36 | St Stephen's AIDS Trust | 2012-12 – 2015-03 |
| [NCT01232127](https://clinicaltrials.gov/study/NCT01232127) | Effects of Famotidine on the Pharmacokinetics of Atazanavir When Coadministered to Participants With HIV Infection | Phase 4 | Completed | 25 | Local Institution | 2011-02 – 2011-06 |
| [NCT00540137](https://clinicaltrials.gov/study/NCT00540137) | The CogNaive Study: Assessing Changes in Neurocognitive Function in Treatment Naïve HIV-1 Positive Subjects | Phase 4 | Completed | 21 | Heart of England NHS Foundation Trust · St. Mary's Hospital | 2007-07 – 2012-12 |
| [NCT00531557](https://clinicaltrials.gov/study/NCT00531557) | Double Protease Inhibitor to Darunavir Switch Study | Phase 4 | Completed | 12 | St Stephens Centre, Chelsea & Westminster Hospital | 2007-09 – 2008-11 |
| [NCT00765154](https://clinicaltrials.gov/study/NCT00765154) | NNRTI/PI Toxicity Switch to Darunavir Study | Phase 4 | Terminated | 12 | Chelsea and Westminster Hospital | 2008-10 – 2010-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 58 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-ritonavir-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0503010U0AAAAAA | Ritonavir 100mg capsules | Ritonavir |
| 0503010U0AAADAD | Ritonavir 100mg oral powder sachets sugar free | Ritonavir |
| 0503010U0AAACAC | Ritonavir 100mg tablets | Ritonavir |
| 0503010U0AAABAB | Ritonavir 80mg/1ml oral solution sugar free | Ritonavir |
| 0503032G0AAAAAA | Generic Viekirax 12.5mg/75mg/50mg tablets | Paritaprevir/ritonavir/ombitasvir |
| 0503010G0BBADAD | Kaletra 100mg/25mg tablets | Lopinavir and ritonavir |
| 0503010G0BBAAAA | Kaletra 133.3mg/33.3mg capsules | Lopinavir and ritonavir |
| 0503010G0BBACAC | Kaletra 200mg/50mg tablets | Lopinavir and ritonavir |
| 0503010G0BBABAB | Kaletra 80mg/20mg/1ml oral solution | Lopinavir and ritonavir |
| 0503010G0AAADAD | Lopinavir 100mg / Ritonavir 25mg tablets | Lopinavir and ritonavir |
| 0503010G0AAAAAA | Lopinavir 133.3mg / Ritonavir 33.3mg capsules | Lopinavir and ritonavir |
| 0503010G0AAACAC | Lopinavir 200mg / Ritonavir 50mg tablets | Lopinavir and ritonavir |
| 0503010G0AAABAB | Lopinavir 400mg/5ml / Ritonavir 100mg/5ml oral solution | Lopinavir and ritonavir |
| 0503060B0AAAAAA | Nirmatrelvir 150mg tablets and Ritonavir 100mg tablets | Nirmatrelvir with Ritonavir |
| 0503010U0BBACAA | Norvir 100mg capsules | Ritonavir |
| 0503010U0BBAEAD | Norvir 100mg oral powder sachets | Ritonavir |
| 0503010U0BBADAC | Norvir 100mg tablets | Ritonavir |
| 0503010U0BBABAB | Norvir 80mg/ml oral solution | Ritonavir |
| 0503060B0BBAAAA | Paxlovid 150mg/100mg tablets | Nirmatrelvir with Ritonavir |
| 0503032G0BBAAAA | Viekirax 12.5mg/75mg/50mg tablets | Paritaprevir/ritonavir/ombitasvir |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Within the BNF, ritonavir sits in the HIV protease inhibitor group (chapter 5, infections).

<!-- review:begin uk-lic-20261106-ritonavir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One single-ingredient authorisation is recorded as valid. Within the BNF, ritonavir sits in the HIV protease inhibitor group (chapter 5, infections)." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-ritonavir-1 -->

<!-- review:begin uk-lf-20261225-ritonavir-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Ritonavir the data hold 20 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Infections | 20 |
| Single ingredient or combination | Combination product | 16 |
| Single ingredient or combination | Single ingredient | 4 |
| BNF product | Ritonavir | 4 |
| BNF product | Kaletra | 4 |
| BNF product | Lopinavir/ritonavir | 4 |
| BNF product | Norvir | 4 |
| BNF product | Paritaprevir/ritonavir/ombitasvir | 1 |
| BNF product | Nirmatrelvir / Ritonavir | 1 |
| BNF product | 2 further value(s) | 2 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 20 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-ritonavir-1 -->

## Safety Considerations

The knowledge graph links ritonavir to contraindication or caution signals in the following conditions (these are graph-derived and are not label text):

- **Cardiac:** long QT syndrome (including familial), torsades de pointes, sudden cardiac arrest, heart conduction disease, atrioventricular block, cardiomyopathy (including hypertrophic), myocardial ischaemia, coronary artery disease
- **Hepatic and biliary:** liver disease, cirrhosis, gallbladder disease, hyperbilirubinaemia, Gilbert syndrome, chronic hepatitis B virus infection
- **Metabolic:** diabetes mellitus, diabetic ketoacidosis, hyperglycaemia, hypertriglyceridaemia, familial combined hyperlipidaemia, potassium deficiency, gout/hyperuricaemia
- **Other:** pancreatitis, haemophilia

**Drug interactions:** 100 interactions were found. Examples of those graded **Major** include loperamide, triamcinolone and budesonide. Moderate interactions include acarbose, metformin, hydrocortisone, dexamethasone, bupropion, aprepitant, clarithromycin and metronidazole. Ritonavir's strong CYP3A4 inhibition underlies many of these, particularly with corticosteroids.

Label warnings and contraindications were not available. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
SIV infection is a non-human primate research model, not a human indication, and the supporting evidence is limited to in vitro and animal studies (L4) with no clinical trials. The high TxGNN score reflects similarity to the existing HIV indication rather than a new therapeutic opportunity.

**To proceed, the following is needed:**
- Confirmation of whether any human or veterinary clinical use is intended; otherwise, deprioritise this prediction
- Mechanism of action data (DrugBank) and the approved indication text from the SmPC
- SmPC and BNF warnings and contraindications (a blocking gap for safety screening)
- A review of the two other predictions (feline AIDS and the neurodevelopmental disorder), which currently have no supporting evidence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One single-ingredient authorisation is recorded as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Norvir (ritonavir) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2849298e-de6e-47bb-8194-56e075b33fc3) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 20 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

