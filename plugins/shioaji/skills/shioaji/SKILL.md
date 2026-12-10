---
name: shioaji
description: >-
  Shioaji (SJ) is SinoPac/永豐金證券's API for trading Taiwan markets
  (台股/期權 on TWSE, TPEX, TAIFEX) and, since 1.8.0,
  US stocks (美股複委託 on NASDAQ, NYSE, BATS, TXSE). Use for any Shioaji
  task, or for Taiwan or US stock trading automation where Shioaji may
  apply: Python sync/async code, the `shioaji` CLI, the local HTTP API
  server with SSE streaming, or HTTP clients in JS/TS, Go, C/C++, C#,
  Rust, Java/Kotlin. Covers login, API keys and CA, contracts, placing
  and managing orders (下單/改單/刪單), order reports, real-time quotes
  and K-bars (即時行情), historical data, market signals, accounts and
  positions, dividends, watchlists, reserve orders, migration, and
  troubleshooting errors. Also use when someone wants to start using
  Shioaji or get SinoPac API access for the first time. HK and other
  markets are not supported. Not for other brokers or generic indicators
  without Shioaji data.
---

# Shioaji Trading API

Shioaji is SinoPac's **cross-language, cross-platform** trading API for Taiwan financial markets (TWSE/TPEX/TAIFEX). It includes Python bindings, a CLI, and an HTTP API server that lets **any programming language** trade Taiwan markets.

Shioaji 是永豐金證券的**跨語言、跨平台**交易 API，提供 Python 綁定、CLI 與 HTTP API 伺服器，讓**任何程式語言**都能透過 HTTP API 交易台灣市場。

> **US stocks 美股 (1.8.0).** US stock contracts, orders, active reports, accounting, realtime quotes, snapshots and historical ticks / K-bars are supported from 1.8.0. Install it with `uv add "shioaji==1.8.*"`; a project pinned to `shioaji==1.7.*` must switch its pin the same way, because `uv sync -P shioaji` only upgrades within the pinned line. US trading needs an Intl (`H`, 複委託) account. HK and other markets are not supported. Start from [US stock references](#us-stocks--美股).
> 1.8.0 起支援美股（商品檔、下單、回報、帳務、即時行情、快照與歷史逐筆／K 棒），用 `uv add "shioaji==1.8.*"` 安裝；已鎖 `shioaji==1.7.*` 的專案也要用同一個指令換版本線，`uv sync -P shioaji` 只會在原版本線內升級。美股要用複委託（H）帳戶；港股等其他市場不支援。

Three access layers / 三種存取層：

- **Python** — native PyO3 binding (`import shioaji`) for best performance, sync and async
- **CLI** — `shioaji` command-line tool for server management, trading, and data queries
- **HTTP API + SSE** — REST endpoints + real-time streaming at `localhost:8080`, accessible from JS/TS, Go, C/C++, C#, Rust, Java/Kotlin, or any HTTP client

> **Reasoning about connections, timeouts, processes, or state? Read [CONCEPTS.md](references/CONCEPTS.md) first.** It is the shared mental model these three layers assume — which timeout applies on which path, why Python needs no server but CLI/HTTP share one daemon, the per-person connection cap, streaming vs request-reply. Answer those questions from CONCEPTS.md instead of guessing.
> **推理連線、逾時、行程或狀態時,先讀 [CONCEPTS.md](references/CONCEPTS.md)。** 這是三個存取層共用的心智模型 — 哪個 timeout 在哪條路徑生效、為何 Python 不需 server 而 CLI/HTTP 共用一個 daemon、每人連線上限、串流 vs 請求-回覆。這類問題從 CONCEPTS.md 找答案,不要猜。

## How to Use References / 如何使用參考文件

Answer users directly from the bundled references. Do not route users to external documentation pages as a substitute for answering. The stable 1.5 API remains the compatibility baseline, while 1.7 features that intentionally change the interface—especially Contract V2—must follow their functional reference. Use [MIGRATION.md](references/MIGRATION.md) only for legacy/deprecated idioms. Response handling always belongs in the matching functional reference. When an exact command flag, request field, or response schema must be confirmed, use installed CLI `--help` or the running server's `/openapi.json`.

**First-time-user response / 首次使用者回應：**

- Use this path only when the user says or clearly implies they have not used Shioaji before, are using it for the first time, do not know how to start, or may not have completed SinoPac API onboarding. Do not treat every broad "I want to use Shioaji" request as first-time by default.
- For confirmed/likely first-time users, load [PREPARE.md](references/PREPARE.md). Treat the first response as an eligibility/onboarding conversation, because they may not even have a SinoPac account or API access yet.
- In a confirmed/likely first-time context, if the user says "walk me through", "step by step", "一步一步帶我", "慢慢來", or similar, continue the onboarding sequence from the first unconfirmed external gate. Do not reinterpret that as permission to inspect the workspace or create a local starter project.
- Before the user answers the first onboarding question, do not run commands, inspect files, mention Python versions, mention existing projects, or discuss local environments. The first step is not "check the folder"; it is "check whether the user can open/use SinoPac API at all."
- The first substantive response must check the basic gates before any technical setup: SinoPac securities/futures account, desired market access (stock / futures-options / both), API key/secret, direct API agreement signing, simulation login/order test, CA for production, and production-readiness check.
- Onboarding gates matter: after account opening, the user must both create API Key and Secret Key at `https://www.sinotrade.com.tw/newweb/PythonAPIKey/` and sign the product API agreements (first check which products — stock, futures/options, US stocks — are already signed, then sign the unsigned ones). These two can be done in either order, but both must be done before the simulation test. Signing pages do not issue API keys. After both are done, do not jump straight to CA; run the required simulation login/order tests first. CA download is from the API management page, not the signing pages.
- When presenting onboarding steps as a table/list, write the explicit correct URL for each web step. Never use the generic SinoPac home page as the account-opening URL. Open account uses `https://www.sinotrade.com.tw/openact?strProd=0254&strWeb=0684&s=013299&utm_source=shioaji`; API Key and CA use `https://www.sinotrade.com.tw/newweb/PythonAPIKey/`; stock signing uses `https://www.sinotrade.com.tw/newweb/signCenter/S_openAPI/`; futures/options signing uses `https://www.sinotrade.com.tw/newweb/signCenter/F_openApi/`; US stocks (sub-brokerage) signing uses `https://www.sinotrade.com.tw/newweb/signCenter/H_openApi/`. Never write "same page"/"同上頁面" for API Key or CA when the previous row is a signing page.
- Never describe the stock / futures / US-stock signing pages as places to apply for API Key / Secret Key. Those pages are only for agreement signing; key creation happens only on the API management page.
- Never ask the user to paste API Key, Secret Key, CA password, or certificate contents into chat, even "temporarily" or "for this conversation". Ask them to save/edit secrets locally instead.
- Do **not** move into installation, project setup, `.env`, `.venv`, `uv sync`, code examples, local file inspection, or order examples until the user confirms the relevant onboarding gates are done or explicitly asks for that technical step.
- For a confirmed/likely first-time user, use this first-response shape and stop there until they answer: "可以，我們一步一步來。Shioaji 不是只安裝套件就能用，前面要先確認永豐帳戶與 API 開通狀態。第一步先確認：你目前已經有永豐證券或期貨帳戶嗎？你想開通的是證券、期貨/選擇權，還是兩者都要？"
- For signing, give the direct product page, not the generic signing center: stock <https://www.sinotrade.com.tw/newweb/signCenter/S_openAPI/>; futures/options <https://www.sinotrade.com.tw/newweb/signCenter/F_openApi/>; US stocks (sub-brokerage) <https://www.sinotrade.com.tw/newweb/signCenter/H_openApi/>.

**只有在知道或明顯推斷使用者沒用過 Shioaji、第一次使用、不知道怎麼開始、或尚未完成永豐 API 開通時，才走首次使用者流程。不要把所有寬泛「我想用 shioaji」都預設為零經驗。確認/推定為首次使用者後，「請一步一步帶我」「慢慢來」「從零開始」代表沿著開通流程逐步確認,不是允許檢查 workspace 或建立本機入門專案。使用者回答第一個開通問題前,不要執行命令、列出檔案、提 Python 版本、提既有專案、提本機環境。第一步是資格/開通確認，不是技術設定：先確認是否已有永豐證券/期貨帳戶、要用證券或期貨/選擇權、API Key/Secret、API 約定書簽署、模擬登入/下單測試、正式環境 CA、正式就緒檢查。開戶後要建立 API Key 與 Secret Key,並簽署對應商品 API 約定書(先確認證券、期貨/選擇權、美股哪些已簽署,再簽未簽署的);兩者順序不限,但都要在模擬測試前完成。簽署頁不會發 API Key,也不可稱為申請金鑰頁。兩者完成後不要直接跳 CA,先跑模擬登入/下單測試。CA 下載在 API 管理頁,不是簽署頁。整理步驟表時每列都要寫明正確 URL;開戶不可使用永豐首頁,必須使用指定開戶頁;API Key 與 CA 不可寫「同上頁面」指向簽署頁。絕對不要要求使用者把 API Key、Secret Key、CA 密碼或憑證內容貼到對話,即使說只暫時使用也不行。除非使用者確認相關前置已完成或明確要求該技術步驟，否則不要進入安裝、`.env`、`.venv`、`uv sync`、程式碼範例、專案檔案檢查或下單範例。**

**Cross-access-layer response guardrails / 跨層回應守則：**

- Do not infer HTTP/SSE/CLI fields from Python wrapper attributes.
- Other languages (JS/Go/Rust/C#/C++/Java) use HTTP/SSE response shapes, not Python objects.
- If a response contains `success=false`, an error code, or an operation status/message, branch on that field before continuing.
- Empty lists and `PendingSubmit` are not final failure/success signals; check the matching functional reference before deciding the next step.

**Token-efficient lookup / 精簡載入：**

- Choose the functional reference first; search inside it for endpoint, method, error text, response type, or headings like `Response and Decision Summary`, `Prerequisites`.
- Read the smallest matching section before loading long examples.
- Load CLI/HTTP/language references only when implementation details (transport setup, SSE parser, auth/error handling, OpenAPI generation) are needed; keep endpoint-specific payload and response decisions in the functional reference.

---

## Task Routing — "I want to..." / 任務路由

For most tasks, load only 1-2 files. Use both axes: **what** (task) + **how** (access method).

Routing rule: choose the functional reference first, then add the access-method reference only when needed. Functional references own the workflow, payload rules, response shapes, and decision logic for that task. Language references explain how to send requests, receive responses, stream SSE, add auth headers, handle errors, and generate typed clients; they must not restate endpoint-specific business rules. Use [HTTP_API.md](references/HTTP_API.md) for endpoint inventory and `/openapi.json` for exact installed-server schemas.

### Axis 1: What do you want to do? / 任務

| Task | Load File |
|------|-----------|
| Understand the architecture: process model, connections, timeout layering, streaming vs request-reply, state | [CONCEPTS.md](references/CONCEPTS.md) |
| Migrate legacy code or fix deprecated Shioaji idioms | [MIGRATION.md](references/MIGRATION.md) |
| Install, login, API keys, CA cert, simulation, env vars, constants | [PREPARE.md](references/PREPARE.md) |
| Install this Shioaji plugin/skill into Claude, Codex, Cursor, or another agent environment | [AGENTS.md](references/AGENTS.md) |
| Use or troubleshoot `agent_harness`, approval capabilities, protected HTTP mutations, `X-Shioaji-Agent-Capability`, or mutation `403` responses | [AGENT_HARNESS.md](references/AGENT_HARNESS.md) + the matching order/reserve reference |
| Contract V2 lookup, typed info, lazy cache behavior, update events, or 1.5 `api.Contracts` compatibility | [CONTRACTS.md](references/CONTRACTS.md) (+ [CONTRACT_FIELDS.md](references/CONTRACT_FIELDS.md) for full Info field lists) |
| Orders, callbacks/HTTP SSE, event IDs, historical empty IDs, deduplication and sequence gaps / 股票／期貨／選擇權／美股下單、改單、刪單；主動回報、事件 ID、歷史空 ID、去重與跳號 | [ORDERS.md](references/ORDERS.md) |
| Build or enumerate combo contracts with `api.contracts.combo_futures`; validate managed `BaseContract` vs legacy directed `ComboBase` legs; subscribe/query futures combo market data; place, price, cancel, or troubleshoot combo orders; derive canonical leg order/actions and `combo_type`; use `update_combostatus` / `list_combotrades` | [COMBO_ORDERS.md](references/COMBO_ORDERS.md) |
| Reserve shares for disposition/attention stocks | [RESERVE.md](references/RESERVE.md) |
| Subscribe real-time quotes, tick/bidask/quote/index callbacks, realtime KBar 即時K棒, SSE streams | [STREAMING.md](references/STREAMING.md) |
| Query authoritative index components or subscribe enriched index data 即時加值資料: calculated index 自算指數, index-components rankings/group projections 成分股排行與產業群組投影, legacy index/industry contribution | [STREAMING_ENRICHED.md](references/STREAMING_ENRICHED.md) |
| Subscribe market signals 市場訊號: price-limit alerts 漲跌停訊號, rapid price moves 急拉急殺, volume burst 爆量大單, simtrade/suspend status filter 試撮/暫停 | [STREAMING_SIGNALS.md](references/STREAMING_SIGNALS.md) |
| **Historical** ticks, K-bars (date-range query 歷史K棒區間查詢), snapshots, ranking scanners 盤後排行 `api.scanners`, credit enquiry | [MARKET_DATA.md](references/MARKET_DATA.md) |
| Account balance, margin, positions, P&L, settlements, limits, US (IntlAccount) positions/P&L/dividends | [ACCOUNTING.md](references/ACCOUNTING.md) |
| Manage watchlists (CRUD, add/remove contracts) | [WATCHLIST.md](references/WATCHLIST.md) |
| Non-blocking mode, quote binding, stop orders, advanced patterns | [ADVANCED.md](references/ADVANCED.md) |
| Interpret an error code / error message the user received, order rejection reasons | [ERROR_CODES.md](references/ERROR_CODES.md) (+ [TROUBLESHOOTING.md](references/TROUBLESHOOTING.md)) |
| Errors, connection issues, troubleshooting | [TROUBLESHOOTING.md](references/TROUBLESHOOTING.md) |
| Inspect Server dashboard request rates, per-endpoint latency/errors, desired subscriptions versus physical topics, or configure Parquet monitoring history | [OBSERVABILITY.md](references/OBSERVABILITY.md) |

### US Stocks / 美股

US stocks (1.8.0) reuse the same functions; each functional reference has a US section. Load the one for the task:
美股（1.8.0 起）沿用同一組函式，各功能文件都有美股一節，依任務載入：

| US task 美股任務 | Load |
|---|---|
| Look up US contracts, `UsStockInfo` fields, exchanges, code tables 美股商品檔 | [CONTRACTS.md § US Stocks](references/CONTRACTS.md#us-stocks-美股) + [CONTRACT_FIELDS.md § UsStockInfo](references/CONTRACT_FIELDS.md#usstockinfo-attributes-美股資訊屬性) |
| Place / reduce / cancel US orders, IntlAccount, price and time-in-force rules, local errors, reservation orders 美股下單、減量、刪單 | [ORDERS.md § US Stock Orders](references/ORDERS.md#us-stock-orders-美股下單) |
| US order reports `IntlOrder` / `IntlDeal`, `event_id` gaps, reconciliation with `update_status` 美股回報與對帳 | [ORDERS.md § US Order Reports](references/ORDERS.md#us-order-reports-美股回報) |
| US positions, tax lots, realized P&L, dividends; what IntlAccounts cannot query yet 美股庫存、損益、股利 | [ACCOUNTING.md § IntlAccount](references/ACCOUNTING.md#intlaccount-美股帳戶) |
| US tick / bid-ask quotes (`QuoteType.Tick` = trimmed: regular-session last-price trades plus extended-hours round-lot trades, `QuoteType.TickFull` = every trade incl. odd lots, US only), halts, trade condition codes 美股即時報價（Tick 精簡、TickFull 全部成交）、暫停、成交條件碼 | [STREAMING.md § US Quotes](references/STREAMING.md#us-quotes-美股行情) |
| US indices (NASDAQ `COMP`, `NDX`, ..., 1.8.1): contracts via `security_type="IND"`, quotes on `on_quote_idx_v1` 美股指數 | [CONTRACTS.md § US Indices](references/CONTRACTS.md#us-indices-美股指數) + [STREAMING.md § US Index Quotes](references/STREAMING.md#us-index-quotes-美股指數行情) |
| US snapshots (`UsSnapshot`, mixed with Taiwan), historical ticks (`UsTicks`, UTC times, 100000-row cap) and K-bars 美股快照、歷史逐筆與 K 棒 | [MARKET_DATA.md § US Market Data](references/MARKET_DATA.md#us-market-data-美股歷史行情與快照) |
| US stocks in watchlists 美股自選股 | [WATCHLIST.md § US Stocks](references/WATCHLIST.md#us-stocks-美股自選股) |
| US over CLI / HTTP | [CLI.md](references/CLI.md) / [HTTP_API.md](references/HTTP_API.md) (search `US` / `Intl`) |

HK and US options/futures are not supported.
港股與美股期權、期貨不支援。

**Common confusions 容易混淆（選檔前先看）:**

| Want 要的 | Not 不是 | Load |
|---|---|---|
| Realtime KBar push 即時K棒推送 (`QuoteType.KBar`, SSE `stream/data/kbar`) | Historical K-bars 歷史K棒查詢 (`api.kbars()`, `POST /api/v1/data/kbars`) | [STREAMING.md](references/STREAMING.md); historical → [MARKET_DATA.md](references/MARKET_DATA.md) |
| Realtime signal push 即時訊號推送 (`subscribe_scanner`: 漲跌停/急變/爆量/試撮) | Ranking query 盤後排行查詢 (`api.scanners(ScannerType…)`) | [STREAMING_SIGNALS.md](references/STREAMING_SIGNALS.md); ranking → [MARKET_DATA.md](references/MARKET_DATA.md) |
| KBar/enriched dedicated HTTP routes 專屬端點 (`/stream/subscribe/kbars`, `/stream/subscribe/calculated_index`, …) | Generic 通用 `/stream/subscribe` (tick/bidask/quote only) | [STREAMING.md](references/STREAMING.md) / [STREAMING_ENRICHED.md](references/STREAMING_ENRICHED.md) |

### Axis 2: What language/access method? / 語言或存取方式

| Access Method | Additional File | Notes |
|---------------|-----------------|-------|
| **Python** (sync or async) | None — task refs include Python examples | Default path |
| **CLI** (`shioaji` command) | [CLI.md](references/CLI.md) | Task ref (concept) + CLI.md (commands) |
| **HTTP API** (any language) | [HTTP_API.md](references/HTTP_API.md) | Canonical endpoint inventory |
| **JavaScript/TypeScript** | [JAVASCRIPT.md](references/JAVASCRIPT.md) | HTTP/SSE client patterns |
| **Go** | [GO.md](references/GO.md) | HTTP/SSE client patterns |
| **C/C++** | [CPP.md](references/CPP.md) | HTTP/SSE client patterns |
| **C#** | [CSHARP.md](references/CSHARP.md) | HTTP/SSE client patterns |
| **Rust** | [RUST.md](references/RUST.md) | HTTP/SSE client patterns |
| **Java/Kotlin** | [JAVA.md](references/JAVA.md) | HTTP/SSE client patterns |

**Python users**: load only the task reference (Axis 1).
**CLI users**: load the task reference + CLI.md.
**Other languages**: load the task reference + language reference. For example, "use JS to place an order" means load [ORDERS.md](references/ORDERS.md) for payload and `Trade` decision logic, plus [JAVASCRIPT.md](references/JAVASCRIPT.md) for `fetch`/SSE implementation patterns.

For installation, first-use setup, API keys, signing, CA, login, and readiness checks, load [PREPARE.md](references/PREPARE.md).
安裝、首次開通、API 金鑰、簽署、CA、登入與就緒檢查請讀 [PREPARE.md](references/PREPARE.md)。

---

## Simulation vs Production Safety / 模擬與正式環境安全

> **WARNING 警告**: Always verify the server mode before placing orders. Production mode executes real trades with real money.
> 下單前務必確認伺服器模式。正式環境會使用真實資金進行真實交易。

- **Default**: simulation mode (no flag needed)
- **Check mode**: `shioaji server check` (CLI) or `GET /api/v1/info` (HTTP — returns `simulation` field)
- **Switch to production 切換至正式環境**: `shioaji server start --production` or `SJ_PRODUCTION=true`
- **Switch back to simulation 切回模擬環境**: `shioaji server stop` then `shioaji server start` (without `--production`)

---

## Rate Limits / 速率限制

Treat limits as guardrails, not as the starting point for API design. Start
from the correct Shioaji workflow: keep one logged-in client/server session per
user process, reuse subscriptions instead of polling, batch or cache repeated
lookups when the functional reference recommends it, and retry only after
checking the response meaning. Correct usage should stay far away from these
limits; hitting them usually means a loop, reconnection pattern, polling design,
or error-retry path is wrong and should be fixed rather than worked around.

使用限制是防濫用邊界，不是設計用法的出發點。回答或實作時先從正確
Shioaji 使用方式開始：每個使用者行程維持一個已登入 client/server
session、用訂閱取代輪詢、依功能參考建議批次或快取重複查詢，並且先判斷
response 意義再 retry。正確用法會離這些限制很遠；若碰到限制，通常代表
迴圈、重連、輪詢或錯誤重試路徑有問題，應修正用法而不是設法貼著限制跑。

| Category | Limit |
|----------|-------|
| Daily Traffic | 500MB–10GB (based on trading volume) |
| Quote Query | 50 requests / 10 sec |
| Accounting Query | 25 requests / 5 sec |
| Connections | 5 per person ID |
| Daily Logins | 1000 times |

Source 來源：[Shioaji 使用限制](https://sinotrade.github.io/zh/tutor/limit/)

---

## Trading Rule Sources / 交易規則來源

Exchange trading rules in this skill (sessions, order type combinations, odd lots, price changes) summarize the official pages below; when they disagree, the official page wins.
本 skill 中的交易規則（交易時段、委託組合、零股、改價）摘錄自以下官方網頁；如有出入，以官方網頁為準。

- [TWSE 集中市場交易制度介紹](https://www.twse.com.tw/zh/products/system/trading.html)
- [TPEx 盤中全面逐筆交易專區](https://www.tpex.org.tw/zh-tw/mainboard/trading/rules/continuous.html)
- [TAIFEX 委託單種介紹](https://www.taifex.com.tw/cht/4/oamIntroduction)

---

## Error Handling / 錯誤處理

HTTP API returns JSON errors: `{"code": 400, "message": "...", "details": "..."}`

Check the task reference before retrying. For example, empty market-data responses, `PendingSubmit` order status, and `success=false` subscription responses each require different next steps.

---

## Logout / 登出

```python
api.logout()
```

---

For task examples, see the functional reference (Axis 1). For transport and client patterns, see the language reference (Axis 2).
任務範例請見功能參考（軸 1）；傳輸與客戶端模式請見語言參考（軸 2）。
