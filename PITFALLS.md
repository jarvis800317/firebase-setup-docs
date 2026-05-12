# Firebase 設定踩坑全記錄

本文集記錄 Firebase CLI + MCP Server 設定過程中所有遇到的錯誤、原因與解決方案。

---

## 坑 1：Firebase MCP 工具列表為空

### 錯誤訊息

初始化收到成功回覆，但 `tools` 陣列是空的：

```json
{
  "serverInfo": { "name": "firebase", "version": "0.3.0" },
  "tools": []
}
```

### 環境

- Firebase CLI v15.17.0
- 嘗試使用 `firebase mcp --tools firestore`

### 原因

使用了錯誤的參數名稱。

- 錯誤：`--tools firestore`
- 正確：`--only firestore`

### 解決

```bash
# 查看正確用法
firebase mcp --help

# 正確啟動方式
firebase mcp --only firestore
```

---

## 坑 2：`firebase.json` 為空導致工具偵測失敗

### 環境

建立 `firebase-mcp` 目錄後執行 `firebase init firestore`，但產生的 `firebase.json` 是空 `{}`。

### 原因

初始化時選項設定不完整，或在非互動環境下執行。

### 解決

手動編輯 `/Users/handsome/.hermes/firebase-mcp/firebase.json`：

```json
{
  "firestore": {
    "version": "2.0.0",
    "indexes": []
  }
}
```

---

## 坑 3：MCP 初始化成功但 call 工具收到 401

### 錯誤訊息

```
Request had invalid authentication credentials. Expected OAuth 2 access token
```

### 環境

- MCP 工具列表正常出現
- 嘗試呼叫 `firestore_query_collection`

### 原因

Gateway 環境變數中的 `FIREBASE_TOKEN` 是 legacy CI refresh token，Firebase MCP 內部需要 OAuth 2.0 access token。兩者是不同的認證格式。

### 解決

```bash
# 執行互動式 OAuth 登入（開瀏覽器）
firebase login

# 登入後重啟 Gateway
hermes gateway restart
```

`firebase login` 會將 OAuth token 存在 `~/.config/firebase/`，MCP 會自動讀取，不需要手動設定環境變數。

---

## 坑 4：launchd 環境讀不到環境變數

### 錯誤訊息

直接在 shell 設定 `FIREBASE_TOKEN` 並 export，重啟 Gateway 後 MCP 仍報 401。

### 原因

Hermes Gateway 是由 launchd（macOS 服務管理）啟動的，**不會讀取 shell 環境變數**（包括 `~/.zshrc`、`~/.bashrc`）。

### 解決

不要依賴環境變數，直接讓 Firebase CLI 用本機 OAuth token 快取（`~/.config/firebase/`）。步驟：

1. 執行 `firebase login`（瀏覽器登入）
2. 不需要任何環境變數，MCP 自動從本機快取取 token

---

## 坑 5：`firebase login` 在非互動環境無法執行

### 嘗試失敗的解法

```bash
# 嘗試 CI token（不起作用）
firebase login:ci
# 輸出：Success! Use this token as access token in your client...
# 但 Firebase MCP 不接受這種格式
```

```bash
# 嘗試設定環境變數
export FIREBASE_TOKEN="[token]"
# MCP 仍然 401
```

### 原因

`login:ci` 產生的是 legacy refresh token，格式與 MCP 內部使用的 OAuth 2.0 token 不同。

### 真正有效的解法

必須執行**互動式** `firebase login`：

```bash
firebase login
# 這會開瀏覽器，必須在有 GUI 的環境執行
```

---

## 坑 6：`add_document` 工具 call 格式不符

### 錯誤訊息

```json
{
  "error": "Invalid value at 'document' (type.googleapis.com/google.firestore.v1.Document)"
}
```

### 環境

- `firestore_query_collection` 成功
- `firestore_add_document` 失敗

### 原因

MCP 工具的 JSON 格式與 Firestore REST API 的 protobuf JSON 格式有差異，文件需要特定結構但格式不符。

### 替代方案

使用 Python SDK 處理寫入（不影響讀取，MCP `query_collection` 完全正常）：

```python
import firebase_admin
from firebase_admin import credentials, firestore

cred = credentials.Certificate("path/to/service-account.json")
firebase_admin.initialize_app(cred)
db = firestore.client()

# 新增文件
db.collection("my_collection").document("my-doc-id").set({
    "field": "value",
    "timestamp": firestore.SERVER_TIMESTAMP
})
```

Python SDK 使用 Service Account JSON，繞過 MCP 格式問題。

---

## 坑 7：使用錯誤的 transport 模式

### 錯誤嘗試

一開始設定 HTTP/SSE transport：

```yaml
mcp_servers:
  firebase:
    command: /path/to/firebase
    args: [mcp, --only, firestore, --json-logging]
    transport: http
    url: http://localhost:...
```

導致 MCP 端點 404 或無法連線。

### 解決

使用 stdio transport（預設，不需要指定）：

```yaml
mcp_servers:
  firebase:
    command: /Users/handsome/.hermes/node/bin/firebase
    args:
      - mcp
      - --only
      - firestore
    cwd: /Users/handsome/.hermes/firebase-mcp
```

---

## 坑 8：REST API 403 Forbidden

### 錯誤訊息

用 curl 直接呼叫 Firestore REST API 時收到：

```json
{
  "error": {
    "code": 403,
    "message": "Missing or insufficient permissions."
  }
}
```

### 原因

用 Service Account JSON 直接產生 ID token 來 call REST API，Firebase 不接受這種方式（Service Account 是給 Admin SDK 用的）。

### 解決

使用 `firebase login` 產生的 OAuth token，或直接用 Python SDK（自動處理認證）。

---

## 坑 9：重啟 Gateway 的正確方式

### 錯誤做法

```bash
# 嘗試用 launchctl 重載
launchctl unload ~/Library/LaunchAgents/...
launchctl load ~/Library/LaunchAgents/...
# 這樣會中斷服務，而且 Hermes 不建議這樣重啟
```

### 正確做法

```bash
hermes gateway restart
```

---

## 坑 10：Gateway 設定變更後未重啟

### 徵狀

修改 `config.yaml` 的 Firebase MCP 設定後，工具行為沒有改變。

### 原因

Gateway 必須重啟才會重新讀取設定檔。

### 解決

每次修改 `config.yaml` 後：

```bash
hermes gateway restart
```

---

## 錯誤快速對照表

| 錯誤 | 原因 | 解決 |
|------|------|------|
| tools 列表為空 | 錯誤參數 `--tools` | 改用 `--only firestore` |
| 401 Invalid credentials | CI token 而非 OAuth token | `firebase login` |
| 工具 call 失敗 | 環境變數讀不到 | 用本機 OAuth cache |
| firebase.json 空 | 初始化不完整 | 手動填寫 `firebase.json` |
| 400 Invalid format | protobuf JSON 格式不符 | 用 Python SDK 替代寫入 |
| 403 Forbidden | REST API 認證方式錯誤 | 用 Firebase SDK |
| HTTP 404 | 用了 HTTP transport | 改用 stdio（預設） |

---

*文件版本：v1.0 — 2026/05/12*