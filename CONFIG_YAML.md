# Firebase MCP Server config.yaml 設定

## 完整 `mcp_servers` 區塊範例

以下是 `/Users/handsome/.hermes/config.yaml` 中 `mcp_servers` 區塊的參考設定。

```yaml
mcp_servers:
  firebase:
    enabled: true
    command: /Users/handsome/.hermes/node/bin/firebase
    args:
      - mcp
      - --only
      - firestore
    env: {}
    cwd: /Users/handsome/.hermes/firebase-mcp

  obsidian:
    enabled: true
    command: /Users/handsome/.hermes/node/bin/node
    args:
      - /Users/handsome/.hermes/node/lib/node_modules/@modelcontextprotocol/server-obsidian/dist/index.js
      - --vault-path
      - /Users/handsome/我的雲端硬碟/2ndBrain
```

## Firebase MCP 設定欄位說明

| 欄位 | 必要 | 說明 |
|------|------|------|
| `enabled` | 是 | `true` 啟用，`false` 停用 |
| `command` | 是 | Firebase CLI 完整路徑 |
| `args` | 是 | 传给 firebase CLI 的參數 |
| `env` | 是 | 環境變數物件（OAuth token 由 Firebase CLI 自己管理，不需要填） |
| `cwd` | 是 | Firebase MCP 工作目錄（需含 `.firebaserc` 和 `firebase.json`） |

## 參數說明

```yaml
args:
  - mcp         # 啟動 MCP 模式
  - --only      # 指定只啟用特定功能
  - firestore   # 只啟用 Firestore（還有 storage, auth, messaging 等可選）
```

### `--only` 可用值

| 值 | 說明 |
|------|------|
| `firestore` | Firestore NoSQL 資料庫 |
| `storage` | Cloud Storage 檔案儲存 |
| `auth` | Authentication 會員系統 |
| `messaging` | Cloud Messaging 推播通知 |
| `remoteconfig` | Remote Config 遠端設定 |
| `database` | Realtime Database |
| `core` | 核心功能 |

多個功能用逗號分隔（無空白）：`firestore,storage,auth`

## 設定檢查清單

- [ ] `command` 指向正確的 Firebase CLI 路徑
- [ ] `args` 使用 `--only` 而非 `--tools`
- [ ] `cwd` 目錄存在 `.firebaserc` 和 `firebase.json`
- [ ] `env` 是空物件 `{}`，不需要填 token
- [ ] 已執行 `firebase login`（OAuth 登入）
- [ ] 已執行 `hermes gateway restart`

## 如何確認設定正確

### 1. 檢查 Firebase MCP 是否啟動

```bash
# 查看 Gateway 日誌
tail -f ~/.hermes/logs/gateway.log
# 應該看到 firebase MCP 初始化成功訊息
```

### 2. 測試工具呼叫

在 Hermes Agent 對話中執行：

```
mcp_firebase_firebase_list_projects
```

正常輸出：
```json
{
  "projects": [
    {
      "projectId": "ai-jsrvisstudy",
      "projectNumber": "484973522620",
      "displayName": "AI-Jsrvisstudy",
      "state": "ACTIVE"
    }
  ]
}
```

### 3. 測試 Firestore 查詢

```
mcp_firebase_firestore_query_collection(collection_path="projects", database="(default)", filters=[])
```

正常輸出應包含 `ai-jsrvisstudy` 專案的文件。

---

*文件版本：v1.0 — 2026/05/12*