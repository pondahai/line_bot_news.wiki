# 📡 LINE Bot AI 新聞整合系統
> **版本:** `line_bot_news_v5_1`  
> **作者:** steam fun  
> **架構:** Flask + LINE Messaging API + OpenAI Chat API + Selenium + APScheduler  
> **特色:**  
> - 非同步新聞摘要與 LLM 整合  
> - 多用戶訂閱快取  
> - 任務鏈式推播  
> - 上下文對話與自動分段傳訊  

---

## 🧩 系統架構總覽

```
+----------------------+
|  LINE 用戶端         |
|  └── 群組 / 私聊訊息  |
+----------┬-----------+
           │ Webhook (HTTPS)
           ▼
+----------------------+           +--------------------+
| Flask Web Server     |           | OpenAI Chat API    |
|  /webhook            |           | GPT-4o / mini      |
|  /scheduler           |<-------->| Summarization LLM  |
+----------------------+           +--------------------+
           │
           ▼
+---------------------------+
| 新聞擷取模組              |
|  - Google News RSS        |
|  - newspaper3k            |
|  - Selenium Fallback      |
|  - ThreadPoolExecutor     |
+---------------------------+
           │
           ▼
+---------------------------+
| 快取與偏好設定模組        |
|  - user_preferences.json  |
|  - conversation_history.json
|  - news_cache.json        |
+---------------------------+
           │
           ▼
+---------------------------+
| APScheduler 任務鏈排程器  |
|  - 每日09:00,16:00推播   |
|  - 任務鏈串行防爆量       |
+---------------------------+
```

---

## ⚙️ 技術亮點

### 🧠 1. LLM 雙階段摘要流程

**階段一：逐篇摘要**
- Prompt: `PROMPT_FOR_INDIVIDUAL_SUMMARY`
- 每篇新聞（限 8,000 字）生成 ≤150 字摘要。
- 自動清除 `<think>` 標籤。
- 每篇間隔 30 秒以避開速率限制。

**階段二：整合彙總**
- Prompt: `PROMPT_FOR_FINAL_AGGREGATION`
- 將多篇摘要整合為具 Podcast 口吻的 500 字內敘事內容。
- 自動附上每篇新聞標題與 Emoji。

> 模型切換  
> - `gpt-4o-mini` 用於快速摘要。  
> - `gpt-4o` 用於最終整合段落。

---

### 📰 2. 非同步新聞擷取設計

- **來源:** Google News RSS（支援繁體中文）  
- **文字抽取:** `newspaper3k`  
- **動態內容備援:** Selenium Headless Chrome  
- **平行下載:** `ThreadPoolExecutor`  
  - `NEWS_FETCH_MAX_WORKERS` 控制並行數量（預設 4）。  
  - 平均速度提升 3–5 倍。  
- **真實網址解析:** `requests.head(..., allow_redirects=True)` 自動跳轉。  

---

### 💾 3. 快取與持久化機制

| 檔案 | 內容 | 更新頻率 | 保存時間 |
|-------|--------|-------------|------------|
| `user_preferences.json` | 用戶訂閱主題與狀態 | 即時 | 永久 |
| `conversation_history.json` | 對話歷史（50則上限） | 每輪更新 | 可設定 |
| `news_cache.json` | LLM 摘要結果與時間戳 | 生成時寫入 | 8 小時 |

> 若用戶再次查詢相同主題，系統會直接從快取返回，避免重複呼叫 LLM。

---

### 💬 4. LINE Bot 實作細節

- **Webhook:** `/webhook`  
  - 驗證：HMAC-SHA256 + base64  
  - 支援事件：
    - `message`：指令處理 (`/bot ...`)
    - `follow`：自動建立訂閱
    - `unfollow`：停用訂閱  

- **訊息分段機制：**
  - 自動切割訊息至 UTF-16 長度 ≤5000。
  - 確保 Emoji、CJK 字不被截斷。
  - 多段訊息自動加上 `(1/3)` 標示。

- **速率控制：**
  - `LINE_MIN_PUSH_INTERVAL_SEC=1.2`  
  - 若遇 429，系統自動延遲重試一次。

---

### ⏱️ 5. APScheduler 任務鏈推播

- **每日固定排程：**
  - 09:00 → `daily_news_cron_morning`
  - 16:00 → `daily_news_cron_afternoon`
- **任務鏈：**
  - 串行執行多用戶推播，防止 API 過載。
- **啟動行為：**
  - `RUN_JOB_ON_STARTUP=true` 時，啟動後 15 秒自動推播一次。

---

### ⚙️ 6. `.env` 設定範例

```env
# LINE
LINE_CHANNEL_ACCESS_TOKEN=YOUR_LINE_TOKEN
LINE_CHANNEL_SECRET=YOUR_LINE_SECRET
BOT_TRIGGER_WORD=/bot

# OpenAI
OPENAI_API_KEY=sk-xxxxxx
OPENAI_COMPLETION_MODEL=gpt-4o-mini
OPENAI_BASE_URL=https://api.openai.com

# News
NEWS_FETCH_MAX_WORKERS=4
NEWS_SUMMARY_CACHE_SECONDS=28800
DEFAULT_NEWS_KEYWORDS=大型語言模型 OR LLM OR 生成式AI OR OpenAI OR Gemini OR Claude

# Message & Rate
MAX_MESSAGE_LENGTH=5000
LINE_MIN_PUSH_INTERVAL_SEC=1.2

# Debug 控制
SHOW_THINKING_PROCESS=false
ALLOW_REASONING_FALLBACK=false
RUN_JOB_ON_STARTUP=false
```

---

### 🧪 7. 測試與開發模式

#### Flask Web 伺服器模式
```bash
python line_bot_news_v5_1.py
```

#### 測試 OpenAI 通路
```bash
python line_bot_news_v5_1.py --test-openai
```

#### 本地新聞摘要測試
```bash
python line_bot_news_v5_1.py --test-news --keywords "OpenAI OR 生成式AI" --limit 5
```

> 執行後會印出各階段摘要與最終 Podcast 風格彙整。

---

### 🧱 8. 防錯與例外處理

| 模組 | 可能錯誤 | 防呆策略 |
|------|-----------|-----------|
| OpenAI API | Timeout / 429 / 無回應 | Retry + Reasoning Fallback |
| Selenium | Renderer Crash / 驅動不符 | Try-Finally 關閉 driver |
| Feedparser | RSS 錯誤 | `bozo` flag 檢查 |
| LINE Push | 429 / 無回應 | 延遲重試一次 |
| JSON 快取 | 同步寫入衝突 | try-catch + 安全覆寫 |

---

## 🧰 主要依賴套件

| 套件 | 版本建議 | 功能 |
|------|-----------|------|
| Flask | ≥ 2.3 | Webhook 伺服器 |
| requests | ≥ 2.31 | API 呼叫 |
| feedparser | ≥ 6.0 | Google News RSS 解析 |
| newspaper3k | ≥ 0.2 | 新聞文字擷取 |
| selenium | ≥ 4.20 | 動態內容備援 |
| apscheduler | ≥ 3.10 | 任務排程 |
| python-dotenv | ≥ 1.0 | 環境變數管理 |

---

## 🧩 部署建議

- **推薦環境：**  
  Ubuntu 22.04 / WSL2 / Python 3.12 / Chrome 125+

- **部署方式：**  
  - 使用 `ngrok` 或 Nginx Proxy 開放 `/webhook`。  
  - 將 `.env` 加入系統環境或 `.bashrc`。  
  - 以 `systemd`、`pm2`、或 `supervisord` 常駐執行。

- **Headless 環境建議：**  
  若使用 Docker，需安裝字型以避免渲染空白：
  ```bash
  apt install -y fonts-noto-cjk fonts-noto-color-emoji
  ```

- **多行程安全：**  
  建議使用 `filelock` 或 SQLite 以保護 JSON 快取寫入。

---

## 🔮 延伸規劃

| 模組 | 功能構想 |
|------|-----------|
| 🔍 `search_pipeline` | 整合 SearXNG / RSS / 爬蟲模組 |
| 💾 `database_cache` | 以 SQLite 儲存快取資料 |
| 🧠 `prompt_templates` | 可切換不同語氣與領域摘要模板 |
| 📊 `usage_monitor` | 統計 LLM Token 消耗與頻率 |
| 🕓 `job_dashboard` | 任務監控與排程視覺化介面 |

---

## 🧾 License
MIT License © 2025 
