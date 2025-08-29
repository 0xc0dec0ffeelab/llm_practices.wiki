# 1. 規格

### 🛡 基本層（安全 & 成本控制）

* **PII Redactor**：

  * 自動遮罩 Email、電話、身份證、地址等敏感資訊。
  * 可設定白名單（例：允許公司域名）。
* **Prompt 壓縮器**：

  * 對上下文進行摘要（只保留必要資訊）。
  * 可選：保留關鍵數據（數字、代號、專有名詞）。
* **答案快取器**：

  * KV-based caching，將 `(Prompt Hash → Answer)` 存起來。
  * 支援 TTL（如 24 小時）。

### 🧩 進階層（Anthropic + Fabric 策略）

* **模組化 Prompt 組裝 (Fabric Patterns)**

  * Section 包含：Task Context、Tone、Background、Rules、Examples、History、Current Ask、Reasoning、Format、Prefill。
  * Compiler 自動判斷哪些 section 要裁剪，以節省 token。
* **策略注入 (Anthropic 方法)**

  * Role prompting → 指定 AI 扮演角色。
  * Few-shot → 自動抽取最 relevant 的例子。
  * CoT → 自動加上「逐步推理」指令。
  * XML / 結構化格式 → 保證輸出穩定。
  * Prefill → 自動填入開頭句。

### ⚙️ 運行模式

* **動態組裝**：

  * Compiler 先判斷任務類型 → 選擇對應 Fabric 模板 → 自動組裝最小化 Prompt → 發送到 LLM。
* **可調節策略**：

  * 節省模式：最大化壓縮、少 examples。
  * 精準模式：保留更多 examples & reasoning。



# 2. 技術 (Cloudflare 免費版限定)

* **Cloudflare Workers**

  * 中央代理層，實作 PII Redactor、Prompt Compiler、快取邏輯。
* **Cloudflare KV (Key-Value Storage)**

  * 存答案快取（Prompt Hash → Response）。
  * 存 Prompt 模板庫（Fabric patterns JSON/YAML）。
* **Cloudflare D1 (SQLite 資料庫)** *(可選)*

  * 存更複雜的 prompt 組裝紀錄、效果評估結果。
* **Cloudflare Durable Objects** *(可選)*

  * 存使用者上下文狀態，避免歷史對話被過度展開。
* **Workers AI (免費測試版)**

  * 可以跑 lightweight summarization / embedding → 做 prompt 壓縮。
* **Cloudflare Pages**

  * 提供簡單的管理介面，能測試與管理模板。

---

# 3. 評估效果 

要衡量 Compiler 的效果，可以從 **三個維度**來測試：

### (A) Token 節省率

* **方法**：統計「原始輸入 token 數量」 vs 「Compiler 處理後 token 數量」。
* **指標**：平均節省率（%），例如 ≥30% 才算達標。

### (B) 成本與延遲

* **方法**：比較每次請求的 **平均 API 成本** & **延遲**。
* **指標**：

  * 成本下降 ≥20%
  * 延遲下降 ≥15%（快取命中時）

### (C) 輸出品質 (Precision / Consistency)

* **方法**：

  * BLEU / ROUGE / cosine similarity，對比「原始 LLM 回答」 vs 「Compiler 模式回答」。
  * 人工評估（標準：正確性、完整性、格式一致性）。
* **指標**：

  * 準確度下降 ≤5%（不因壓縮而嚴重犧牲質量）。
  * 格式遵守率 ≥90%（Format 模組有效）。

### (D) 快取命中率

* **方法**：統計多少請求直接由快取回應。
* **指標**：命中率 ≥20% 即可顯著省錢。

---

# 🎯 小結

* **規格**：包含安全 (PII)、壓縮、省錢 (快取)，並結合 Anthropic + Fabric 策略做模組化。
* **技術**：全靠 Cloudflare 免費方案 (Workers, KV, D1, Durable Objects, Workers AI, Pages)。
* **評估**：用 Token 節省率、成本/延遲、品質、快取命中率來量化效果。


