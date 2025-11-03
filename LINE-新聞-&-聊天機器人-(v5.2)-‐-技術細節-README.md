
# Technical README for `line_bot_v5_2.py`

## 1. 總覽 (Overview)

`line_bot_v5_2.py` 是一個整合了新聞抓取、大型語言模型 (LLM) 摘要、以及 LINE Bot 互動功能的全功能 Python 應用程式。此版本的核心亮點是將新聞抓取流程從過去的平行處理重構為循序執行，並引入「工作範疇 (Scope of Work)」的 Selenium 實例管理模式，旨在提升資源使用效率和系統穩定性。

本應用程式透過 Flask 框架提供 Webhook 端點以接收 LINE 平台事件，並使用 APScheduler 執行定時任務（如每日新聞推播）。

## 2. 核心功能 (Core Features)

- **LINE Bot 互動**：
  - 響應關鍵字 `/bot` 觸發。
  - 支援指令解析，如 `新聞`、`訂閱`、`取消訂閱`、`查看訂閱` 等。
  - 處理一般性對話，並記錄上下文歷史。
  - 自動處理加好友 (follow) 與封鎖 (unfollow) 事件。

- **動態新聞抓取與解析**：
  - 從 Google News RSS Feed 獲取新聞列表。
  - 使用 `newspaper3k` 進行初步文章內容提取。
  - **智慧備援機制**：當 `newspaper3k` 提取內容過短時，自動啟用 Selenium 進行動態頁面渲染與內容抓取。

- **兩階段式 LLM 摘要引擎**：
  1.  **第一階段 (個別摘要)**：將每篇抓取到的新聞文章，透過 LLM 濃縮成一段精簡、客觀的摘要。
  2.  **第二階段 (彙總生成)**：將所有個別摘要彙整後，交由另一個風格化的 LLM Prompt，生成一篇連貫、帶有主持人風格的談話性內容。

- **排程與即時任務**：
  - **排程推播**：透過 `APScheduler` 設定每日定時向所有訂閱用戶推送新聞摘要。
  - **即時請求**：用戶可隨時透過指令立即觸發一次性的新聞摘要生成。

- **持久化與快取**：
  - **使用者偏好** (`user_preferences.json`)：儲存用戶的訂閱狀態與自訂關鍵字。
  - **對話歷史** (`conversation_history.json`)：儲存每個對話情境 (context) 的上下文。
  - **新聞快取** (`news_cache.json`)：快取已生成的新聞摘要，在有效時間內重複請求相同主題時可直接返回結果，減少 API 呼叫與運算成本。
  - **使用者資料快取** (In-memory)：暫存用戶的 LINE Display Name，減少 API 請求次數。

## 3. 系統架構 (System Architecture)

### 3.1. 新聞抓取流程 (v5.2 重構)

此版本最大的架構改進在於新聞抓取模組 `fetch_and_parse_articles`。

**舊版 (v5 之前，推測)**：可能為每篇文章啟動一個獨立的處理程序或執行緒，每個程序都包含一個全新的 Selenium 瀏覽器實例。這種方式雖然可以平行處理，但會瞬間產生大量瀏覽器進程，造成 CPU 和記憶體的巨大開銷，且容易被網站偵測為爬蟲。

**新版 (v5.2)**：採用循序執行的「工作範疇」模式。
1.  **單一實例啟動**：在一次完整的新聞抓取任務（例如一次 `/bot 新聞` 指令或一次排程推播）開始時，僅啟動 **一個** Selenium `webdriver` 實例。
2.  **實例重複使用**：在 `with webdriver.Chrome(...) as driver:` 的區塊內，所有需要 Selenium 備援的文章都會 **重複使用** 這同一個 `driver` 實例來訪問頁面。
3.  **自動關閉**：當所有文章處理完畢或發生錯誤跳出 `with` 區塊時，`driver` 實例會被自動、可靠地關閉。

**優點**：
- **資源高效**：極大地減少了反覆啟動和關閉瀏覽器的系統開銷。
- **負載平滑**：避免了瞬間產生大量進程導致的系統負載尖峰。
- **提升穩定性**：降低了因資源耗盡或進程管理問題導致的錯誤。

### 3.2. LLM 互動與摘要流程



1.  **觸發**：由用戶指令或排程器觸發 `summarize_news_flow`。
2.  **第一階段 (Map)**：並行或循序地將 `N` 篇文章分別發送給 LLM，使用 `PROMPT_FOR_INDIVIDUAL_SUMMARY`，產出 `N` 個獨立短摘要。
3.  **第二階段 (Reduce)**：將 `N` 個短摘要合併成一個大的 Prompt，發送給 LLM，使用 `PROMPT_FOR_FINAL_AGGREGATION`，產出最終的整合播報稿。
4.  **回應處理**：`handle_llm_response_with_think` 函式負責解析 LLM 可能包含的 `<think>` 標籤，將思考過程與正式回答分離。

### 3.3. 任務調度與執行緒管理

- **即時新聞請求**：為避免 LINE Webhook 30 秒超時限制，`handle_text_message_event` 在收到新聞請求後，會將耗時的 `generate_and_push_news_for_user` 任務提交到 `ThreadPoolExecutor` 背景執行緒中，並立即回覆一則「處理中」的訊息給用戶。
- **排程新聞推播**：`daily_news_push_job` 是一個「任務鏈啟動器」。它只負責啟動 **第一個** 用戶的新聞生成任務。每個任務完成後，會在其 `finally` 區塊中註冊 **下一個** 用戶的任務。這種鏈式調度確保了在任何時間點，系統中只有一個耗資源的排程新聞任務在執行，避免了多用戶同時推播造成的系統崩潰。

## 4. 環境設定與部署 (Setup and Deployment)

### 4.1. 前置需求

- Python 3.8+
- Google Chrome 瀏覽器
- 對應版本的 ChromeDriver
- 一個用於接收 Webhook 的公開網址 (可使用 ngrok)。

### 4.2. 安裝依賴

根據 `import` 語句，建立 `requirements.txt` 檔案：

```txt
# requirements.txt
requests
flask
python-dotenv
apscheduler
feedparser
newspaper3k
selenium
```

執行安裝：
```bash
pip install -r requirements.txt
```

### 4.3. 環境變數設定

在專案根目錄建立 `.env` 檔案，並填入以下變數：

```dotenv
# --- LINE Bot ---
LINE_CHANNEL_ACCESS_TOKEN="YOUR_LINE_CHANNEL_ACCESS_TOKEN"
LINE_CHANNEL_SECRET="YOUR_LINE_CHANNEL_SECRET"
BOT_TRIGGER_WORD="/bot"

# --- OpenAI / LLM Provider ---
OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
OPENAI_BASE_URL="https://api.openai.com" # Or your proxy URL
OPENAI_COMPLETION_MODEL="gpt-4o-mini" # Model for most tasks
# OPENAI_SUMMARY_MODEL="gpt-4o" # Optional: Use a more powerful model for final aggregation

# --- Selenium & Scraping ---
SELENIUM_HEADLESS="true" # Set to "false" to see the browser UI during development
NEWS_FETCH_TARGET_COUNT=6
NEWS_FETCH_DAYS_LIMIT=3 # Filter news within the last 3 days

# --- Bot Behavior & Debugging ---
TARGET_USER_ID_FOR_TESTING="" # Optional: Specify a user ID for testing scheduled pushes
RUN_JOB_ON_STARTUP="false" # Set to "true" to run a push job 15s after startup
SHOW_THINKING_PROCESS="false" # Set to "true" to show LLM's <think> process to user
```

### 4.4. 啟動應用

- **生產模式 (Flask Server)**：
  ```bash
  python line_bot_v5_2.py
  ```

- **開發測試模式**：
  - **測試 OpenAI API 連線**：
    ```bash
    python line_bot_v5_2.py --test-openai
    ```
  - **測試完整新聞抓取與摘要流程**：
    ```bash
    # 使用預設關鍵字
    python line_bot_v5_2.py --test-news

    # 使用自訂關鍵字和文章數量限制
    python line_bot_v5_2.py --test-news --keywords "人工智慧" --limit 3
    ```

## 5. 程式碼結構與關鍵函式

- `fetch_and_parse_articles()`: 核心新聞抓取函式，實現了 v5.2 的循序處理邏輯。
- `_get_page_html_with_driver()`: Selenium 互動的核心輔助函式，負責使用 **已存在的** driver 實例抓取頁面。
- `summarize_news_flow()`: 實現兩階段摘要流程的業務邏輯。
- `call_openai_api()`: 封裝了對 LLM API 的呼叫，包含錯誤處理。
- `_extract_assistant_text_from_response()`: 穩健地從多種可能的 LLM 回應格式中提取最終文本。
- `handle_text_message_event()`: Webhook 的主要訊息處理函式，解析指令並分派任務。
- `generate_and_push_news_for_user()`: 整合新聞抓取、摘要、快取管理和訊息推送的完整流程。
- `daily_news_push_job()`: 排程任務的入口點，實現了鏈式調度。

## 6. 未來可改進方向 (Potential Improvements)

- **資料庫替換 JSON**：將 `user_preferences.json`, `conversation_history.json` 和 `news_cache.json` 替換為更穩健的資料庫系統，如 SQLite (輕量級) 或 PostgreSQL (生產級)，以提高讀寫效能和資料一致性。
- **引入非同步框架**：將 Flask 替換為非同步框架 (如 FastAPI)，並將 `requests` 替換為 `httpx`，可以進一步提高 I/O 密集型操作的吞吐量。
- **任務隊列系統**：對於更複雜的系統，可以引入 Celery 和 Redis/RabbitMQ 來管理背景任務，取代目前的 `ThreadPoolExecutor` 和鏈式調度，提供更好的任務監控、重試機制和擴展性。
- **單元與整合測試**：為關鍵模組（如新聞抓取、摘要流程、指令解析）編寫測試案例，確保程式碼品質和未來重構的安全性。