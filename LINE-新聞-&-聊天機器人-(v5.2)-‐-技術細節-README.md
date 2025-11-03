
# Technical README for `line_bot_v5_2.py` (Time-Aware Edition)

## 1. 總覽 (Overview)

`line_bot_v5_2.py` 是一個整合了新聞抓取、大型語言模型 (LLM) 摘要、以及 LINE Bot 互動功能的全功能 Python 應用程式。此版本的核心亮點是採用循序執行的「工作範疇」Selenium 實例管理模式，以提升資源使用效率和系統穩定性。

本應用程式透過 Flask 框架提供 Webhook 端點以接收 LINE 平台事件，並使用 APScheduler 執行定時任務（如每日新聞推播）。

### 1.1. 版本亮點 (What's New)

此版本在原 v5.2 的基礎上，引入了**時效性感知 (Time-Aware)** 的摘要能力：
- **日期資訊傳遞**：在新聞抓取階段獲取的 `publish_date` 會被完整傳遞到最終的摘要生成階段。
- **智慧化 Prompt**：最終的彙總 Prompt (`PROMPT_FOR_FINAL_AGGREGATION`) 經過優化，會明確引導 LLM 利用新聞的發布日期，生成如「昨天」、「本週稍早」等更具人性化和時效性的播報內容，顯著提升了摘要的品質與上下文脈絡感。

## 2. 核心功能 (Core Features)

- **LINE Bot 互動**：
  - 響應關鍵字 `/bot` 觸發。
  - 支援指令解析，如 `新聞`、`訂閱`、`取消訂閱`、`查看訂閱` 等。
  - 處理一般性對話，並記錄上下文歷史。
  - 自動處理加好友 (follow) 與封鎖 (unfollow) 事件。

- **動態新聞抓取與解析**：
  - 從 Google News RSS Feed 獲取新聞列表。
  - 使用 `newspaper3k` 進行初步文章內容提取，並從中解析**發布日期**。
  - **智慧備援機制**：當 `newspaper3k` 提取內容過短時，自動啟用 Selenium 進行動態頁面渲染與內容抓取。
  - **時效性過濾**：在抓取後，會根據 `publish_date` 過濾掉過舊的新聞，並按日期由新到舊排序。

- **兩階段式 LLM 摘要引擎 (含時效性感知)**：
  1.  **第一階段 (個別摘要)**：將每篇抓取到的新聞文章，透過 LLM 濃縮成一段精簡、客觀的摘要。
  2.  **第二階段 (彙總生成)**：將所有個別摘要與其**發布日期**彙整後，交由一個風格化的 LLM Prompt，生成一篇連貫、帶有主持人風格與**時效感**的談話性內容。

- **排程與即時任務**：
  - **排程推播**：透過 `APScheduler` 設定每日定時向所有訂閱用戶推送新聞摘要。
  - **即時請求**：用戶可隨時透過指令立即觸發一次性的新聞摘要生成。

- **持久化與快取**：
  - **使用者偏好** (`user_preferences.json`)：儲存用戶的訂閱狀態與自訂關鍵字。
  - **對話歷史** (`conversation_history.json`)：儲存每個對話情境 (context) 的上下文。
  - **新聞快取** (`news_cache.json`)：快取已生成的新聞摘要，減少 API 呼叫與運算成本。
  - **使用者資料快取** (In-memory)：暫存用戶的 LINE Display Name，減少 API 請求次數。

## 3. 系統架構 (System Architecture)

### 3.1. 新聞抓取流程 (v5.2 Refactored)

採用循序執行的「工作範疇」模式：
1.  **單一實例啟動**：在一次完整的新聞抓取任務開始時，僅啟動 **一個** Selenium `webdriver` 實例。
2.  **實例重複使用**：在 `with webdriver.Chrome(...) as driver:` 的區塊內，所有需要 Selenium 備援的文章都會 **重複使用** 這同一個 `driver` 實例來訪問頁面。
3.  **自動關閉**：當所有文章處理完畢或發生錯誤跳出 `with` 區塊時，`driver` 實例會被自動、可靠地關閉。

**優點**：資源高效、負載平滑、提升穩定性。

### 3.2. LLM 互動與摘要流程 (Time-Aware)


*流程示意圖*

1.  **觸發**：由用戶指令或排程器觸發 `summarize_news_flow`。
2.  **第一階段 (Map)**：將 `N` 篇文章分別發送給 LLM，使用 `PROMPT_FOR_INDIVIDUAL_SUMMARY`，產出 `N` 個獨立短摘要。
3.  **第二階段 (Reduce & Contextualize)**：
    - 將 `N` 個短摘要與其對應的**發布日期 (`publish_date`)** 合併成一個結構化的 Prompt。傳遞給 LLM 的內容格式如下：
      ```
      新聞 1 (發布於: 2023-10-27):
      標題: [新聞標題A]
      摘要內容: [摘要A]
      ---
      新聞 2 (發布於: 2023-10-26):
      標題: [新聞標題B]
      摘要內容: [摘要B]
      ---
      ```
    - 該 Prompt (`PROMPT_FOR_FINAL_AGGREGATION`) 已被優化，明確指示 LLM **參考發布日期**與當前日期，使用更自然的語言（如『昨天』、『本週稍早』）來串連新聞，從而產出更具時效感與人性化的最終播報稿。
4.  **回應處理**：`handle_llm_response_with_think` 函式負責解析 LLM 可能包含的 `<think>` 標籤，將思考過程與正式回答分離。

### 3.3. 任務調度與執行緒管理

- **即時新聞請求**：為避免 LINE Webhook 超時，耗時任務會提交到 `ThreadPoolExecutor` 背景執行緒中。
- **排程新聞推播**：採用**鏈式調度 (Chained Scheduling)**。啟動器只觸發第一個用戶的任務，每個任務完成後再註冊下一個，確保系統負載平穩。

## 4. 環境設定與部署 (Setup and Deployment)

### 4.1. 前置需求
- Python 3.8+
- Google Chrome 瀏覽器 & 對應版本的 ChromeDriver

### 4.2. 安裝依賴
```bash
pip install requests flask python-dotenv apscheduler feedparser newspaper3k selenium
```

### 4.3. 環境變數設定 (`.env` file)
```dotenv
# --- LINE Bot ---
LINE_CHANNEL_ACCESS_TOKEN="YOUR_LINE_CHANNEL_ACCESS_TOKEN"
LINE_CHANNEL_SECRET="YOUR_LINE_CHANNEL_SECRET"
BOT_TRIGGER_WORD="/bot"

# --- OpenAI / LLM Provider ---
OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
OPENAI_BASE_URL="https://api.openai.com"
OPENAI_COMPLETION_MODEL="gpt-4o-mini"

# --- Selenium & Scraping ---
SELENIUM_HEADLESS="true"
NEWS_FETCH_TARGET_COUNT=6
NEWS_FETCH_DAYS_LIMIT=3 # 過濾新聞的天數限制

# --- Bot Behavior & Debugging ---
TARGET_USER_ID_FOR_TESTING=""
RUN_JOB_ON_STARTUP="false"
SHOW_THINKING_PROCESS="false"
```

### 4.4. 啟動應用
- **生產模式 (Flask Server)**：
  ```bash
  python line_bot_v5_2.py
  ```
- **開發測試模式**：
  ```bash
  # 測試 OpenAI API
  python line_bot_v5_2.py --test-openai

  # 測試完整新聞抓取與摘要流程
  python line_bot_v5_2.py --test-news --keywords "人工智慧" --limit 3
  ```

## 5. 程式碼結構與關鍵函式

- `fetch_and_parse_articles()`: 核心新聞抓取函式，實現循序處理、日期解析與過濾。
- `summarize_news_flow()`: 實現兩階段摘要流程的業務邏輯。**此函式現在負責將文章的 `publish_date` 格式化並注入到第二階段的 Prompt 中，是實現時效性感知摘要的關鍵**。
- `PROMPT_FOR_FINAL_AGGREGATION`: 全域變數，定義了最終摘要的風格與**時效性引導指令**。
- `call_openai_api()`: 封裝了對 LLM API 的呼叫，包含錯誤處理。
- `_extract_assistant_text_from_response()`: 穩健地從多種 LLM 回應格式中提取最終文本。
- `handle_text_message_event()`: Webhook 的主要訊息處理函式，解析指令並分派任務。
- `generate_and_push_news_for_user()`: 整合新聞抓取、摘要、快取管理和訊息推送的完整流程。
- `daily_news_push_job()`: 排程任務的入口點，實現了鏈式調度。

## 6. 未來可改進方向 (Potential Improvements)

- **資料庫替換 JSON**：將 `.json` 檔案替換為 SQLite 或 PostgreSQL，以提高讀寫效能和資料一致性。
- **引入非同步框架**：將 Flask 替換為 FastAPI，並將 `requests` 替換為 `httpx`，可以進一步提高 I/O 密集型操作的吞吐量。
- **任務隊列系統**：引入 Celery 和 Redis/RabbitMQ 來管理背景任務，提供更好的任務監控、重試機制和擴展性。
- **單元與整合測試**：為關鍵模組（如新聞抓取、摘要流程、指令解析）編寫測試案例，確保程式碼品質。