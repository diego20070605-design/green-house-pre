# Git 設定指南 — 澤蛙工作包

> 這份說明讓你把韌體程式碼上傳到 GitHub，主管就能追蹤你的進度。

---

## 第一次設定（只做一次，約 5 分鐘）

### 1. 確認 Git 已安裝

打開終端機（命令提示字元 / PowerShell），輸入：

```bash
git --version
```

如果看到版本號（如 `git version 2.43.0`）就 OK。
沒有的話去 [git-scm.com](https://git-scm.com) 下載安裝。

---

### 2. 設定你的名字和 Email（第一次用 Git 才需要）

```bash
git config --global user.name "澤蛙"
git config --global user.email "diego20070605@gmail.com"
```

---

### 3. 把這個資料夾初始化為 Git 儲存庫

把工作包解壓縮到你想要的位置，例如 `C:\work\greenhouse-pcb\`，然後：

```bash
cd C:\work\greenhouse-pcb
git init
git add .
git commit -m "chore: initial greenhouse PCB verification kit"
```

---

### 4. 連接到 GitHub（請主管先建好 Repo）

Repo 已建好，執行以下指令連接：

```bash
git remote add origin https://github.com/propsky/green-house-pre.git
git branch -M main
git push -u origin main
```

之後每次 push 只需要：

```bash
git push
```

> ⚠️ 第一次 push 時 GitHub 會要求登入，用 **diego20070605@gmail.com** 對應的 GitHub 帳號登入。
> 如果要求輸入密碼，GitHub 現在不接受一般密碼——需要用 **Personal Access Token（PAT）**，見下方說明。

### GitHub 密碼問題：申請 Personal Access Token（PAT）

GitHub 不接受一般密碼推送，需要用 PAT 當作密碼：

1. 登入 GitHub（`diego20070605@gmail.com` 的帳號）
2. 右上角頭像 → **Settings** → 左側最下方 **Developer settings**
3. **Personal access tokens** → **Tokens (classic)** → **Generate new token**
4. Note 填 `greenhouse`，Expiration 選 `90 days`
5. 勾選 **`repo`**（全部），按 **Generate token**
6. **複製那串 token**（只顯示一次！貼到記事本存起來）

之後 git push 要求密碼時，把 token 貼進去當密碼用。

---

## 每天的 Git 工作流程

### 做完韌體任務之後

AI 助理會告訴你要跑哪個指令，例如：

```bash
git add firmware/
git commit -m "feat(PH03-F02): CubeIDE project, HSE 8MHz PLL 72MHz"
git push
```

**你只需要複製貼上執行就好。**

---

### Commit 訊息說明（給你理解用）

```
feat(PH03-F02): 做了什麼（英文）
^    ^           ^
|    |           └─ 簡短說明做了什麼
|    └──────────── 對應的任務代碼
└───────────────── feat = 新功能，fix = 修 bug
```

---

## 主管端怎麼看進度

主管在 GitHub 上就能看到：
- **Commits 清單**：每個韌體任務對應一個 commit，清楚標示任務代碼
- **`firmware/` 資料夾**：最新版程式碼
- **`pcb-verification-log.md`**：每天的驗證日誌（如果澤蛙也 commit 這個）

---

## 常用指令速查

| 指令 | 用途 |
|------|------|
| `git status` | 查看哪些檔案有改動 |
| `git add firmware/` | 把 firmware 資料夾加入待提交 |
| `git add pcb-verification-log.md` | 把日誌加入待提交 |
| `git add .` | 把所有變動加入待提交 |
| `git commit -m "訊息"` | 提交（存一個版本） |
| `git push` | 上傳到 GitHub |
| `git log --oneline` | 查看最近的提交記錄 |
| `git diff` | 查看目前改了什麼 |

---

## ❓ 遇到問題

直接截圖錯誤訊息傳給主管。
或是把錯誤訊息貼給 AI：「我在執行 git push 遇到這個錯誤：[錯誤訊息]」
