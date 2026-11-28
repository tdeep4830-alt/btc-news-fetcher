# PRD — btc-news-fetcher（第一階段：重構 + 修已知 bug，不加功能）

- 日期：2026-11-28（UTC）
- 作者：architect profile
- 狀態：**已批准**（Toby 2026-11-28 裁決 D-01…D-09 全數凍結；可拆 ticket、可寫 code）
- 依據：`docs/CONTEXT.md`（project 憲法）、`docs/research/discovery-2026-11-28.md`（741 行研究報告，已由 orchestrator 驗證）、`src/fetch_btc_news.py`（308 行）、`tests/test_fetch_btc_news.py`（345 行）、`tests/conftest.py`（68 行）。

> 本文件係規劃文件，唔係實作。所有「修好後行為」都係**設計目標**，未有一行 code 寫咗。

---

## Change Log

> 2026-11-28 Toby 裁決 D-01…D-09（凍結）後，本文件由「初稿」更新為「已批准」。逐項記錄改動；任何同裁決不一致嘅內容都已同步。

| # | 改動章節 | 改咗乜 | 依據 |
| --- | --- | --- | --- |
| 1 | §4 F-04 | 修自指錯誤：依賴由「T-007、T-008」改為只「T-007」（T-008 即 F-04 自己） | 內部修正 |
| 2 | §8 D-01、§4 F-02、§6 A-03 | 裁定：唔收非 BTC 幣圈新聞，過濾規則行 strict BTC-only；A-03「btc_focused 餵任意標題」改為「餵含 BTC 標題」 | Toby 2026-11-28 D-01 |
| 3 | §8 D-02、§4 F-11 | 裁定：保留 Google News + per-source cap = 每來源最多 3 篇 | Toby 2026-11-28 D-02 |
| 4 | §8 D-03、§4 F-12、§2 | 裁定：📝 summary 行維持現狀；F-12 defer，另開 issue，唔入今次 ticket | Toby 2026-11-28 D-03 |
| 5 | §8 D-04、§4 F-13、§2 | 裁定：Bitcoin Magazine URL `/.rss/full` → `/feed` 當「修 bug」；加新來源 out of scope，另開 issue | Toby 2026-11-28 D-04 |
| 6 | §8 D-05、§4 F-10 | 裁定：Blockworks 保留 + 健康 warning，但唔加 `max_age_days` 過濾；F-10 只做「太舊 → stderr warning」 | Toby 2026-11-28 D-05 |
| 7 | §8 D-06、§4 F-01 | 裁定：移除 HEADERS 嘅 `br`（改 `gzip, deflate`），零新 dependency | Toby 2026-11-28 D-06 |
| 8 | §8 D-07、§4 F-09、§5.5 | 裁定：`ZoneInfo("Asia/Hong_Kong")` 寫死，唔靠 `TZ` | Toby 2026-11-28 D-07 |
| 9 | §8 D-08、§6 A-01 | 裁定：今次唔補 CI；明寫「測試通過」只靠本地實跑 | Toby 2026-11-28 D-08 |
| 10 | §8 D-09、§5.3 | 裁定：准許 F-06 ticket 同步更新 `tests/conftest.py` 嘅 `_isolate` fixture（只改隔離方式，唔改 assert） | Toby 2026-11-28 D-09 |
| 11 | §4 F-08 | 收窄範圍：只加 `updated_parsed` fallback（published→updated→now），「unknown 排最後」defer 另開 issue（避免改現有 test） | 內部修正（同 D-09「唔改 test assert」一致） |
| 12 | §9 | Ticket 列表同步裁決（T-001…T-014；F-12 除外；另開 issue：新來源、F-12、F-08「unknown」部分） | Toby 2026-11-28 全數裁決 |

---

## 1. 背景同目標

btc-news-fetcher 從 8 個 RSS 來源抓 Bitcoin 新聞、去重排序、加 BTC 現價、經 Telegram 推送，係 Toby 嘅 Hermes Agent 財經助手 skill 之一。呢個 repo 係 **AI Develop Team 嘅第一個試行 project，目的係測試成條開發流程（PRD → ticket → build → audit → 部署），唔係加新功能**（CONTEXT §1）。

而家個 script 表面上「行到」：45 個 test passed、Telegram 照出 10 條。但研究報告證實 **8 個來源有 4 個靜靜死咗**（brotli 解碼失敗 3 個 + Bitcoin Magazine feed 路徑失效 1 個），實際輸出 100% 嚟自 Google News，而 Google News 嘅 summary 同 link 都冇資訊價值。程式照樣 exit 0，冇任何 alert。

本 PRD 嘅目標：喺「唔改輸出格式、唔改 CLI、唔加新功能」嘅硬約束下，定出一份可以拆成 ticket 嘅重構 + 修 bug 計劃，令 (a) 4 個死來源復活或明確報錯、(b) 5 條 xfail 全部轉正、(c) 重構拆模組之後行為同而家一致。

---

## 2. 範圍表（In / Out）

### In scope（全部嚟自 CONTEXT §2 喺範圍內一欄）

| 項目 | 內容 |
| --- | --- |
| 重構 | 拆模組、移走全域狀態、加 type hints |
| 補測試 | 修 `tests/` 入面 5 條 xfail 已知問題；為「未有 test 嘅已知問題」補 characterization test |
| 錯誤處理/logging | 來源層三態（ok / parse_error / no_match）、stderr 分辨、健康檢查 warning |

### Out of scope（每項寫「為什麼唔做 + 幾時再考慮」）

| 項目 | 為什麼唔做 | 幾時再考慮 |
| --- | --- | --- |
| 新功能（AI 摘要、網頁 dashboard、DB、async 抓取） | CONTEXT §2 明文 out of scope；呢個 project 係試行流程，唔係加功能 | 試行流程跑通、Toby 開新 issue 之後 |
| 改輸出格式（Telegram 訊息欄位/emoji/分隔線、GN `📝` 行抑制） | CONTEXT §2 明文「要同而家一樣」 | D-03 已裁決「唔改」；F-12 defer，另開 issue 等第二階段 |
| 改 CLI 參數（`--telegram`/`--brief`/`--limit`） | CONTEXT §2 明文要保留 | 冇計劃 |
| 換 HTTP client（httpx） | 研究報告 §6.2 結論：會重寫成個網絡層 + 15+ 處 test mock，churn 最大、收益唔值 | 將來要 async 並行抓 8 個 feed（慳 ~3 秒）先評估 |
| 加 tenacity | 研究報告 §6.4 結論：retry 只係 ~12 行、已有 3 條 test 鎖住，tenacity 反而難寫 per-status 分支 | 冇計劃 |
| 新增來源（Bitcoin.com News、Bitcoin Optech） | CONTEXT §2 範圍表寫明「新來源」out of scope | D-04 已裁決 out of scope，另開 issue |
| `max_age_days` 過濾（Blockworks 停更文章唔收錄） | D-05 裁決：屬「新增過濾行為」，會改變輸出語意，超出「重構＋修 bug」範圍 | 見 D-05；另開 issue 先評估 |
| 裝 brotli 保住壓縮率 | D-06 裁決：移除 `br`、零 dependency 係首選；頻寬差 <1MB 冇意義 | 若部署目標（Docker/ARM）需要，再開 issue |
| 部署 production | CONTEXT §8 明文要 Toby 批准，Coder/QA 唔可以部署 | 全部 ticket 驗收後，由 Toby 批 |

---

## 3. 現況量化

> 所有數字標明來源。我（architect）自己只做咗基線 pytest 重跑同 source 逐行核對；其餘數字引用研究報告（已由 orchestrator 驗證）。

### 3.1 測試基線

```
$ cd /srv/projects/btc-news-fetcher && PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests \
    /home/hermes/.hermes/profiles/studio-orchestrator/cache/venvs/btc-news-fetcher/bin/python \
    -m pytest tests -q -p no:cacheprovider
45 passed, 5 xfailed
```

- 我實測：**45 passed, 5 xfailed**（0.61s；研究報告 0.19s，時長會浮動，唔影響結論）。
- 5 條 xfail 逐條對得上 CONTEXT §6（研究報告 §1.2）。

### 3.2 來源健康（研究報告 §2.2、§3.2）

- **8 個來源有 4 個死（50%）**：
  - CoinDesk / CoinTelegraph / Blockworks：server 回 `content-encoding: br`，環境冇 brotli decoder（`brotli=None`、`brotlicffi=None`），`r.content` 係壓縮二進位 → `feedparser` `bozo=1, entries=0`。
  - Bitcoin Magazine：`/.rss/full` 301 去一篇 HTML 文章頁（`text/html`），即使移除 br 都仍然 0 篇 → **獨立第二個故障**（研究報告 §2.3）。
- 其餘 4 個健康：The Block 20 篇、Decrypt 35 篇、Google News 97 篇、Google News ZH 81 篇（研究報告 §2.2 表）。
- **移除 br 後**（`Accept-Encoding: gzip, deflate`）：CoinDesk 25 篇、CoinTelegraph 30 篇、Blockworks 50 篇；Bitcoin Magazine 仍然 0（研究報告 §3.2b）。經 production 過濾+去重後：16 / 19 / 20 篇（研究報告 §3.2c）。

### 3.3 真實輸出（研究報告 §3.4、§0）

- 現況 production 輸出：`總數=10，來源分佈=Counter({'Google News': 9, 'Google News ZH': 1})` → **Top 10 100% 嚟自 Google News**，其餘 6 個來源全滅。
- 修好 br 之後：`Top10 = Counter({'Google News': 7, 'CoinTelegraph': 2, 'CoinDesk': 1})` → Google News 仍然佔 70%。

### 3.4 Google News 質素（研究報告 §0、§7 F1/F2/F3）

- `summary` 中位數 **91%** 就係標題本身（`<a>標題</a>&nbsp;&nbsp;來源`），`&nbsp;` 未 unescape。
- 100 條 `link` 全部係 `news.google.com/rss/articles/...`，跟一條跳去 `consent.google.com`，唔係原文。
- 標題截斷：實測 3/97（3.1%），唔係「Top 5 全部截斷」（研究報告 §7 F4，部分 unverified）。

### 3.5 過濾雜訊（研究報告 §4.2）

- CoinTelegraph 收 19 篇 → **16 篇標題冇 BTC（84%）**；Blockworks 收 20 篇 → **18 篇（90%）**。觸發詞主要係 `crypto`（substring 比對）。
- Google News ZH 100 條 → 92 條標題有 BTC，**8 條完全無 BTC**（USDC 成交量、ETH 行情），證明 `btc_focused=True` 全收有漏。

### 3.6 其他 bug 實測（研究報告 §4.3、§4.5、§7 F11）

- `fetch_btc_price()` 遇 CoinGecko 回 200 + `{}` → `{'price': 0, 'change_24h': 0, 'source': 'CoinGecko'}`（Telegram 出 `$0`）。
- 最後一次 429 照 sleep：實測 `sleeps=[5,10], sum=15`（唔係 CONTEXT 寫嘅 10 秒）。
- 全域 `cache_title_set`：同一 process 第二次 `fetch_news()` 回 **0 篇**。
- Blockworks feed 最新一篇 = **325.1 日前**（2026-01-07），係「活住但停更」嘅僵屍 feed。
- Host 時區 = **UTC**（`/etc/timezone=Etc/UTC`，`TZ` env 空），`format_full`/`format_brief` 標頭顯示 UTC。

---

## 4. 問題清單

> 編號 F-01…。每條：一句描述、根因（檔案:行號）、現在 vs 修好後、測試方法（可執行）、嚴重性、依賴。

### F-01 — `Accept-Encoding` 宣告 `br` 但冇 brotli decoder，3 個來源靜靜死

- **根因**：`src/fetch_btc_news.py:40`（`"Accept-Encoding": "gzip, deflate, br"`）；`requirements.txt` 冇 brotli。
- **現在行為**：CoinDesk/CoinTelegraph/Blockworks server 回 `br`，`requests` 唔 raise，直接交壓縮 bytes 俾 `feedparser.parse()`（`:158`）→ `bozo=1, entries=0`；log 寫「共 0 篇文章，無符合 BTC 條件」。
- **修好後行為**（D-06 裁決）：移除 `br`，3 個來源正常 parse（raw entries 25/30/50，研究報告 §3.2b）。
- **測試方法**：
  - `test_accept_encoding_matches_installed_decoders`（`tests/test_fetch_btc_news.py:186-189`）由條件式 xfail 轉普通 test，直接刪 `@pytest.mark.xfail` 保留 assert。
  - 新增：assert `"br" not in m.HEADERS["Accept-Encoding"]`。
  - 新增（最重要）：餵一段「真 brotli 壓縮嘅 RSS bytes」俾 `fetch_feed`（fixture 放 `tests/fixtures/`），assert 要麼成功 parse 出 entries、要麼明確報錯，**唔可以靜靜回 `[]`**（研究報告 §4.1 test B）。
- **嚴重性**：極高（P1）。4 個死來源之中 3 個（CoinDesk／CoinTelegraph／Blockworks）死亡嘅直接原因，且「靜靜死」；Bitcoin Magazine 係**另一故障**（路徑 301），見 F-13。
- **依賴**：F-07（T-002）先落地，test B 先可以 assert「明確報錯」。

### F-02 — substring 關鍵字比對令非 BTC 幣圈新聞收錄（`crypto` 命中）

- **根因**：`src/fetch_btc_news.py:89`（`any(kw in title ...)` 純 substring）+ 關鍵字表 `:59-70`（`lightning` `:66`、`crypto` `:69`）。
- **現在行為**：`lightning` 命中天氣新聞（test canary）；真流血係 `crypto`：CoinTelegraph 84%、Blockworks 90% 收錄文章標題冇 BTC（研究報告 §4.2）。
- **修好後行為**（D-01 裁決，strict BTC-only）：非 BTC 幣圈新聞（ETH/HYPE/USDC）**唔收**。`lightning`/`crypto`/`cryptocurrency`/`digital asset` 呢類寬關鍵字唔再單獨觸發收錄；`btc_focused=True` 來源亦要過「標題或 body 含 BTC 特定關鍵字」先收，唔再「全部收錄」。
- **測試方法**：
  - `test_lightning_weather_news_rejected`（`:57`）xfail → 普通 test。
  - 新增：`crypto exchange hacked`、`Ethereum ETF inflows`、`Solana outage`、`USDC 成交量`、`ETH 行情` 等全部 assert reject（鎖死 strict BTC-only）。
  - 新增：`btc_focused=True` 來源標題完全無 `bitcoin|btc|比特幣` 都要 reject（用 Google News ZH 真實 8 篇做案例）。
- **嚴重性**：高（P2）。直接影響「BTC 每日摘要」相關性。
- **依賴**：無（D-01 已裁決）。

### F-03 — CoinGecko 空 payload 回 `$0`，冇 fallback Binance

- **根因**：`src/fetch_btc_news.py:222-224`（`btc = data.get("bitcoin", {})` → `price=0, change_24h=0` 直接 return）。
- **現在行為**：CoinGecko 回 200 + `{}` → `{'price': 0, 'change_24h': 0, 'source': 'CoinGecko'}` → Telegram 出 `💰 現價: $0 USD`，比冇價格更誤導。
- **修好後行為**：`usd` 唔存在／非 number → `continue` 落 Binance；「有 `usd` 但冇 `usd_24h_change`」嘅半成功，按 PRD 選定（建議：change 缺失當 0，但仍用 CoinGecko 嘅 price）。
- **測試方法**：
  - `test_coingecko_empty_payload_falls_back`（`:253`）xfail → 普通 test。
  - 新增：`{"bitcoin": {"usd": 95000}}`（缺 24h change）→ 選定行為；`{"bitcoin": {"usd": null}}` → fallback Binance。
- **嚴重性**：高（P3）。
- **依賴**：無。

### F-04 — 去重 key 只用標題頭 60 字，誤殺唔同文章

- **根因**：`src/fetch_btc_news.py:165`（`title_key = ...[:60]`）+ `:203`（`key = art["title"].lower()[:60]`），兩處都係 60 字。
- **現在行為**：357 篇 8 組碰撞、吞 8 篇；其中 6 組係「真重複」（Google News 版 vs 原站版，合併係想要嘅效果），**2 組真誤殺**（唔同 publisher 用同一標題模板）；中文 60 字（≈20 個中文字）更短，資訊量更少。
- **修好後行為**：去重 key 改為「正規化完整標題」（lowercase → 去 ` - Publisher` 尾綴 → 去標點 → collapse whitespace）+ `link` 正規化（去 query/fragment/尾斜線）雙 key；「原站 vs GN（多了 ` - Publisher`）」當同一篇，「兩 publisher 同標題」收 2 篇。
- **測試方法**：
  - `test_different_articles_with_same_prefix_kept`（`:216`）xfail → 普通 test。
  - 新增：原站標題 vs GN 標題（多 ` - Publisher`）→ assert 收 1 篇；兩個唔同 publisher 同標題 → assert 收 2 篇。
- **嚴重性**：中（P4）。
- **依賴**：T-007（兩次去重合併，先於本項）。

### F-05 — 最後一次 429 之後仲 sleep

- **根因**：`src/fetch_btc_news.py:145-149`（`if r.status_code == 429:` 無判斷 `attempt == retries-1`）。
- **現在行為**：`sleeps=[5,10], sum=15`（實測 15 秒，唔係 CONTEXT 寫嘅 10 秒）；而且 429 真實發生過（研究報告 §7 F12）。
- **修好後行為**：`if attempt < retries - 1: time.sleep(wait)`；`sum(sleeps) == 5`。
- **測試方法**：
  - `test_no_sleep_after_final_429`（`:174`）xfail → 普通 test，`assert sum(sleeps) == 5`。
  - 新增：`retries=3` 時 sleep 序列 = `[5, 10]`（無尾隨 15）。
- **嚴重性**：低（P5）。
- **依賴**：無。

### F-06 — 全域 `cache_title_set` 跨 call 保留，第二次 `fetch_news()` 回 0 篇

- **根因**：`src/fetch_btc_news.py:56`（module-level `cache_title_set = set()`）+ `:165-168`（`fetch_feed` 內 add）。
- **現在行為**：同一 process 第二次 `fetch_news()` 回 0 篇（研究報告 §7 F11 實測）；`fetch_news` 嘅第二次去重（`:201-206`）變成死 code。今日 cron 每次起新 process 所以未中，但任何「一 process 跑多次」都會靜靜出 0 篇。
- **修好後行為**：去重狀態唔可以係 module-level global；改為 per-call 參數／instance 狀態。`fetch_feed` 同 `fetch_news` 嘅兩次去重合併成一次。
- **測試方法**：
  - 新增 characterization test：同一 process 連續兩次 `fetch_news()` 各自返到結果（第二次唔係 0）。
  - 注意：現有 `tests/conftest.py:14-21` `_isolate` fixture 引用 `m.cache_title_set.clear()`；修 F-06 要同步更新呢個 fixture（D-09 已裁決准許）。
- **嚴重性**：高。
- **依賴**：無（D-09 已裁決：准許同步改 conftest fixture）。

### F-07 — 「解析失敗」同「冇 BTC 新聞」log 唔分（靜靜失敗）

- **根因**：`src/fetch_btc_news.py:178-182`（`if articles: ... else: print("共 {total} 篇文章，無符合 BTC 條件")`）；`feed.bozo` 冇判斷；`:150-155` 只查 HTTP 200 + bytes ≥ 200，壓縮垃圾 7KB 過關。
- **現在行為**：4 個來源死咗，log 照寫「共 0 篇文章，無符合 BTC 條件」，exit code 0，Telegram 照出，**冇任何 alert**。研究報告 §10 明言呢個先係最大風險。
- **修好後行為**：來源層分三態 `ok` / `parse_error` / `no_match`；`feed.bozo` 真時行 `parse_error`，stderr 明確寫「解析失敗」+ `bozo_exception`；`no_match` 先至寫「無符合 BTC 條件」；全部來源 `parse_error` 時 exit 1。
- **測試方法**：
  - 新增：餵 `feedparser` 會 `bozo=1` 嘅 bytes → assert `fetch_feed` 行 parse_error 分支 + `capsys` 驗 stderr 有「解析失敗」。
  - 新增：餵正常但無 BTC 嘅 feed → assert stderr 有「無符合 BTC 條件」而唔係「解析失敗」。
- **嚴重性**：極高。防將來同類 bug 再靜靜死。
- **依賴**：無（甚至應先於 F-01，做「保險絲」）。

### F-08 — 冇日期文章用 `now` 排最前（潛在）

- **根因**：`src/fetch_btc_news.py:107-113`（`parse_published_time` 只睇 `published_parsed`，冇 fallback 去 `updated_parsed`；兩者都冇就 `return datetime.now(timezone.utc)`）。
- **現在行為**：現有 8 來源實測**冇一篇缺日期**（研究報告 §7 F6），所以係潛在問題；但若將來來源只有 `updated_parsed`，會靜靜用「而家」→ 排最前。
- **修好後行為**：fallback 次序 published → updated → now（保留 `now` 做最後 fallback）。
  - ⚠ 初稿原本寫「unknown 排最後」，但咁會改動現有 test `test_missing_date_falls_back_to_now`（`tests/test_fetch_btc_news.py:69-71`，鎖住「兩者都冇 → now」），違反 D-09「唔改 test assert」。所以本項收窄為「加 `updated_parsed` fallback」，唔改「兩者都冇」嘅行為；「unknown 排最後」另開 issue 等第二階段。
- **測試方法**：
  - 新增：`entry(published_parsed=...)` → 用 published（已有 test 鎖住）；只有 `updated_parsed` → 用 updated；兩者都冇 → 仍然 `now`（現有 test 鎖住，唔改）。
- **嚴重性**：中。
- **依賴**：無。

### F-09 — `format_full`/`format_brief` 用 `datetime.now()` 跟 host 時區（UTC）

- **根因**：`src/fetch_btc_news.py:233`（`format_full`）、`:256`（`format_brief`）`datetime.now().strftime(...)`。
- **現在行為**：host 實測 UTC → 訊息標頭顯示 UTC，香港用戶覺得「時間唔對」。（文章 `time_ago` 用 UTC aware 係啱嘅。）
- **修好後行為**（D-07 裁決）：標頭時間用 `ZoneInfo("Asia/Hong_Kong")` 寫死。
- **測試方法**：
  - 新增：`format_full`/`format_brief` 標頭時間 assert 喺 `Asia/Hong_Kong` 時區（monkeypatch 固定時間）。
- **嚴重性**：低-中。
- **依賴**：無（D-07 已裁決）。

### F-10 — 僵屍 feed 冇健康檢查（Blockworks 325 日）

- **根因**：`fetch_feed` 只查 HTTP 200 + bytes ≥ 200（`:150-155`），冇檢查「最新一篇幾日前」。
- **現在行為**：Blockworks parse 到 50 篇但最新係 2026-01-07（325 日前），會被當有效來源（比 0 篇更陰險）。
- **修好後行為**（D-05 裁決）：每個來源計算「最新一篇 age」；太舊（> 門檻，如 7 日）→ **只出 stderr warning（帶日數）**，**輸出集合不變**（仍然收錄）。**唔加 `max_age_days` 過濾**——`max_age_days` 屬「新增過濾行為」，會改變輸出語意，超出「重構＋修 bug」範圍。
- **測試方法**：
  - 新增：fixture feed 含「一年前」日期 → assert **仍收錄** + `capsys` 驗 stderr warning 含日數。
  - 新增：健康來源（0.x 日）→ assert 正常收錄、**冇 warning**。
- **嚴重性**：中。
- **依賴**：無（D-05 已裁決）。

### F-11 — Google News 壟斷輸出（佔 70–100%）

- **根因**：`src/fetch_btc_news.py:208`（純按 `published` 倒序）；Google News 嘅 `published` 係索引時間，幾乎永遠最新，原創媒體被排到後面。
- **現在行為**：Top10 現況 100% Google News；修 br 後仍 70%（研究報告 §3.4）。
- **修好後行為**（D-02 裁決）：保留 Google News，加 per-source cap = 每來源最多 3 篇。
- **測試方法**：新增 test：同一來源多篇（> 3）→ `fetch_news` 對該來源只保留 3 篇；其他來源不受影響。
- **嚴重性**：中。
- **依賴**：無（D-02 已裁決）。

### F-12 — Google News `summary`/`link` 冇資訊價值（**defer，唔入今次 ticket**）

- **根因**：GN `summary` 91% 就係標題（`src:171` `_clean_summary` 只 strip tag、`&nbsp;` 未 unescape）；`link` 全係 `news.google.com`，跟去 `consent.google.com`（`src:172`）。
- **現在行為**：`📝` 行係標題重複；`🔗` 去 consent 頁，功能上失效。
- **修好後行為**（D-03 裁決）：**唔改（維持現狀）**，遵守 CONTEXT §2。
- **測試方法**：無（本項 defer）。
- **嚴重性**：低-中。
- **依賴**：無。D-03 已裁決「唔改」；本項**另開 issue 等第二階段**，唔入今次任何 ticket。

### F-13 — Bitcoin Magazine feed 路徑失效（301 去 HTML 文章頁）

- **根因**：`src/fetch_btc_news.py:48`（URL 係 `https://bitcoinmagazine.com/.rss/full`）。
- **現在行為**：301 → `https://bitcoinmagazine.com/news/full-of-strategic-bitcoin-reserve-bill`（`text/html`），0 entries、bozo=1；即使移除 br 都仍然 0 篇（研究報告 §2.3）。
- **修好後行為**：換 `https://bitcoinmagazine.com/feed`（官方首頁 `<link rel=alternate>` 宣告；實測 200, gzip, 10 entries, 6/10 標題有 BTC, 最新 0.9d）。
- **測試方法**：
  - 更新 `NEWS_SOURCES` 中 Bitcoin Magazine 條目 URL；現有「8 來源成功 parse」驗收（A-03）會覆蓋佢（用 fixture）。
- **嚴重性**：高（1/8 來源死）。
- **依賴**：無（D-04 已裁決：換 `/feed` 當修 bug）。

---

## 5. 重構要求

> 目標：拆模組 + 移走全域狀態 + 加 type hints，但**行為同而家完全一致**。以下係模組邊界同介面**建議**，最終由 ticket 落實；關鍵不變式一定要守住。

### 5.1 模組邊界（建議，唔好過度設計）

| 模組 | 內容 | 公開介面（俾人 import） | 唔准改嘅行為 |
| --- | --- | --- | --- |
| `src/fetch_btc_news.py`（保留，entry point） | `main()` + argparse + **re-export 全部公開名** | `main()`、以及以下所有名（見 5.2） | CONTEXT §3 要 `python3 src/fetch_btc_news.py` 行到；tests 要 `import fetch_btc_news as m` 照過 |
| `src/config.py` | `NEWS_SOURCES`、`HEADERS`、`BTC_KEYWORDS_TITLE/BODY`、`ENV_PATH`、`load_dotenv` | 呢啲常數 | source 順序、emoji、`btc_focused` 旗標、URL（F-13 除外）、HEADERS（F-01 除外） |
| `src/filtering.py` | `is_btc_related`、`parse_published_time`、`time_ago`、`_clean_summary`、去重/正規化 helper | 呢啲函數 | `is_btc_related` 三條規則嘅**結果**唔可以變（除 F-02 依 D-01 strict BTC-only 收緊） |
| `src/fetching.py` | `fetch_feed`、`fetch_news`、`fetch_btc_price` | 呢啲函數 | retry 規則（2 次、403 放棄、429 等待）唔准倒退（CONTEXT §5） |
| `src/formatting.py` | `format_full`、`format_brief` | 呢啲函數 | 輸出格式逐項唔准變（見 §6 A-04） |
| `src/notify.py` | `send_telegram` | 呢個函數 | 4000 字分片、0.3s sleep、欄位 |

### 5.2 必須守住嘅公開介面（characterization tests 嘅錨點）

以下係 `tests/test_fetch_btc_news.py` 直接 `m.X` 引用嘅名，重構後 `fetch_btc_news` 模組**必須照樣 expose**（re-export），否則 45 條 passing test 會爆：

- 函數：`is_btc_related`、`parse_published_time`、`time_ago`、`_clean_summary`、`fetch_feed`、`fetch_news`、`fetch_btc_price`、`format_full`、`format_brief`、`send_telegram`、`main`。
- 常數/狀態：`HEADERS`、`NEWS_SOURCES`、`BTC_KEYWORDS_TITLE`（現時 test 冇直接引用但屬公開 API）。
- **模組對象**（test 會 monkeypatch 佢哋嘅 attribute）：`m.requests`、`m.time`、`m.sys`。
  - 關鍵不變式：`fetching.py` 內部必須用 `requests.get(...)`（模組 attribute 呼叫），**唔可以用 `from requests import get`**；否則 `monkeypatch.setattr(m.requests, "get", ...)` 唔會生效，15+ 條 test 會紅。
  - 同理 `time.sleep` 要經 `import time` 嘅模組 attribute 呼叫。

### 5.3 移走全域狀態（對應 F-06）

- `cache_title_set`（`src:56`）要由 module-level global 變 per-call 參數／instance 狀態。
- `fetch_feed` 同 `fetch_news` 嘅兩次去重合併成一次（研究報告 §4.4 第 4 點）。
- **後果要明寫**：現有 `tests/conftest.py:14-21` `_isolate` fixture 用 `m.cache_title_set.clear()` 隔離跨 test 狀態；移走 global 之後呢個 fixture 要同步改。呢個係「修 F-06」同「唔准改 test」之間嘅衝突，已由 D-09 裁決：**准許** F-06 ticket 同步更新 `_isolate` fixture（只改隔離方式，唔改任何 test assert、唔刪 test）。

### 5.4 Type hints

- 所有公開函數補 type hints（`list[dict]`、`dict | None` 等，跟現有 `fetch_feed`/`fetch_btc_price` 嘅寫法）。
- 建議引入一個 `Article` dataclass（`title/summary/link/source/emoji/published`）取代而家嘅裸 `dict`，但**只係建議**，若 Coder 判斷會令 characterization tests churn 過大可以唔做（test 用 `article()` 建 dict，改用 dataclass 要確認 `.get()`/key 存取兼容）。

### 5.5 「重構前後行為一致」驗證方法（characterization tests 要點留住）

1. **重構前**：以現有 45 條 passing test 做基線快照（佢哋鎖住而家行為）。
2. **重構後**：呢 45 條一條都唔准紅、唔准改 assert（除非嗰條 test 對應嘅 bug 正喺修，即 xfail→普通 嗰 5 條）。
3. **新增 characterization tests** 專鎖「而家嘅邊緣行為」——至少：
   - `fetch_news` 排序（newest first + limit）——已有 `test_merges_sorts_newest_first_and_limits`。
   - `time_ago` 各區間——已有 parametrize。
   - `_clean_summary` 150 字截斷——已有。
   - `send_telegram` 4000 分片——已有。
   - **新增**：`format_full`/`format_brief` 對一組固定 `article` 嘅**完整字串快照**（golden output），確保拆模組後逐字元一致。
     - **必須凍結時間**：`format_full`／`format_brief` 標頭用 `datetime.now()`（`src:233`、`src:256`），快照會每次唔同、逐字元比對必爆。golden test 必須 monkeypatch 時間（freeze `datetime.now`，例如 monkeypatch `m.datetime`），並用一個**固定時間值**：`datetime(2026, 1, 15, 8, 30, 0, tzinfo=ZoneInfo("Asia/Hong_Kong"))`（即 2026-01-15 08:30 HKT，跟 D-07 裁決嘅 `ZoneInfo("Asia/Hong_Kong")` 一致）。咁先可以做到逐字元一致。

---

## 6. 驗收條件總表

> 每條可執行、可判定。所有 test 用 mock/fixture，**唔准真連網做 gate**（CONTEXT §9）。

### A-01 — pytest 基線由 `45 passed, 5 xfailed` → 0 條 xfail 且 `>= 50 passed`

```
cd /srv/projects/btc-news-fetcher && PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests \
  /home/hermes/.hermes/profiles/studio-orchestrator/cache/venvs/btc-news-fetcher/bin/python \
  -m pytest tests -q -p no:cacheprovider
```

判定（**四項同時成立**，缺一即 fail；全部可機器判定，唔靠人手）：

1. exit code == 0；
2. `pytest -q` 輸出**唔含** `xfailed`／`xpassed`（`grep -E "xfailed|xpassed"` 為空）；
3. `passed` 數字 **>= 50**；
4. `-rxX` 輸出**冇任何 `XFAIL` 行**（`grep -c "XFAIL"` 等於 0）。

> **唔准用「輸出含 `0 xfailed`」做判定**。實測證明 pytest **永遠唔會印** `0 xfailed`：
> 當 0 條 xfail 時，pytest 直接省略 `, N xfailed` 呢段（輸出只係 `NN passed` 或 `NN passed, M deselected`），
> 所以「含 `0 xfailed`」永遠唔成立，驗收會變人手誤判。
>
> 實測證據（2026-11-28，我 architect 自己跑）：
>
> ```
> $ PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests \
>     /home/hermes/.hermes/profiles/studio-orchestrator/cache/venvs/btc-news-fetcher/bin/python \
>     -m pytest tests -q -p no:cacheprovider \
>     -k "not lightning_weather_news_rejected and not no_sleep_after_final_429 and not accept_encoding_matches and not same_prefix_kept and not coingecko_empty_payload"
> 45 passed, 5 deselected in 0.10s
> ```
> 呢次 run：exit_code=0、`grep "0 xfailed"` 命中 0 次、`grep -E "xfailed|xpassed"` 命中 0 次 —— 直接證明 pytest 喺 0 條 xfail 時唔會印 `0 xfailed`。
>
> 對照基線（5 條 xfail 未修）：`45 passed, 5 xfailed`（exit_code=0）、`-rxX` 列出 5 行 `XFAIL`、`grep -c "XFAIL" = 5` ——
> 示範第 2、4 項點樣可靠區分「未修」同「已修」。（5 條 xfail 轉正 + 新增測試，故 passed 必然 > 50；第 3 項係防止「刪 test 令 xfail 數字消失」嘅保險。）

> **D-08 已裁決：今次唔補 CI。** 上面 A-01 全部判定只靠「本地實跑」上述 pytest 指令；唔可以聲稱 CI 會攔。驗收時由 QA 喺本地跑一次並貼出真實 output。

### A-02 — CLI 三個參數行為不變（指令寫死）

| 參數 | 行為（唔准變） | 驗證指令 |
| --- | --- | --- |
| `--brief` | 唔攞價格、唔發 Telegram | `pytest tests/test_fetch_btc_news.py::TestMain::test_brief_skips_price_and_telegram -q` |
| `--limit N` | 傳 N 入 `fetch_news`（預設 10） | `pytest tests/test_fetch_btc_news.py::TestMain::test_limit_and_telegram_flags -q` |
| `--telegram` | 呼叫 `send_telegram` 一次 | `pytest tests/test_fetch_btc_news.py::TestMain::test_limit_and_telegram_flags -q` |
| 冇新聞 | exit code 1 | `pytest tests/test_fetch_btc_news.py::TestMain::test_no_articles_exits_1 -q` |

### A-03 — 8 個來源每個都要有「成功 parse」證明（mock/fixture，唔靠真連網）

- 新增一條 parametrized test，遍歷 `NEWS_SOURCES` 全部 8 條：
  - 對 `btc_focused=False` 來源：餵含 BTC 標題嘅 RSS fixture → assert `fetch_feed(source)` 回 `>= 1` 篇。
  - 對 `btc_focused=True` 來源：餵含 BTC 標題嘅 RSS fixture → assert `>= 1` 篇。（D-01 strict 之後，`btc_focused` 唔再「任意標題」都收。）
- 判定：呢條 test 對 8 個來源全部 green。
- **依賴**：D-04（已裁決：換 URL 當修 bug，由 T-006 執行）。
- 註：A-03 驗「成功 parse」，唔驗「內容係最新」（嗰個係 F-10 健康檢查）；亦唔驗「真連網」——真連網健康由研究報告 §2.2/§3.2 量度，ticket 測試一律 mock。

### A-04 — 輸出格式逐項唔准變（清單）

`format_full`（`src:232-252`）唔准變：
- `📰 BTC 每日新聞摘要 — {now}`
- 空行 → `🔥 重點新聞（最新 Top {len(articles)}）` → `━━━━━━━━━━━━━━━━━━━━━━`
- 每篇：`\n{i}. {title}` → `   {emoji} {source} | ⏰ {time_ago}` →（有 summary）`   📝 {summary}` →（有 link）`   🔗 {link}`
- 有 price：`📊 BTC 價格快照` → `━━━━━━━━━━━━━━━━━━━━━━` → `   💰 現價:   ${price:,.0f} USD` → `   {📈|📉} 24h:   {+|空}{change:.2f}%` → `   📡 來源:   {source}`
- 結尾 `\n─────────────────────────`

`format_brief`（`src:255-260`）唔准變：
- `₿ BTC 新聞速覽 — {now}` → 空行 → 每篇 `{i}. [{source}] {title}`

`send_telegram`（`src:263-278`）唔准變：
- 4000 字分片（`message[i:i+4000]`）、每片 POST `/sendMessage`、片間 `sleep(0.3)`、成功印 `✅ Telegram 已發送`。

來源 emoji（`src:46-53`）唔准變：CoinDesk `📰`、CoinTelegraph `📡`、Bitcoin Magazine `₿`、The Block `🔷`、Decrypt `🔐`、Blockworks `⛏️`、Google News `🌐`、Google News ZH `🇹🇼`。

驗證：A-04 用 golden-output 快照 test 鎖住（§5.5 第 3 點），唔靠人手睇。

### A-05 — 失敗模式（exit code 1 條件 + stderr 分辨）

- exit code 1 條件唔准變：`fetch_news()` 回空 → print `\n⚠️  未找到 BTC 相關新聞` → `sys.exit(1)`（`src:291-293`）。
- **新增** stderr 分辨（F-07）：
  - 來源 parse 失敗（`bozo=1`）→ stderr 含「解析失敗」。
  - 來源 parse 成功但冇 BTC → stderr 含「無符合 BTC 條件」。
  - 兩者唔可以混用。
- 驗證：`capsys`/`capfd` test 分開 assert 兩條 stderr 訊息。

---

## 7. 已知限制同風險（照抄研究報告 §8，唔美化）

| 項目 | 狀態 | 原因 |
| --- | --- | --- |
| Google News `CBMi…` base64 decode 拎原 URL | **[unverified]** | 只知連結會去 consent 頁；decode 方法未實測 |
| Blockworks 網站係唔係仍然每日更新 | **弱證據** | 首頁只抽到 6 個 ISO 日期（可能 JS render），`最新 2026-11-03`；feed 最新 2026-01-07 係強證據，但「網站仍更新」係弱 |
| Production container 有冇 brotli | **未驗** | 唔准讀 secrets／唔准掂部署；只驗咗 studio-orchestrator venv（冇 brotli）同 scratch target install（裝到） |
| 多日更新頻率 | **未做** | 30 分鐘內只做單次快照；「最新一篇幾日前」係單點量度 |
| `httpx` 實際行為 | **未測** | 唔想為研究裝新 dependency |
| `brotlicffi` 喺 Python 3.14 嘅 wheel | **未驗** | 只確認 `brotli` 1.2.1 有 3.14 wheel（實裝到 .so） |
| CoinDesk/CoinTelegraph 429 行為、長期封 IP 風險 | **未驗** | 只跑咗幾次 |
| 「Top 5 全部標題截斷」 | **複現唔到** | 實測 3/97；可能係唔同時段 |
| cron 設定 / 有冇重複 run | **未查** | 唔准 `ps`；HISTFILE/cron 屬其他 profile |

---

## 8. 已裁決事項（Toby 2026-11-28，全部凍結）

> 原「需要 Toby 裁決嘅事項」已全部裁決。逐條保留原問題描述，加「裁決（2026-11-28）」。裁決後唔准再提替代方案、唔准自行更改。

### D-01 — 非 BTC 幣圈新聞（ETH/HYPE/USDC）收唔收？

- **影響**：F-02（過濾規則修法）ticket。
- **裁決（2026-11-28）**：**唔收**。過濾規則行 strict BTC-only。

### D-02 — Google News 仲要唔要／要唔要降權？

- **影響**：F-11 ticket、A-03 來源分佈期望。
- **裁決（2026-11-28）**：**保留**，並加 **per-source cap = 每來源最多 3 篇**。

### D-03 — `📝` summary 行對 Google News 要唔要抑制？（**同 CONTEXT §2 衝突，已明寫**）

- **問題**（原）：研究報告 §7 F2 證明 GN `summary` 91% 就係標題（重複），想抑制 `📝` 行；但 CONTEXT §2 明文「改輸出格式＝out of scope」。**兩個要求直接衝突，Toby 裁決。**
- **影響**：F-12 ticket 有冇得做。
- **裁決（2026-11-28）**：**唔改（維持現狀）**。F-12 今次 defer，只喺 PRD 寫明「另開 issue，等第二階段」，唔可以入任何 ticket。

### D-04 — 來源清單改動：換 URL 算「修 bug」定「新來源」？加新來源一定係新來源

- **影響**：F-13 ticket、A-03（8 來源成功 parse 驗收）。
- **裁決（2026-11-28）**：Bitcoin Magazine URL `/.rss/full` → `/feed` **當「修 bug」**（保留 8 個來源數目）；**加新來源（Bitcoin.com / Optech 等）今次 out of scope**，只寫明「另開 issue」。

### D-05 — Blockworks（325 日僵屍）drop 定保留 + `max_age_days` 過濾？

- **影響**：F-10 ticket。
- **裁決（2026-11-28）**：**保留來源 ＋ 加健康 warning，但唔准加 `max_age_days` 過濾**。
  - ⚠ 呢條同本 PRD 初稿建議（`max_age_days=7`）唔同，係 Toby 側 orchestrator 提出、Toby 批准嘅最終決定：`max_age_days` 屬「新增過濾行為」，會改變輸出語意，超出「重構＋修 bug」範圍。
  - 所以 F-10 嘅修法 = 只做「偵測到最新文章太舊 → stderr warning（帶日數）」，**輸出集合不變**。A-03「8 個來源 parse 成功」不受影響（Blockworks parse 得到 50 篇）。

### D-06 — brotli：移除 `Accept-Encoding` 嘅 `br`（零 dependency）定加 `brotli>=1.2.1,<2`？

- **影響**：F-01 ticket。
- **裁決（2026-11-28）**：**移除 HEADERS 嘅 `br`**（改成 `gzip, deflate`，零新 dependency）。唔准加 `brotli` package。

### D-07 — 時區：`ZoneInfo("Asia/Hong_Kong")` 定靠 `TZ` 環境變數？

- **影響**：F-09 ticket。
- **裁決（2026-11-28）**：**`ZoneInfo("Asia/Hong_Kong")` 寫死**，唔靠 `TZ` 環境變數。

### D-08 — CI：`.github/workflows/ci.yml` 係 0 bytes、`main` 冇 branch protection，今次補唔補？

- **影響**：驗收「測試通過」嘅可信度／執行位置。
- **裁決（2026-11-28）**：**今次唔補**。PRD 要明寫「測試通過」只靠**本地實跑**，唔可以聲稱 CI 會攔。

### D-09 — 修 F-06 要掂 `tests/conftest.py`，同「唔准改 test」衝突

- **問題**（原）：`tests/conftest.py:14-21` `_isolate` autouse fixture 用 `m.cache_title_set.clear()` 隔離跨 test 狀態；修 F-06（移走全域 cache）會令 `m.cache_title_set` 唔存在 → fixture 爆。而「唔准改 test」係硬約束。
- **影響**：F-06 ticket 範圍。
- **裁決（2026-11-28）**：**准許** F-06 ticket 同步更新 `tests/conftest.py` 嘅 `_isolate` fixture。只可以改 fixture 隔離方式，唔准改任何 test 嘅 assert 或刪 test。

---

## 9. Ticket 拆分（最終；詳細規格見 `docs/TICKETS.md`）

> 已對齊 GitHub：#1 = T-001（現有 issue，body 重寫成真規格）；其餘 T-002…T-014 為新開（由 #2 起）。F-12 唔入今次 ticket。
> 依賴次序（建議執行次序）：T-002 → T-003 → {T-004, T-005, T-006, T-009, T-010, T-011, T-012, T-013 可並行} → T-007 → T-008 → T-001 → T-014（重構，最後）。

| Ticket | 對應 F-xx | 一句範圍 | 依賴 ticket | GitHub |
| --- | --- | --- | --- | --- |
| T-001 | F-04/F-06（純 test） | `tests/test_dedup.py` 去重 helper unit test | T-007、T-008 | #1（重寫） |
| T-002 | F-07 | `fetch_feed` 三態 + stderr 分辨 | 無 | 新開 |
| T-003 | F-01 | `HEADERS` 移除 `br` | T-002 | 新開 |
| T-004 | F-03 | CoinGecko 空 payload fallback | 無 | 新開 |
| T-005 | F-05 | 最後 429 唔 sleep | 無 | 新開 |
| T-006 | F-13 | Bitcoin Magazine URL → `/feed`（含 A-03） | 無 | 新開 |
| T-007 | F-06 | 移走全域 cache + 併去重 + conftest | 無 | 新開 |
| T-008 | F-04 | 去重 key 正規化 + link 雙 key | T-007 | 新開 |
| T-009 | F-02 | strict BTC-only 過濾 | 無 | 新開 |
| T-010 | F-08 | 日期 fallback 加 `updated` | 無 | 新開 |
| T-011 | F-09 | 標頭時間 HKT 寫死 | 無 | 新開 |
| T-012 | F-10 | 僵屍 feed warning（唔加 `max_age` 過濾） | 無 | 新開 |
| T-013 | F-11 | GN per-source cap = 3 | 無 | 新開 |
| T-014 | 重構 | 拆模組 + type hints + golden snapshot（A-01/A-02/A-04） | T-001…T-013 全部 | 新開 |

> **另開 issue（唔入今次 phase）**：
> 1. F-12（GN `📝` summary 抑制）—— D-03 裁決「唔改」，等第二階段。
> 2. 新增來源（Bitcoin.com News / Bitcoin Optech）—— D-04 裁決 out of scope。
> 3. F-08「unknown 排最後」—— 避免改現有 `test_missing_date_falls_back_to_now`，defer。

---

## 10. 附錄：測試指令全集（copy-paste）

```bash
# 環境
VENV=/home/hermes/.hermes/profiles/studio-orchestrator/cache/venvs/btc-news-fetcher/bin/python
cd /srv/projects/btc-news-fetcher

# 基線 / 驗收 A-01
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests -q -p no:cacheprovider

# 列出 5 條 xfail（開工前核對）
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests -q -p no:cacheprovider -rxX

# 檢查仲有冇 xfail（修完後應該 0 條）—— 用 -rxX 睇 XFAIL 行；grep -c "XFAIL" 應為 0。
#   ⚠ 唔准用 `-m xfail` 做判定：當 0 條 xfail 時，`-m xfail` 會 select 0 條 test，
#   pytest 以 exit code 5（"no tests ran"）收工，會被誤判成測試失敗。
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests -q -p no:cacheprovider -rxX
# 判定：exit code 0 且 `grep -c "XFAIL"` 等於 0（exit code 5 = 冇 test 跑到，唔係通過）。

# CLI 驗收 A-02
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests/test_fetch_btc_news.py::TestMain -q -p no:cacheprovider
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest "tests/test_fetch_btc_news.py::TestMain::test_brief_skips_price_and_telegram" "tests/test_fetch_btc_news.py::TestMain::test_limit_and_telegram_flags" "tests/test_fetch_btc_news.py::TestMain::test_no_articles_exits_1" -q -p no:cacheprovider

# 輸出格式 / 去重 / 價格 驗收
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests/test_fetch_btc_news.py::TestFormatting tests/test_fetch_btc_news.py::TestFetchBtcPrice -q -p no:cacheprovider
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests/test_fetch_btc_news.py::TestFetchNews tests/test_fetch_btc_news.py::TestFetchFeed -q -p no:cacheprovider

# 唔連網保證（ticket 完成後，全部 test 都應該唔掂真網絡；可用下面斷網自檢，optional）
#   跑 test 前 set 一個唔通嘅 proxy，任何 test 若真連網會即時 timeout 失敗：
#   HTTPS_PROXY=http://127.0.0.1:1 HTTP_PROXY=http://127.0.0.1:1 \
#     PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests -q -p no:cacheprovider
```

---

## 附註（唔係 PRD 主體，係寫俾 reviewer）

- 研究報告第 57 行有一處小錯：寫 `TestBtcPrice`，實際 class 名係 `TestFetchBtcPrice`（`tests/test_fetch_btc_news.py:225`）。本 PRD 已用正確名。
- 本 PRD 冇改任何 code / test / requirements.txt；`docs/research/` 保持原樣。
