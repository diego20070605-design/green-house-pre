# 🐸 Greenhouse PCB 驗證 — 澤蛙工作包

> 這包資料是你完成 STM32F103C8T6 主控板驗證所需的全部工具。

---

## 📦 這個資料夾有什麼

| 檔案 | 用途 |
|------|------|
| `CLAUDE.md` | AI 助理的角色設定（自動載入，不用動） |
| `pcb-verification-log.md` | 工作日誌，AI 會直接讀寫這個檔案 |
| `任務清單.html` | 所有測試任務，可打勾追蹤進度（用瀏覽器開啟） |
| `上手指南.html` | 每天怎麼工作的完整說明（用瀏覽器開啟） |
| `claude-project-prompt.md` | 如果你用 claude.ai 網頁版，把這個貼進 Project Instructions |

---

## 🚀 用 OpenCode 或 Claude Code（終端機工具）

### 第一次設定（1 分鐘）

1. 把這整個資料夾放到你電腦上，例如：
   ```
   C:\work\greenhouse-pcb\
   ```

2. 安裝 OpenCode：
   ```bash
   npm install -g opencode
   ```
   或是 Claude Code：
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

3. 在終端機進入資料夾：
   ```bash
   cd C:\work\greenhouse-pcb
   ```

4. 啟動：
   ```bash
   opencode
   # 或
   claude
   ```

### ✅ 就這樣！

工具啟動後，`CLAUDE.md` 會自動被載入，AI 就已經知道你在做什麼了。
AI 也可以直接讀寫 `pcb-verification-log.md`，不需要手動複製貼上。

---

## 📋 每天工作流程

```
① 開啟「任務清單.html」（瀏覽器，全程開著追蹤進度）
② 終端機 cd 到這個資料夾 → 執行 opencode 或 claude
③ 告訴 AI：「我開始了，現在是 09:30」
④ 做測試 → 完成後在清單打勾 → 跟 AI 說完成了什麼
⑤ AI 會自動把日誌寫入 pcb-verification-log.md（不用手動存）
⑥ 收工，關掉就好，明天再 opencode 繼續
```

> **重點**：AI 會直接更新 `pcb-verification-log.md`，每天進度自動保存，不需要手動複製。

---

## 🌐 用 claude.ai 網頁版（備用）

如果不想用終端機工具：

1. 前往 [claude.ai](https://claude.ai)
2. 建立 Project「Greenhouse PCB 驗證」
3. 把 `claude-project-prompt.md` 的內容貼進 **Project Instructions**
4. 上傳 `pcb-verification-log.md` 到 **Project Knowledge**
5. 每天在這個 Project 開新對話，說「我開始了」

缺點：每次更新日誌需要手動存檔（請 AI 輸出更新後的 MD，自己複製覆蓋檔案）。

---

## ❓ 有問題？

把問題截圖傳給主管。

---

*Greenhouse PCB Verification Kit · 2026-08-11*
