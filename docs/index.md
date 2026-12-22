---
layout: default
title: UkTxGNN - UK Drug Repurposing Predictions
description: "TxGNN drug repurposing reports for 678 medicines in the NHSBSA BNF code information (UK), with evidence levels L1–L5 from clinical trials and literature."
last_modified_at: 2026-12-22
---

# UkTxGNN

Drug repurposing predictions for the United Kingdom using the TxGNN graph neural network.

<!-- local-home:start（母目錄 .claude/gen_local_home_20261029.py 產生，勿手改）-->
## United Kingdom: what this site covers

This site publishes reports for **{{ site.data.drug_stats.total_drugs }}** medicines in the [NHSBSA BNF code information](https://opendata.nhsbsa.net/) (United Kingdom).

### United Kingdom medicine data

| Item | Detail |
|------|--------|
| Dataset | BNF code information, current year (latest monthly `BNF_CODE_CURRENT_<YYYYMM>` CSV) |
| Publisher | NHS Business Services Authority (NHSBSA) open data portal |
| Download | `https://opendata.nhsbsa.net/api/3/action/package_show?id=bnf-code-information-current-year` (dataset record; the latest CSV resource is used) |
| Nature of the data | Prescribing presentation codes, not a licence register: MHRA licence status is not included |
| Update | Downloaded again every Monday by an automated workflow; listing status in drug reports is updated from the new file |

Details: [Data Sources]({{ '/sources/' | relative_url }}).

Reports by evidence level:

| Evidence level | Reports | Share |
|---|---|---|
| L1 | {{ site.data.drug_stats.level_counts.L1 }} | {{ site.data.drug_stats.level_counts.L1 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L2 | {{ site.data.drug_stats.level_counts.L2 }} | {{ site.data.drug_stats.level_counts.L2 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L3 | {{ site.data.drug_stats.level_counts.L3 }} | {{ site.data.drug_stats.level_counts.L3 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L4 | {{ site.data.drug_stats.level_counts.L4 }} | {{ site.data.drug_stats.level_counts.L4 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L5 | {{ site.data.drug_stats.level_counts.L5 }} | {{ site.data.drug_stats.level_counts.L5 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
{% assign na = site.data.drug_stats.total_drugs | minus: site.data.drug_stats.level_counts.L1 | minus: site.data.drug_stats.level_counts.L2 | minus: site.data.drug_stats.level_counts.L3 | minus: site.data.drug_stats.level_counts.L4 | minus: site.data.drug_stats.level_counts.L5 %}{% if na > 0 %}| N/A | {{ na }} | {{ na | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |{% endif %}

54 predicted drug–disease pairs on this site appear on no other of the 30 TxGNN sites.

### Highest evidence levels on this site

| Medicine | Evidence level |
|---|---|
| [Bromfenac](/drugs/bromfenac/) | L1 |
| [Busulfan](/drugs/busulfan/) | L1 |
| [Nepafenac](/drugs/nepafenac/) | L1 |
| [Ribavirin](/drugs/ribavirin/) | L1 |
| [Clomipramine](/drugs/clomipramine/) | L1 |
| [Ketorolac](/drugs/ketorolac/) | L1 |
| [Tacrolimus](/drugs/tacrolimus/) | L1 |
| [Dapsone](/drugs/dapsone/) | L1 |
| [Ketamine](/drugs/ketamine/) | L1 |
| [Bupropion](/drugs/bupropion/) | L2 |

### Medicines covered only by this site among the 30 TxGNN sites

| Medicine | Evidence level |
|---|---|
| [Pirenzepine](/drugs/pirenzepine/) | L3 |
| [Diethylstilbestrol](/drugs/diethylstilbestrol/) | L4 |
| [Sulfapyridine](/drugs/sulfapyridine/) | L5 |
| [Sulfinpyrazone](/drugs/sulfinpyrazone/) | L5 |
| [Indoramin](/drugs/indoramin/) | L5 |
| [Dihydrotachysterol](/drugs/dihydrotachysterol/) | L5 |
| [Methysergide](/drugs/methysergide/) | L5 |
| [Oxandrolone](/drugs/oxandrolone/) | L5 |
| [Gamolenic Acid](/drugs/gamolenic-acid/) | L5 |
| [Meptazinol](/drugs/meptazinol/) | L5 |
| [Cholesterol](/drugs/cholesterol/) | N/A |
| [Ethanolamine Oleate](/drugs/ethanolamine-oleate/) | N/A |
| [Etilefrine](/drugs/etilefrine/) | N/A |
| [Fenbufen](/drugs/fenbufen/) | N/A |
| [Metipranolol](/drugs/metipranolol/) | N/A |

<!-- local-home:end -->

<!-- home-lists:start（母目錄 .claude/gen_home_lists_20261214.py 產生，勿手改；清單內容由 docs/_data/local_facts.json 經 Liquid 帶入，資料檔重算後自動更新）-->
### Medicines with the most BNF presentation codes in these data

| Medicine | BNF presentation codes | Evidence level |
|---|---|---|
{% for d in site.data.local_facts.top_licensed %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.lt }} | {{ d.l }} |
{% endfor %}
{% if site.data.local_facts.recent_licence_reviews.size > 0 %}
### Latest corrections in the review logs

Facts on a report page that were checked against the NHSBSA BNF prescribing code data and corrected; each page lists its corrections in its Review Log.

| Medicine | Corrected on |
|---|---|
{% for d in site.data.local_facts.recent_licence_reviews limit: 8 %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.d }} |
{% endfor %}{% endif %}
<!-- home-lists:end -->

## More about this site

How the predictions are made is on [Methodology]({{ '/methodology/' | relative_url }}); the data behind them on [Data Sources]({{ '/sources/' | relative_url }}); the FHIR R4 API and open data files on [Downloads]({{ '/downloads/' | relative_url }}); the developer and contact details on [About]({{ '/about/' | relative_url }}).

## Disclaimer

**Research Use Only**: The predictions provided by UkTxGNN are for research purposes only and do not constitute medical advice. All drug repurposing candidates require clinical validation before any therapeutic application.

This is not an MHRA-approved tool. Always consult healthcare professionals and refer to NICE guidelines for medical decisions.

---

*Last updated: {{ page.last_modified_at | date: "%Y-%m-%d" }}*
