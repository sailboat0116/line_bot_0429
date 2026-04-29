# W11 作業：股票 LINE Bot

> **繳交方式**：將你的 GitHub repo 網址貼到作業繳交區
> **作業性質**：個人作業

---

## 作業目標

利用上週設計的 Skill，開發一個股票相關的 LINE Bot。
重點不是功能多寡，而是你設計的 **Skill 品質**——Skill 寫得越具體，AI 產出的程式碼就越接近可以直接執行。

---

## 功能要求（擇一實作）

| 功能 | 說明 |
| --- | --- |
| AI 分析股票 | 使用者說股票名稱，Gemini 給出分析 |
| 追蹤清單 | 儲存使用者的自選股清單到 SQLite |
| 查詢即時價格 | 整合 yfinance 或 twstock 取得股價 |

> 本專案實作了 **AI 分析股票** 與 **查詢即時價格** 的雙重功能，整合 `yfinance` 抓取股價並由 `Gemini` (google-genai) 進行分析。

---

## 繳交項目

你的 GitHub repo 需要包含：

| 項目 | 說明 |
| --- | --- |
| `app.py` | LINE Webhook + Gemini + SQLite 後端 |
| `requirements.txt` | 所有套件 |
| `.env.example` | 環境變數範本（不含真實 token） |
| `.agents/skills/` | 至少包含 `/linebot-implement` Skill |
| `README.md` | 本檔案（含心得報告） |
| `screenshots/result.png` | LINE Bot 對話截圖（至少一輪完整對話） |

---

## 專案結構

```
your-repo/
├── .agents/
│   └── skills/
│       ├── prd/SKILL.md
│       ├── linebot-implement/SKILL.md
│       └── commit/SKILL.md
├── docs/
│   └── PRD.md
├── screenshots/
│   └── result.png
├── app.py
├── database.py             ← SQLite 記錄對話
├── stock_ai_service.py     ← yfinance 與 Gemini 邏輯
├── requirements.txt
├── .env.example
└── README.md
```

> `.env` 和 `interactions.db` 不要 commit（已加入 `.gitignore`）

---

## 系統截圖

下方為股票 LINE Bot 的實際運行對話截圖：

- **LINE Bot 對話實測**
  <br>![LINE Bot 對話實測](screenshots/result.png)

---

## 啟動方式

```bash
# 1. 建立虛擬環境
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 2. 安裝套件
pip install -r requirements.txt

# 3. 設定環境變數
cp .env.example .env
# 編輯 .env，填入三個 token: LINE_CHANNEL_SECRET, LINE_CHANNEL_ACCESS_TOKEN, GEMINI_API_KEY

# 4. 啟動 FastAPI
uvicorn app:app --reload
# 或直接執行 python app.py

# 5. 另開終端機啟動 ngrok
ngrok http 8000
# 複製 https 網址，填入 LINE Developers Console 的 Webhook URL（加上 /callback）
# 點「Verify」確認連線正常後，掃 QR Code 加好友開始測試
```

---

## 心得報告

**姓名**：薛帆凱
**學號**：D1150313

**Q1. 你在 `/linebot-implement` Skill 的「注意事項」寫了哪些規則？為什麼這樣寫？**

> 規定必須使用 `yfinance` 抓取股價並使用最新的 `google-genai` 套件進行 Gemini 分析。此外，要求實作 SQLite 來記錄 userId，因為這樣才能確保產生出來的程式碼完全符合本次作業的規定，且能提供穩定的即時股價分析功能。

---

**Q2. 你的 Skill 第一次執行後，AI 產出的程式直接能跑嗎？需要修改哪些地方？修改後有沒有更新 Skill？**

> 第一次產出的程式大致上能跑，但在環境變數以及 LINE Webhook URL 的設定上卡關了一下（例如沒開 Use webhook 開關、Token 填寫錯誤）。還有原本舊版的 `google.generativeai` 套件已經停用，後來手動改成使用最新的 `google-genai` 與 `gemini-2.5-flash-lite` 模型才解決了 404 及 503 的大塞車錯誤。

---

**Q3. 你遇到什麼問題是 AI 沒辦法自己解決、需要你介入處理的？**

> LINE Developer Console 上的設定（像是打開 Webhook 開關、複製長效型的 Channel Access Token 等）必須要親自登入 LINE 的後台去操作與核對。此外，當 Gemini 發生伺服器過載 (503) 或找不到模型 (404) 時，也需要我親自進到 `stock_ai_service.py` 修改模型名稱。

---

**Q4. 如果你要把這個 LINE Bot 讓朋友使用，你還需要做什麼？**

> 1. 需要把程式部署到 24 小時運作的雲端伺服器（例如 Render 或 Zeabur），目前只能在自己的電腦用 ngrok 開啟，電腦關機就沒了。
> 2. 要把 SQLite 資料庫換成更穩定的雲端關聯式資料庫（如 PostgreSQL），否則雲端伺服器重新部署後對話資料可能會遺失。
> 3. 可以增加更多防呆機制與介面優化（例如選單功能），讓朋友更容易操作。
