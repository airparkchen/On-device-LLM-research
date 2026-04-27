# 論文閱讀報告模板

## 基本資訊

- 論文標題：
- 作者：
- 年份：
- 發表會議 / 來源：
- 論文連結：
- 程式碼 / 專案連結：
- 相關領域：
  - 推論效率優化（Inference Optimization）
  - 模型壓縮（Model Compression）
  - 小模型能力強化（Small Model Amplification）
  - VLM 優化（VLM Optimization）
  - 硬體 / Runtime 優化（Hardware / Runtime Optimization）

## 一句話摘要

用一句話描述這篇論文最核心的貢獻。

## 研究問題

- 這篇論文想解決什麼問題？
- 為什麼這個問題對 on-device LLM / VLM 重要？

## 核心想法

- 主要方法是什麼？
- 它優化的是模型、推論流程，還是整體系統？
- 這個方法屬於模型層、推論層，還是系統層？

## 方法細節

- 目標模型類型：
- 目標硬體 / runtime：
- 使用的優化技術：
- 是否需要訓練：
- 是否需要 calibration data：
- 是否改變模型架構：
- 是否改變 decoding / inference pipeline：

## 實驗設計

- 評估模型：
- 使用 benchmark：
- 硬體環境：
- 比較基準（baselines）：
- 評估指標：
  - 準確率 / benchmark score：
  - 延遲（latency）：
  - 吞吐量（throughput）：
  - 記憶體使用量（memory）：
  - 能耗（energy）：

## 主要結果

- 模型效果影響：
- 效率提升：
- 記憶體降低：
- 主要 trade-off：

## 優點

- 這篇論文做得好的地方是什麼？
- 這個方法為什麼有用？

## 限制

- 這個方法依賴哪些假設？
- 可能在哪些情境下失效？
- 是否容易重現或部署？

## 與本專案的關聯

- 這篇論文如何對應本研究專案？
- 它支援哪一個研究問題？
- 是否能在本地端進行實驗驗證？

## 後續問題

- 接下來需要確認什麼？
- 應該和哪些論文或方法進行比較？

## 標籤

`#llm` `#vlm` `#on-device` `#quantization` `#inference`
