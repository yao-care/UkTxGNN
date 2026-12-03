# TxGNN 國際化 SOP - 從初始化包建立地區藥品老藥新用預測系統

## 目標

將此初始化包轉換為您國家的藥品老藥新用預測系統。

**使用方式**：
1. 解壓縮 TxGNN_init.zip
2. 閱讀本文件，按照階段化流程執行
3. 將 `.template` 檔案改名並填入當地資訊
4. 執行預測流程

---

## 一、元件分類總覽

### 1.1 通用元件（直接使用，約 60-70%）

| 類別 | 檔案 | 說明 |
|------|------|------|
| **TxGNN 知識圖譜** | `data/node.csv`, `data/kg.csv` | 知識圖譜基礎資料（需下載） |
| **詞彙表提取** | `scripts/prepare_external_data.py` | 從 TxGNN 提取 DrugBank/疾病詞彙 |
| **藥名正規化** | `src/txgnn/mapping/normalizer.py` | 通用藥名標準化 |
| **DrugBank 映射** | `src/txgnn/mapping/drugbank_mapper.py` | 成分 → DrugBank ID |
| **KG 預測** | `src/txgnn/predict/repurposing.py` | 知識圖譜方法 |
| **DL 預測** | `src/txgnn/predict/txgnn_model.py` | 深度學習方法 |
| **通用收集器** | `collectors/clinicaltrials.py`, `pubmed.py`, `drugbank.py`, `ictrp.py` | 全球資料來源 |
| **收集器基類** | `src/txgnn/collectors/base.py` | 收集器介面 |

### 1.2 需在地化元件（約 30-40%）

| 類別 | 模板檔案 | 需修改內容 |
|------|----------|------------|
| **專案設定** | `pyproject.toml.template` | 專案名稱 |
| **欄位映射** | `config/fields.yaml.template` | 藥監局資料欄位對應 |
| **資料載入** | `src/txgnn/data/loader.py.template` | 載入邏輯 |
| **疾病映射** | `src/txgnn/mapping/disease_mapper.py.template` | DISEASE_DICT（當地語言→英文） |
| **資料處理** | `scripts/process_fda_data.py.template` | ZIP/JSON 解析 |
| **預測腳本** | `scripts/run_kg_prediction.py.template` | 微調欄位名稱 |
| **FHIR 生成** | `scripts/generate_fhir_resources.py.template` | URL 和管轄區域 |
| **新聞同義詞** | `data/news/synonyms.json.template` | 疾病/藥物同義詞 |
| **網站設定** | `docs/_config.yml.template` | 標題、URL |
| **SMART App** | `docs/smart/launch.html.template` | Client ID |
| **CI/CD** | `.github/workflows/pages.yml.template` | 部署設定 |

---

## 二、階段化實施流程

### Phase 0：專案初始化

**目標**：設定專案基礎

#### 步驟：

1. **重新命名專案**
   ```bash
   # 建議命名：{Country}TxGNN
   # 例：JpTxGNN, KrTxGNN, ThTxGNN
   mv TxGNN_init {Country}TxGNN
   cd {Country}TxGNN
   ```

2. **設定 pyproject.toml**
   ```bash
   mv pyproject.toml.template pyproject.toml
   # 編輯 pyproject.toml，修改 name 和 description
   ```

3. **下載 TxGNN 資料**
   ```bash
   mkdir -p data
   curl -L -o data/node.csv "https://dataverse.harvard.edu/api/access/datafile/7144482"
   curl -L -o data/kg.csv "https://dataverse.harvard.edu/api/access/datafile/7144484"
   ```

4. **安裝依賴**
   ```bash
   uv sync
   ```

**品質檢查點**：
- [ ] 專案已重新命名
- [ ] `pyproject.toml` 已修改
- [ ] `uv sync` 執行成功
- [ ] TxGNN 資料下載完成（node.csv ~15MB, kg.csv ~500MB）

---

### Phase 1：FDA 資料整合

**目標**：整合當地藥監局資料

#### 1.1 調查資料來源

常見藥監局資料來源：

| 國家 | 藥監局 | 資料來源 |
|------|--------|----------|
| 日本 | PMDA | https://www.pmda.go.jp/ |
| 韓國 | MFDS | https://nedrug.mfds.go.kr/ |
| 泰國 | Thai FDA | https://www.fda.moph.go.th/ |

**產出**：記錄資料來源 URL、格式、欄位說明

#### 1.2 建立欄位映射設定

```bash
mv config/fields.yaml.template config/fields.yaml
# 編輯 fields.yaml，填入欄位對應
```

**fields.yaml 範例（日本 PMDA）**：
```yaml
country_code: JP
language: ja
regulatory_agency: PMDA

field_mapping:
  license_id: "承認番号"
  brand_name_local: "販売名"
  brand_name_en: "一般名"
  ingredients: "有効成分"
  indication: "効能・効果"
  dosage_form: "剤形"
  status: "承認状況"

withdrawn_statuses:
  - "取消"
  - "回収"
```

#### 1.3 實作資料載入器

```bash
mv src/txgnn/data/loader.py.template src/txgnn/data/loader.py
# 編輯 loader.py，實作載入邏輯
```

#### 1.4 實作資料處理腳本

```bash
mv scripts/process_fda_data.py.template scripts/process_fda_data.py
# 編輯並執行
uv run python scripts/process_fda_data.py
```

**品質檢查點**：
- [ ] `config/fields.yaml` 建立完成
- [ ] `loader.py` 能正確載入資料
- [ ] `process_fda_data.py` 執行成功
- [ ] `data/raw/{country}_fda_drugs.json` 產生

---

### Phase 2：疾病映射

**目標**：建立當地語言 → 英文疾病對照

#### 2.1 建立 DISEASE_DICT

```bash
mv src/txgnn/mapping/disease_mapper.py.template src/txgnn/mapping/disease_mapper.py
# 編輯 disease_mapper.py，填入 DISEASE_DICT
```

**目標數量**：150-200 個疾病詞條

**分類建議**：

| 分類 | 建議數量 |
|------|----------|
| 心血管系統 | 15-20 |
| 呼吸系統 | 10-15 |
| 消化系統 | 15-20 |
| 神經系統 | 10-15 |
| 精神疾病 | 8-12 |
| 內分泌系統 | 10-15 |
| 肌肉骨骼 | 10-15 |
| 皮膚疾病 | 10-15 |
| 泌尿系統 | 8-12 |
| 眼科 | 5-8 |
| 耳鼻喉 | 5-8 |
| 感染症 | 10-15 |
| 過敏 | 5-8 |
| 婦科 | 8-12 |
| 腫瘤/癌症 | 10-15 |
| 一般症狀 | 15-20 |

#### 2.2 建立新聞同義詞

```bash
mv data/news/synonyms.json.template data/news/synonyms.json
# 編輯 synonyms.json，填入當地語言同義詞
```

**品質檢查點**：
- [ ] DISEASE_DICT 有 150+ 詞條
- [ ] 涵蓋所有主要疾病分類
- [ ] `synonyms.json` 建立完成

---

### Phase 3：KG 預測流程

**目標**：執行知識圖譜預測

#### 執行步驟：

```bash
# 1. 準備詞彙表
uv run python scripts/prepare_external_data.py

# 2. 設定預測腳本
mv scripts/run_kg_prediction.py.template scripts/run_kg_prediction.py
# 編輯並執行

# 3. 執行預測
uv run python scripts/run_kg_prediction.py
```

#### 預期產出：

| 檔案 | 預期內容 |
|------|----------|
| `data/external/drugbank_vocab.csv` | ~7,958 個藥物 |
| `data/external/disease_vocab.csv` | ~17,081 個疾病 |
| `data/external/drug_disease_relations.csv` | ~80,127 個關係 |
| `data/processed/repurposing_candidates.csv` | 視藥品數量而定 |

**品質檢查點**：
- [ ] 詞彙表正確產生
- [ ] `repurposing_candidates.csv` 產生
- [ ] DrugBank 映射率 > 30%
- [ ] 疾病映射率 > 20%

---

### Phase 4：網站與 FHIR

**目標**：部署文件網站與 FHIR API

#### 4.1 Jekyll 設定

```bash
mv docs/_config.yml.template docs/_config.yml
# 編輯 _config.yml，修改標題、URL、語言
```

#### 4.2 FHIR 資源設定

```bash
mv scripts/generate_fhir_resources.py.template scripts/generate_fhir_resources.py
# 編輯 BASE_URL 和 JURISDICTION
uv run python scripts/generate_fhir_resources.py
```

#### 4.3 SMART App 設定

```bash
mv docs/smart/launch.html.template docs/smart/launch.html
# 編輯 CLIENT_ID
```

#### 4.4 本地測試

```bash
cd docs
bundle install
bundle exec jekyll serve
# 訪問 http://localhost:4000
```

**品質檢查點**：
- [ ] Jekyll 本地建置成功
- [ ] `/fhir/metadata` 可存取
- [ ] FHIR 資源正確產生

---

### Phase 5：證據收集

**目標**：設定證據收集器

#### 5.1 建立當地 FDA 收集器

建立 `src/txgnn/collectors/{country}fda.py`：

```python
from .base import BaseCollector, CollectorResult

class {Country}FDACollector(BaseCollector):
    source_name = "{country}fda"

    def search(self, drug: str, disease: str | None = None) -> CollectorResult:
        # 實作搜尋邏輯
        pass
```

#### 5.2 區域臨床試驗註冊

ICTRP 涵蓋的區域註冊：
- 日本：JPRN (UMIN-CTR, JapicCTI)
- 韓國：CRIS
- 泰國：TCTR

**品質檢查點**：
- [ ] 當地 FDA 收集器建立
- [ ] ClinicalTrials.gov 收集器正常
- [ ] PubMed 收集器正常

---

### Phase 6：新聞監測

**目標**：設定健康新聞監測

#### 6.1 設定關鍵字模式

建立 `scripts/generate_news_keywords.py`，參考 TwTxGNN 版本。

#### 6.2 新增當地新聞來源

建立 `scripts/fetchers/{country}_news.py`

**品質檢查點**：
- [ ] `keywords.json` 產生
- [ ] 新聞爬蟲正常運作

---

### Phase 7：驗證與部署

**目標**：端對端驗證並部署

#### 7.1 設定 GitHub Actions

```bash
mv .github/workflows/pages.yml.template .github/workflows/pages.yml
# 編輯部署設定
```

#### 7.2 完整流程測試

```bash
uv run python scripts/process_fda_data.py
uv run python scripts/prepare_external_data.py
uv run python scripts/run_kg_prediction.py
uv run python scripts/generate_fhir_resources.py
```

#### 7.3 品質指標

| 指標 | 台灣參考值 | 目標 |
|------|-----------|------|
| FDA 藥品總數 | 71,552 | 記錄 |
| 有效藥品比例 | 33% | > 20% |
| DrugBank 映射率 | 73.87% | > 50% |
| 疾病映射率 | 44.85% | > 30% |
| 預測候選數 | 142,328 | 記錄 |

**品質檢查點**：
- [ ] 端對端流程通過
- [ ] GitHub Pages 部署成功
- [ ] SMART App 可從 SMART Launcher 啟動

---

## 三、關鍵檔案詳解

### 3.1 `config/fields.yaml`

欄位映射設定檔，定義藥監局資料欄位與標準欄位的對應關係。

### 3.2 `src/txgnn/data/loader.py`

資料載入器，根據 `fields.yaml` 載入並過濾藥品資料。

### 3.3 `src/txgnn/mapping/disease_mapper.py`

疾病映射模組，包含 `DISEASE_DICT`（當地語言→英文對照表）。

### 3.4 `scripts/process_fda_data.py`

資料處理腳本，將原始資料轉換為標準 JSON 格式。

---

## 四、GitHub Actions 設定

### 需設定的 Workflow：

| Workflow | 功能 | 需修改 |
|----------|------|--------|
| `pages.yml` | Jekyll 部署 | URL |
| `link-check.yml` | 連結檢查 | 無 |
| `check-new-evidence.yml` | 證據檢查 | 無 |

### 需設定的 Secrets：

| Secret | 用途 |
|--------|------|
| `GITHUB_TOKEN` | 自動提供 |
| `NCBI_API_KEY` | PubMed API（可選，提高速率限制） |

---

## 五、驗證清單

### 總體完成檢查

- [ ] Phase 0：專案初始化完成
- [ ] Phase 1：FDA 資料整合完成
- [ ] Phase 2：疾病映射完成
- [ ] Phase 3：KG 預測完成
- [ ] Phase 4：網站與 FHIR 完成
- [ ] Phase 5：證據收集完成
- [ ] Phase 6：新聞監測完成
- [ ] Phase 7：驗證與部署完成

### YMYL 檢查（醫療內容必檢）

- [ ] 免責聲明：「僅供研究參考，不構成醫療建議」
- [ ] 預測結果標註：「需經臨床驗證」
- [ ] 資料來源標註完整

---

## 六、附錄：區域特殊考量

### 日本 (PMDA)
- 資料格式：可能有 Shift-JIS 編碼
- 藥名：漢字/平假名/片假名混用
- 臨床試驗：JPRN (UMIN-CTR, JapicCTI, JMACCT)

### 韓國 (MFDS)
- 資料格式：UTF-8
- 藥名：韓文 + 英文音譯
- 臨床試驗：CRIS

### 泰國 (Thai FDA)
- 資料格式：UTF-8
- 藥名：泰文 + 英文
- 臨床試驗：TCTR

### 常見挑戰

1. **成分名稱變異**：同一藥物可能有不同鹽類形式
2. **品牌名映射**：當地品牌名需對應到國際名稱
3. **適應症文字解析**：不同語言的標點符號慣例不同
4. **日期格式**：各地區日期格式不同
5. **狀態碼**：有效/註銷的術語不同

---

## 常用命令

```bash
# 安裝依賴
uv sync

# 處理 FDA 資料
uv run python scripts/process_fda_data.py

# 準備詞彙表資料
uv run python scripts/prepare_external_data.py

# 執行知識圖譜預測
uv run python scripts/run_kg_prediction.py

# 生成 FHIR 資源
uv run python scripts/generate_fhir_resources.py

# 本地測試網站
cd docs && bundle exec jekyll serve

# 執行測試
uv run pytest tests/ -v
```

---

## 注意事項

- 本專案結果僅供研究參考，不構成醫療建議
- 老藥新用候選需經過臨床驗證才能應用
- 所有網站頁面需包含 YMYL 免責聲明

---

## 藥物頁查核機制（2026-11-12 起）

用戶 2026-11-12 決定：30 站各有自己的查核機制，核心流程比照 TwTxGNN（Tw 的 CLAUDE.md「藥物頁人工查核紀錄」「藥物頁許可證表與張數」兩節；
做法同 UsTxGNN，見 UsTxGNN/CLAUDE.md 同名一節）。規則與程式都在本 repo；頁面文字用英文（英式拼法），依據是NHSBSA BNF 處方代碼清單（不是 MHRA 許可證，資料不含 MHRA 許可狀態）。本站的在地設定集中在 `src/uktxgnn/regulatory/site.py`。

| 環節 | 本站檔案 | 說明 |
|------|----------|------|
| 查核紀錄 | `docs/_data/drug_reviews.json` | 單一真實來源，欄位同 Tw（correct／annotate／rereview／rereview_result／header_level／description_level、history、status） |
| 套用 | `scripts/apply_drug_reviews.py` | 套到 `docs/_drugs/*.md`：查核框 `<!-- review:begin id -->`、每頁查核紀錄表；可重複執行；`--check` 只檢查、`--touch` 連 last_modified_at 一起改 |
| 頁首等級 | `src/uktxgnn/regulatory/page_format.py`（規則在 site.py 的 HEADER_RULE） | 頁首＝Quick Overview「Evidence Level」格的**第一個**等級（主預測）。2026-11-12 實測 551 頁有總覽等級，全部符合；整格取最高會有 10 頁不同 |
| 撤回預測 | `src/uktxgnn/regulatory/withdrawn.py` | verdict=withdraw 的預測不進證據監測（`scripts/extract_drug_list.py`）、搜尋索引與 FHIR（母目錄 `.claude/rebuild_search_index.py`、`.claude/sync_fhir_levels.py` 會讀本站這支） |
| 許可證 | `scripts/sync_license_tables.py`、`snapshots/uk_licenses.json.gz`、`scripts/build_license_snapshot.py`、`src/uktxgnn/regulatory/licenses.py` | 程式產生的表前後有 `<!-- licenses:begin/end -->` 標記；快照存程式表列、總數、本藥號碼、事實層；gate 依快照驗程式區塊、號碼歸屬、狀態列與張數列 |
| 刪改轉紀錄 | `scripts/reviews_from_edits.py` | 依成分重建刪句後（`scripts/license_rebuild_run.py` 有的話會自動跑）或依 git 前後版本，把正文刪改轉成 correct 紀錄 |
| 待查清單 | `docs/_data/drug_reviews_uncertain.json`、`scripts/check_original_indications.py` | 原適應症交叉驗證；證據包沒有適應症文字的頁不比對，程式照實回報 |
| gate | `scripts/check_seo_docs.py` 第 17–20 項 | 紀錄都已套用、許可證＝快照、頁首＝本站規則算出的等級、撤回預測沒有對外發布 |

原則（同 Tw）：基本事實照主管機關資料更正；模型預測原文不刪不改寫，只加註；證據等級與決策只經重審（rereview → rereview_result）變更。

改頁之後要跑：

```bash
python3 scripts/apply_drug_reviews.py          # 重套查核紀錄（sync_notes_to_docs.py、license_rebuild_run.py、每週排程結尾都會自動跑）
python3 scripts/build_license_snapshot.py --ws <工作目錄>   # 證據包或事實層變了才要（排程與重建會自動跑）
python3 scripts/check_seo_docs.py              # 必須 exit 0
```

2026-10-31～11-06 依成分重建後直接刪掉的矛盾子句，2026-11-12 已用 `scripts/reviews_from_edits.py --git` 轉成 465 筆紀錄（399 頁；其中 1 筆因報告在 11 月經 AI 重產、原句已不在頁面，標 resolved_by_regeneration）。
`scripts/sync_notes_to_docs.py` 依 notes 重寫整頁時，會重套紀錄（有程式許可證表的站也保留舊頁的程式區塊），notes 裡的舊錯句會被紀錄再更正一次。

## 同一 DrugBank ID 的重複公開頁改轉址（2026-11-19）

用戶 2026-11-19 決定（照 ARTxGNN 同日做法）：公開藥物頁同一 DrugBank ID、預測相同的，留一頁、另一頁改轉址（layout: id_redirect、permalink 不變、sitemap: false、search_exclude、nav_exclude）。
1 組 DB00945：acetylsalicylic_acid→aspirin（預測 7 項、L5、BNF 代碼 78 個相同；aspirin 有 4 筆查核紀錄、字數多一倍，也是 BNF 的名稱；acetylsalicylic_acid 沒有查核紀錄）。db00945 轉址頁改成直接指 aspirin。
公開藥物頁 584→583；被轉址頁自己的 MK 由 sync_fhir_levels 當重複刪（MK 584→583、CUD 3122→3115）；衍生檔、hreflang 照重產。

## 作用機轉段的資料來源與查核機制（2026-11-19）

用戶 2026-11-19 決定把 NZTxGNN 同日的作法推到各站（seo-ops 轉交：搜「<藥名> mechanism of action」落在藥物頁排名 30–99，因為頁面寫「作用機轉資料不可得」）。
2026-11-19 量測：本站公開藥物頁（排除 noindex、轉址頁）有 529 頁在正文章節寫這種句子（證據包 drugbank.source＝vocab_only、沒有作用機轉文字，AI 照實寫「沒有資料」；本站最常見的寫法：「Detailed mechanism of action data is not available in the data compiled for this report.」）。
作用機轉是藥物本身的基本藥理事實、不是模型預測，所以照查核機制補：每段都節錄官方仿單或資料庫原文、附可點的出處與取用日期，不自己寫。

- 來源（理由同 NZTxGNN/CLAUDE.md 同名一節）：美國 FDA 核准仿單（openFDA drug label，連結到 NLM DailyMed 同一份 SPL setid；FDA 仿單是美國政府公開資料），美國沒有仿單時用 ChEMBL drug mechanism 表（CC BY-SA 3.0）；證據包的 DrugBank 欄位只有 vocab，DrugBank 文字授權也不允許轉載，不用。
  2026-11-19 這次用 openFDA 的 drug label 全量下載檔（download.open.fda.gov，同一批資料，只留 human prescription 仿單；`--fda-bulk <目錄>`），不吃 API 每日 1,000 次配額；之後少量重跑可直接用 API（不給 `--fda-bulk`）。快取目錄各站共用。
- `scripts/build_mechanism_reviews.py --cache <目錄> [--fda-bulk <目錄>]`：掃公開頁正文章節（排除結論／下一步的待辦、安全性、摘要、總覽表、查核紀錄、免責聲明等）裡同時有「作用機轉」「資料」「沒有」字樣的短句（本站語言的字樣在檔內 L 的 KW／DATA／NEG／EXCL）→ 依 front matter monitor_inn（INN 另對 USAN，表在 US_NAME）查 openFDA，選仿單規則同 NZ：只用單一成分、主成分名（去鹽類；酯類要相同）跟本頁相同的處方藥仿單；排序全身給藥→節錄夠長→有 12.1→有品牌名→版本新；美國只有複方仿單的只節錄 12.1 裡講本藥成分的句子並寫明是複方；節錄照原文 2～4 句、不改寫。
  紀錄寫進 `docs/_data/drug_reviews.json`（action＝mechanism，id `uk-moa-<日期>-<藥>-1`，sources 附 url、accessed、excerpt、label_version、section、set_id 或 chembl_id）；仿單與 ChEMBL 都沒有的，列進 `docs/_data/drug_reviews_uncertain.json`（source＝mechanism of action，附原因）。已有紀錄或已列待查的頁不重抓。`--list` 只列仍寫「不可得」的頁。
- 替換句格式：「According to the … section of the US FDA-approved prescribing information for <藥>: "…" ([DailyMed: …](…), label version …; accessed …)」；本站英式拼法只用在本站自己的字句，仿單引文照原文。只換「不可得」那一句（英文站句首子句後接 so／but 的後半句是 AI 推論，保留），不加框；查核紀錄表列原句與出處。模型預測與其他正文不動。
- 2026-11-19 結果：453 頁寫入紀錄（美國仿單 382、ChEMBL 71），76 頁列待查（美國沒有單一成分處方藥仿單、仿單段落不是作用機轉，且 ChEMBL 沒有已核准分子的機轉紀錄；多是胺基酸、維生素、礦物質、賦形劑、生物製劑或只在別國上市的藥）。
- `scripts/apply_drug_reviews.py` 支援 mechanism；gate 第 21 項（`scripts/check_seo_docs.py`，函式在 build_mechanism_reviews.gate_errors）：公開頁仍寫「不可得」、既沒有 mechanism 紀錄也沒列待查的，擋下；有紀錄沒套上的由查核紀錄那一項擋。
- 注意：節錄的是美國仿單，劑型與適應症可能跟本站市場的產品不同（例如取到外用仿單）；文字上已寫明是美國 FDA 核准仿單。`sync_notes_to_docs.py` 整頁重寫後會重套紀錄（claim 是頁面原句）；報告重產、原句改寫後要再跑 build_mechanism_reviews.py。
- 2026-11-20 補做：程式更新：同頁不只一句「不可得」時每句各一筆紀錄（-1、-2…）；同頁別筆紀錄的更正文字、錨點與已套上的節錄不再當成「不可得」句；gate 改成公開頁仍寫「不可得」、又沒列待查就擋（不再只看該頁有沒有紀錄）。
- 2026-11-20 試跑母目錄「交付前驗證」規則時補做：偵測改成原條件不動、另加新增寫法（L2，比中的再用 NOT 排除以缺資料為前提的模型推論），字樣用獨立、更寬的偵測全量掃出的候選句逐句標註校準（A 沒有漏、B 沒有誤中）；偵測漏抓的「不可得」句補 5 筆紀錄；節錄後面接著 AI 說明「上面描述依據」的句子（會讀成美國仿單的出處）16 筆改成那句在節錄前（原文不改，只換順序）；以上同 id 重發，前版存 history。程式另加 reorder_src_tail、同頁已引用同一段節錄時改指向上方（產生器 txgnn/.claude/moa_rollout_20261119/fix_20261120/）。
- 2026-12-01 放寬比對重抓（用戶決定「放寬比對重跑，查不到的結案」）：`scripts/build_mechanism_reviews.py` 原規則不動，另加一組只在原規則找不到時才試的規則（PRODRUG_MOIETIES：前驅藥載體與鹽類字樣，例 olmesartan medoxomil、perindopril erbumine，每筆附理由，不同的活性酯照舊不放寬；US_NAME_EXTRA：INN→USAN 補表，例 calcipotriol→calcipotriene；keep_own_tokens：藥名本身就是鹽類字樣的 arginine、magnesium sulfate 等以前被當成沒有 INN），`--retry-uncertain` 重抓已列待查的頁。結果：作用機轉待查 open 76 項 → 0；找到來源 5 頁（5 筆：美國仿單 5、ChEMBL 0），仍查不到的 71 頁標 unresolvable（searched 列出試過的名稱與來源），頁面已不寫「不可得」的 0 項標 resolved。
- 2026-12-01 補做（用戶要求不留待決事項）：`scripts/apply_drug_reviews.py` 的 mechanism 分支補上「頁面停在前版節錄時換成新版」（以前同 id 重發的 mechanism 紀錄套不上，要手改頁面）。

## 說明頁與證據等級頁的在地資料（2026-11-19）

用戶 2026-11-19 決定的第一批改版（母目錄 `.claude/gen_local_pages_20261119.py` 產生，不逐站手改）：說明頁（about／guide／sources／downloads／methodology，自有結構站只有證據等級頁與隱私頁）加本站資料區塊（`<!-- local-facts -->`）、證據等級頁的事實段與藥名表（`<!-- tier-facts -->`、`<!-- tier-table -->`）、隱私頁的適用法律／權利／著作權與資料來源段（`<!-- privacy-law -->`）；en／es／de 樣板站的共用長段落縮成一段（`<!-- local-condensed -->`）。
資料檔 `docs/_data/local_facts.json`、`docs/_data/evidence_tier_facts.json` 由 `scripts/local_facts.py`（＝母目錄 `.claude/local_facts_lib.py`）依藥物頁、許可證快照、查核紀錄、FHIR 算；`apply_drug_reviews.py`、許可證快照程式結尾會自動 `--write`，`check_seo_docs.py` 跑 `--check` 擋過期。跨站欄位（cross：本站獨有預測、30 站中位數）與頁面區塊只由母目錄產生器更新；藥物頁改等級、noindex 或預測後要在母目錄重跑。

## 藥物頁 description 句尾在地化（2026-11-19）

用戶 2026-11-19 決定（「藥物頁簡述在地化」，SEO 工具判定 30 站藥物頁近似重複，原因之一是 description 句尾都是同一句「原適應症：本地資料未記載」）：公開藥物頁（排除 noindex、轉址頁）front matter description 句尾的「Approved use: Not recorded in the local data」換成本站許可證快照事實層（`snapshots/*_licenses.json.gz`，經 `src/*/regulatory/licenses.py` 的 snapshot()）的品項數句子，資料名稱照本站口徑：NHSBSA BNF 處方代碼（只寫筆數、不寫有效）。藥名、預測新適應症、等級字樣不動（母目錄 sync_description_levels.py 照舊對得到）；已有原適應症原文的頁不動。
例：aceclofenac「Approved use: Not recorded in the local data」→「In the UK: 2 NHSBSA BNF presentation codes」；2026-11-19 改了 297 頁。
由母目錄 `.claude/drug_meta_description.py --apply --site UkTxGNN` 產生（站上複本 `tools/txgnn/.claude/drug_meta_description.py --apply --root .`），改動記在 `docs/_data/description_local_log.json`（pages＝目前句尾與原字樣、entries＝每次改動前後整行，可還原）。快照數字變了重跑會換新數字；`apply_drug_reviews.py`、`build_license_snapshot.py` 結尾會自動 --apply，`check_seo_docs.py` 跑 --check 擋「還是未記載句尾」或「數字跟快照不符」。只改 front matter，lastmod_fix 不算正文改動、last_modified_at 不動。
同日修：`apply_drug_reviews.py`、`build_license_snapshot.py` 結尾重算 local_facts 的 atexit 掛鉤在結束時取不到 `__file__`（NameError，之前其實沒跑成），改成先算好路徑。

## 正文 BNF 代碼筆數由程式改寫（2026-11-24）

用戶 2026-11-24 決定（各站同日，「許可證張數與狀態不再每週過期」）：本站市場段落的 BNF 代碼表 2026-11-06 起已由 `scripts/sync_license_tables.py` 產生（A 不重做），這次只做 B——正文寫死的筆數改由程式依快照事實層改寫。
- `scripts/rewrite_license_counts.py`＋`src/uktxgnn/regulatory/count_prose.py`（照 PhTxGNN 同名檔移植，Kr／My 的規則；名詞加 BNF presentation code／presentation／preparation，本地資料字樣 UK／NHS／BNF／NHSBSA）：只改句型明確的「N BNF presentation codes／N UK products」；
  有保留、講證據包或查詢、相對數、劑型或廠商子集、顯示筆數、partial 頁不動，說「N MHRA licences」的句子不改（BNF 代碼不是 MHRA 許可）；0／1 張與 both（單複數要跟著改）、單方張數（本站事實層 single_total 依 BNF chemical substance 欄，複方常掛在單一成分下，數字只驗不改）列待查。不寫查核框；查核紀錄 replacement／anchor 所在的句子不改。
- 接上：`apply_drug_reviews.py`（非 --check）結尾；`build_license_snapshot.py` 寫完快照先跑 sync_license_tables.py 重排程式表、再跑改寫（不給 --ws 時只跑這兩支；`--no-rewrite` 都不跑，license_rebuild_run.py 轉紀錄前那次用）；
  `scripts/license_adapter.py` 加 `sync_tables`（每週排程依證據包重排程式表）與 `PAGE_NOTE`（3b 放行程式區塊標記、來源句、Showing 句、沒有代碼的說明句）；gate 第 22 項擋「再跑一次會變」。
- `site.py` 的 `_fig`（reviews_from_edits.py 寫紀錄說明用）改成不寫筆數；既有 435 筆說明裡的「This drug has N BNF presentation codes in that list」同 id 重發成「The Quick Overview and the BNF code table … show the current number of BNF presentation codes.」（前版存 history）。
  更正文字講舊表筆數的 3 筆同 id 重發：esomeprazole「The list is limited to the single record」、naratriptan「Only the following product entry is available:」刪掉（框改錨在市場段落標題），minoxidil「This is the only record found (a single-ingredient product)」改成「The listed identifiers are BNF-style codes rather than PL numbers.」。
- 2026-11-24 第一次套用（資料 data-20261116-160902）：句型明確、要改的正文筆數句 0 句（10-31～11-06 的刪句已清掉大部分）。另寫的寬偵測（獨立於改寫規則，含待辦、含 noindex）掃到 41 句，標註後要改 25 句：
  市場段落說明句把程式表講成只有一筆或單方的 8 句以 `uk-lic-20261124-*` 更正（didanosine、levamisole、inositol_nicotinate、nisoldipine、terlipressin、menotropins 刪句；felypressin 單方→prilocaine/felypressin 複方；fenoterol「Both products … 3.1.4」→3.1）、上面 3 筆紀錄重發；
  待辦 10 句、結論決策理由 2 句、摘要劑型 2 句列進待查清單（open）。另有 44 頁摘要寫「marketed in the UK as a <劑型>」（依舊證據包的一筆寫的，現在多數有多種劑型），屬劑型子集、超過 30 頁，未處理、待用戶決定。checker 前後都是 0/633；gate exit 0。正文有變的 11 頁 last_modified_at 改 2026-11-24，只改查核框說明的頁不動。

## 劑型說法與待查句的逐句更正（2026-11-24 第二輪）

用戶 2026-11-24 第二輪決定：第一輪列進待查的 14 句與「marketed in the UK as a <劑型>」這類劑型說法（依舊證據包單一筆寫的），逐句對照證據包（Release data-20261116-160902）全部 BNF presentation 的劑型與規格。
- 不成立的寫 correct 紀錄 `uk-lic-20261124b-<藥>-N`（58 筆、56 頁）：摘要句 35 句（含 ivabradine）與 desogestrel 推理段 1 句改成成立的寫法「listed in the UK BNF prescribing codes in several forms, including <原劑型>」（不寫張數；例 methadone「marketed in the UK as a 5 mg tablet」→「in many forms, including 5 mg tablets」，ivabradine 的「UK marketing authorisation」一併改成 BNF 代碼口徑）；
  BNF 清單沒有本藥的 cysteine、xylitol 刪掉「在英國有產品」子句；etanercept 刪「listed as a 50 mg/mL pre-filled syringe」；待辦與結論 19 句只拿掉「only one UK product／only a gel／two／both」這類錯的前提，建議內容不動（doxycycline 證據包另有漱口液，前提整段拿掉）。
- 查證後成立、不改的 18 頁：dexketoprofen（4 個代碼都是含 25 mg 的錠劑）、dorzolamide、flumethasone、methyl_aminolevulinate、parathyroid_hormone、penciclovir、piperacillin、ropivacaine、stannous_fluoride、terlipressin、tocofersolan、yohimbine、rimexolone、tioconazole、travoprost、fulvestrant、flunisolide、aspirin（判定理由在本機產生器 decisions.py 的 HOLD，未進 repo）。
- 待查清單 2026-11-24 的 14 項全部標 resolved（附 record_ids）；mechanism of action 76 項維持 open。
- 正文有變的 56 頁 last_modified_at 改 2026-11-24。checker 前後 0；gate exit 0；寬偵測（同句有劑型字、only／single／both／as a、UK／listed 等字樣）改前 72 句、改後 25 句，剩下都是成立句或這次改寫後的句子。
- 沒處理：約 300 處單數泛稱（「for the UK product」「the UK licence record has no indication text」，含原適應症格與 description），不是張數或劑型全稱、句數多，待用戶決定；acenocoumarol、eltrombopag、fenbufen 3 個公開頁沒有市場段落（有 BNF 代碼），照程式表規則不新增段落。

## 補市場段落、單數泛稱改寫（2026-11-24 第三輪）

用戶 2026-11-24 第三輪決定：
- B. 整頁沒有「## UK Market Information」、證據包有 BNF 代碼紀錄的公開頁補段落（比照 JpTxGNN 第二輪）：`scripts/sync_license_tables.py` 的 `add_section`（process 找不到段落時呼叫），
  在「## Safety Considerations」之前（沒有就 Conclusion and Next Steps、再沒有就 Disclaimer 之前）補標題與程式表；noindex 頁與沒有紀錄的頁不補。
  gate（`src/uktxgnn/regulatory/licenses.py` 第 5 項，check_seo_docs 許可證那一項）擋「公開頁快照有程式表列卻沒有市場段落」；PAGE_NOTE 放行補的標題行（license_adapter 讀同一份）。
  2026-11-24 補了 acenocoumarol（2 個代碼）、eltrombopag（6）、fenbufen（6，已知用途頁，放在 Disclaimer 前）3 頁；量測時沒有市場段落、有紀錄的另 25 頁都是 noindex，不補。
- C. 單數泛稱「the UK product／UK licence／UK authorisation（record／data）」（原適應症格、待辦條目、正文、description）：本藥 BNF 代碼不只 1 個、而且是 NHS 處方代碼不是 MHRA 許可，
  改成複數或 BNF 代碼寫法（「for the UK products」「the UK BNF presentation code records contain」「the UK BNF prescribing code data」「the UK product details／records」），句子其他文字不動，不寫成 licence。
  只有 1 個代碼的 ganirelix、inositol、sorbitol 維持單數不改。316 筆 `uk-lic-20261124c-<藥>-N`（245 頁：原適應症格 82、待辦條目 207、正文 13、description 14）＋3 筆同 id 重發（amifampridine、everolimus-2、tioconazole：原句在既有紀錄的更正文字裡，前版存 history）。
  句子是劑型說法而跟證據包不符的照實改：ketamine 待辦拿掉「the UK product is an oral solution」前提（另有注射劑、膠囊）、fusidic_acid「The UK product recorded is an ocular formulation」→「The UK BNF prescribing codes include an ocular formulation」；pramocaine（2 個代碼都是直腸用複方）、tioconazole（2 個都是指甲用）改複數。
  description 用 correct＋`field: "description"`（`scripts/apply_drug_reviews.py` 新增：只改 description 那一行、不插框、只列在查核紀錄表）；另修 apply：replacement 含原句（product→products）且已套上時不再替換（不然重複執行會疊字）。
  改寫規則與逐句覆寫在本機產生器（scratchpad UkTxGNN-r3/gen.py、rules.py，未進 repo）。正文有變的 222 頁 last_modified_at 改 2026-11-24（另 29 頁本來就是當天）。
- 驗證：改後同一支字樣偵測（the/its/this＋UK product／licence／authorisation 單數）只剩中性寫法（product details／records／information／data）與單一代碼 3 頁；另寫的寬偵測（a／one／single／only 等＋單數，排除查核框）另有約 10 句「with a UK marketing authorisation」「a marketed UK product」「A UK licence record with…」（olmesartan、oxitriptan、degarelix、ziprasidone、dabigatran_etexilate、chlorpropamide、pimozide、minoxidil、alprostadil、prednisone），屬許可存在說法、不在這次範圍，待用戶決定。checker 前後 0；gate exit 0。

## 把 BNF 處方代碼講成 MHRA 許可的句子（2026-11-24 第四輪）

用戶 2026-11-24 第四輪決定：第三輪寬偵測剩下的「with a UK marketing authorisation」「a marketed UK product」「A UK licence record with…」這類把 NHSBSA BNF 處方代碼講成 MHRA 許可的句子，改成 BNF 代碼口徑（不寫 licence／marketing authorisation、不寫死張數），待辦與理由只拿掉錯的前提。
- 另寫一支更寬的獨立偵測（marketing authorisation／licen[cs]e／authorised／MHRA 等＋UK 語境，排除查核框、程式表、引文與查核紀錄表；含 noindex 頁）全量掃：1,515 句（633 頁），其中 581 句是程式維護的「UK Market Status」列；另掃「licence／authorisation data／record／entry」名詞片語 84 處。逐句標註後處理三類：
  摘要把代碼講成許可或上市產品 5 句（olmesartan、oxitriptan、degarelix、dabigatran_etexilate、ziprasidone，改成「listed in the UK BNF prescribing codes as …」，劑型照快照程式表列）；
  快速總覽原適應症格與 description 把資料叫成 licence／authorisation data／record（「Not stated in the licence data compiled for this report」「the licence record contains no indication text」等）61 處，改成「UK BNF prescribing code data」「UK BNF presentation code records」（description 18 筆用 `field: "description"`）；felodipine 多一列「Number of Approvals | 1 licence record」刪掉；
  市場段落說明句把代碼叫成 authorisation／licence number 並要求「verify it against the MHRA register」約 40 句（含 noindex 的 capsaicin、phenothrin、retapamulin、somatotropin），改成「The codes shown are NHSBSA BNF presentation codes, not MHRA PL numbers; MHRA licence details should be checked in the MHRA register」，句中其他事實照留；
  理由與待辦以許可紀錄為前提的 30 處（chlorpropamide「absence of UK marketing authorisations」、saline、ketorolac「products authorised in the UK」、alprostadil「the current urethral stick record」（程式表另有 500 microgram 輸注液）、minoxidil、pimozide「A UK licence record／authorisation record with…」、「for the UK authorisations／recorded authorisation」等），只拿掉錯的前提或改成 UK products。
- 127 筆 `uk-lic-20261124d-<藥>-N`（100 頁，含 noindex 6 頁）＋19 筆同 id 重發（原句在 11-06、11-24 紀錄的更正文字裡；前版存 history），113 頁；正文有變的頁 last_modified_at 改 2026-11-24。產生器在本機 scratchpad UkTxGNN-r4（edits.py 逐句替換表、gen4.py），未進 repo。
- 照留、不改：要求向 MHRA 取得許可資料的待辦（「a verified MHRA licence record」「Verification of the MHRA authorisation number」等，前提成立）、已正確說明代碼是 BNF-style code 的句子、「no licence indication text is available」（資料確實沒有 SmPC 適應症）、rufinamide 的已知 UK 適應症、cinnarizine 註記；摘要「X is (currently) marketed in the UK」約 45 句屬上市說法、不是許可字樣，沒處理（待用戶決定）。
- 驗證：同一支寬偵測改後只剩上述照留類；名詞片語偵測剩 5 處，全是向 MHRA 取得紀錄的待辦或 cinnarizine 註記；checker 全量前後 0；gate exit 0；正文張數改寫 0 頁。

## 「marketed／available in the UK」改成 BNF 代碼口徑（2026-11-25 第五輪）

用戶 2026-11-25 第五輪決定：摘要與正文「X is (currently) marketed in the UK」「available in the UK as …」這類句子，BNF 代碼只表示有 NHS 處方代碼、不代表目前在售，改成 BNF 代碼口徑（「listed in the UK BNF prescribing codes」），不寫死張數；待辦與理由只拿掉錯的前提。
- 另寫一支更寬的獨立偵測（marketed／available／sold／on the market／commercially／supplied／discontinued 等＋UK 語境，排除查核框、程式表、引文與查核紀錄表；含 noindex 頁）全量掃：1,525 句（633 頁），其中 633 句是程式維護的「UK Market Status」列、608 句只是段落標題或「資料／適應症文字不可得」；另掃不帶國名的「the marketed product」句 15 句；複查時另以引言（「> 」開頭的 AI 註記）再掃一次，找到 4 句漏網（parathyroid_hormone、carbidopa、cinnarizine 的註記與 flumethasone「outside the marketed route」）。
- 逐句標註後 85 處更正（77 頁）：81 筆 `uk-lic-20261125-<藥>-N`（摘要與正文 69、待辦條目 10、快速總覽原適應症格 1、description 1，felypressin 用 `field: "description"`）＋4 筆同 id 重發（原句在 `uk-lic-20261106-fulvestrant-2`、`uk-lic-20261124c-pramocaine-1`、`uk-lic-20261106-charcoal-2`、`uk-lic-20261106-carbidopa-1` 的更正文字裡，前版存 history）。
  句中劑型逐句對照證據包 tfda.records（Release data-20261116-160902），不全的改成「in several forms, including …」：例 acyclovir（另有錠劑、輸注液、眼藥膏）、fluticasone（不只複方吸入劑）、allantoin（另有 lidocaine 複方）、dihydrocodeine 的「cold, flu」拿掉（複方是 paracetamol 止痛錠）、nefopam「the marketed product is an oral tablet」（另有懸液、注射劑）、cinchocaine「topical ointment」（BNF 1.7 肛門直腸軟膏與栓劑）、charcoal 的 CharcoAid（不在 BNF 清單，改列 Actidose-Aqua、Carbomix、Charcodote）、cysteine 待辦拿掉「the marketed product is a 5 mg tablet」（BNF 清單沒有 cysteine）、carbidopa（noindex）「not available as a standalone licensed medicine … only in fixed-dose combination products」（BNF 另有 Carbidopa 25 mg tablets）。
- 照留、不改：講別國上市的（estriol「marketed in Europe and Asia」）、歷史事實（dosulepin「formerly one of the most widely prescribed … in the United Kingdom」、chlorpropamide「discontinued from the UK market」，noindex）、不帶國名的一般說法（ramipril、pirenzepine「already marketed」）、azelastine「in clinical use internationally」、要求確認英國供應情況的待辦（nefazodone、rifampicin、tobramycin、dexketoprofen）。
- 產生器在本機 scratchpad UkTxGNN-r5（wide5.py、edits5.py、gen5.py），未進 repo。正文有變的 77 頁 last_modified_at 改 2026-11-25。

## 搜尋索引的原適應症改讀頁面（2026-12-01）

用戶 2026-12-01 決定「全部改讀頁面」（照 TwTxGNN 第七輪、JpTxGNN 51bc129）：搜尋索引 `docs/data/search-index.json` 的 drugs[].original 以前取自證據包（知識圖譜的英文已知適應症，或收錯品項的適應症），跟頁面對不上，SMART App 與站內搜尋顯示的是這個值。
- `scripts/sync_search_index_originals.py`：值＝頁面快速總覽「原適應症」列（列名照母目錄 drug_meta_description.py 的 ORIG_LABEL；原文照抄，只拿掉只有連結的「…PDF」與 markdown）；沒有這列用 front matter description 的「<原適應症標籤>：…」；都沒有＝空字串（SMART 顯示「—」）。截 50 字。母目錄 rebuild_search_index.py 會沿用既有 original，同步後重產不會被改回。
- `scripts/apply_drug_reviews.py`（非 --check）結尾每次跑；`scripts/check_seo_docs.py` 擋索引跟頁面不一致。
- 2026-12-01 套用：583 個藥中 568 個改變（頁面寫「本地資料未記載」的照抄那句；空字串 41 個）。頁面沒有改。

## 作用機轉節錄防重複（2026-12-01）

用戶 2026-12-01 問「未來不會重複發生吧」：ethinylestradiol 那筆是複方仿單講複方療效的句子被當成本藥機轉，原因在程式，所以補程式防線並照同一規則全量更正。
- `scripts/build_mechanism_reviews.py`（另成一組，原規則不動，標記 WEAK_EXCERPT_2026_12_01）：`weak_excerpt` 判定節錄沒有本藥作用機轉內容（講複方「the combination of／fixed-dose combination／consists of」、只寫機轉不明而沒有機轉內容、「X and Y is …」複方當主詞而後文不再提本藥）；複方仿單路徑的句子也過這個判定；選到的美國仿單節錄是 weak 時，ChEMBL 有具體機轉（不是 Unknown）就改用 ChEMBL，沒有就照用仿單。`chembl_source` 在本體編號查不到機轉時依 parent_molecule_chembl_id 查同一成分的鹽類（例 doxylamine succinate、minocycline hydrochloride、abacavir sulfate），來源附 note 寫明鹽類。
- 既有紀錄照同一規則更正：weak 的美國仿單節錄 6 筆同 id 重發改用 ChEMBL（前版存 history；ChEMBL 也沒有具體機轉的 cantharidin、edaravone、pentosan polysulfate、pirfenidone 照留仿單原文）。
- 之前標 unresolvable、ChEMBL 依鹽類查得到的頁：14 頁、新紀錄 14 筆（待查項目標 resolved，resolution 寫明依鹽類補查；仿單不重查，2026-12-01 已查過）。作用機轉待查剩 unresolvable 57 項（美國仿單與 ChEMBL 本體、鹽類都沒有）。
- `scripts/apply_drug_reviews.py` 查核紀錄說明寫明「官方仿單或資料庫」的節錄（ChEMBL 來源不是仿單）。
- 驗證：apply --check 0、gate 通過、逐語言抽頁讀過成品；full_check.sh 通過。
- 2026-12-01 追加（用戶：「不能每次重產後都靠 AI 去驗證」）：改成全部由程式做，不需要人或 AI 讀過才放行。
  - gate（`scripts/check_seo_docs.py` 作用機轉那一項，函式 build_mechanism_reviews.gate_errors＋weak_record_errors）：已套用的作用機轉紀錄，美國仿單節錄沒有本藥機轉內容、又沒有 weak_kept（程式查過 ChEMBL 也沒有具體機轉）就擋。
  - `scripts/build_mechanism_reviews.py --fix-weak`：程式自動把這類節錄同 id 重發改用 ChEMBL（前版存 history），ChEMBL 也沒有就標 weak_kept 並寫明查過的日期；ChEMBL 連不上時不動、回報，gate 照擋。
  - `scripts/sync_notes_to_docs.py` 重寫頁面後自動跑 `auto_after_regen`（補「不可得」句的附出處紀錄＋fix_weak），再重套紀錄；查不到來源的頁照舊列待查。
  - 翻譯記憶：非英文站同語言同一段英文節錄，沿用本站與同層各站紀錄裡已有的翻譯；真的沒有的新節錄才列出待翻（這時頁面維持原句，gate 會擋，不會發布未翻譯的節錄）。
  - 測試：拿掉 riluzole 紀錄、頁面還原「不可得」原句（模擬重產）→ gate 擋 → 只跑 auto_after_regen → 程式自動判定仿單節錄 weak、改用 ChEMBL、沿用翻譯 → gate 通過；把 abacavir 紀錄換回舊的複方節錄 → weak_record_errors 擋下。
- 2026-12-02 補做（用戶：「為什麼又留下一個事情沒做」）：翻譯也改成程式做，不留給人。全新節錄沒有翻譯記憶時，`scripts/build_mechanism_reviews.py` 的 `auto_translate`（標記 AUTO_TRANSLATE_2026_12_02）用 claude CLI 依固定規則翻（不增不減；藥名、基因與受體符號、數字、單位、「[…]」照原文；附本站已核可的譯例），譯文先過 `translation_problems`（空白或沒翻、少數字、少字母數字符號、「[…]」數目、句尾標點跟原文不一致（泰文不比）、沒有本站文字、長度比例），沒過就帶問題重翻一次，再沒過不寫紀錄、頁面維持原句、gate 擋；`auto_after_regen`（sync_notes_to_docs.py 重寫後）與 `--fix-weak` 都會自動翻。claude CLI 不可用時照舊列出、gate 擋。
  - gate（作用機轉那一項，`translation_record_errors`）對所有已存的譯文跑同一支檢查。規則先用 30 站既有 8,037 筆譯文校準（希臘字母名與單一字母可在地化，如 alfa1、bêta2、ดี3；純縮寫可在地化，如 DNA→ADN；中日韓長度下限另訂），全部通過；再以少數字、少 CYP3A4、沒翻、沒有本站文字、空白的假譯文確認會擋。
  - 測試：ES 拿掉 riluzole 紀錄、頁面還原原句、停用翻譯記憶（模擬全新節錄）→ 只跑 auto_after_regen → 自動翻譯通過檢查、補上 ChEMBL 紀錄 → apply、gate 通過；之後還原原紀錄。程式檢查只擋可機械判定的錯，不判斷語意。

## 新聞關鍵字、同義詞與搜尋來源（2026-12-02）

用戶 2026-12-02 決定（TwTxGNN 試點後逐站推；規則與理由見 TwTxGNN/CLAUDE.md「新聞關鍵字的藥物連結：修誤連…」「新聞試點：擴大來源…」兩節）：
- 改前：keywords.json 270 個條目，在地詞放在 Tw 樣板的「zh」鍵（內容其實是 synonyms.json 的英文詞），預測病名多半沒有在地說法；比對用子字串，適應症新聞頁不分預測與原適應症。
- `scripts/news_lang.py`：各站共用、依站名取設定。本站：語言 en、在地詞放在 keywords.json 的「local」鍵、Google News hl=en-GB&gl=GB&ceid=GB:en、同義詞語言「British English」。
- `scripts/news_links.py`：keywords.json 每次由 synonyms.json（人工）＋ data/news/synonyms_auto.json（預測病名在地同義詞）＋每個預測病名的英文標準名重建（不沿用舊條目）；related_drugs＝預測適應症對上（related_basis 記是哪個預測、等級）、original_drugs＝原適應症提到，分開列；癌症等大類詞與程式判為太寬的詞只連 L1–L4 預測；人工同義詞表的詞不做太寬判定（大類與亞型刻意列在一起）。
- `scripts/build_news_synonyms.py`：claude CLI 依固定規則給每個預測病名 0～4 個「British English」說法（只給專指這個病的、罕見病沒有通行說法就不給），每個詞過程式檢查（本站文字、長度、不是泛稱、同一個詞不指兩個病、不跟人工表衝突，拼音文字不分大小寫）。2026-12-02：852 個預測病名全部處理，收 281 個病名、423 個詞，不收 154 個。
- `scripts/fetchers/google_search.py`：依 keywords.json 有預測藥物的在地詞每小時輪查 60 個（近 7 天、每詞最多 10 則），news-monitor 排程在 news_links.py 之後、process_news.py 之前跑；查到的新聞仍要被關鍵字比對到才上頁面。
- `scripts/process_news.py` 換成跟 Tw 相同的版本：適應症新聞頁分「預測適應症相關」與「原適應症提及」兩張卡、每則新聞一行「對應」依據（預測名與等級／原適應症／新聞提到本藥）、英文整詞比對、在地詞最長詞優先、全大寫短縮寫大小寫相符、沿用上次配對先以現行規則複核。
- news-monitor.yml 補裝 feedparser（搜尋來源要用）。
- gate（scripts/check_seo_docs.py）擋 keywords.json 跟重算不一致、同義詞沒過檢查或有預測病名還沒處理；母目錄 .claude/rebuild_search_index.py 寫完索引會自動補同義詞並重算。
- 量測（2026-12-02 本機：搜尋跑一輪 60 詞＋既有來源）：新聞 144 則、對到 42 則；新聞頁 藥物 105、適應症 22；關鍵字 873 個（有預測藥物 850、有原適應症藥物 77；太寬的詞 10 個）。新聞頁由每小時排程產生，本機產生的頁沒有提交。gate exit 0。
- 異常追蹤（2026-12-03 用戶決定「每個 repo 固定一個 issue」）：news-monitor.yml 最後一步 `scripts/news_health.py`（`if: always()`，不論前面成敗都跑）。異常＝本次有步驟失敗，或某個新聞來源（data/news/*.json 裡有 fetched_at 與筆數的檔，例如 google_rss、google_search、本站 *_news）連續 3 次排程收 0 則或沒更新（google_search 全部查詢失敗也算 0 則；單次 0 則可能剛好沒新聞，不算）。異常時重開本 repo 唯一的 `news-health` issue（標題「新聞排程異常追蹤（自動）」）並留言，同樣的異常不重複留言；恢復時留言並關閉。issue 不另開，歷次重開與留言就是反覆發生的紀錄；各來源連續次數存在 issue 內文的隱藏註解，不寫進 repo。google_search.py 連線失敗或回錯誤頁（feedparser 不丟例外）改算查詢失敗。
- 來源修正（2026-12-03，用戶要求檢查 CH、FR 的 google_rss 0 則與 Tw 的慈濟嘉義來源）：`scripts/process_news.py`（30 站同一份）以前只讀來源檔的 `news` 欄，存在 `articles`／`items`（Ca／Hk／Sg 是 `{"articles": {"all": [...]}}`）的來源（多站的 google_rss.json、Ca／Hk／Sg／Eu／Th 的在地新聞）一直沒被讀到；改由 `source_items()` 轉成統一格式（日期解析不了用來源檔 fetched_at），已是統一格式的不動。`scripts/news_health.py` 來源檔從 repo 移除後不再追蹤。
