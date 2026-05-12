# Firebase MCP Server 設定指南

Firebase MCP Server 讓 AI Agent（Hermes）能直接操作 Firestore、Storage、Auth 等 Firebase 服務，無需寫程式或開瀏覽器。

## 前置需求

- Firebase CLI 已安裝（v15.17.0+）
- Firebase 專案已建立（`ai-jsrvisstudy`）
- OAuth 登入已完成（`firebase login`）
- Hermes Agent 已啟動

## 步驟 1：建立 Firebase MCP 工作目錄

```bash
mkdir -p /Users/handsome/.hermes/firebase-mcp
cd /Users/handsome/.hermes/firebase-mcp
```

## 步驟 2：初始化 Firebase 專案設定

```bash
firebase init firestore
```

互動式選項：
- Select project → `ai-jsrvisstudy`
- Default location → 選 `asia-east1` 或預設

完成後會產生：
- `.firebaserc`
- `firebase.json`

## 步驟 3：確認 `firebase.json` 有正確內容

```json
{
  "firestore": {
    "version": "2.0.0",
    "indexes": []
  }
}
```

> ⚠️ 如果是空 `{}`，工具偵測會失敗。

## 步驟 4：設定 `config.yaml`

編輯 `/Users/handsome/.hermes/config.yaml`，在 `mcp_servers` 區塊加入：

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
```

> ⚠️ 注意：
> - 使用 `stdio` transport（預設），不需要額外指定
> - 不需要 `FIREBASE_TOKEN` 環境變數，MCP 會從 `~/.config/firebase/` 讀取 OAuth token
> - `cwd` 必須是含有 `.firebaserc` 和 `firebase.json` 的目錄

## 步驟 5：重啟 Gateway

```bash
hermes gateway restart
```

等待約 5 秒讓服務啟動。

## 步驟 6：驗證 MCP 工具已就緒

重啟完成後，在對話中測試：

```
# 列出專案（確認連線）
mcp_firebase_firebase_list_projects

# 列出 Firestore 資料庫
mcp_firebase_firestore_list_databases
```

## MCP 可用工具

啟用 `--only firestore` 後可用的工具：

| 工具 | 用途 |
|------|------|
| `firestore_query_collection` | 查詢集合文件（支援篩選條件） |
| `firestore_add_document` | 新增文件 |
| `firestore_update_document` | 更新文件 |
| `firestore_delete_document` | 刪除文件 |
| `firestore_list_collections` | 列出所有集合 |
| `firestore_list_indexes` | 列出 Firestore 索引 |
| `firestore_delete_index` | 刪除索引 |
| `firebase_login` | 登入（工具呼叫版） |
| `firebase_logout` | 登出 |
| `firebase_validate_security_rules` | 驗證安全性規則語法 |
| `firebase_list_projects` | 列出可存取專案 |
| `firebase_get_project` | 取得專案資訊 |
| `firebase_get_security_rules` | 取得安全性規則 |
| `firestore_get_database` | 取得資料庫設定 |
| `firestore_create_index` | 建立複合索引 |

## 查詢集合語法範例

```json
{
  "collection_path": "construction_logs",
  "database": "(default)",
  "filters": [
    {
      "field": "projectId",
      "op": "EQUAL",
      "compare_value": { "string_value": "PROJ-001" }
    }
  ]
}
```

## 疑難排解

### 症狀：收到 401 Invalid credentials

代表 OAuth token 無效。執行：

```bash
firebase logout
firebase login
hermes gateway restart
```

### 症狀：工具列表為空

檢查 `firebase.json` 是否為空或缺少 `firestore` 區塊。

### 症狀：所有工具 call 都失敗（400/403）

OAuth 登入成功但權限不足。需要確認帳號有該專案的 Firestore 編輯權限。

---

*文件版本：v1.0 — 2026/05/12*