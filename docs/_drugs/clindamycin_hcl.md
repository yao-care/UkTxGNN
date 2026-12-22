---
layout: default
title: Clindamycin Hcl
parent: Model Prediction Only (L5)
nav_order: 180
evidence_level: L5
indication_count: 6
drugbank_id: DB01190
monitor_inn: "Clindamycin"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "exposure keratitis", "non-human animal disease", "neurotrophic keratopathy", "epidemic keratoconjunctivitis", "postmenopausal atrophic vaginitis"]
last_modified_at: 2026-12-22
---

# Clindamycin Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

這份報告的上一個回覆被安全分類器中止了，因此我不會重新產生或改寫該內容。這不是工具或 API 錯誤，我也不知道是哪一部分觸發的。

不過，我在 Evidence Pack 中看到幾個資料問題，建議在產生報告的流程中修正：

1. **單方與複方分類有誤**：以下 8 筆 clindamycin 品牌產品被標為 `combo`，但應屬單方（Zindaclin 中的鋅請對照 SmPC 確認是否僅為賦形成分）：
   - Dalacin 2% cream
   - Dalacin C 75mg 及 150mg capsules
   - Dalacin C Phosphate 300mg/2ml 及 600mg/4ml
   - Dalacin T lotion 及 solution
   - Zindaclin 1% gel

   修正後應為單方 30 筆、複方 7 筆，目前是 22 與 15。

2. **許可證號並非 MHRA PL 號碼**：`1306010F0AAAAAA` 這類代碼看起來是 BNF presentation code。若直接當作上市許可號碼，許可證張數與上市狀態的呈現都可能誤導讀者。

3. **核准適應症全部空白**：37 筆的 `approved_indication_text` 都是空值，需另從 SmPC 補齊。

4. **候選編號前綴**：`candidate_id` 以 `TW-` 開頭，但資料是英國的，請確認是否沿用了其他地區的設定。

如果需要，我可以協助擬定這些欄位的修正規則或資料檢核清單。
## Clindamycin Hcl: Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## UK Market Information

<!-- licenses:begin -->

| BNF presentation code | BNF presentation | BNF chemical substance |
|------|------|------|
| 1306010F0AAAAAA | Clindamycin 1% alcoholic solution | Clindamycin phosphate |
| 1306010F0AAABAB | Clindamycin 1% aqueous lotion | Clindamycin phosphate |
| 1306010F0AAADAD | Clindamycin 1% gel | Clindamycin phosphate |
| 0501060D0AAATAT | Clindamycin 100mg/5ml oral suspension | Clindamycin hydrochloride |
| 0501060D0AAAJAJ | Clindamycin 120mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAABAB | Clindamycin 150mg capsules | Clindamycin hydrochloride |
| 0501060D0AAAHAH | Clindamycin 150mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAAQAQ | Clindamycin 150mg/5ml oral suspension | Clindamycin hydrochloride |
| 0702020E0AAAAAA | Clindamycin 2% vaginal cream | Clindamycin phosphate |
| 0501060D0AAARAR | Clindamycin 200mg/5ml oral suspension | Clindamycin hydrochloride |
| 0501060D0AAAFAF | Clindamycin 20mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAAMAM | Clindamycin 300mg capsules | Clindamycin hydrochloride |
| 0501060E0AAAAAA | Clindamycin 300mg/2ml solution for injection ampoules | Clindamycin phosphate |
| 0501060D0AAAGAG | Clindamycin 300mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAAIAI | Clindamycin 400mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAAPAP | Clindamycin 450mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAASAS | Clindamycin 50mg/5ml oral suspension | Clindamycin hydrochloride |
| 0501060E0AAABAB | Clindamycin 600mg/4ml solution for injection ampoules | Clindamycin phosphate |
| 0501060D0AAALAL | Clindamycin 60mg/5ml oral solution | Clindamycin hydrochloride |
| 0501060D0AAAAAA | Clindamycin 75mg capsules | Clindamycin hydrochloride |

Showing 20 of 37 BNF presentation codes. Source: NHSBSA BNF code information (NHS prescribing codes). These are not MHRA licences, and MHRA licence status is not included in this data.

<!-- licenses:end -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

