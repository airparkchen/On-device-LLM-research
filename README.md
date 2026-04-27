# On-device-LLM-research

# LLM / VLM 本地端輕量化與效能優化研究專案

## 一、專案背景

隨著大型語言模型（LLM）與視覺語言模型（VLM）的快速發展，其應用逐漸從雲端延伸至本地端（如個人電腦、行動裝置、嵌入式設備）。然而，這類模型普遍面臨以下問題：

* 模型參數龐大（數十億至數百億）
* 推論延遲高（latency）
* 記憶體需求高（VRAM / RAM）
* 計算資源受限（edge / on-device）

因此，如何在有限硬體資源下，維持模型效果並提升推論效率，成為關鍵研究議題。

---

## 二、研究目標

本專案的核心目標為：

> 在本地端硬體限制下，透過模型壓縮、推論優化與系統設計，提升 LLM / VLM 的整體效能與實用性。

具體而言，本研究關注以下三大方向：

---

### 1. 推論效率優化（Inference Optimization）

* 降低推論延遲（latency）
* 提升 token 生成速度（throughput）
* 降低記憶體與頻寬使用
* 在效能提升的同時維持模型品質

---

### 2. 大模型輕量化（Model Compression）

* 降低模型參數量與記憶體需求
* 在 benchmark 表現（如 MMLU、GSM8K、VQAv2）不顯著下降的前提下進行壓縮
* 探討不同壓縮技術的效果與限制

---

### 3. 小模型能力強化（Capability Amplification）

* 提升小型模型（如 7B 等級）的推理能力
* 縮小與大型模型（如 13B / 70B）的性能差距
* 探索 agent 架構、prompt engineering 等系統層方法

---

## 三、研究範疇與方法

本專案將「輕量化」定義為系統層級的整體優化，而非僅限於模型本身壓縮，涵蓋以下三大類技術：

---

### A. 效率優化（Efficiency）

* Attention 優化（如 FlashAttention）
* KV Cache 優化（壓縮 / 量化 / eviction）
* 推論策略（Speculative Decoding 等）

---

### B. 模型壓縮（Compression）

* 量化（Quantization，如 GPTQ / AWQ / INT4）
* 低秩方法（LoRA / QLoRA）
* 知識蒸餾（Distillation）
* 剪枝（Pruning）

---

### C. 能力放大（System-level Optimization）

* 結構化 Prompt（Structured Prompting）
* Agent 架構（如 OpenClaw 類方法）
* Tool Use / RAG / Self-reflection

---

## 四、研究問題（Research Questions）

本專案將聚焦於以下核心問題：

1. 在本地端限制下，如何在效能與效果之間取得最佳平衡？
2. 量化與推論優化技術在實際部署中的效果差異為何？
3. 小模型是否能透過 agent / prompt 設計逼近大型模型？
4. 系統層優化是否能作為模型輕量化的替代方案？

---

## 五、實驗與評估方式

### 評估指標

---

### 實驗設計（初步）

---

## 六、研究 Roadmap


## 七、預期成果

* 建立一套 LLM / VLM 本地端優化的分析框架
* 產出 efficiency vs quality 的實驗結果
* 評估不同技術（quantization / agent / decoding）之效果
* 找出可行的研究方向或優化策略

---

## 八、未來發展方向

* Edge AI / on-device AI 應用落地
* 小模型 + agent 系統設計
* 多模態模型（VLM）輕量化
* 結合硬體（GPU / NPU）之最佳化策略

---

## 九、專案定位

本專案定位為：

> 結合理論研究與工程實作，探索 LLM / VLM 在本地端部署的最佳化方法。

目標不僅在於理解既有技術，更在於找出可進一步優化的研究方向與實作策略。

---

## 十、專案資料夾規劃

```text
reference/
  papers/        # 論文 PDF、官方連結或來源資料
  bib/           # BibTeX、引用資料與文獻 metadata
  reading-list/  # 候選論文清單，可依主題分類

reports/
  papers/        # 已深度閱讀的單篇論文分析筆記
  surveys/       # 跨論文主題整理與技術比較
  templates/     # 論文閱讀報告模板
```

本專案採用「先蒐集 reference，再產出 report」的工作流。`reference/` 用於保存尚未完整閱讀或仍在篩選階段的論文資料；`reports/` 則用於存放已閱讀後的理解、分析、優缺點、實驗整理與後續研究問題。
