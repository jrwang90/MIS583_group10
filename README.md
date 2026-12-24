# 基於注意力與門控融合機制之社群媒體熱門程度預測
sutdent:M144020051 Wang Chih-Chieh · B124011015 Tseng Guan-Yao
Social Media Popularity Prediction Using Attention-Gated Fusion

## 1. 專案簡介（Project Overview）

本專案運用深度學習技術，結合社群媒體貼文的文字內容與使用者資訊，進行貼文熱門程度預測。透過比較不同的特徵融合策略，探討注意力機制（Attention Mechanism）與門控機制（Gating Mechanism）對模型預測效能的影響，並進一步分析模型的可解釋性。

## 2. 研究目的（Research Objectives）

- 建立結合文字特徵與使用者特徵的熱門程度預測模型。
- 比較不同特徵融合方法的預測效能。
- 探討注意力與門控機制結合後，是否能提升預測準確性。
- 分析門控機制對文字特徵的篩選與抑制效果。
- 透過模型可解釋性分析，了解特徵對熱門程度預測的影響。

## 3. 資料集介紹（Dataset）

本研究使用 Social Media Prediction Dataset（SMPD-Image），由 SMP Challenge Organization 提供。

經資料前處理後，共包含 305,613 筆資料，並以使用者為單位進行資料切分，避免同一使用者同時出現在不同資料集中。

### 資料來源

https://smp-challenge.com/download_image.html

### 資料檔案

| 檔案名稱 | 資料內容 |
|---|---|
| train_category.json | 貼文類別、子類別及概念 |
| train_temporalspatial_information.json | 貼文發布時間及地理資訊 |
| train_text.json | 貼文標題及標籤 |
| train_user_data.json | 使用者基本資訊及相關特徵 |

### 資料集切分

| 資料集 | 比例 |
|---|---:|
| Training Set | 70% |
| Validation Set | 15% |
| Test Set | 15% |

本研究主要使用文字特徵及使用者特徵，不納入影像特徵，並以 Popularity Score 作為預測目標。

## 4. 深度學習模型架構（Model Architecture）

本研究建立四種深度學習模型，並在相同資料切分與訓練條件下進行比較。

| 模型 | 說明 |
|---|---|
| Feature Concatenation | 直接串接文字與使用者特徵 |
| Attention Fusion | 透過注意力機制分配不同模態的權重 |
| Gated Fusion | 透過門控機制控制特徵的保留與抑制 |
| Attention-Gated Fusion | 結合注意力與門控機制，為本研究提出的模型 |

### 模型處理流程

1. 原始資料讀取與整合
2. 資料清理與缺失值處理
3. 探索性資料分析（EDA）
4. 特徵選擇
5. TF-IDF 文字特徵轉換
6. Truncated SVD 降維
7. 深度學習模型訓練
8. 模型效能評估
9. 模型可解釋性分析

### Attention-Gated Fusion

本研究提出的模型結合注意力機制與門控機制。注意力機制負責調整不同模態的相對重要性，門控機制則負責控制各模態內部特徵的保留程度，最後將融合後的特徵輸入多層感知器（MLP），預測貼文熱門程度。

## 5. 實驗結果（Experimental Results）

本研究採用以下三項指標評估模型效能：

| 評估指標 | 說明 | 評估方向 |
|---|---|---|
| MAE | 平均絕對誤差 | 越低越好 |
| MSE | 平均平方誤差 | 越低越好 |
| SRCC | Spearman 等級相關係數 | 越高越好 |

透過比較四種模型在測試資料集上的表現，評估不同特徵融合策略對熱門程度預測的影響。

此外，本研究透過 Gate Bypass、特徵活化分析及文字擾動實驗，探討門控機制對模型預測結果的影響。

完整模型訓練紀錄、實驗結果及視覺化分析請參閱專案中的 Jupyter Notebook。

## 6. 程式執行方式（How to Run）

### 執行環境

- Python
- Google Colab
- Jupyter Notebook
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- SciPy
- Matplotlib
- Seaborn

### 執行步驟

1. 下載本 GitHub Repository。
2. 將資料集壓縮檔下載並解壓縮。
3. 使用 Google Colab 開啟專案中的 .ipynb 檔案。
4. 上傳解壓縮後的原始資料集。
5. 依序執行 Notebook 中的程式區塊。
6. 查看模型訓練結果、效能比較及可解釋性分析。

## 7. 資料解壓縮與合併方式（Data Extraction）

由於 GitHub 網頁上傳具有單一檔案大小限制，因此本專案將原始資料集進行無損壓縮，並將較大的使用者資料拆分為四個壓縮檔。

### 壓縮檔案清單

- train_category.zip
- train_temporalspatial_information.zip
- train_text.zip
- train_user_data_fixed_part01.zip
- train_user_data_fixed_part02.zip
- train_user_data_fixed_part03.zip
- train_user_data_fixed_part04.zip

所有 ZIP 壓縮檔皆可獨立解壓縮，且單一壓縮檔大小皆低於 25 MB。

前三個壓縮檔可直接解壓縮。使用者資料則需下載全部四個壓縮檔，解壓縮並依序合併，還原為完整的 train_user_data.json 後，才能執行原始程式。

資料壓縮過程未刪除原始資料。

---

本專案為深度學習課程期末研究專案，主要用於學術研究與教學用途。
