**ffuf**（全稱為 **Fuzz Faster U Fool**）是一款由作者 **@joohoi** 開發的開源、高效能**網路模糊測試（Web Fuzzing）工具**。它使用 **Go 語言**編寫，以其極高的掃描速度、靈活性以及能與外部工具輕鬆整合的特性，在滲透測試與漏洞賞金（Bug Bounty）領域極受歡迎。

以下是關於 `ffuf` 的詳細介紹與使用指南：

### 1. 安裝與設定
在大多數主流的滲透測試作業系統（如 Kali Linux 或 Parrot OS）中，`ffuf` 通常已經預裝。若需手動安裝，可透過以下方式：

*   **透過套件管理器安裝：**
    ```bash
    sudo apt update && sudo apt install ffuf -y
    ```
*   **透過 Go 語言安裝（最新版）：**
    ```bash
    go install github.com/ffuf/ffuf/v2@latest
    ```

### 2. 核心概念與基本語法
`ffuf` 的運作原理是將**字典檔（Wordlist）**中的每一行內容，替換掉指令中的關鍵字 `FUZZ`，並向目標伺服器發送請求。

*   **基本語法：**
    ```bash
    ffuf -u http://target.com/FUZZ -w /path/to/wordlist.txt
    ```
    *   **`-u`**：目標 URL，需包含 `FUZZ` 關鍵字。
    *   **`-w`**：字典檔路徑，可指定多個字典。

### 3. 常見使用場景
`ffuf` 幾乎可以對 HTTP 請求的任何部分進行模糊測試：

| 功能 | 指令範例 | 說明 |
| :--- | :--- | :--- |
| **目錄掃描** | `ffuf -u http://site.com/FUZZ -w dict.txt` | 尋找隱藏的資料夾。 |
| **檔案/副檔名掃描** | `ffuf -u http://site.com/indexFUZZ -w ext.txt` | 尋找如 `.php`, `.aspx` 等副檔名。 |
| **子網域測試** | `ffuf -u http://FUZZ.site.com -w sub.txt` | 發現隱藏的子域名。 |
| **虛擬主機 (VHost)** | `ffuf -u http://site.com -H "Host: FUZZ.site.com" -w vhost.txt` | 針對共享 IP 的伺服器測試 VHosts。 |
| **參數名稱測試** | `ffuf -u http://site.com/p.php?FUZZ=val -w params.txt` | 尋找未公開的 GET 參數。 |
| **POST 數據測試** | `ffuf -u http://site.com -X POST -d "FUZZ=val" -w data.txt` | 模糊測試 POST 請求的內容。 |

### 4. 匹配與過濾選項 (Match & Filter)
由於掃描會產生大量結果，`ffuf` 提供強大的選項來過濾掉無用的資訊（例如 404 頁面）。

*   **匹配選項 (Match)**：僅顯示符合條件的結果。
    *   **`-mc`**：匹配 HTTP 狀態碼（預設為 200, 204, 301, 302, 307, 401, 403）。
    *   **`-ms`**：匹配回應大小（Size）。
    *   **`-ml`**：匹配回應行數。
    *   **`-mr`**：匹配正規表示式（Regex）內容。
*   **過濾選項 (Filter)**：排除特定條件的結果。
    *   **`-fc`**：過濾特定狀態碼（如 `-fc 404`）。
    *   **`-fs`**：過濾特定回應大小。
    *   **`-fw`**：過濾特定字數的回應。

### 5. 進階實用功能
*   **遞迴掃描 (`-recursion`)**：當發現新目錄時，自動進入該目錄繼續進行掃描，可設定深度 `-recursion-depth`。
*   **自動校準 (`-ac`)**：讓 `ffuf` 自動偵測並排除虛假的 200 回應（例如客製化的錯誤頁面）。
*   **彩色輸出 (`-c`)**：讓終端機顯示不同顏色的狀態碼，方便閱讀。
*   **多執行緒 (`-t`)**：調整掃描速度，預設為 40，可根據需求調高以增加效率。
*   **代理與整合 (`-replay-proxy`)**：可將發現的有趣結果轉發至 **Burp Suite** 等代理工具進行後續分析。
*   **HTTP 認證與 Cookie**：
    *   **`-H`**：自定義標頭（如 `Authorization`）。
    *   **`-b`**：傳遞 Cookie 數據進行身份驗證後的掃描。

### 6. 輸出格式
`ffuf` 支援多種格式以便於記錄和整合到自動化流程中，使用 `-o` 指定檔名，`-of` 指定格式：
*   **HTML**、**CSV**、**JSON**。
*   **All**：同時生成所有格式的報告。

---

**比喻理解：**
`ffuf` 就像是一位**極速快遞員**，手中拿著一份厚厚的「地址清單」（字典檔），在短短幾秒鐘內敲開目標大樓（網頁伺服器）裡所有可能的房門（URL），只為了幫你找出哪扇門後面藏著真正的房間，而不是牆壁。
