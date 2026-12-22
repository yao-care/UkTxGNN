---
layout: default
title: Cinchocaine Hcl
parent: Model Prediction Only (L5)
nav_order: 170
evidence_level: L5
indication_count: 7
drugbank_id: DB00527
monitor_inn: "Cinchocaine"
predicted_indications: ["bronchitis", "acrodermatitis chronica atrophicans", "neonatal dermatomyositis", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease", "acne keloid", "hydroa vacciniforme, familial", "amyopathic dermatomyositis"]
last_modified_at: 2026-12-22
description: "Cinchocaine Hcl: predicted new indication Bronchitis (evidence level L5). In the UK: 12 NHSBSA BNF presentation codes"
---

# Cinchocaine Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Cinchocaine Hcl: Bronchitis
{: .text-alpha }

## One-Sentence Summary

Cinchocaine (also known as dibucaine) is a potent, long-acting amide-type local anaesthetic historically used for topical and spinal anaesthesia. Insufficient data is available to support a repurposing recommendation at this time.

## Quick Overview

| Item | Content |
|------|---------|
| Drug (INN) | Cinchocaine HCl (Dibucaine) |
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 (No model prediction or supporting studies) |
| UK Market Status | Listed in the NHSBSA BNF prescribing code list (12 presentation codes) – MHRA licence status is not included in this data |
| Number of BNF Presentation Codes | 12 |
| Number of Marketing Authorisations | 12 |
| Recommended Decision | **Hold** |

## Why Was This Drug Evaluated?

Cinchocaine HCl (INN: cinchocaine; also widely known as dibucaine) is an amide-type local anaesthetic. It has historically been used in topical preparations for the relief of pain and pruritus (e.g. haemorrhoidal creams and ointments) and, less commonly, in spinal anaesthesia. It acts by reversibly blocking sodium channels in neuronal membranes, thereby inhibiting the initiation and conduction of nerve impulses.

However, detailed mechanism of action data was not available in the supplied evidence pack, and no DrugBank identifier was resolved for this compound. Without a confirmed DrugBank mapping, the TxGNN knowledge graph pipeline could not generate repurposing predictions. As a result, the predicted indications list is empty and no mechanistic bridging analysis can be performed.

## Clinical Trial Evidence

Currently no related clinical trials registered for a repurposed indication of cinchocaine.

## Literature Evidence

Currently no related literature available linking cinchocaine to a novel repurposed indication.

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0107010G0AAAAAA | Cinchocaine 1.1% ointment | Cinchocaine hydrochloride |
| 0107020J0AAAEAE | Cinchocaine 0.5% / Hydrocortisone 0.5% ointment | Hydrocortisone |
| 0107020P0AAACAC | Cinchocaine 0.5% / Prednisolone 0.19% ointment | Prednisolone |
| 0107020P0AAADAD | Cinchocaine 1mg / Prednisolone hexanoate 1.3mg suppositories | Prednisolone |
| 0107020J0AAAFAF | Cinchocaine 5mg / Hydrocortisone 5mg suppositories | Hydrocortisone |
| 0107010G0BBAAAA | Nupercainal 1.1% ointment | Cinchocaine hydrochloride |
| 0107020J0BEAAAE | Proctosedyl ointment | Hydrocortisone |
| 0107020J0BEABAF | Proctosedyl suppositories | Hydrocortisone |
| 0107020P0BCAAAC | Scheriproct ointment | Prednisolone |
| 0107020P0BCABAD | Scheriproct suppositories | Prednisolone |
| 0107020J0BFACAE | Uniroid HC ointment | Hydrocortisone |
| 0107020J0BFADAF | Uniroid HC suppositories | Hydrocortisone |

Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the SmPC and BNF for safety information. Report suspected adverse reactions via the [Yellow Card Scheme](https://yellowcard.mhra.gov.uk/).

> **Note:** Key warnings, contraindications, and drug interaction data were not available in the evidence pack. Prescribers should consult the BNF monograph for dibucaine/cinchocaine and the relevant SmPC before considering any clinical use.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No TxGNN repurposing predictions were generated for cinchocaine HCl due to the absence of a confirmed DrugBank identifier mapping. There is insufficient evidence to support any repurposing evaluation at this stage.

**To proceed, the following is needed:**

1. **Resolve DrugBank mapping** — Confirm the DrugBank ID for cinchocaine HCl (likely [DB00527](https://go.drugbank.com/drugs/DB00527) for dibucaine) and re-run the TxGNN TxGNN model (deep learning) prediction pipeline
2. **Obtain mechanism of action data** — Query DrugBank API with the confirmed identifier to retrieve pharmacodynamic and pharmacokinetic profiles
3. **Retrieve safety data** — Source the SmPC or BNF entry for cinchocaine to populate key warnings, contraindications, and interaction profiles
4. **Confirm UK regulatory status** — Verify current MHRA product licence status via the [MHRA Products database](https://products.mhra.gov.uk/) to determine if any authorised products containing cinchocaine remain on the UK market
5. **Re-run evidence collection** — Once the DrugBank mapping is established, execute the ClinicalTrials.gov, PubMed, and ICTRP collectors against any newly predicted indications

---

*This report was generated on 5 April 2026. Results are for research purposes only and do not constitute medical advice. Any drug repurposing candidates require rigorous clinical validation before application.*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against the official data this site uses (the NHSBSA BNF prescribing code list; MHRA licence status is not included in it). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "and there are currently **no marketing authorisations** held in the UK" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "No MHRA marketing authorisations were identified for cinchocaine HCl in this evidence pack. but no current product licences are recorded her" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |
| 2026-11-24 | Removed: "the drug currently holds no UK marketing authorisations, and" | No longer present after the report was regenerated (2026-12-22: 本頁依新證據包重產，原句已不在頁面; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [NHSBSA BNF code information](https://www.nhsbsa.nhs.uk/prescription-data/understanding-our-data/bnf-classification) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

