
# LINE 新聞 & 聊天機器人 (v5.2) - 技術細節 README

這是一個功能完整、高效能的 LINE 聊天機器人專案。它整合了基於大型語言模型（LLM）的上下文聊天功能，以及一套強大的新聞自動抓取、摘要與推播系統。

此 v5.2 版本專注於優化新聞抓取流程的效能與資源管理。

## 核心功能

*   **指令驅動互動**: 在群組或私聊中，透過 `/bot` 關鍵字觸發，避免打擾。
*   **上下文感知聊天**: 記錄對話歷史，實現連貫的多輪對話。
*   **進階新聞系統**:
    *   **即時查詢**: 支援用戶透過關鍵字即時查詢新聞。
    *   **訂閱推播**: 用戶可訂閱特定主題，接收每日定時新聞。
    *   **兩階段摘要**: 採用「單篇精摘」+「整合播報」的兩階段 LLM 流程，生成高品質、風格化的新聞內容。
*   **強固的網頁抓取**: 結合 `newspaper3k` 和 `Selenium`，能有效處理靜態與動態 JavaScript 渲染的網頁。
*   **高效能與穩定性**:
    *   **背景任務處理**: 所有耗時操作（API 請求、網頁抓取）均在背景執行緒中完成，確保 Webhook 迅速回應。
    *   **任務鏈排程**: 定時推播採用序列化任務鏈，避免對後端 LLM 服務造成負載衝擊。
    *   **多層次快取**: 包含新聞內容快取與使用者資料快取，大幅提升回應速度並降低 API 成本。

## v5.2 版本的核心技術變更

此版本最大的改進在於 `fetch_and_parse_articles` 函式中對 Selenium WebDriver 的管理策略。

#### **變更前 (v5): 平行處理 + 拋棄式實例**
*   **作法**: 使用 `ThreadPoolExecutor` 平行處理多個新聞 URL。每個執行緒在需要時，都會獨立啟動一個全新的 `webdriver.Chrome` 實例，用完後立即銷毀。
*   **優點**: 理論上可以縮短處理一批新聞的總時間。
*   **缺點**:
    1.  **巨大的資源開銷**: 同時啟動多個瀏覽器實例會造成極高的 CPU 和記憶體瞬間負載。
    2.  **啟動延遲**: 瀏覽器啟動過程（約 2-5 秒）是最耗時的環節。在平行模式下，這個延遲被乘以執行緒的數量。
    3.  **不穩定性**: 在資源受限的環境（如小型 VPS 或 Docker 容器）中，容易因資源耗盡而導致程序崩潰。

#### **變更後 (v5.2): 循序執行 + 工作範疇單一實例 (Job-Scoped Singleton)**
*   **作法**:
    1.  移除了 `ThreadPoolExecutor`，改用單純的 `for` 迴圈循序處理新聞 URL。
    2.  在迴圈開始前，**僅啟動一次** `webdriver.Chrome` 實例。
    3.  在整個新聞抓取任務中，所有需要 Selenium 的網頁都**重複使用**這一個已經存在的瀏覽器實例。
    4.  使用 `with` 陳述式管理 driver 生命週期，確保在所有任務完成或發生錯誤時，瀏覽器實例能被妥善關閉。
*   **優點**:
    1.  **顯著降低資源消耗**: 任何時候都只有一個瀏覽器實例在運行，記憶體和 CPU 使用量平穩且可控。
    2.  **消除重複啟動延遲**: 只有第一次抓取承受啟動開銷，後續所有抓取都幾乎是零延遲，整體效率反而可能更高。
    3.  **大幅提升穩定性**: 程式在低資源環境下也能穩定運行。
*   **權衡 (Trade-off)**: 總執行時間可能會略長於理想情況下的平行處理，但換來了穩定性與資源效率的巨大提升，對於後端服務而言是更優的選擇。

---

## 系統架構與工作流程

### 1. 核心組件
*   **Web 伺服器 (Flask)**: 接收來自 LINE Platform 的 Webhook 請求。
*   **事件處理器 (`handle_text_message_event`)**: 解析收到的文字訊息，判斷是指令或一般聊天。
*   **新聞抓取管線 (`fetch_and_parse_articles`)**:
    1.  使用 `feedparser` 解析 Google News RSS Feed 獲取新聞列表。
    2.  **(v5.2 核心)** 啟動一個共用的 Selenium WebDriver 實例。
    3.  **循序**遍歷新聞列表：
        *   優先使用 `newspaper3k` 快速抓取靜態內容。
        *   若內容不足，則呼叫 `_get_page_html_with_driver`，使用**共用的 WebDriver 實例**來渲染動態頁面並獲取 HTML。
    4.  任務結束後，自動關閉 WebDriver 實例。
*   **LLM 摘要模組 (`summarize_news_flow`)**:
    *   **Stage 1**: 將抓取到的多篇文章，逐一發送給 LLM 進行客觀摘要。
    *   **Stage 2**: 將所有單篇摘要整合後，再次發送給 LLM，生成 Podcast 風格的最終內容。
*   **排程器 (APScheduler)**:
    *   負責每日定時觸發 `daily_news_push_job`。
    *   該任務會啟動一個「任務鏈」，逐一為訂閱用戶生成並推送新聞，避免 API 壅塞。
*   **資料持久化**:
    *   `user_preferences.json`: 儲存用戶的訂閱狀態與關鍵字。
    *   `conversation_history.json`: 儲存各對話的聊天記錄。
    *   `news_cache.json`: 快取已生成的新聞摘要，避免重複運算。

### 2. 即時新聞查詢 (`/bot 新聞 ...`) 工作流程
1.  用戶發送指令。
2.  Flask Webhook 接收請求，轉發至 `handle_text_message_event`。
3.  函式解析出「新聞」指令和關鍵字。
4.  **在背景執行緒中**啟動 `generate_and_push_news_for_user` 任務，並立即回覆用戶「處理中...」訊息，避免 Webhook 逾時。
5.  `generate_and_push_news_for_user` 開始執行：
    a. 檢查 `news_cache.json` 是否有符合關鍵字的有效快取。若有，則直接發送快取內容並結束。
    b. 若無快取，則呼叫 `fetch_and_parse_articles` (v5.2 循序版本) 進行網頁抓取。
    c. 抓取成功後，呼叫 `summarize_news_flow` 進行兩階段摘要。
    d. 將最終摘要存入快取。
    e. 透過 LINE Push API 將摘要傳送給用戶。

---

## 安裝與設定

### 1. 環境需求
*   Python 3.8+
*   Google Chrome 瀏覽器
*   ChromeDriver (版本必須與您安裝的 Google Chrome 版本完全對應)
*   一個能接收公開網路請求的環境 (可使用 `ngrok` 進行本地測試)

### 2. 安裝步驟
1.  **克隆專案**:
    ```bash
    git clone <your-repository-url>
    cd <repository-directory>
    ```

2.  **建立虛擬環境**:
    ```bash
    python -m venv venv
    source venv/bin/activate  # on Windows: venv\Scripts\activate
    ```

3.  **安裝依賴套件**:
    ```bash
    pip install Flask python-dotenv apscheduler feedparser newspaper3k selenium requests
    ```

4.  **設定環境變數**:
    在專案根目錄建立一個 `.env` 檔案，並填入以下內容：

    ```ini
    # .env.example

    # --- LINE Bot Credentials ---
    LINE_CHANNEL_ACCESS_TOKEN="YOUR_LINE_CHANNEL_ACCESS_TOKEN"
    LINE_CHANNEL_SECRET="YOUR_LINE_CHANNEL_SECRET"

    # --- OpenAI API Credentials ---
    OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
    OPENAI_BASE_URL="https://api.openai.com" # 如果使用代理或第三方服務，請修改此處
    OPENAI_COMPLETION_MODEL="gpt-4o-mini" # 用於摘要和聊天的模型

    # --- Bot Configuration ---
    BOT_TRIGGER_WORD="/bot" # 觸發機器人的指令前綴
    
    # --- Selenium Configuration ---
    # 在 Docker 或無 GUI 環境中設為 "true"，本地測試可設為 "false" 查看瀏覽器運作
    SELENIUM_HEADLESS="true" 

    # --- Scheduler Configuration ---
    # 設為 "true" 可在伺服器啟動時立刻執行一次新聞推播任務，方便測試
    RUN_JOB_ON_STARTUP="false" 
    ```

### 3. 運行方式

*   **啟動 Web 伺服器 (生產模式)**:
    ```bash
    python line_bot_v5_2.py
    ```
    伺服器將在 5000 埠啟動。請將 `https://<your_domain>/webhook` 設定到您的 LINE Developer Console 的 Webhook URL 中。

*   **本地新聞抓取與摘要測試**:
    此模式不會啟動 Web 伺服器，而是直接在終端機中執行一次完整的新聞抓取和摘要流程，並印出結果。
    ```bash
    # 使用預設關鍵字
    python line_bot_v5_2.py --test-news

    # 使用自訂關鍵字
    python line_bot_v5_2.py --test-news --keywords "蘋果 WWDC"
    ```