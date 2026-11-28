# TICKETS — btc-news-fetcher（第一階段）

> 用途：俾 orchestrator 直接用 `gh` 開／改 GitHub issue 嘅完整規格。每張 ticket 一個 section，最尾有「Issue body」可以直接 copy 落 GitHub issue。
>
> - 依據：`docs/PRD.md`（已批准，Toby 2026-11-28 裁決 D-01…D-09）、`docs/CONTEXT.md`、`docs/research/discovery-2026-11-28.md`。
> - 全部 ticket 嘅測試一律 **mock 網絡**，唔准真連 RSS／CoinGecko／Binance／Telegram（CONTEXT §9）。
> - GitHub 現況（orchestrator 已查）：只有 issue `#1`「T-001: 為 dedup 邏輯補 unit test」（OPEN，Project 3 Status = Backlog，body 係 placeholder）。所以 **#1 = T-001 保留原號、body 重寫**；其餘 T-002…T-014 全部係**新開**（由 #2 起）。
> - **本文件唔負責開 issue、唔 push**——只有 orchestrator 做。每張 ticket 嘅 `commit message` 格式已寫死。

## 執行次序總覽（依賴圖）

```
T-002（F-07 保險絲）
 └─ T-003（F-01 brotli，依賴 T-002）
T-004（F-03）  T-005（F-05）  T-006（F-13）  T-009（F-02）  T-010（F-08）
T-011（F-09）  T-012（F-10）  T-013（F-11）          ← 以上可並行（互相無依賴）
T-007（F-06 全域 cache）
 └─ T-008（F-04 去重 key，依賴 T-007）
     └─ T-001（dedup test，依賴 T-007、T-008）
T-014（重構，依賴 T-001…T-013 全部）
```

驗收條件歸屬（PRD §6 A-01…A-05 全部落到具體 ticket）：

| 驗收 | 負責 ticket |
| --- | --- |
| A-01（pytest 0 xfail、>= 50 passed） | T-014（最終 gate）+ 各轉正 ticket（T-003/T-004/T-005/T-008/T-009 各自轉正自己嗰條 xfail） |
| A-02（CLI 三參數不變） | T-014 |
| A-03（8 來源 parse 成功） | T-006 |
| A-04（輸出格式 golden snapshot） | T-014 |
| A-05（exit 1 + stderr 分辨） | T-002 |

---

### T-001: 為去重邏輯補 unit test

- **GitHub issue**：#1（重寫 body）
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-04（去重 key 正規化）、F-06（兩次去重合併）。呢張 ticket 只補 test，唔改 production code。
- **範圍**：
  - 准改：新增 `tests/test_dedup.py`（只此一個檔）。
  - 不准改：`src/` 任何檔；`tests/test_fetch_btc_news.py`、`tests/conftest.py` 任何 assert／test；唔准刪任何 test。
- **驗收條件**（逐條可執行）：
  1. `tests/test_dedup.py` 存在，且用 `import fetch_btc_news as m`（或直接 import 去重 helper）做白盒 unit test。
  2. `PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests/test_dedup.py -q -p no:cacheprovider` → exit code 0，輸出 `NN passed`（無 xfail／error）。
  3. 每個 helper 至少一個 assert：正規化標題（case／` - Publisher` 尾綴／標點／collapse whitespace）、正規化 link（query／fragment／尾斜線）、dedup key 計算。
  4. 邊界案例要覆蓋：空標題／`title=None`／全中文標題／`link` 缺失／unicode 標題。
- **測試要求**：
  - 全部 mock 網絡（呢張 ticket 唔掂網絡，純 helper）。
  - 轉正：無（本 ticket 唔轉 xfail）。
  - 新增：`tests/test_dedup.py` 白盒 edge-case suite。
- **依賴**：T-007（合併兩次去重）、T-008（key 正規化）。
- **commit message 格式**：`T-001: 為去重邏輯補 unit test`
- **為何排最後又唔刪**：呢張 issue 原意係「為 dedup 邏輯補 test」。但現有去重邏輯（`title[:60]` 兩次）已經俾 `test_dedups_within_feed`、`test_dedups_across_sources_by_first_60_chars` 鎖住，且即將被 F-06/F-04 改寫；未改 production 之前，呢張 ticket「冇新嘢可測」。所以將佢定位為「F-06/F-04 落地後嘅白盒補全」——測嘅係**新**正規化去重 helper 嘅邊界，同 T-008 嘅「整合案例」分工：T-008 鎖契約（原站 vs GN、兩 publisher），T-001 鎖 helper 邊界（中文／空／unicode／link 正規化）。**保留原號 #1，唔刪。**

### Issue body

```markdown
## T-001: 為去重邏輯補 unit test

**背景**：PRD §4 F-04（去重 key 正規化）、F-06（兩次去重合併）。呢張 ticket 只補 test，唔改 production code。

**範圍**
- 准改：新增 `tests/test_dedup.py`（只此一個檔）。
- 不准改：`src/` 任何檔；`tests/test_fetch_btc_news.py`、`tests/conftest.py` 任何 assert／test；唔准刪任何 test。

**驗收條件**
1. `tests/test_dedup.py` 存在，白盒 unit test 去重 helper。
2. `PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests/test_dedup.py -q -p no:cacheprovider` → exit 0、`NN passed`（無 xfail／error）。
3. 覆蓋：正規化標題（case／` - Publisher` 尾綴／標點／collapse whitespace）、正規化 link（query／fragment／尾斜線）、dedup key。
4. 邊界：空標題／`title=None`／全中文／`link` 缺失／unicode。

**依賴**：T-007（合併兩次去重）、T-008（key 正規化）。

**測試**：全 mock 網絡；新增 `tests/test_dedup.py`。

**commit message**：`T-001: 為去重邏輯補 unit test`
```

---

### T-002: 分辨「解析失敗」同「無 BTC 新聞」（來源三態）

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-07、§6 A-05。研究報告 §10：最大風險係「4 來源死咗都 exit 0、log 寫『無符合 BTC 條件』」。
- **範圍**：
  - 准改：`src/fetch_btc_news.py` 嘅 `fetch_feed()`（`:133-193`，尤其 `:150-155` HTTP/byte 檢查、`:158` `feedparser.parse`、`:178-182` log 分支）。
  - 不准改：CLI 參數、輸出格式（`format_full`/`format_brief`/`send_telegram`）、`NEWS_SOURCES`、`HEADERS`、`is_btc_related` 邏輯、`fetch_news` 排序／limit、`fetch_btc_price`。
- **驗收條件**（逐條可執行）：
  1. 餵 `feed.bozo=1` 嘅 bytes → `fetch_feed(source)` 行 parse_error 分支；`capsys` 驗 `stderr` 含「解析失敗」。
  2. 餵正常但無 BTC 嘅 feed → `stderr` 含「無符合 BTC 條件」，**唔含**「解析失敗」。
  3. 全部來源 parse_error 時（`fetch_news` 回空來源）→ 沿用 `main()` 現有 exit 1 路徑（`test_no_articles_exits_1` 保持 green）。
  4. `PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests/test_fetch_btc_news.py::TestFetchFeed -q -p no:cacheprovider` → exit 0、`NN passed`（新增 test 後呢個 class 全綠）。
- **測試要求**：
  - 轉正：無（本 ticket 唔涉及 5 條 xfail）。
  - 新增（mock 網絡）：`fetch_feed` 三態 test × 2（parse_error、no_match）+ 全來源 parse_error 時 exit 1 嘅整合 test。
- **依賴**：無。
- **commit message 格式**：`T-002: 分辨「解析失敗」同「無 BTC 新聞」三態`

### Issue body

```markdown
## T-002: 分辨「解析失敗」同「無 BTC 新聞」（來源三態）

**背景**：PRD §4 F-07、§6 A-05。研究報告 §10：最大風險係「4 來源死咗都 exit 0、log 寫『無符合 BTC 條件』」。

**範圍**
- 准改：`src/fetch_btc_news.py` `fetch_feed()`（`:133-193`，尤其 `:150-155`、`:158`、`:178-182`）。
- 不准改：CLI 參數、輸出格式、`NEWS_SOURCES`、`HEADERS`、`is_btc_related` 邏輯、`fetch_news` 排序／limit、`fetch_btc_price`。

**驗收條件**
1. 餵 `feed.bozo=1` bytes → `fetch_feed` 行 parse_error 分支；`capsys` 驗 `stderr` 含「解析失敗」。
2. 餵正常但無 BTC feed → `stderr` 含「無符合 BTC 條件」，唔含「解析失敗」。
3. 全部來源 parse_error 時沿用 `main()` exit 1（`test_no_articles_exits_1` 保持 green）。
4. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → exit 0、`NN passed`。

**測試**：全 mock 網絡；新增三態 test × 2 + 全來源 parse_error 整合 test。

**commit message**：`T-002: 分辨「解析失敗」同「無 BTC 新聞」三態`
```

---

### T-003: 由 HEADERS 移除 br，修 3 來源 brotli 靜靜死

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-01、D-06 裁決（移除 `br`、零新 dependency）。研究報告 §2.2/§3.2。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:40`（`"Accept-Encoding": "gzip, deflate, br"` → `"gzip, deflate"`）；`tests/test_fetch_btc_news.py:186-189`（`test_accept_encoding_matches_installed_decoders` 由條件式 xfail 轉普通 test）。
  - 不准改：`requirements.txt`（唔准加 `brotli`／`brotlicffi`）；`NEWS_SOURCES`；`fetch_feed` 三態邏輯（屬 T-002）；輸出格式。
- **驗收條件**（逐條可執行）：
  1. `grep -n '"br"' src/fetch_btc_news.py` → 無 `br` 喺 HEADERS（應無輸出）。
  2. `test_accept_encoding_matches_installed_decoders` 唔再係 xfail：`PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest "tests/test_fetch_btc_news.py::test_accept_encoding_matches_installed_decoders" -q -p no:cacheprovider` → exit 0、`1 passed`。
  3. 新增 test A：`assert "br" not in m.HEADERS["Accept-Encoding"]`。
  4. 新增 test B（最重要）：餵真 brotli bytes 俾 `fetch_feed` → 唔可以靜靜回 `[]`（要麼 parse 到、要麼 stderr「解析失敗」）。fixture 放 `tests/fixtures/`（可用 `brotli` 打包一次、落檔，或 commit 一段已知 brotli bytes；測試本身唔依賴 runtime 有 brotli）。
- **測試要求**：
  - 轉正：`test_accept_encoding_matches_installed_decoders`（刪 `@pytest.mark.xfail`，保留 assert）。
  - 新增（mock 網絡）：test A（HEADERS 無 br）+ test B（brotli bytes 唔靜靜回空）。
- **依賴**：T-002（test B 要 assert「明確報錯」需要三態 stderr）。
- **commit message 格式**：`T-003: 由 HEADERS 移除 br，修 3 來源 brotli 靜靜死`

### Issue body

```markdown
## T-003: 由 HEADERS 移除 br，修 3 來源 brotli 靜靜死

**背景**：PRD §4 F-01、D-06 裁決（移除 `br`、零新 dependency）。研究報告 §2.2/§3.2。

**範圍**
- 准改：`src/fetch_btc_news.py:40`；`tests/test_fetch_btc_news.py:186-189`（conditional xfail → 普通 test）。
- 不准改：`requirements.txt`（唔准加 `brotli`）；`NEWS_SOURCES`；`fetch_feed` 三態（屬 T-002）；輸出格式。

**驗收條件**
1. `grep -n '"br"' src/fetch_btc_news.py` → 無輸出（HEADERS 冇 br）。
2. `pytest tests/test_fetch_btc_news.py::test_accept_encoding_matches_installed_decoders -q` → `1 passed`。
3. 新增：`assert "br" not in m.HEADERS["Accept-Encoding"]`。
4. 新增：餵真 brotli bytes → 唔可以靜靜回 `[]`（要麼 parse 到、要麼 stderr「解析失敗」）。

**測試**：全 mock 網絡；轉正 1 條 xfail；新增 2 條。

**commit message**：`T-003: 由 HEADERS 移除 br，修 3 來源 brotli 靜靜死`
```

---

### T-004: 修 CoinGecko 空 payload 唔 fallback Binance

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-03。研究報告 §4.3。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:222-224`（CoinGecko 分支）；`tests/test_fetch_btc_news.py:253-260`（`test_coingecko_empty_payload_falls_back` xfail → 普通 test）。
  - 不准改：Binance 分支（`:225-226`）、retry 邏輯、輸出格式、CLI。
- **驗收條件**（逐條可執行）：
  1. `pytest tests/test_fetch_btc_news.py::TestFetchBtcPrice::test_coingecko_empty_payload_falls_back -q` → exit 0、`1 passed`（CoinGecko 回 `{}` → 落到 Binance）。
  2. 新增：`{"bitcoin": {"usd": 95000}}`（缺 24h change）→ 選定行為（change 當 0、仍用 CoinGecko price）。
  3. 新增：`{"bitcoin": {"usd": null}}` → fallback Binance。
  4. `pytest tests/test_fetch_btc_news.py::TestFetchBtcPrice -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：`test_coingecko_empty_payload_falls_back`。
  - 新增（mock 網絡）：半成功（缺 24h change）、`usd: null` 兩條。
- **依賴**：無。
- **commit message 格式**：`T-004: 修 CoinGecko 空 payload 唔 fallback Binance`

### Issue body

```markdown
## T-004: 修 CoinGecko 空 payload 唔 fallback Binance

**背景**：PRD §4 F-03。研究報告 §4.3。

**範圍**
- 准改：`src/fetch_btc_news.py:222-224`；`tests/test_fetch_btc_news.py:253-260`。
- 不准改：Binance 分支、retry、輸出格式、CLI。

**驗收條件**
1. `pytest tests/test_fetch_btc_news.py::TestFetchBtcPrice::test_coingecko_empty_payload_falls_back -q` → `1 passed`。
2. 新增：`{"bitcoin": {"usd": 95000}}`（缺 24h change）→ change 當 0、仍用 CoinGecko price。
3. 新增：`{"bitcoin": {"usd": null}}` → fallback Binance。
4. `pytest tests/test_fetch_btc_news.py::TestFetchBtcPrice -q` → `NN passed`。

**測試**：全 mock 網絡；轉正 1 條 xfail；新增 2 條。

**commit message**：`T-004: 修 CoinGecko 空 payload 唔 fallback Binance`
```

---

### T-005: 修最後一次 429 之後照 sleep

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-05。研究報告 §4.5。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:145-149`（429 分支）；`tests/test_fetch_btc_news.py:174-178`（`test_no_sleep_after_final_429` xfail → 普通 test）。
  - 不准改：403 分支、timeout 分支、retry 次數（retries=2）、其他 sleep。
- **驗收條件**（逐條可執行）：
  1. `pytest tests/test_fetch_btc_news.py::TestFetchFeed::test_no_sleep_after_final_429 -q` → exit 0、`1 passed`（`sum(sleeps) == 5`）。
  2. 新增：`retries=3` 時 sleep 序列 == `[5, 10]`（無尾隨 15）。
  3. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → exit 0、`NN passed`（`test_429_backs_off_then_gives_up` 仍 green）。
- **測試要求**：
  - 轉正：`test_no_sleep_after_final_429`。
  - 新增（mock 網絡）：`retries=3` sleep 序列 test。
- **依賴**：無。
- **commit message 格式**：`T-005: 修最後一次 429 之後照 sleep`

### Issue body

```markdown
## T-005: 修最後一次 429 之後照 sleep

**背景**：PRD §4 F-05。研究報告 §4.5。

**範圍**
- 准改：`src/fetch_btc_news.py:145-149`；`tests/test_fetch_btc_news.py:174-178`。
- 不准改：403 分支、timeout 分支、retry 次數、其他 sleep。

**驗收條件**
1. `pytest tests/test_fetch_btc_news.py::TestFetchFeed::test_no_sleep_after_final_429 -q` → `1 passed`（`sum(sleeps) == 5`）。
2. 新增：`retries=3` 時 sleep 序列 == `[5, 10]`。
3. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → `NN passed`。

**測試**：全 mock 網絡；轉正 1 條 xfail；新增 1 條。

**commit message**：`T-005: 修最後一次 429 之後照 sleep`
```

---

### T-006: 換 Bitcoin Magazine feed URL 做 /feed（含 A-03）

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-13、§6 A-03、D-04 裁決（換 `/feed` 當修 bug、保留 8 來源數目）。研究報告 §2.3/§5.2。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:48`（Bitcoin Magazine URL `https://bitcoinmagazine.com/.rss/full` → `https://bitcoinmagazine.com/feed`）。
  - 不准改：`NEWS_SOURCES` 其餘 7 條；來源順序／emoji；`btc_focused` 旗標值；**唔准加新來源**（D-04）。
- **驗收條件**（逐條可執行）：
  1. `grep -n 'bitcoinmagazine.com' src/fetch_btc_news.py` → 只有 `https://bitcoinmagazine.com/feed`（唔再有 `/.rss/full`）。
  2. 新增 A-03 parametrized test：遍歷 `NEWS_SOURCES` 全部 8 條，每條餵「含 BTC 標題」嘅 RSS fixture（mock `requests.get`）→ assert `fetch_feed(source)` 回 `>= 1` 篇；對 8 條全 green。
  3. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：無。
  - 新增（mock 網絡）：A-03 parametrized 8 來源 parse test；可另加「Bitcoin Magazine URL == /feed」斷言。
- **依賴**：無（D-04 已裁決；A-03 真連網健康由研究報告量度，測試 mock）。
- **commit message 格式**：`T-006: 換 Bitcoin Magazine feed URL 做 /feed`

### Issue body

```markdown
## T-006: 換 Bitcoin Magazine feed URL 做 /feed（含 A-03）

**背景**：PRD §4 F-13、§6 A-03、D-04 裁決（換 `/feed` 當修 bug、保留 8 來源）。研究報告 §2.3/§5.2。

**範圍**
- 准改：`src/fetch_btc_news.py:48`（Bitcoin Magazine URL → `https://bitcoinmagazine.com/feed`）。
- 不准改：其餘 7 條來源；來源順序／emoji；`btc_focused` 旗標值；唔准加新來源（D-04）。

**驗收條件**
1. `grep -n 'bitcoinmagazine.com' src/fetch_btc_news.py` → 只有 `https://bitcoinmagazine.com/feed`。
2. 新增 A-03：parametrize 8 條來源，餵含 BTC 標題 fixture（mock）→ `fetch_feed` 回 `>= 1`；8 條全 green。
3. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → `NN passed`。

**測試**：全 mock 網絡；新增 A-03 parametrized test。

**commit message**：`T-006: 換 Bitcoin Magazine feed URL 做 /feed`
```

---

### T-007: 移走全域 cache_title_set 並合併兩次去重

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-06、§5.3、D-09 裁決（准許同步改 conftest fixture）。研究報告 §7 F11/§4.4。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:56`（`cache_title_set = set()`）、`:165-168`（`fetch_feed` 內 add）、`:196-209`（`fetch_news` 嘅第二次去重）；`tests/conftest.py:14-21`（`_isolate` fixture，改隔離方式，D-09 准許）。
  - 不准改：任何 test 嘅 `assert` 或刪 test（D-09）；去重 key 本身（仍係 `title.lower()[:60]`，正規化屬 T-008）；`fetch_news` 排序／limit。
- **驗收條件**（逐條可執行）：
  1. 新增 characterization test：同一 process 連續兩次 `fetch_news()` 各自返到結果（第二次**唔係** 0 篇）。
  2. `pytest tests/test_fetch_btc_news.py::TestFetchFeed tests/test_fetch_btc_news.py::TestFetchNews -q` → exit 0、`NN passed`（`test_dedups_within_feed`、`test_dedups_across_sources_by_first_60_chars` 保持 green）。
  3. `grep -n 'cache_title_set' src/fetch_btc_news.py` → 無 module-level global（應該無輸出）。
  4. `pytest tests -q -p no:cacheprovider` → exit 0、`NN passed, 5 xfailed`（呢個時間點其餘 xfail 未轉正，符合預期；本 ticket 只保證自己範圍 green）。
- **測試要求**：
  - 轉正：無。
  - 新增（mock 網絡）：兩次 `fetch_news` 各自返結果嘅 characterization test。
  - 同步改：`tests/conftest.py` `_isolate` fixture（唔再依賴 `m.cache_title_set`；只改隔離方式）。
- **依賴**：無（D-09 已裁決）。
- **commit message 格式**：`T-007: 移走全域 cache_title_set 並合併兩次去重`

### Issue body

```markdown
## T-007: 移走全域 cache_title_set 並合併兩次去重

**背景**：PRD §4 F-06、§5.3、D-09 裁決（准許同步改 conftest fixture）。研究報告 §7 F11/§4.4。

**範圍**
- 准改：`src/fetch_btc_news.py:56`、`:165-168`、`:196-209`；`tests/conftest.py:14-21`（`_isolate` fixture 改隔離方式）。
- 不准改：任何 test 嘅 `assert`／刪 test（D-09）；去重 key 本身（仍 `title[:60]`，正規化屬 T-008）；排序／limit。

**驗收條件**
1. 新增：同一 process 兩次 `fetch_news()` 各自返結果（第二次唔係 0）。
2. `pytest tests/test_fetch_btc_news.py::TestFetchFeed tests/test_fetch_btc_news.py::TestFetchNews -q` → `NN passed`。
3. `grep -n 'cache_title_set' src/fetch_btc_news.py` → 無 module-level global。
4. `pytest tests -q` → `NN passed, 5 xfailed`（其餘 xfail 未轉正屬預期）。

**測試**：全 mock 網絡；新增 characterization test；改 conftest `_isolate` 隔離方式（唔改 assert）。

**commit message**：`T-007: 移走全域 cache_title_set 並合併兩次去重`
```

---

### T-008: 改去重 key 做正規化標題 + link 雙 key

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-04。研究報告 §4.4/§4.5 F7。
- **範圍**：
  - 准改：`src/fetch_btc_news.py` 去重 key 計算（合併後單一位置；正規化完整標題 + link 雙 key）；`tests/test_fetch_btc_news.py:216-220`（`test_different_articles_with_same_prefix_kept` xfail → 普通 test）。
  - 不准改：`fetch_news` 排序／limit、來源三態、過濾邏輯（T-009 先唔好掂）、輸出格式。
- **驗收條件**（逐條可執行）：
  1. `pytest tests/test_fetch_btc_news.py::TestFetchNews::test_different_articles_with_same_prefix_kept -q` → exit 0、`1 passed`。
  2. 新增：原站標題 vs GN 標題（多 ` - Publisher`）→ `fetch_news` 收 1 篇。
  3. 新增：兩個唔同 publisher 同標題 → `fetch_news` 收 2 篇。
  4. `pytest tests/test_fetch_btc_news.py::TestFetchNews -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：`test_different_articles_with_same_prefix_kept`。
  - 新增（mock 網絡）：原站 vs GN（收 1）、兩 publisher（收 2）兩條。
  - ⚠ 設計提醒（唔係驗收）：「兩 publisher 同標題」要求唔可以單純「strip ` - Publisher` 後 title 相等就 merge」——GN 兩篇唔同 publisher 嘅文章 strip 後標題一樣，要收 2 篇。Coder 需設計 key（例如 link 做 primary，或「至少一方非 GN」先 merge），以兩條新增 test 做契約。
- **依賴**：T-007（先合併成單一去重位置）。
- **commit message 格式**：`T-008: 改去重 key 做正規化標題 + link 雙 key`

### Issue body

```markdown
## T-008: 改去重 key 做正規化標題 + link 雙 key

**背景**：PRD §4 F-04。研究報告 §4.4/§4.5 F7。

**範圍**
- 准改：`src/fetch_btc_news.py` 去重 key（合併後單一位置）；`tests/test_fetch_btc_news.py:216-220`。
- 不准改：排序／limit、三態、過濾邏輯、輸出格式。

**驗收條件**
1. `pytest tests/test_fetch_btc_news.py::TestFetchNews::test_different_articles_with_same_prefix_kept -q` → `1 passed`。
2. 新增：原站 vs GN（多 ` - Publisher`）→ 收 1 篇。
3. 新增：兩唔同 publisher 同標題 → 收 2 篇。
4. `pytest tests/test_fetch_btc_news.py::TestFetchNews -q` → `NN passed`。

**測試**：全 mock 網絡；轉正 1 條 xfail；新增 2 條。
**注意**：唔可以單純「strip ` - Publisher` 後 title 相等就 merge」；以兩條新增 test 做契約。

**commit message**：`T-008: 改去重 key 做正規化標題 + link 雙 key`
```

---

### T-009: 過濾規則改 strict BTC-only

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-02、D-01 裁決（strict BTC-only）。研究報告 §4.2。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:59-75`（`BTC_KEYWORDS_TITLE/BODY`）、`:77-104`（`is_btc_related`，含 `btc_focused` 嘅「全部收錄」短路）；`tests/test_fetch_btc_news.py:57-59`（`test_lightning_weather_news_rejected` xfail → 普通 test）。
  - 不准改：輸出格式、CLI、`NEWS_SOURCES` 結構、去重邏輯、`fetch_news` 排序／limit。
- **驗收條件**（逐條可執行）：
  1. `pytest tests/test_fetch_btc_news.py::TestIsBtcRelated::test_lightning_weather_news_rejected -q` → exit 0、`1 passed`。
  2. 新增：`crypto exchange hacked`、`Ethereum ETF inflows`、`Solana outage`、`USDC 成交量`、`ETH 行情` → 全部 `is_btc_related` 回 False（strict BTC-only）。
  3. 新增：`btc_focused=True` 來源、標題完全無 `bitcoin|btc|比特幣` → 回 False。
  4. 新增：正面案例仍收（`Bitcoin ETF inflows`、`比特幣突破十萬`）→ True。
  5. `pytest tests/test_fetch_btc_news.py::TestIsBtcRelated -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：`test_lightning_weather_news_rejected`。
  - 新增（mock 網絡）：strict reject 案例 × 5、`btc_focused` 無 BTC 標題 reject、正面案例收錄。
  - ⚠ 呢張 ticket 會令 `btc_focused=True` 唔再「全部收錄」；注意 `TestIsBtcRelated::test_focused_source_accepts_everything`（`tests:33-34`，餵 title="Weather today" 到 SOURCE_FOCUSED）——strict 之後呢條會紅，需要同步改成「餵含 BTC 標題」。呢個係 D-01 嘅必然後果（改 assert 反映政策變更，唔係改「行為」），Coder 要喺 PR 明寫。
- **依賴**：無（D-01 已裁決）。
- **commit message 格式**：`T-009: 過濾規則改 strict BTC-only`

### Issue body

```markdown
## T-009: 過濾規則改 strict BTC-only

**背景**：PRD §4 F-02、D-01 裁決（strict BTC-only）。研究報告 §4.2。

**範圍**
- 准改：`src/fetch_btc_news.py:59-75`、`:77-104`（含 `btc_focused` 短路）；`tests/test_fetch_btc_news.py:57-59`。
- 不准改：輸出格式、CLI、`NEWS_SOURCES` 結構、去重、排序／limit。

**驗收條件**
1. `pytest tests/test_fetch_btc_news.py::TestIsBtcRelated::test_lightning_weather_news_rejected -q` → `1 passed`。
2. 新增：`crypto exchange hacked`、`Ethereum ETF inflows`、`Solana outage`、`USDC 成交量`、`ETH 行情` → 全 False。
3. 新增：`btc_focused=True` + 標題無 `bitcoin|btc|比特幣` → False。
4. 新增：`Bitcoin ETF inflows`、`比特幣突破十萬` → True。
5. `pytest tests/test_fetch_btc_news.py::TestIsBtcRelated -q` → `NN passed`。

**測試**：全 mock 網絡；轉正 1 條 xfail；新增 reject/accept 案例。
**注意**：`test_focused_source_accepts_everything`（`tests:33-34`）strict 後需同步改（餵 BTC 標題）；喺 PR 明寫呢個 assert 變更屬 D-01 政策後果。

**commit message**：`T-009: 過濾規則改 strict BTC-only`
```

---

### T-010: 日期 fallback 加 updated_parsed

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-08（已收窄）。研究報告 §7 F6。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:107-113`（`parse_published_time`，加 `updated_parsed` fallback）。
  - 不准改：`test_missing_date_falls_back_to_now`（`tests:69-71`，保留「兩者都冇 → now」行為，唔改 assert）；排序／limit。
- **驗收條件**（逐條可執行）：
  1. 新增：`entry(published_parsed=...)` → 用 published（現有 `test_uses_published_parsed` 已鎖）。
  2. 新增：只有 `updated_parsed` → 用 updated（而唔係 now）。
  3. 現有 `test_missing_date_falls_back_to_now`（兩者都冇 → now）保持 green（**唔改 assert**）。
  4. `pytest tests/test_fetch_btc_news.py::TestParsePublishedTime -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：無。
  - 新增（mock 網絡）：`updated_parsed` fallback test。
  - ⚠ 明確 defer：PRD 初稿嘅「unknown 排最後」另開 issue，唔喺呢張 ticket 做（會改 `test_missing_date_falls_back_to_now`）。
- **依賴**：無。
- **commit message 格式**：`T-010: 日期 fallback 加 updated_parsed`

### Issue body

```markdown
## T-010: 日期 fallback 加 updated_parsed

**背景**：PRD §4 F-08（已收窄）。研究報告 §7 F6。

**範圍**
- 准改：`src/fetch_btc_news.py:107-113`（`parse_published_time` 加 `updated_parsed` fallback）。
- 不准改：`test_missing_date_falls_back_to_now`（`tests:69-71`，保留「兩者都冇 → now」，唔改 assert）；排序／limit。

**驗收條件**
1. 新增：只有 `updated_parsed` → 用 updated（唔係 now）。
2. 現有 `test_missing_date_falls_back_to_now`（兩者都冇 → now）保持 green（唔改 assert）。
3. `pytest tests/test_fetch_btc_news.py::TestParsePublishedTime -q` → `NN passed`。

**測試**：全 mock 網絡；新增 1 條；「unknown 排最後」另開 issue，唔喺呢度做。

**commit message**：`T-010: 日期 fallback 加 updated_parsed`
```

---

### T-011: 標頭時間寫死香港時區

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-09、D-07 裁決（`ZoneInfo("Asia/Hong_Kong")` 寫死）。研究報告 §7 F8。
- **範圍**：
  - 准改：`src/fetch_btc_news.py:233`（`format_full`）、`:256`（`format_brief`）嘅 `datetime.now()` 改為 HKT 時區。
  - 不准改：輸出格式其他欄位（A-04）；`time_ago`（仍用 UTC aware）；CLI。
- **驗收條件**（逐條可執行）：
  1. 新增：`format_full`／`format_brief` 標頭時間 assert 喺 `Asia/Hong_Kong`（monkeypatch 固定時間，例如 `datetime(2026,1,15,8,30, tzinfo=ZoneInfo("Asia/Hong_Kong"))`）。
  2. `pytest tests/test_fetch_btc_news.py::TestFormatting -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：無。
  - 新增（mock 網絡）：標頭 HKT 時區 test（monkeypatch `m.datetime` 凍結時間）。
- **依賴**：無（D-07 已裁決）。
- **commit message 格式**：`T-011: 標頭時間寫死香港時區`

### Issue body

```markdown
## T-011: 標頭時間寫死香港時區

**背景**：PRD §4 F-09、D-07 裁決（`ZoneInfo("Asia/Hong_Kong")` 寫死）。研究報告 §7 F8。

**範圍**
- 准改：`src/fetch_btc_news.py:233`、`:256`（`datetime.now()` → HKT）。
- 不准改：輸出格式其他欄位（A-04）；`time_ago`（仍 UTC aware）；CLI。

**驗收條件**
1. 新增：標頭時間 assert 喺 `Asia/Hong_Kong`（monkeypatch 凍結時間）。
2. `pytest tests/test_fetch_btc_news.py::TestFormatting -q` → `NN passed`。

**測試**：全 mock 網絡；新增 1 條（freeze time）。

**commit message**：`T-011: 標頭時間寫死香港時區`
```

---

### T-012: 加僵屍 feed 健康 warning（唔加 max_age 過濾）

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-10、D-05 裁決（保留 Blockworks + warning，唔加 `max_age_days` 過濾）。研究報告 §5.3。
- **範圍**：
  - 准改：`src/fetch_btc_news.py` `fetch_feed()` 計算「最新一篇 age」並出 stderr warning。
  - 不准改：輸出集合（**唔准過濾**，太舊都照收）；`max_age_days` 唔准引入；`NEWS_SOURCES`（Blockworks 保留）。
- **驗收條件**（逐條可執行）：
  1. 新增：fixture feed 含「一年前」日期 → assert `fetch_feed` **仍收錄**（len >= 1）+ `capsys` 驗 stderr warning 含日數（例如「325 日」）。
  2. 新增：健康來源（0.x 日）→ assert 正常收錄、**冇** warning。
  3. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：無。
  - 新增（mock 網絡）：僵屍 warning（仍收錄）、健康無 warning 兩條。
- **依賴**：無（D-05 已裁決）。
- **commit message 格式**：`T-012: 加僵屍 feed 健康 warning（唔加 max_age 過濾）`

### Issue body

```markdown
## T-012: 加僵屍 feed 健康 warning（唔加 max_age 過濾）

**背景**：PRD §4 F-10、D-05 裁決（保留 Blockworks + warning，唔加 `max_age_days` 過濾）。研究報告 §5.3。

**範圍**
- 准改：`src/fetch_btc_news.py` `fetch_feed()` 計「最新一篇 age」+ stderr warning。
- 不准改：輸出集合（唔准過濾，太舊都照收）；唔准引入 `max_age_days`；`NEWS_SOURCES`（Blockworks 保留）。

**驗收條件**
1. 新增：feed 含「一年前」日期 → 仍收錄（len >= 1）+ stderr warning 含日數。
2. 新增：健康來源（0.x 日）→ 正常收錄、冇 warning。
3. `pytest tests/test_fetch_btc_news.py::TestFetchFeed -q` → `NN passed`。

**測試**：全 mock 網絡；新增 2 條。

**commit message**：`T-012: 加僵屍 feed 健康 warning（唔加 max_age 過濾）`
```

---

### T-013: 加 Google News per-source cap = 3

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §4 F-11、D-02 裁決（保留 + 每來源最多 3 篇）。研究報告 §7 F1/§3.4。
- **範圍**：
  - 准改：`src/fetch_btc_news.py` `fetch_news()`（`:196-209`，加 per-source cap）。
  - 不准改：排序方向（仍 newest first）、`limit` 參數語意、去重 key、輸出格式。
- **驗收條件**（逐條可執行）：
  1. 新增：同一來源多篇（> 3）→ `fetch_news` 對該來源只保留 3 篇。
  2. 新增：多來源混合，cap 後仍按 published 倒序 + 總 `limit` 生效。
  3. `pytest tests/test_fetch_btc_news.py::TestFetchNews -q` → exit 0、`NN passed`。
- **測試要求**：
  - 轉正：無。
  - 新增（mock 網絡）：per-source cap test × 2。
- **依賴**：無（D-02 已裁決）。
- **commit message 格式**：`T-013: 加 Google News per-source cap = 3`

### Issue body

```markdown
## T-013: 加 Google News per-source cap = 3

**背景**：PRD §4 F-11、D-02 裁決（保留 + 每來源最多 3 篇）。研究報告 §7 F1/§3.4。

**範圍**
- 准改：`src/fetch_btc_news.py` `fetch_news()`（`:196-209`，加 per-source cap）。
- 不准改：排序方向、`limit` 語意、去重 key、輸出格式。

**驗收條件**
1. 新增：同一來源多篇（> 3）→ 該來源只保留 3 篇。
2. 新增：多來源混合，cap 後仍按 published 倒序 + `limit` 生效。
3. `pytest tests/test_fetch_btc_news.py::TestFetchNews -q` → `NN passed`。

**測試**：全 mock 網絡；新增 2 條。

**commit message**：`T-013: 加 Google News per-source cap = 3`
```

---

### T-014: 拆模組 + type hints + golden snapshot 重構

- **GitHub issue**：新開
- **Project Status 建議**：Backlog
- **背景**：PRD §5（重構要求）、§6 A-01/A-02/A-04。呢張係最後一張，喺全部 bug 修完先做，最小化 churn。
- **範圍**：
  - 准改：新增 `src/config.py`、`src/filtering.py`、`src/fetching.py`、`src/formatting.py`、`src/notify.py`；`src/fetch_btc_news.py`（保留 entry point + `main()` + re-export 全部公開名）；補 type hints。
  - 不准改：輸出格式（A-04 逐項）、CLI 參數、retry 規則、`is_btc_related` 結果、`NEWS_SOURCES`／`HEADERS` 常數值（呢啲前面 ticket 已定）。
- **驗收條件**（逐條可執行）：
  1. A-01 四項判定：`pytest tests -q` exit 0、`grep -E "xfailed|xpassed"` 為空、`passed >= 50`、`-rxX` 冇 `XFAIL` 行。
  2. A-02：`pytest tests/test_fetch_btc_news.py::TestMain -q` → exit 0、`NN passed`。
  3. A-04：新增 `format_full`／`format_brief` golden-output 快照 test（monkeypatch 凍結時間 `datetime(2026,1,15,8,30,tzinfo=ZoneInfo("Asia/Hong_Kong"))`）→ 逐字元一致。
  4. 模組 attribute 不變式：`import fetch_btc_news as m` 後 `m.requests`／`m.time`／`m.sys` 仍可 monkeypatch（現有 45+ passing test 全綠，一條唔准紅）。
- **測試要求**：
  - 轉正：無（前面 ticket 已轉正 5 條）。
  - 新增（mock 網絡）：golden-output snapshot test（`format_full`/`format_brief`）。
  - 保留：現有 45+ passing test 全綠、唔改 assert。
- **依賴**：T-001、T-002、T-003、T-004、T-005、T-006、T-007、T-008、T-009、T-010、T-011、T-012、T-013（全部完成先做）。
- **commit message 格式**：`T-014: 拆模組 + type hints + golden snapshot 重構`

### Issue body

```markdown
## T-014: 拆模組 + type hints + golden snapshot 重構

**背景**：PRD §5、§6 A-01/A-02/A-04。最後一張，喺全部 bug 修完先做。

**範圍**
- 准改：新增 `src/config.py`、`src/filtering.py`、`src/fetching.py`、`src/formatting.py`、`src/notify.py`；`src/fetch_btc_news.py`（保留 entry point + `main()` + re-export 全部公開名）；補 type hints。
- 不准改：輸出格式（A-04）、CLI、retry 規則、`is_btc_related` 結果、`NEWS_SOURCES`／`HEADERS` 值。

**驗收條件**
1. A-01：`pytest tests -q` exit 0、無 `xfailed|xpassed`、`passed >= 50`、`-rxX` 冇 `XFAIL` 行。
2. A-02：`pytest tests/test_fetch_btc_news.py::TestMain -q` → `NN passed`。
3. A-04：golden-output 快照 test（freeze 時間 HKT）逐字元一致。
4. `import fetch_btc_news as m` 後 `m.requests`/`m.time`/`m.sys` 仍可 monkeypatch（現有 passing test 全綠）。

**測試**：全 mock 網絡；新增 golden snapshot；保留全部 passing test、唔改 assert。

**commit message**：`T-014: 拆模組 + type hints + golden snapshot 重構`
```

---

## 附：依賴自檢（無自指、無環）

- T-001 → T-007、T-008
- T-002 → 無
- T-003 → T-002
- T-004 / T-005 / T-006 / T-009 / T-010 / T-011 / T-012 / T-013 → 無
- T-007 → 無
- T-008 → T-007
- T-014 → T-001…T-013

逐張核對：冇一張依賴自己；最長鏈 T-014 → T-001 → T-008 → T-007，終止，無環。
