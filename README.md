# Firebase CLI + MCP Server 設定指南

> 本文件記錄 Firebase CLI 安裝與 Firebase MCP Server（適用於 Hermes Agent）的完整設定過程，包括所有踩過的坑與解決方案。

## 📋 目錄

- [環境資訊](#環境資訊)
- [快速開始](#快速開始)
- [詳細安裝步驟](#詳細安裝步驟)
  - [Firebase CLI 安裝](#1-firebase-cli-安裝)
  - [Firebase MCP Server 設定](#2-firebase-mcp-server-設定)
  - [OAuth 登入](#3-oauth-登入)
- [踩過的坑總整理](#-踩過的坑總整理)
- [相關檔案路徑](#-相關檔案路徑)

---

## 環境資訊

| 項目 | 版本 / 路徑 |
|------|------------|
| Node.js | v22.22.2 — `/Users/handsome/.hermes/node/bin/node` |
| npm | (Hermes 內建) |
| Firebase CLI | v15.17.0 — `/Users/handsome/.hermes/node/bin/firebase` |
| Hermes Agent Gateway | 運行中（PID 請用 `pgrep -f hermes-gateway` 查） |
| Firebase 專案 | `ai-jsrvisstudy`（number: 484973522620） |
| Firestore 區域 | asia-east1 |

## 快速開始

```bash
# 1. 確認 Firebase CLI 已安裝
/Users/handsome/.hermes/node/bin/firebase --version

# 2. 登入（互動式，會開瀏覽器）
/Users/handsome/.hermes/node/bin/firebase login

# 3. 測試專案存取
/Users/handsome/.hermes/node/bin/firebase projects:list
```

---

## 詳細安裝步驟

### 1. Firebase CLI 安裝

Firebase CLI **不透過 npm global install**，而是跟著 Hermes Agent 的 Node.js 環境一起安裝。

#### 安裝指令

```bash
# 使用 Hermes 內建的 npm 安裝
/Users/handsome/.hermes/node/bin/npm install -g firebase-tools
```

#### 驗證版本

```bash
/Users/handsome/.hermes/node/bin/firebase --version
# 預期輸出：15.17.0
```

> ⚠️ **不要**用系統的 `firebase` 指令（Mac 預設不在 PATH）。每次執行都要用完整路徑，或將以下路徑加入 `~/.zshrc`：
>
> ```bash
> export PATH="/Users/handsome/.hermes/node/bin:$PATH"
> ```

---

### 2. Firebase MCP Server 設定

Firebase MCP Server 是 Firebase CLI 內建的 MCP 功能，啟動後可讓 AI Agent（Hermes）直接呼叫 Firestore、Storage 等工具。

#### 2.1 建立 Firebase MCP 工作目錄

```bash
mkdir -p /Users/handsome/.hermes/firebase-mcp
cd /Users/handsome/.hermes/firebase-mcp
```

#### 2.2 初始化 Firebase 專案（如果還沒有）

在該目錄執行（只需一次）：

```bash
firebase init firestore
# 選擇現有專案：ai-jsrvisstudy
# 預設設定即可
```

此步驟會在 `/Users/handsome/.hermes/firebase-mcp/` 產生兩個檔案：
- `.firebaserc` — 設定預設專案
- `firebase.json` — Firebase 服務設定

#### 2.3 `firebase.json` 內容（確認有服務設定）

```json
{
  "firestore": {
    "version": "2.0.0",
    "indexes": []
  }
}
```

> ⚠️ 如果 `firebase.json` 是空 `{}`，Firebase MCP 工具偵測會失敗，導致工具列表為空。

#### 2.4 在 `config.yaml` 加入 MCP Server 設定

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

#### 2.5 參數說明

| 參數 | 說明 |
|------|------|
| `--only firestore` | 指定只啟用 Firestore 功能（其他如 storage/auth/messaging 可視需要加入） |
| `cwd` | 工作目錄，必須是含有 `.firebaserc` 和 `firebase.json` 的資料夾 |

#### 2.6 重啟 Gateway

```bash
hermes gateway restart
```

等待約 5 秒後，Firebase MCP 工具就會出現在對話中。

---

### 3. OAuth 登入

Firebase MCP Server **需要 OAuth 2.0 access token**，不接受 legacy CI token（`FIREBASE_TOKEN`）。

#### 執行互動式登入

```bash
/Users/handsome/.hermes/node/bin/firebase login
```

系统會：
1. 開啟瀏覽器視窗
2. 讓你選擇 Google 帳號授權
3. 將 OAuth refresh token 存在本機（`~/.config/firebase/`）

#### 驗證登入成功

```bash
/Users/handsome/.hermes/node/bin/firebase projects:list
# 預期輸出：ai-jsrvisstudy (ACTIVE)
```

#### 登入後重啟 Gateway

```bash
hermes gateway restart
```

---

## 🔥 踩過的坑總整理

### 坑 1：Firebase MCP 工具列表是空的

**徵狀**：初始化成功（收到 serverInfo），但 `tools` 陣列為空。

**原因**：
1. 使用了錯誤參數 `--tools firestore`（正確是 `--only firestore`）
2. `firebase.json` 是空 `{}`，導致服務偵測失敗

**解決**：
```bash
# 確認 firebase.json 有內容（不能是空物件）
cat /Users/handsome/.hermes/firebase-mcp/firebase.json
# 必須包含 "firestore": {...}

# 使用正確參數
firebase mcp --only firestore
```

---

### 坑 2：MCP 初始化收到 401 Invalid credentials

**徵狀**：工具出現了，但呼叫時收到：
```
Request had invalid authentication credentials. Expected OAuth 2 access token
```

**原因**：使用了 `FIREBASE_TOKEN`（CI refresh token），但 Firebase MCP 內部需要 OAuth 2.0 access token。

**解決**：
```bash
# 必須執行互動式登入（不能用 firebase login:ci）
firebase login
```

---

### 坑 3：FIREBASE_TOKEN 無法在 launchd 環境使用

**徵象**：在 Terminal 直接設定環境變數可以運作，但重啟 Gateway（由 launchd 啟動）後 Firebase MCP 認證失敗。

**原因**：launchd 啟動的程序不會讀取 shell 環境變數（`~/.zshrc`）。

**解決**：
1. 執行 `firebase login` 產生本機 OAuth token cache（存在 `~/.config/firebase/`）
2. 讓 Firebase MCP 從本機快取取得 token，不依賴環境變數

---

### 坑 4：stdio 模式下 Firebase MCP 工具 call 格式不符

**徵象**：Firestore `query_collection` 正常，但 `add_document` / `update_document` 一直失敗：
```
Invalid value at 'document' (type.googleapis.com/google.firestore.v1.Document)
```

**說明**：`add_document` / `update_document` 的文件格式（protobuf JSON）是底層實作問題，仍建議以 `firestore_query_collection` 搭配 Python SDK（firebase-admin）處理寫入操作作為替代方案。

**替代寫入方式**：使用 Python SDK（不受此問題影響）

```python
import firebase_admin
from firebase_admin import credentials, firestore

cred = credentials.Certificate("path/to/service-account.json")
firebase_admin.initialize_app(cred)
db = firestore.client()

# 新增文件
db.collection("my_collection").document("my-doc-id").set({
    "field": "value"
})
```

---

### 坑 5：查詢正常但寫入時 403 Forbidden

**徵象**：透過 REST API（curl）寫入時收到 403。

**原因**：Service Account JSON key 的憑證是 Firebase Admin SDK 專用，直接用 REST API 需要不同的 OAuth 2.0 權杖。

**解決**：使用 `firebase login` 產生的本機 OAuth token，或使用 Python SDK。

---

### 坑 6：重啟 Gateway 的正確方式

**千萬不要**用 `launchctl unload/reload` 重新載入，會導致服務中斷。

**正確方式**：
```bash
hermes gateway restart
```

---

## 📁 相關檔案路徑

| 檔案 | 用途 |
|------|------|
| `/Users/handsome/.hermes/node/bin/firebase` | Firebase CLI 主程式 |
| `/Users/handsome/.hermes/node/bin/node` | Node.js 環境 |
| `/Users/handsome/.hermes/config.yaml` | Hermes Agent 設定檔（包含 MCP Server 設定） |
| `/Users/handsome/.hermes/firebase-mcp/.firebaserc` | Firebase 專案設定 |
| `/Users/handsome/.hermes/firebase-mcp/firebase.json` | Firebase 服務設定 |
| `~/.config/firebase/` | OAuth token 快取目錄 |
| `/Users/handsome/我的雲端硬碟/資料交換/ai-jsrvisstudy-firebase-adminsdk-fbsvc-1ac1463129.json` | Firebase Service Account（Python SDK 用） |

---

## ✅ 設定完成確認清單

- [ ] `firebase --version` 回應 15.17.0
- [ ] `firebase projects:list` 顯示 `ai-jsrvisstudy`
- [ ] Gateway 重啟後 Firebase MCP 工具出現（`firestore_query_collection` 等）
- [ ] `firestore_query_collection` 可成功查詢集合
- [ ] OAuth 登入完成後無 401 錯誤

---

*文件版本：v1.0 — 2026/05/12*
*適用環境：macOS，Hermes Agent，Firebase CLI v15.17.0*