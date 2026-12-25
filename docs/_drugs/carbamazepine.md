---
layout: default
title: Carbamazepine
parent: Model Prediction Only (L5)
nav_order: 131
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-20
description: "Carbamazepine: predicted new indication Trigeminal nerve neoplasm (evidence level L5). Approved use: Epilepsy (also partial epilepsy, bipolar disorder…"
monitor_inn: "Carbamazepine"
predicted_indications: ["trigeminal nerve neoplasm", "beta-ketothiolase deficiency", "Rett syndrome, congenital variant"]
---

# Carbamazepine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Carbamazepine: From Epilepsy to Trigeminal Nerve Neoplasm
{: .text-alpha }

## One-Sentence Summary

Carbamazepine is an established antiseizure medicine, originally used for epilepsy, bipolar disorder and trigeminal neuralgia.
The TxGNN model predicts it may be effective for **trigeminal nerve neoplasm** (score 1.0000), but **no clinical trials** are registered and the 18 publications retrieved are mostly case reports and reviews of tumour-related neuralgia, not treatment of the tumour itself. The evidence is therefore weak.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Epilepsy (also partial epilepsy, bipolar disorder, Lennox-Gastaut syndrome, trigeminal and glossopharyngeal neuralgia) |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (44 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 44 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for carbamazepine: "Tegretol has demonstrated anticonvulsant properties in rats and mice with electrically and chemically induced seizures. It appears to act by reducing polysynaptic responses and blocking the post-tetanic potentiation. […] The principal metabolite of Tegretol, carbamazepine-10,11-epoxide, has anticonvulsant activity as demonstrated in several in vivo animal models of seizures." ([DailyMed: Tegretol (carbamazepine) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8d409411-aa9f-4f3a-a52c-fbcb0c3ec053), label version 2026-08-20; accessed 2026-11-19.) Carbamazepine is widely known to block voltage-gated sodium channels, which reduces abnormal repetitive neuronal firing. This is the basis of its use in epilepsy and trigeminal neuralgia.

The predicted indication is probably a semantic artefact. Trigeminal neuralgia is a listed original indication, and the retrieved papers describe neuralgia that is *secondary to* tumours or masses (schwannoma, lipoma, meningioma, dermoid cyst, lymphoma). In these reports carbamazepine controls the pain symptomatically, and in several cases it failed or was poorly tolerated. This is symptom control, not an antineoplastic effect. The high TxGNN score (1.0000) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as "trigeminal nerve neoplasm" and "trigeminal neuralgia", not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

The most relevant publications retrieved (none is an RCT):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36824641](https://pubmed.ncbi.nlm.nih.gov/36824641/) | 2022 | Review | Acta Clin Croat | Treatment options for trigeminal neuralgia, including tumour-related causes |
| [17997704](https://pubmed.ncbi.nlm.nih.gov/17997704/) | 2007 | Review | Expert Rev Neurother | Medical and surgical treatments for trigeminal neuralgia |
| [30741017](https://pubmed.ncbi.nlm.nih.gov/30741017/) | 2023 | Case report | Br J Neurosurg | Primary lymphoma of the trigeminal nerve; carbamazepine did not relieve symptoms |
| [25142539](https://pubmed.ncbi.nlm.nih.gov/25142539/) | 2014 | Case report | Rinsho Shinkeigaku | Lymphoma spreading along the trigeminal nerve; initial pain improvement with carbamazepine, then loss of effect |
| [15235745](https://pubmed.ncbi.nlm.nih.gov/15235745/) | 2004 | Case report | Arq Neuropsiquiatr | Primary melanoma of Meckel's cave; pain not relieved by carbamazepine |
| [25433061](https://pubmed.ncbi.nlm.nih.gov/25433061/) | 2014 | Case report | No Shinkei Geka | Cerebellopontine angle lipoma; pain poorly controlled on carbamazepine because of side effects |
| [33989821](https://pubmed.ncbi.nlm.nih.gov/33989821/) | 2021 | Case report | World Neurosurg | Petroclival meningioma causing trigeminal neuralgia; treated surgically |
| [11286444](https://pubmed.ncbi.nlm.nih.gov/11286444/) | 2001 | Survey | Br J Oral Maxillofac Surg | UK survey of trigeminal neuralgia investigation and carbamazepine monitoring practice |
| [3181365](https://pubmed.ncbi.nlm.nih.gov/3181365/) | 1988 | Preclinical | Exp Neurol | Carbamazepine inhibited spontaneous activity in experimental rat neuromas |

---

<!-- review:begin uk-lt-20261225-carbamazepine-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Carbamazepine as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT04610879](https://clinicaltrials.gov/study/NCT04610879) | Changing Agendas on Sleep, Treatment and Learning in Epilepsy | Phase 4 | Terminated | 5 | King's College Hospital NHS Foundation Trust · Tameside Hospital · Whiston Hospital | 2019-08-02 – 2020-09-23 |
| [NCT00175903](https://clinicaltrials.gov/study/NCT00175903) | Levetiracetam Versus Standard Antiepileptic Drugs (Carbamazepine and Valproate) Used as Monotherapy in Patients With Newly Diagnosed Epilepsy | Phase 3 | Completed | 1701 | Ashford · Bangor · Bristol and 11 more site(s) | 2005-02 – 2007-10 |
| [NCT01243177](https://clinicaltrials.gov/study/NCT01243177) | Trial Comparing the Efficacy and Safety of Lacosamide (LCM) to Carbamazepine Controlled-Release (CBZ-CR); Initial Monotherapy in Epilepsy; Subjects Ag… | Phase 3 | Completed | 888 | 466 · 472 · 471 | 2011-04 – 2015-08 |
| [NCT00477295](https://clinicaltrials.gov/study/NCT00477295) | A Double-blind Study to Compare the Efficacy and Safety of Zonisamide and Carbamazepine as Monotherapy, in Newly Diagnosed Partial Epilepsy | Phase 3 | Completed | 583 | Bristol · Liverpool · Treliske | 2007-05 – 2011-01 |
| [NCT01465997](https://clinicaltrials.gov/study/NCT01465997) | Evaluating Long Term Safety of Lacosamide (LCM) to Carbamazepine Controlled-release (CBZ-CR); Initial Monotherapy in Epilepsy Subjects 16 Years and Ol… | Phase 3 | Completed | 551 | 472 · 471 | 2012-05 – 2017-01 |
| [NCT00848549](https://clinicaltrials.gov/study/NCT00848549) | Assessing The Long-Term Safety And To Explore The Long-Term Efficacy Of Zonisamide As Monotherapy In Newly Diagnosed Partial Seizures | Phase 3 | Completed | 295 | Bristol · Cardiff · Glasgow and 3 more site(s) | 2008-10 – 2011-11 |
| [NCT00381537](https://clinicaltrials.gov/study/NCT00381537) | Prediction of Childhood Epilepsy Outcome in Bangladesh | N/A | Completed | 92 | Institute of Child Health | – |
| [NCT05840952](https://clinicaltrials.gov/study/NCT05840952) | A First-in-Human Multi-Part Phase 1 Study in Healthy Volunteers to Evaluate the Safety, Tolerability, Pharmacokinetics, and Drug-Drug Interaction Pote… | Phase 1 | Completed | 90 | Hammersmith Medicines Research | 2023-07-04 – 2024-04-29 |
| [NCT06173596](https://clinicaltrials.gov/study/NCT06173596) | A Study to Evaluate Potential Drug Interactions Between ALXN2080 and Itraconazole, Fluconazole & Carbamazepine in Healthy Adults | Phase 1 | Completed | 60 | Research Site | 2024-01-10 – 2024-05-16 |
| [NCT06547164](https://clinicaltrials.gov/study/NCT06547164) | A Study to Investigate the Pharmacokinetics of Midazolam After Repeated Doses of Camizestrant (AZD9833) and to Investigate the Pharmacokinetics of Cam… | Phase 1 | Completed | 40 | Research Site | 2024-08-27 – 2025-08-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-carbamazepine-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0408010C0AAAJAJ | Carbamazepine 100mg chewable tablets sugar free | Carbamazepine |
| 0408010C0AAABAB | Carbamazepine 100mg tablets | Carbamazepine |
| 0408010C0AABDBD | Carbamazepine 100mg/5ml oral liquid | Carbamazepine |
| 0408010C0AAAPAP | Carbamazepine 100mg/5ml oral suspension sugar free | Carbamazepine |
| 0408010C0AABGBG | Carbamazepine 10mg/5ml oral liquid | Carbamazepine |
| 0408010C0AABFBF | Carbamazepine 120mg/5ml oral liquid | Carbamazepine |
| 0408010C0AAAUAU | Carbamazepine 125mg suppositories | Carbamazepine |
| 0408010C0AAAKAK | Carbamazepine 200mg chewable tablets sugar free | Carbamazepine |
| 0408010C0AAAGAG | Carbamazepine 200mg modified-release tablets | Carbamazepine |
| 0408010C0AAACAC | Carbamazepine 200mg tablets | Carbamazepine |
| 0408010C0AAAXAX | Carbamazepine 200mg/5ml oral liquid | Carbamazepine |
| 0408010C0AAAVAV | Carbamazepine 250mg suppositories | Carbamazepine |
| 0408010C0AABEBE | Carbamazepine 35mg/5ml oral liquid | Carbamazepine |
| 0408010C0AAAHAH | Carbamazepine 400mg modified-release tablets | Carbamazepine |
| 0408010C0AAADAD | Carbamazepine 400mg tablets | Carbamazepine |
| 0408010C0AABHBH | Carbamazepine 40mg/5ml oral suspension | Carbamazepine |
| 0408010C0AAAYAY | Carbamazepine 500mg/5ml oral suspension | Carbamazepine |
| 0408010C0AABIBI | Carbamazepine 50mg/5ml oral solution | Carbamazepine |
| 0408010C0BGAAAG | Arbil MR 200mg tablets | Carbamazepine |
| 0408010C0BGABAH | Arbil MR 400mg tablets | Carbamazepine |

Showing 20 of 44 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

Dosage form and indication text are not available in the compiled data, and the identifier is not in the usual PL format. Please check the MHRA register and the BNF (Section 4.8.1, antiepileptic drugs) for current licensed products and indications.

<!-- review:begin uk-lic-20261106-carbamazepine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One valid single-ingredient authorisation is recorded. Dosage form and indication text are not available in the compiled data, and the identifier is not in the usual PL format." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-carbamazepine-1 -->

---

<!-- review:begin uk-lf-20261225-carbamazepine-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Carbamazepine the data hold 44 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 44 |
| Single ingredient or combination | Combination product | 26 |
| Single ingredient or combination | Single ingredient | 18 |
| BNF product | Carbamazepine | 18 |
| BNF product | Tegretol | 11 |
| BNF product | Carbagen | 5 |
| BNF product | Epimaz | 5 |
| BNF product | Arbil | 2 |
| BNF product | Teril | 2 |
| BNF product | 1 further value(s) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 44 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-carbamazepine-1 -->

## Safety Considerations

**Contraindications and conditions of concern (from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence, and not label text):**
- **Haematological:** neutropenia, agranulocytosis, pancytopenia, thrombocytopenia, anaemia, and congenital or cyclic neutropenia syndromes
- **Cardiovascular:** atrioventricular block and heart conduction disease, coronary artery disease, sudden cardiac arrest, hypertension
- **Hepatic and renal:** liver disease, kidney disease, impaired renal function, gallbladder disease
- **Other:** glaucoma and ocular hypertension, inappropriate ADH secretion (SIADH), absence epilepsy, anxiety and neurotic disorders

**Drug interactions (100 recorded; examples):**
- **Major:** clarithromycin, eliglustat
- **Moderate:** doxycycline, corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone), bupropion, aprepitant, morphine, metronidazole, cimetidine, pioglitazone, canagliflozin, vitamin D analogues, dronabinol, activated charcoal

Carbamazepine is a strong enzyme inducer, so interactions are numerous. Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction has only model-score support. No trials exist, and the literature shows symptomatic pain control in tumour-associated neuralgia rather than any effect on the neoplasm. Carbamazepine's established role in trigeminal neuralgia is not new repurposing. The seizure-related predictions are plausible but mostly overlap with its existing epilepsy indication, supported by animal or case-level evidence only.

**To proceed, the following is needed:**
- Mechanism of action data and any rationale for antitumour activity (none currently supported)
- Reframing of the question: either symptomatic neuralgia control in tumour patients, or the reflex epilepsy syndromes (e.g. startle epilepsy, where a clinical series reported carbamazepine response)
- Controlled clinical data in whichever indication is chosen
- Full UK licence details (dosage forms, indications) from the MHRA and SmPC
- A haematological, hepatic, cardiac and interaction monitoring plan, including HLA-B*1502 and HLA-A*3101 screening per SmPC where applicable

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "One valid single-ingredient authorisation is recorded" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tegretol (carbamazepine) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8d409411-aa9f-4f3a-a52c-fbcb0c3ec053) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 44 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

