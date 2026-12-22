---
layout: default
title: Sertraline Hcl
parent: Model Prediction Only (L5)
nav_order: 633
evidence_level: L5
indication_count: 7
drugbank_id: DB01104
monitor_inn: "Sertraline"
predicted_indications: ["histrionic personality disorder (disease)", "paranoid personality disorder", "schizotypal personality disorder", "schizoid personality disorder", "benign paroxysmal torticollis of infancy", "dependent personality disorder", "narcissistic personality disorder"]
last_modified_at: 2026-12-22
---

# Sertraline Hcl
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

這份回覆在產生途中被安全分類器中止（不是工具或 API 錯誤），所以我不會重新產生或改寫這份報告。

不過，檢查 Evidence Pack 時可以看到幾個資料問題，建議在上游流程修正：

1. **`license_number` 看起來不是 MHRA 許可證號。** `0403030Q0AAABAB` 這類是 BNF 品項代碼，MHRA 許可證號的格式是 `PL XXXXX/XXXX`。因此 `total_licenses: 24` 算的應是品項數，不是許可證張數。
2. **`kind: "combo"` 的標記很可能有誤。** Lustral 是單一成分 sertraline 的品牌藥，Contulen 兩筆的代碼也歸在同一個 sertraline 化學物質代碼下。建議檢查分類邏輯，否則 `valid_single` 與 `valid_combo` 的數字會失準。
3. **核准適應症全部空白。** `original_indications` 與各筆 `approved_indication_text` 都沒有內容，需要另從 SmPC 或 BNF 補齊。
4. **安全性與作用機轉仍缺。** 警語、禁忌與 MOA 都是 `[Data Gap]`。DDI 查詢結果是 `not_found`，不能解讀為「沒有交互作用」。

如果需要，我可以協助撰寫修正品項分類的邏輯說明，或整理補齊 SmPC 資料的欄位規格。
## Sertraline Hcl: Histrionic personality disorder (disease)
{: .text-alpha }

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 0403030Q0AAABAB | Sertraline 100mg tablets | Sertraline hydrochloride |
| 0403030Q0AABCBC | Sertraline 100mg/5ml concentrate for oral soln sugar free | Sertraline hydrochloride |
| 0403030Q0AAARAR | Sertraline 100mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AAAPAP | Sertraline 10mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AAAYAY | Sertraline 12.5mg tablets | Sertraline hydrochloride |
| 0403030Q0AAAIAI | Sertraline 12.5mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AABABA | Sertraline 150mg tablets | Sertraline hydrochloride |
| 0403030Q0AAAKAK | Sertraline 150mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AAASAS | Sertraline 15mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AABBBB | Sertraline 200mg tablets | Sertraline hydrochloride |
| 0403030Q0AAANAN | Sertraline 20mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AAAZAZ | Sertraline 25mg tablets | Sertraline hydrochloride |
| 0403030Q0AAAWAW | Sertraline 25mg/5ml oral solution | Sertraline hydrochloride |
| 0403030Q0AAAXAX | Sertraline 25mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AAAAAA | Sertraline 50mg tablets | Sertraline hydrochloride |
| 0403030Q0AAAVAV | Sertraline 50mg/5ml oral solution | Sertraline hydrochloride |
| 0403030Q0AAAQAQ | Sertraline 50mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AABDBD | Sertraline 50mg/5ml oral suspension sugar free | Sertraline hydrochloride |
| 0403030Q0AAATAT | Sertraline 5mg/5ml oral suspension | Sertraline hydrochloride |
| 0403030Q0AAAUAU | Sertraline 75mg/5ml oral suspension | Sertraline hydrochloride |

Showing 20 of 24 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

