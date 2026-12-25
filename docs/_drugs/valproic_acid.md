---
layout: default
title: Valproic Acid
parent: Model Prediction Only (L5)
nav_order: 650
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Valproic acid"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia"]
description: "Valproic Acid: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In the UK: 18 NHSBSA BNF presentation codes"
---

# Valproic Acid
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

## Valproic Acid: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Valproic acid is an established antiseizure medicine, originally used for epilepsy and manic episodes of bipolar disorder.
The TxGNN model's top-ranked prediction is **trigeminal nerve neoplasm**, but there are **no registered clinical trials** and only **1 publication** (a 1997 case series on Sturge-Weber syndrome), which does not support this prediction.
The more plausible predicted uses are epilepsy-related (for example trigeminal neuralgia and startle epilepsy), and these are discussed below.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (18 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 18 |
| Recommended Decision | Hold |

For context, the other leading predictions are:

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Recommendation |
|------|------|------|------|------|
| 3 | Trigeminal neuralgia | 0.9983 | L4 | Research question |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for valproic acid: "Valproic acid dissociates to the valproate ion in the gastrointestinal tract. The mechanisms by which valproate exerts its antiepileptic effects have not been established. It has been suggested that its activity in epilepsy is related to increased brain concentrations of gamma-aminobutyric acid (GABA)." ([DailyMed: Valproic (valproic acid) prescribing information, Aphena Pharma Solutions - Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=34a0d45a-4388-7d8b-e063-6394a90a6c3f), label version 2025-05-23; accessed 2026-11-19.) Based on the literature reviewed, valproic acid is a broad-spectrum antiseizure drug. Its reported actions include enhancing GABAergic inhibition, blocking sodium channels and T-type calcium channels, and inhibiting histone deacetylase (HDAC).

For the top-ranked prediction, **trigeminal nerve neoplasm**, there is no credible mechanistic link. The only retrieved paper is a case series on Sturge-Weber syndrome, where valproic acid is probably used just for seizure control. The high model score is not backed by clinical or mechanistic evidence, and it should be treated as a likely artefact.

The epilepsy-related predictions are more reasonable, but most are extensions of the existing epilepsy indication rather than true repurposing:

- **Visual, reading and other reflex epilepsies:** valproate is a standard treatment in idiopathic generalised epilepsies, which include photosensitive and reflex forms. No study directly tests it in these specific seizure types.
- **Trigeminal neuralgia:** sodium channel blockade and GABAergic inhibition could reduce paroxysmal neuropathic pain. Reviews mention valproate as a second-line option, with carbamazepine as first-line. Much of the retrieved literature concerns carbamazepine instead.
- **Startle epilepsy:** one small clinical study examined valproate and the auditory startle reflex, and a case report describes a response in hyperekplexia (a distinct glycinergic disorder), so the link is indirect.
- **Audiogenic seizures:** evidence is entirely from animal models.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for any of the ten predicted indications.

---

## Literature Evidence

Evidence for the top-ranked prediction (trigeminal nerve neoplasm):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9157801](https://pubmed.ncbi.nlm.nih.gov/9157801/) | 1997 | Case series | Anales espanoles de pediatria | Review of 14 Sturge-Weber syndrome cases; not relevant to tumour treatment |

Selected evidence for the more plausible predictions:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20200383](https://pubmed.ncbi.nlm.nih.gov/20200383/) | 2010 | RCT | N Engl J Med | Ethosuximide, valproic acid and lamotrigine compared in childhood absence epilepsy (indirect, supports existing epilepsy use) |
| [30592252](https://pubmed.ncbi.nlm.nih.gov/30592252/) | 2019 | Review | Curr Neuropharmacol | Molecular mechanisms and clinical evidence for valproic acid in epilepsy |
| [1774173](https://pubmed.ncbi.nlm.nih.gov/1774173/) | 1991 | Review | Headache | Medical management of trigeminal neuralgia; valproic acid listed among anticonvulsants reported to be efficacious |
| [15246950](https://pubmed.ncbi.nlm.nih.gov/15246950/) | 2004 | Review | Epileptic Disord | Antiepileptic drugs for non-epileptic indications; evidence mostly from case series and small trials |
| [11129121](https://pubmed.ncbi.nlm.nih.gov/11129121/) | 2000 | Review | Drugs | Anticonvulsants for neuropathic pain: mechanisms and place in therapy |
| [29262725](https://pubmed.ncbi.nlm.nih.gov/29262725/) | 2018 | Clinical study | Clin EEG Neurosci | Examined whether valproate suppresses the auditory startle reflex in epilepsy |
| [2496695](https://pubmed.ncbi.nlm.nih.gov/2496695/) | 1989 | Case report | Pediatr Neurol | Hyperekplexia with complete resolution on valproic acid (indirect) |
| [33551767](https://pubmed.ncbi.nlm.nih.gov/33551767/) | 2020 | Preclinical | Front Behav Neurosci | Cannabidiol and valproate in an audiogenic seizure hamster model |
| [39786974](https://pubmed.ncbi.nlm.nih.gov/39786974/) | 2025 | Cohort/Review | Future Oncol | Levetiracetam and valproic acid in glioma: antiseizure and possible antineoplastic effects (indirect) |
| [16302877](https://pubmed.ncbi.nlm.nih.gov/16302877/) | 2005 | Review | Epilepsia | Photosensitivity in idiopathic generalised epilepsies (indirect) |

---

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 040801020AAAHAH | Valproic acid 125mg gastro-resistant capsules | Valproic acid |
| 040801020AAAAAA | Valproic acid 150mg gastro-resistant capsules | Valproic acid |
| 0402030Q0AAAAAA | Valproic acid 250mg gastro-resistant tablets | Valproic acid |
| 040801020AAAFAF | Valproic acid 250mg/5ml oral liquid | Valproic acid |
| 040801020AAABAB | Valproic acid 300mg gastro-resistant capsules | Valproic acid |
| 040801020AAACAC | Valproic acid 500mg gastro-resistant capsules | Valproic acid |
| 0402030Q0AAABAB | Valproic acid 500mg gastro-resistant tablets | Valproic acid |
| 040801020AAAGAG | Valproic acid 500mg/5ml oral liquid | Valproic acid |
| 0402030Q0BCAAAA | Belvo 250mg gastro-resistant tablets | Valproic acid |
| 0402030Q0BCABAB | Belvo 500mg gastro-resistant tablets | Valproic acid |
| 040801020BBAAAA | Convulex 150mg gastro-resistant capsules | Valproic acid |
| 040801020BBABAB | Convulex 300mg gastro-resistant capsules | Valproic acid |
| 040801020BBACAC | Convulex 500mg gastro-resistant capsules | Valproic acid |
| 040801020BCACAH | Depakote 125mg sprinkle gastro-resistant capsules | Valproic acid |
| 0402030Q0BBAAAA | Depakote 250mg gastro-resistant tablets | Valproic acid |
| 0402030Q0BBABAB | Depakote 500mg gastro-resistant tablets | Valproic acid |
| 0402030Q0BDABAA | Syonell 250mg gastro-resistant tablets | Valproic acid |
| 0402030Q0BDAAAB | Syonell 500mg gastro-resistant tablets | Valproic acid |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The identifier appears to be a BNF-style code (chapter 4, central nervous system) rather than a standard MHRA PL number, and no approved indication text is available. Please check the current SmPC and BNF for licensed indications and NICE guidance.

<!-- review:begin uk-lic-20261106-valproic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report lists one valid single-ingredient authorisation (a modified-release 500 mg tablet). The identifier appears to be a BNF-style code (chapter 4, central nervous system) rather than a standard MHRA PL number, and no approved indication text is available." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-valproic_acid-1 -->

---

<!-- review:begin uk-lf-20261225-valproic_acid-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Valproic Acid the data hold 18 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Central Nervous System | 18 |
| Single ingredient or combination | Combination product | 10 |
| Single ingredient or combination | Single ingredient | 8 |
| BNF product | Valproic acid (Epilepsy) | 6 |
| BNF product | Convulex | 3 |
| BNF product | Valproic acid (Bipolar) | 2 |
| BNF product | Belvo | 2 |
| BNF product | Depakote (Bipolar) | 2 |
| BNF product | Syonell | 2 |
| BNF product | 1 further value(s) | 1 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 18 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-valproic_acid-1 -->

## Safety Considerations

**Contraindications suggested by the knowledge graph** (these are model-derived associations, not label text): anxiety disorder, neurotic disorder, dysthymic disorder, carbamoyl phosphate synthetase I deficiency, inherited porphyria and other porphyrias, kidney disease, pyoureter, hyperargininemia, haematological disease, pancreatitis, citrullinemia, cognitive disorder, liver disease, gallbladder disease and thrombocytopenia.

**Drug interactions:** 100 interactions were identified; the first 20 returned include:

- **Major:** glycerol phenylbutyrate
- **Moderate:** bupropion, morphine (including liposomal), acetylsalicylic acid, clarithromycin, difenoxin, diphenoxylate, activated charcoal, dronabinol, metoclopramide, nabilone
- **Minor:** cimetidine, magnesium oxide, aluminium hydroxide, calcium carbonate, esomeprazole, magaldrate, magnesium carbonate, magnesium hydroxide

The retrieved literature also notes interactions with carbapenem antibiotics, which can lower valproate levels. Valproate in females of reproductive age carries well-recognised teratogenic risk, so current MHRA pregnancy prevention requirements apply.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, trigeminal nerve neoplasm, has no supporting trials, no mechanistic link and only one irrelevant case series (L5). The epilepsy-related predictions are plausible but largely extend the existing indication, with only indirect, preclinical or case-level evidence (L4). Of these, trigeminal neuralgia, visual epilepsy and startle epilepsy are the most reasonable research questions.

**To proceed, the following is needed:**
- Review the model's top-ranked prediction (trigeminal nerve neoplasm) and confirm it is a spurious result
- Detailed mechanism of action data
- Approved indication text and dosage forms for the UK products, confirmed against the MHRA record and SmPC
- Label-based warnings and contraindications from the SmPC and BNF (the current safety data are knowledge-graph derived)
- For trigeminal neuralgia: a valproate-specific controlled comparison against carbamazepine
- A risk-benefit assessment covering teratogenicity and hepatotoxicity before any new use is considered

<!-- review:begin uk-lic-20261124c-valproic_acid-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Approved indication text and dosage forms for the UK authorisation, confirmed against the MHRA record and SmPC" Corrected wording only: the text referred to a single UK product, licence or authorisation record, or called the UK market data licence or authorisation data. This site's UK market data is the NHSBSA BNF prescribing code list (snapshot of the Release data-20261116-160902), which lists more than one BNF presentation code for this drug; these are NHS prescribing codes, not MHRA licences, and they carry no indication text. The phrase was changed to the plural or to BNF prescribing codes; the rest of the sentence is unchanged. See the Quick Overview and the BNF code table under UK Market Information. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261124c-valproic_acid-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The data compiled for this report lists one valid single-ingredient authorisation (a modified-release 500 mg tablet)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-19 | "Currently, detailed mechanism of action data compiled for this report is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Valproic (valproic acid) prescribing information, Aphena Pharma Solutions - Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=34a0d45a-4388-7d8b-e063-6394a90a6c3f) |
| 2026-11-24 | Corrected: "Approved indication text and dosage forms for the UK authorisation, confirmed against the MHRA record and SmPC" | Corrected | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 18 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

