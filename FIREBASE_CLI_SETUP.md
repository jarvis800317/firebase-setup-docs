# Firebase CLI 安裝指南（Hermes Agent 環境）

## 安裝方式

Firebase CLI 透過 npm 全域安裝，使用 Hermes Agent 內建的 Node.js 環境。

```bash
# 安裝
/Users/handsome/.hermes/node/bin/npm install -g firebase-tools

# 驗證版本
/Users/handsome/.hermes/node/bin/firebase --version
# 輸出：15.17.0
```

## 為什麼用自訂路徑？

Hermes Agent 使用自訂 Node.js 環境（`/Users/handsome/.hermes/node/bin/`），**不在系統預設 PATH**。好處是：

1. 與 macOS 系統 Node.js 隔離，避免版本衝突
2. Hermes Gateway（launchd 啟動）可以穩定找到 firebase 指令
3. 所有工具集中在統一環境

## 每次使用都要打完整路徑嗎？

建議將以下加入 `~/.zshrc`，就不用每次打完整路徑：

```bash
export PATH="/Users/handsome/.hermes/node/bin:$PATH"
```

之後就可以直接用 `firebase` 而不用完整路徑。

## 驗證 Firebase CLI 功能

```bash
# 確認已登入（如果還沒登入，會導向瀏覽器）
firebase projects:list

# 列出 Firestore 資料庫
firebase firestore:databases:list --project ai-jsrvisstudy

# 查看 Firebase CLI 版本
firebase --version
```

## Firebase CLI 常用指令

| 指令 | 用途 |
|------|------|
| `firebase login` | 互動式 OAuth 登入（開瀏覽器） |
| `firebase logout` | 登出 |
| `firebase projects:list` | 列出所有可存取專案 |
| `firebase projects:add` | 將本機目錄關聯到專案 |
| `firebase init firestore` | 在目前目錄初始化 Firestore |
| `firebase mcp --help` | 查看 MCP 功能幫助 |

## MCP 子命令

Firebase CLI 內建 MCP 模式，啟動後可讓 AI Agent 调用 Firestore 工具。

```bash
# 查看完整 MCP 幫助
firebase mcp --help

# 只啟用 Firestore 功能
firebase mcp --only firestore

# 啟用多個功能（用逗號分隔，無空白）
firebase mcp --only firestore,storage,auth
```

可用的 `--only` 選項：`core`, `firestore`, `storage`, `auth`, `messaging`, `remoteconfig`, `database`, `developerknowledge`。

## 與 Python SDK 的差異

| | Firebase CLI | Firebase Admin SDK (Python) |
|---|---|---|
| 用途 | CLI 操作、MCP Server | Python 程式寫入 Firestore |
| 認證 | OAuth 2.0（需 `firebase login`） | Service Account JSON |
| 安裝 | npm | `pip install firebase-admin` |

**兩者可以同時使用**，互補。

---

*文件版本：v1.0 — 2026/05/12*