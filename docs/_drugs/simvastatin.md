---
layout: default
title: Simvastatin
parent: Model Prediction Only (L5)
nav_order: 569
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
monitor_inn: "Simvastatin"
predicted_indications: ["brain stem infarction", "cholesterol-ester transfer protein deficiency", "HIV infectious disease", "ABri amyloidosis", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
description: "Simvastatin: predicted new indication Brain stem infarction (evidence level L5). In the UK: 34 NHSBSA BNF presentation codes"
---

# Simvastatin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Simvastatin: Brain stem infarction
{: .text-alpha }

## One-Sentence Summary

Simvastatin is an HMG-CoA reductase inhibitor (statin) originally used for lipid disorders and the prevention of atherosclerotic vascular disease, including stroke.
The TxGNN model predicts it may be effective for **familial hypercholesterolaemia**, with **8 clinical trials** and **20 publications** compiled for this direction.
Familial hypercholesterolaemia overlaps with simvastatin's existing indications, so this is largely a confirmation of current use rather than true repurposing, and most trials test simvastatin in combination with other agents.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Brain stem infarction |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (34 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 34 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

Simvastatin inhibits HMG-CoA reductase, the rate-limiting enzyme of hepatic cholesterol synthesis. Lower intracellular cholesterol upregulates LDL receptors, which increases clearance of LDL cholesterol (LDL-C) from the blood. This description reflects the well-established pharmacology of the statin class. According to the Mechanism of Action section of the US FDA-approved prescribing information for simvastatin: "Simvastatin is a prodrug and is hydrolyzed to its active β-hydroxyacid form, simvastatin acid, after administration. Simvastatin acid and its metabolites are inhibitors of HMG-CoA reductase, the rate-limiting enzyme that converts HMG-CoA to mevalonate, a precursor of cholesterol." ([DailyMed: Zocor (simvastatin) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8f55d5de-5a4f-4a39-8c84-c53976dd6af9), label version 2025-03-28; accessed 2026-11-19.)

In familial hypercholesterolaemia, LDL-C is persistently raised, mostly through LDL receptor pathway defects, and patients develop premature coronary artery disease. Because statins act on this same pathway, and residual LDL receptor function in heterozygous patients allows the response, the prediction is mechanistically coherent. Homozygous familial hypercholesterolaemia is already among simvastatin's listed original indications.

An important caveat: several Phase 3 trials test ezetimibe or alirocumab added to simvastatin, so the evidence for simvastatin alone is partly confounded by combination therapy.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00552097](https://clinicaltrials.gov/study/NCT00552097) (ENHANCE) | Phase 3 | Completed | 720 | Ezetimibe plus high-dose simvastatin vs simvastatin alone on carotid atherosclerosis progression in heterozygous FH (simvastatin-alone comparator arm) |
| [NCT00129402](https://clinicaltrials.gov/study/NCT00129402) | Phase 3 | Completed | 248 | Ezetimibe with simvastatin vs simvastatin alone in adolescents (10–17 years) with heterozygous FH |
| [NCT03884452](https://clinicaltrials.gov/study/NCT03884452) | Phase 3 | Completed | 50 | Ezetimibe 10 mg added to atorvastatin or simvastatin in homozygous FH |
| [NCT03885921](https://clinicaltrials.gov/study/NCT03885921) | Phase 3 | Completed | 44 | 24-month open-label safety and tolerability extension of ezetimibe added to atorvastatin or simvastatin in homozygous FH |
| [NCT01709500](https://clinicaltrials.gov/study/NCT01709500) | Phase 3 | Completed | 249 | Alirocumab vs placebo in heterozygous FH on lipid-modifying therapy (simvastatin likely background only) |
| [NCT00654446](https://clinicaltrials.gov/study/NCT00654446) | Phase 3 | Completed | 442 | Open-label comparison of renal effects of rosuvastatin and simvastatin in Fredrickson type IIa/IIb dyslipidaemia, including heterozygous FH |
| [NCT03510884](https://clinicaltrials.gov/study/NCT03510884) | Phase 3 | Completed | 153 | Alirocumab vs placebo in children and adolescents with heterozygous FH on statin therapy (simvastatin role not confirmed) |
| [NCT03510715](https://clinicaltrials.gov/study/NCT03510715) | Phase 3 | Completed | 18 | Open-label alirocumab in children and adolescents with homozygous FH (simvastatin at most background) |
| [NCT01890967](https://clinicaltrials.gov/study/NCT01890967) | Phase 2 | Completed | 527 | Dose-ranging study of LY3015014 in primary hypercholesterolaemia with background statins (simvastatin not the test drug) |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|---------|---------|
| [18376000](https://pubmed.ncbi.nlm.nih.gov/18376000/) | 2008 | Trial report (ENHANCE) | N Engl J Med | Simvastatin with or without ezetimibe in FH, assessing effects on atherosclerosis progression |
| [28685504](https://pubmed.ncbi.nlm.nih.gov/28685504/) | 2017 | Systematic review (Cochrane) | Cochrane Database Syst Rev | Statins for children with familial hypercholesterolaemia |
| [31696945](https://pubmed.ncbi.nlm.nih.gov/31696945/) | 2019 | Systematic review (Cochrane) | Cochrane Database Syst Rev | Updated review of statins in children with FH |
| [12908847](https://pubmed.ncbi.nlm.nih.gov/12908847/) | 2003 | Review | Drug Saf | Benefits and risks of simvastatin in FH; long-term safety and tolerability |
| [15794711](https://pubmed.ncbi.nlm.nih.gov/15794711/) | 2005 | Review | Expert Opin Drug Saf | Benefit–risk assessment of simvastatin in FH |
| [12034651](https://pubmed.ncbi.nlm.nih.gov/12034651/) | 2002 | Randomised double-blind trial | Circulation | Ezetimibe with atorvastatin or simvastatin in 50 patients with homozygous FH |
| [11383320](https://pubmed.ncbi.nlm.nih.gov/11383320/) | 2001 | Comparative study | Nutr Metab Cardiovasc Dis | Atorvastatin vs simvastatin for LDL-C goal attainment in heterozygous FH |
| [2679083](https://pubmed.ncbi.nlm.nih.gov/2679083/) | 1989 | Clinical study | Am J Med | Simvastatin 20 mg lowered LDL-C by 38% at 8 weeks, and 42% at 40 mg, in FH |
| [35629051](https://pubmed.ncbi.nlm.nih.gov/35629051/) | 2022 | Cross-sectional study | J Clin Med | Cellular immunity in children with FH treated with simvastatin 10 mg |
| [41824590](https://pubmed.ncbi.nlm.nih.gov/41824590/) | 2026 | Guideline | J Am Coll Cardiol | 2026 ACC/AHA multisociety dyslipidaemia guideline, replacing the 2018 cholesterol guideline |

---

<!-- review:begin uk-lt-20261225-simvastatin-1 -->

## Registered Clinical Trials in the United Kingdom

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Simvastatin as an intervention and have at least one trial site in the United Kingdom. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in the United Kingdom. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in the UK | Period |
|------|------|------|------|------|------|------|
| [NCT00125593](https://clinicaltrials.gov/study/NCT00125593) | Study of Heart and Renal Protection | Phase 4 | Completed | 9438 | Clinical Trial Service Unit & Epidemiological Studies Unit, University of Oxford | 2003-06 – 2010-08 |
| [NCT01151306](https://clinicaltrials.gov/study/NCT01151306) | The Effect of Statins in Patients With Chronic Obstructive Pulmonary Disease (COPD) | Phase 4 | Completed | 70 | Nottingham Respiratory Biomedical Research Unit | 2010-06 – 2013-08 |
| [NCT00680641](https://clinicaltrials.gov/study/NCT00680641) | Simvastatin in Chronic Obstructive Pulmonary Disease (COPD) | Phase 4 | Unknown | 20 | CRTU University of East Anglia · CRTU Norfolk and Norwich University Hospital | 2008-04 – 2012-02 |
| [NCT01047423](https://clinicaltrials.gov/study/NCT01047423) | Targeting Microvascular Dysfunction in Young Hypertensive Patients | Phase 4 | Withdrawn | 0 | Belfast health and social care trust | 2009-08 – 2011-08 |
| [NCT00461630](https://clinicaltrials.gov/study/NCT00461630) | Treatment of HDL to Reduce the Incidence of Vascular Events HPS2-THRIVE | Phase 3 | Completed | 25673 | Clinical Trial Service Unit, University of Oxford | 2007-01 – 2012-10 |
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Basildon Hospital · Basingstoke and North Hampshire Hospital · Royal United Hospital, Bath and 150 more site(s) | 2016-04-11 – 2029-02 |
| [NCT00124072](https://clinicaltrials.gov/study/NCT00124072) | Study of the Effectiveness of Additional Reductions in Cholesterol and Homocysteine | Phase 3 | Completed | 12064 | CTSU, Richard Doll Building, University of Oxford | 1998-07 – 2008-05 |
| [NCT01763866](https://clinicaltrials.gov/study/NCT01763866) | LDL-C Assessment With PCSK9 Monoclonal Antibody Inhibition Combined With Statin Therapy-2 | Phase 3 | Completed | 2067 | Research Site | 2013-01-15 – 2013-12-04 |
| [NCT03387670](https://clinicaltrials.gov/study/NCT03387670) | Multiple Sclerosis-Simvastatin Trial 2 | Phase 3 | Completed | 964 | Belfast City Hospital · St Luke s Hospital · Royal Sussex County Hospital and 28 more site(s) | 2018-03-28 – 2024-08-25 |
| [NCT00309777](https://clinicaltrials.gov/study/NCT00309777) | Study to Compare the Efficacy and Safety of Pitavastatin and Simvastatin | Phase 3 | Completed | 857 | St Michael's Partnership · Avondale Surgery · Knowle House Surgery and 7 more site(s) | 2005-09 – 2006-10 |
| [NCT00256178](https://clinicaltrials.gov/study/NCT00256178) | Efficacy of Lapaquistat Acetate and Simvastatin in Subjects With Primary Dyslipidemia. | Phase 3 | Completed | 411 | Bath · Birmingham · Blackpool and 9 more site(s) | 2005-10 – 2007-03 |
| [NCT03780673](https://clinicaltrials.gov/study/NCT03780673) | Efficacy of the Combination of Simvastatin Plus Rifaximin in Patients With Decompensated Cirrhosis to Prevent ACLF Development | Phase 2/3 | Completed | 254 | Royal Free Hospital | 2019-01-03 – 2022-12-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]United Kingdom AND AREA[StudyType]INTERVENTIONAL). 28 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end uk-lt-20261225-simvastatin-1 -->

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0212000Y0AAAAAA | Simvastatin 10mg tablets | Simvastatin |
| 0212000Y0AAAFAF | Simvastatin 10mg/5ml oral suspension | Simvastatin |
| 0212000Y0AAABAB | Simvastatin 20mg tablets | Simvastatin |
| 0212000Y0AAAGAG | Simvastatin 20mg/5ml oral liquid | Simvastatin |
| 0212000Y0AAAKAK | Simvastatin 20mg/5ml oral suspension sugar free | Simvastatin |
| 0212000Y0AAAPAP | Simvastatin 25mg/5ml oral liquid | Simvastatin |
| 0212000Y0AAADAD | Simvastatin 40mg tablets | Simvastatin |
| 0212000Y0AAAMAM | Simvastatin 40mg/5ml oral liquid | Simvastatin |
| 0212000Y0AAALAL | Simvastatin 40mg/5ml oral suspension sugar free | Simvastatin |
| 0212000Y0AAAHAH | Simvastatin 80mg tablets | Simvastatin |
| 1305020Z0AAAAAA | Cholesterol 2% / Simvastatin 2% cream | Cholesterol/simvastatin |
| 0212000AJBBAAAA | Cholib 145mg/20mg tablets | Fenofibrate/simvastatin |
| 0212000AJBBABAB | Cholib 145mg/40mg tablets | Fenofibrate/simvastatin |
| 0212000AJAAAAAA | Fenofibrate 145mg / Simvastatin 20mg tablets | Fenofibrate/simvastatin |
| 0212000AJAAABAB | Fenofibrate 145mg / Simvastatin 40mg tablets | Fenofibrate/simvastatin |
| 0212000ACBBAAAA | Inegy 10mg/20mg tablets | Simvastatin and ezetimibe |
| 0212000ACBBABAB | Inegy 10mg/40mg tablets | Simvastatin and ezetimibe |
| 0212000ACBBACAC | Inegy 10mg/80mg tablets | Simvastatin and ezetimibe |
| 0212000Y0BFAAAA | Lloydspharmacy Cholesterol Lowering 10mg tablets | Simvastatin |
| 0212000Y0BEAAAA | Ranzolont 10mg tablets | Simvastatin |

Showing 20 of 34 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

The dosage form and indication text are missing, and the identifier is not in the usual MHRA PL format, so it should be checked against the MHRA register. Please also consult the BNF (lipid-regulating drugs) and relevant NICE guidance for current UK use in familial hypercholesterolaemia.

<!-- review:begin uk-lic-20261106-simvastatin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only one single-ingredient authorisation is recorded in the data compiled for this report. The dosage form and indication text are missing, and the identifier is not in the usual MHRA PL format, so it should be checked against the MHRA register." Removed: it treated BNF prescribing codes as MHRA licences or stated a licence status or count; this site's market data is the NHSBSA BNF prescribing code list, rebuilt by ingredient on 2026-11-06, which lists NHS prescribing codes and does not include MHRA licence status. The Quick Overview and the BNF code table under UK Market Information show the current number of BNF presentation codes. Source: [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification).

<!-- review:end uk-lic-20261106-simvastatin-1 -->

---

<!-- review:begin uk-lf-20261225-simvastatin-1 -->

## NHS BNF Prescribing Code Facts for the UK

This table is generated by a program from the NHSBSA BNF prescribing code data used in this report. For Simvastatin the data hold 34 BNF presentation code(s). These are NHS prescribing codes, not MHRA PL licences: the BNF list carries no licence status, so every code in the data is counted. The values in the «Value» column are copied from the BNF wording.

| Category | Value (BNF wording) | BNF presentation codes |
|------|------|------|
| BNF chapter | Cardiovascular System | 33 |
| BNF chapter | Skin | 1 |
| Single ingredient or combination | Combination product | 24 |
| Single ingredient or combination | Single ingredient | 10 |
| BNF product | Simvastatin | 10 |
| BNF product | Zocor | 5 |
| BNF product | Simvador | 4 |
| BNF product | Inegy | 3 |
| BNF product | Ranzolont | 3 |
| BNF product | Simvastatin and ezetimibe | 3 |
| BNF product | 4 further value(s) | 6 |

Source: NHSBSA BNF presentation codes as held in the data used for this report; counted over 34 code(s) for the UK. The program recalculates the table whenever the BNF data change. Accessed 2026-12-25

<!-- review:end uk-lf-20261225-simvastatin-1 -->

## Safety Considerations

**Contraindications (from disease associations in the knowledge graph, not label text):** liver disease, pancreatitis, gallbladder disease, myopathy and other muscle diseases, rhabdomyolysis, thrombocytopenia, blood coagulation disorders, diabetes mellitus and diabetic ketoacidosis, hyperglycaemia, gout, peptic ulcer disease, hypotensive disorder, substance abuse/dependence, and several cardiac conditions (acute coronary syndrome, coronary artery disease, myocardial infarction). Several of these, such as coronary artery disease, are likely to be graph artefacts rather than true contraindications, so they should be verified against the SmPC.

**Drug Interactions:** The data list 100 interactions. Those classed as Major include:
- Amiodarone
- Amlodipine
- Fenofibrate

Moderate interactions include nifedipine, paclitaxel, omeprazole, zidovudine, ethanol, apalutamide and aprepitant. Simvastatin is a CYP3A4 substrate, so exposure rises markedly with CYP3A4 inhibitors such as HIV protease inhibitors and cobicistat, increasing the risk of myopathy and rhabdomyolysis.

Please refer to the SmPC and BNF for full safety information. Report suspected adverse reactions via the Yellow Card Scheme.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Multiple completed Phase 3 trials in familial hypercholesterolaemia include simvastatin, and its mechanism is well established, supporting evidence level L1. However, most trials test combinations, and the indication overlaps with existing use, so this confirms current practice rather than demonstrating new efficacy.

**To proceed, the following is needed:**
- Complete MHRA authorisation details (dosage form, indication text and a verified PL number)
- SmPC warnings and contraindications to replace the graph-derived list
- Evidence isolating simvastatin monotherapy from combination effects
- A drug-interaction management plan, particularly for CYP3A4 inhibitors and fibrates
- Detailed mechanism-of-action data from DrugBank

---

### Other Predicted Indications (for reference)

| Predicted Indication | Score | Evidence Level | Recommendation | Comment |
|------|------|------|------|------|
| HIV infectious disease | 0.9922 | L3 | Research Question | Evidence concerns drug interactions and HIV-associated dyslipidaemia, not antiviral effect; one pilot study found no anti-HIV activity |
| Brain stem infarction | 0.9941 | L5 | Hold | Only a tangential preclinical paper; no trials |
| CETP deficiency | 0.9939 | L5 | Hold | Model prediction only |
| ABri amyloidosis | 0.9913 | L5 | Hold | Model prediction only |
| Neurodevelopmental disorder with ataxic gait and absent speech | 0.9910 | L5 | Hold | Model prediction only |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Only one single-ingredient authorisation is recorded in the data compiled for this report" | Corrected (revised 2026-11-24; earlier version kept in the record) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so this description reflects the well-established pharmacology of the statin class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Zocor (simvastatin) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8f55d5de-5a4f-4a39-8c84-c53976dd6af9) |
| 2026-12-25 | NHS BNF prescribing code facts for the UK (counted over 34 presentation code(s)) | Added a sourced section | [NHSBSA — BNF prescribing code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-snomed-mapping) |
| 2026-12-25 | Registered trials in the United Kingdom: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

