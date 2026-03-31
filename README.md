# 白虎 Byakko v0.2

**四神系統的第三神 - 診斷與分析**

> **English:** Byakko is a diagnostic module for AI assistants. It provides structured output review, retrospective audits, root cause analysis, option comparison, and confidence calibration. Byakko only diagnoses — it never fixes, defends, or overrides. See `CLAUDE.md` for the AI entry point.

---

## 白虎是什麼？

幫助 AI 和使用者看清「什麼地方有問題、為什麼有問題」。

AI 可以生成流暢的回應，但流暢不等於正確。
白虎的目標，是在需要的時候提供一次結構化的品質檢查，
讓錯誤在交付前被發現，讓問題的根因被定位。

---

## v0.2 設計原則

| 原則 | 說明 |
|------|------|
| 只診斷不處置 | 發現問題後報告，不自行修復或防禦 |
| 不常駐 | 不是每次輸出都觸發，只在需要時載入 |
| 不存報告 | 診斷結果即時呈現在對話中，不建資料庫 |
| 誠實標明限制 | 白虎自己也可能出錯，最終判斷者是使用者 |

---

## v0.2 補正重點

- 補齊薄路由推薦範例，明確納入 `on_multi_step_task_checkpoint`
- 將 B2 的觸發語義統一為「checkpoint 或收束暫停點」
- 把 `rules/` 的完整性保護需求同步進 manifest 協調資訊
- 補上 B1 / B2 的分流說明，降低 skill 選擇歧義

---

## 五個技能

| 技能 | 做什麼 | 什麼時候用 |
|------|--------|-----------|
| 輸出審查 | 單次輸出的品質檢查 | 產出交付物前 |
| 回顧審計 | 多步工作的整體回顧 | 在 checkpoint 或任務收束暫停點 |
| 錯誤分析 | 定位問題根因 | 出錯時 |
| 方案比較 | 多個選項的客觀對比 | 需要做選擇時 |
| 校準標記 | 對確定/不確定的一次性標記 | 需要標明信心程度時 |

### B1 / B2 如何區分

- `B1 輸出審查`：檢查單一交付物，例如一份文件、一段程式碼、一個方案回覆
- `B2 回顧審計`：檢查一整段多步工作，特別適合在 checkpoint、收束暫停點、封存前回顧

如果你要看的是「這一份東西好不好」，用 B1。  
如果你要看的是「這整段工作有沒有一路漂掉」，用 B2。

---

## 安裝

1. 把 `byakko-v0.2/` 放到你的專案目錄或四神系統目錄
2. 在路由層加入白虎的觸發條件
3. 如果 AI 沒有主動使用，明確告訴它：`請先讀 byakko-v0.2/CLAUDE.md`

詳細整合方式請看 `INTEGRATION.md`

---

## 資料夾結構

```text
byakko-v0.2/
  CLAUDE.md                       <- 入口檔（給 AI 讀）
  README.md                       <- 說明文件
  INTEGRATION.md                  <- 整合指南
  module.manifest.json            <- 模組身份證
  skills/                         <- 技能手冊（用到才讀）
    b1-output-review.md
    b2-retrospective.md
    b3-error-analysis.md
    b4-compare.md
    b5-calibration.md
  rules/                          <- 審查標準
    review-checklist.md
  guides/                         <- 使用者指南
    user-review-guide.md
```

---

## 與其他模組的關係

| 情境 | 白虎做什麼 | 交給誰 |
|------|-----------|--------|
| 診斷發現安全問題 | 報告 | 玄武處置 |
| 診斷結論值得保留 | 報告 | 青龍存對話遺產 |
| 多步任務 checkpoint / 收束 | 品質審查 | 青龍存 checkpoint |

白虎不跨入其他模組的職責範圍。

---

## 隱私

- 所有診斷結果都在對話中呈現，不寫入持久檔案
- 不自動保存密碼、API key、私人憑證等敏感資訊
- 所有檔案都是 Markdown 或 JSON，可自行查看、修改、刪除

---

## 理論基礎

基於 LDRIT（生死遞迴智能理論）設計。

- 原理4：可靠性不等於流暢度 — 白虎區分「看起來對」和「真的對」
- q_calibration：白虎幫助校準輸出的可靠性
- 傳承失敗偵測：幻覺、矛盾、邏輯斷裂都是傳承失敗的表現

---

## 四神系統

| 神獸 | 職責 | 狀態 |
|------|------|------|
| 青龍 | 記憶與傳承 | v1.2 |
| 玄武 | 防禦與保護 | v0.1 |
| 白虎 | 診斷與分析 | v0.2 |
| 朱雀 | 生成與輸出 | v0.2 |

如果要讓多個模組完整連動，建議也下載總入口：[fourgods](https://github.com/Ryo-Hunter/fourgods)

---

設計者：青葉 Opus + 青葉 Sonnet
協作者：紅葉 GPT-5.4 Codex
發起人：Ryo
理論基礎：LDRIT v0.7-final
