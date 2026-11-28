# Discovery 研究報告 — btc-news-fetcher

- 日期：2026-11-28（UTC，實測時間 16:05–16:15 UTC）
- 研究者：researcher profile
- Repo：`/srv/projects/btc-news-fetcher`，branch `main`，HEAD `e8f5f24`
- 範圍：只做研究同量度，**冇改過 src/、tests/、requirements.txt**（`git status` 開工前後都係 clean）

---

## 0. TL;DR（五句）

1. 8 個來源之中 **4 個實際上係死嘅**：CoinDesk、CoinTelegraph、Blockworks 係 **brotli 解碼失敗**（回應 `content-encoding: br`，環境冇 brotli），Bitcoin Magazine 係 **feed 路徑失效**（301 去文章頁）。呢個同 orchestrator 講嘅一致，我獨立重跑確認咗。
2. 只要將 `Accept-Encoding` 由 `gzip, deflate, br` 改成 `gzip, deflate`，或者裝 brotli，**3 個來源即刻復活**（CoinDesk 16 篇、CoinTelegraph 19 篇、Blockworks 20 篇）；Bitcoin Magazine 仍然 0 篇 → 證明佢係**獨立第二個故障**。
3. 而家 production 真實輸出：**Top 10 裏面 9 篇英文 Google News + 1 篇中文 Google News，其餘 6 個來源全滅**（Google News 佔 100%）。
4. Google News 嘅 `summary` 有 **90–93% 字數就係標題本身**（`<a>標題</a> 來源`），而 `link` 全部係 `news.google.com/rss/articles/...`，無 cookie 一開就跳去 `consent.google.com` → **摘要同連結兩個欄位實際上冇資訊價值**。
5. Blockworks feed 雖然 parse 到 50 篇，但**最新一篇係 2026-01-07（325 日前）** → 佢係「活住但停更」嘅僵屍 feed，比 0 篇更危險（會被當成有效來源）。

---

## 1. 方法同環境

### 1.1 環境實測

```
$ /home/hermes/.hermes/profiles/studio-orchestrator/cache/venvs/btc-news-fetcher/bin/python -V
Python 3.14.9

feedparser 6.0.14
requests   2.34.2
urllib3    2.8.0
brotli     None
brotlicffi None

$ cat /etc/timezone
Etc/UTC
$ echo "TZ env=[$TZ]"
TZ env=[]
```

→ Host 時區係 **UTC**，唔係香港時間（影響 `format_full()` 嘅時間標頭，見 F 節）。

### 1.2 基線重跑（唔照抄，自己跑）

```
$ cd /srv/projects/btc-news-fetcher && PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests \
    <venv>/bin/python -m pytest tests -q -p no:cacheprovider
45 passed, 5 xfailed in 0.19s
```

`pytest -rxX` 列出嘅 5 條 xfail 同 CONTEXT.md 完全對得上：

```
XFAIL tests/test_fetch_btc_news.py::TestIsBtcRelated::test_lightning_weather_news_rejected
XFAIL tests/test_fetch_btc_news.py::TestFetchFeed::test_no_sleep_after_final_429
XFAIL tests/test_fetch_btc_news.py::test_accept_encoding_matches_installed_decoders
XFAIL tests/test_fetch_btc_news.py::TestFetchNews::test_different_articles_with_same_prefix_kept
XFAIL tests/test_fetch_btc_news.py::TestBtcPrice::test_coingecko_empty_payload_falls_back
```

基線確認：**45 passed, 5 xfailed**，同 orchestrator 報嘅一樣。

### 1.3 Probe 腳本（全部喺 scratch，唔喺 /tmp）

```
~/.hermes/profiles/researcher/cache/scratch/btcprobe/
  probe_a.py   8 個來源 × 3 種 header 組合
  probe_c.py   5 條 xfail 逐條重現（mock，唔連網）
  probe_c2.py  全域 cache_title_set 跨 call 行為
  probe_d.py   18 個候選 feed + 首頁 feed discovery
  probe_e.py   真實 fetch_news() 執行 + 修好 br 後嘅分佈
  probe_f.py   過濾雜訊量化、Google News 摘要/link 質素、去重策略比較
  probe_g.py   把 brotli 放入 PYTHONPATH 模擬「裝咗 brotli」
  probe_h.py   title[:60] 碰撞清單、標題截斷、summary 內容
  probe_i.py   Blockworks 網站 vs feed 新鮮度
  *.json       原始量度數據
```

> 誠實披露：`probe_a/c/f` 用真實 `$HOME` 執行，`import fetch_btc_news` 會觸發模組頂部 `load_dotenv(ENV_PATH)` 讀 `btc_news.env`。我**冇印出、冇寫入、冇記錄過任何 secret 值**；之後所有 probe 改用 `HOME=<scratch>/fakehome` 令 `ENV_PATH` 唔存在，完全避開讀取。冇用過 `--telegram`。

---

## 2. A. 8 個現有 RSS 來源實測

### 2.1 量度方法

用 `src/fetch_btc_news.py` 裏面**同一個 `HEADERS` object**（`probe_a.py` 直接 `import fetch_btc_news as m` 再 `m.HEADERS`），`allow_redirects=True`（同 `requests.get` 預設一致），`timeout=20`，然後 `feedparser.parse(r.content)` —— 同 production code path 一模一樣。

### 2.2 量度結果（Pass 1：原封不動用 `m.HEADERS`）

| # | 來源 | 原始 URL | 原始→final（redirect） | status | content-type | content-encoding | bytes | bozo | entries |
|---|------|----------|------------------------|--------|--------------|------------------|-------|------|---------|
| 1 | CoinDesk | `https://www.coindesk.com/arc/outboundfeeds/rss/` | 308 → `https://www.coindesk.com/arc/outboundfeeds/rss`（去尾斜線） | 200 | `application/xml` | **br** | 7,060 | **1** | **0** |
| 2 | CoinTelegraph | `https://cointelegraph.com/rss` | 無 | 200 | `application/xml; charset=utf-8` | **br** | 8,424 | **1** | **0** |
| 3 | Bitcoin Magazine | `https://bitcoinmagazine.com/.rss/full` | **301** → `https://bitcoinmagazine.com/news/full-of-strategic-bitcoin-reserve-bill` | 200 | **`text/html; charset=UTF-8`** | **br** | 77,073 | **1** | **0** |
| 4 | The Block | `https://www.theblock.co/rss.xml` | 無 | 200 | `text/xml; charset=UTF-8` | gzip | 29,217 | 0 | **20** |
| 5 | Decrypt | `https://decrypt.co/feed` | 無 | 200 | `application/xml` | gzip | 39,350 | 0 | **35** |
| 6 | Blockworks | `https://blockworks.co/feed/` | **308** → `https://blockworks.com/feed/`（.co → .com） | 200 | `text/xml` | **br** | 8,016 | **1** | **0** |
| 7 | Google News | `…/rss/search?q=Bitcoin+BTC+price&hl=en-US…` | 無 | 200 | `application/xml; charset=utf-8` | gzip | 118,239 | 0 | **97** |
| 8 | Google News ZH | `…/rss/search?q=比特幣+BTC+價格…` | 無（只係 URL 被 percent-encode 正規化，`r.history` 係空） | 200 | `application/xml; charset=utf-8` | gzip | 103,301 | 0 | **81** |

**證據輸出（節錄）**

```
$ python probe_a.py
HEADERS['Accept-Encoding'] = gzip, deflate, br
CoinDesk          status=200 bytes=7060  ce=br   ct=application/xml redir=True bozo=1 entries=0 markup=False
    final=https://www.coindesk.com/arc/outboundfeeds/rss
    history=[(308, '/arc/outboundfeeds/rss', 'https://www.coindesk.com/arc/outboundfeeds/rss/')]
    bozo_exc='<unknown>:2:3: not well-formed (invalid token)'
CoinTelegraph     status=200 bytes=8424  ce=br   ct=application/xml; charset=utf-8 redir=False bozo=1 entries=0
Bitcoin Magazine  status=200 bytes=77073 ce=br   ct=text/html; charset=UTF-8 redir=True bozo=1 entries=0
    history=[(301, 'https://bitcoinmagazine.com/news/full-of-strategic-bitcoin-reserve-bill', 'https://bitcoinmagazine.com/.rss/full')]
The Block         status=200 bytes=29217 ce=gzip ct=text/xml; charset=UTF-8 redir=False bozo=False entries=20 markup=True
Decrypt           status=200 bytes=39350 ce=gzip ct=application/xml redir=False bozo=False entries=35 markup=True
Blockworks        status=200 bytes=8016  ce=br   ct=text/xml redir=True bozo=1 entries=0
    history=[(308, 'https://blockworks.com/feed/', 'https://blockworks.co/feed/')]
Google News       status=200 bytes=118239 ce=gzip ct=application/xml; charset=utf-8 redir=False bozo=False entries=97
Google News ZH    status=200 bytes=103301 ce=gzip ct=application/xml; charset=utf-8 redir=False bozo=False entries=81
```

`markup=False` 嘅意思：`r.content` 開頭 5 bytes 唔係 `<?xml` / `<rss` / `<feed` / `<!DOC` —— 即係**根本唔係 text**，係壓縮二進位。

註：Google News ZH 嘅 entries 數量會浮動（16:05 量到 81，16:11 量到 100），因為個 search query 結果會更新。其他數字穩定。

### 2.3 結論：邊幾個係死嘅？死因係乜？

**死嘅來源 = 4 個：CoinDesk、CoinTelegraph、Bitcoin Magazine、Blockworks（8 個之中 50%）。**

死因**唔係同一個**，要分兩類：

| 死因 | 來源 | 證據 |
|------|------|------|
| **A. brotli 解碼失敗**（回應 `br`，環境冇 decoder，`r.content` 係壓縮二進位） | CoinDesk、CoinTelegraph、Blockworks | 三個 response header 都係 `content-encoding: br`；`bozo=1`；`bozo_exception = "<unknown>:2:3: not well-formed (invalid token)"`；改 header 即 0 → 25/30/50 |
| **B. feed 路徑失效**（301 去一篇文章頁，`content-type: text/html`） | Bitcoin Magazine | `301 → /news/full-of-strategic-bitcoin-reserve-bill`；77 KB `text/html`；**即使移除 br 都仍然 0 entries（515 KB HTML，bozo=1）** |

**Bitcoin Magazine 係「雙重故障」**：佢同時回 `br` **同** 同時 redirect 去 HTML 文章頁。但因果上主因係路徑失效 —— 證據：移除 br 之後佢都仲係 0 篇。所以**唔可以**話「4 個都係 brotli 問題」。

**額外發現（比「死」更陰險）**：Blockworks 修好之後雖然有 20 篇，但最新一篇係 **2026-01-07（325 日前）**，見第 5 節。佢係「parse 得成但內容停更」嘅僵屍 feed。

---

## 3. B. 核對 orchestrator 基線（三點逐點驗）

### 3.1 第①點：四個來源 `entries=0, bozo=1`

**✅ 確認**（見 2.2 表）。另外三個（The Block 20、Decrypt 35、Google News 97、Google News ZH 81）`bozo=0`，同 orchestrator 講嘅完全一致。

### 3.2 第②點：`content-encoding: br` 而環境冇 brotli

**✅ 確認**。三個獨立證據：

**(a) 環境冇 decoder**
```
$ python -c 等價檢查（probe_c.py）
HEADERS Accept-Encoding = 'gzip, deflate, br'
brotli installed = None
brotlicffi installed = None
```
再加 `pip install --target ./brotlitest brotli` 之後 `ls brotlitest` 見到 `_brotli.cpython-314-x86_64-linux-gnu.so` —— 證明**原本 venv 真係冇**（唔係 import 名問題）。

**(b) 只改 `Accept-Encoding`（唔改 code），3 個來源即刻有 entries**

```
$ python probe_a.py   # Pass 2：h2 = dict(m.HEADERS); h2["Accept-Encoding"] = "gzip, deflate"
CoinDesk          status=200 bytes=30070  ce=gzip bozo=False entries=25  markup=True
CoinTelegraph     status=200 bytes=53854  ce=gzip bozo=False entries=30  markup=True
Bitcoin Magazine  status=200 bytes=515445 ce=gzip bozo=1    entries=0   markup=False   ← 仍然死
Blockworks        status=200 bytes=56282  ce=gzip bozo=False entries=50  markup=True
```

**(c) 唔改 code、只把 brotli 放入 PYTHONPATH（模擬裝 brotli），production code path 復活**

```
$ PYTHONPATH=./brotlitest python probe_g.py
brotli spec = ... origin='.../brotlitest/brotli.py'
brotli OK, version attr = 1.2.1
urllib3 自動 ACCEPT_ENCODING（有 brotli）=  'gzip,deflate,br,zstd'
HEADERS 仍然係: gzip, deflate, br
   ✅ CoinDesk: 16 篇
   ✅ CoinTelegraph: 19 篇
   ℹ️  Bitcoin Magazine: 共 0 篇文章，無符合 BTC 條件     ← 證明 BM 係另一個 bug
   ✅ The Block: 14 篇
   ✅ Decrypt: 15 篇
   ✅ Blockworks: 20 篇
   ✅ Google News: 89 篇
   ✅ Google News ZH: 98 篇
```

（篇數 16/19 vs Pass 2 嘅 25/30 係「過濾 + 去重」之後嘅數，Pass 2 係 raw entries，兩者一致。）

### 3.3 第③點：`Accept-Encoding` 同已裝 decoder 唔一致係唔係主因

**✅ 係主因，但要講清楚範圍：影響 3 個來源（CoinDesk / CoinTelegraph / Blockworks），唔影響 Bitcoin Magazine（佢係路徑問題）。**

機制實測：

```
$ probe_c.py
urllib3 2.8.0
urllib3 BrotliDecoder import failed: cannot import name 'BrotliDecoder' from 'urllib3.response'
urllib3 auto ACCEPT_ENCODING = 'gzip,deflate,zstd'     ← 冇 brotli 時，urllib3 自己都唔會 advertise br
```

即係：**如果我哋唔手動寫 `br` 落 header，urllib3 根本唔會同伺服器講「我接受 br」，伺服器就唔會回 br，就唔會爆。** 係 `fetch_btc_news.py:40` 呢一行手動加咗 `br` 出嚟。

對照 feedparser 自己點做（裝機版本 6.0.14 原始碼）：
```
site-packages/feedparser/http.py:111:    request.add_header('Accept-encoding', 'gzip, deflate')
site-packages/feedparser/http.py:179:    if data and 'gzip' in result['headers'].get('content-encoding', ''):
site-packages/feedparser/http.py:192:    elif data and 'deflate' in result['headers'].get('content-encoding', ''):
```
→ feedparser 自己只宣告 `gzip, deflate`、亦只有 gzip/deflate 解碼分支，**冇 brotli**。呢個正好解釋「有人以為 feedparser 直連會 work，但我哋用 requests 帶瀏覽器 header 反而死」——因為自訂 header 加咗 feedparser 根本解唔到嘅 `br`。

**同 xfail 嘅關係**：`tests/test_fetch_btc_news.py:186-189` 嘅 xfail 條件係 `@pytest.mark.xfail(not _HAS_BROTLI, strict=True)`，佢檢查嘅係**環境有冇 decoder**，唔係 code 對唔對。所以呢條「test 係綠/紅」其實係環境狀態嘅探測器，唔係行為測試。詳細見 C 節 P1。

### 3.4 順帶量到：呢個 bug 係「靜靜死」

```
$ python probe_e.py  # E1，原封不動跑 m.fetch_news(limit=10)
   ℹ️  CoinDesk: 共 0 篇文章，無符合 BTC 條件
   ℹ️  CoinTelegraph: 共 0 篇文章，無符合 BTC 條件
   ℹ️  Bitcoin Magazine: 共 0 篇文章，無符合 BTC 條件
   ✅ The Block: 14 篇
   ✅ Decrypt: 15 篇
   ℹ️  Blockworks: 共 0 篇文章，無符合 BTC 條件
   ✅ Google News: 90 篇
   ✅ Google News ZH: 98 篇

總數 = 10
來源分佈 = Counter({'Google News': 9, 'Google News ZH': 1})
```

`fetch_btc_news.py:178-182`：`if articles: … else: total = len(feed.entries); print("共 {total} 篇文章，無符合 BTC 條件")`。當 `feedparser` 因 brotli 垃圾而 parse 失敗時 `feed.entries` 係 0，於是 log 寫「共 0 篇文章，無符合 BTC 條件」——**講到好似「抓到了但冇 BTC」，實際上係「解壓失敗」**。exit code 仍然係 0（因為其他來源有嘢），冇任何 alert。呢個係 bug 嘅放大器：4 個來源死咗都冇人知。

---

## 4. C. 5 條 xfail 逐條分析

### 4.0 總表（我嘅優先次序）

| 優先 | test | 根因位置 | 嚴重性 | 判定 | 修法成本 |
|------|------|----------|--------|------|----------|
| **P1** | `test_accept_encoding_matches_installed_decoders` | `src/fetch_btc_news.py:40` + `requirements.txt` | **極高**：靜靜令 3/8（37.5%）來源失效，用戶只見到 Google News | **真 bug** | 1 行（刪 `, br`）或加 1 個 dependency |
| **P2** | `test_lightning_weather_news_rejected` | `:59-70` 關鍵字表（`:66` `lightning`、`:69` `crypto`）+ `:89` substring 比對 | **高**：同一 root cause 令實測 **CoinTelegraph 19 篇收咗 16 篇標題冇 BTC**、**Blockworks 20 篇收咗 18 篇** | **真 bug**（test 本身係「學術性」canary，但 bug class 係真） | 中（要改比對法 + 決定 ETH 政策） |
| **P3** | `test_coingecko_empty_payload_falls_back` | `:222-224` | **高**：Telegram 會出 `$0` + `0.00%`，比冇價格更誤導 | **真 bug** | 3 行 |
| **P4** | `test_different_articles_with_same_prefix_kept` | `:165`（`[:60]`）+ `:203`（第二次去重又用 `[:60]`） | **中**：實測 357 篇入面 8 篇被吞，其中 2 組係真誤殺 | **真 bug** | 中（要設計 dedupe key） |
| **P5** | `test_no_sleep_after_final_429` | `:145-149` | **低**：浪費 15 秒（唔係 10 秒）；只在 429 時發生 | **真 bug，但效益最低** | 2 行 |

### 4.1 P1 — `test_accept_encoding_matches_installed_decoders`

**根因**：`src/fetch_btc_news.py:40` `"Accept-Encoding": "gzip, deflate, br"`，但 `requirements.txt` 冇 brotli/brotlicffi。`requests` 唔會因為「解唔到」而 raise，只會**原封不動交返壓縮 bytes** 俾 `feedparser.parse(r.content)`（`:158`），後者當佢係 XML 解析 → `bozo=1`、`entries=[]`。

**影響（實測）**：3 個來源全滅，佔 8 個來源嘅 37.5%，而且係 Top 榜單嘅主要內容來源（修好之後 CoinDesk/CoinTelegraph 會入 Top 10）。日誌誤導（見 3.4）。**呢條係「會令來源靜靜死掉」嘅典型。**

**修法方向（唔寫 code，只描述）**：
1. 首選：`HEADERS["Accept-Encoding"]` 移除 `br`，只留 `gzip, deflate`（同 urllib3 無 brotli 時嘅 `gzip,deflate,zstd` 行為一致）。零 dependency，5 秒改完。
2. 次選：加 `brotli` 到 `requirements.txt` 並 pin（見 E 節），保留 `br` —— 頻寬細 ~2–6 倍（實測 CoinDesk br 7,060 B vs gzip 30,070 B），但多一個 native dependency，Docker/ARM 要驗 wheel。
3. **無論揀邊個，都要加「parse 失敗 ≠ 冇新聞」嘅分辨**：`feed.bozo` 為真時要 `stderr` 明確講「解析失敗」，唔可以行 `:180-182` 嘅「無符合 BTC 條件」分支。呢個係獨立 ticket，比 P1 本身更重要（防止將來同類 bug 再靜靜死）。

**test 改法**：
- `test_accept_encoding_matches_installed_decoders`：修好之後**由「條件式 xfail」變成普通 test**（直接刪 `@pytest.mark.xfail`，保留 assert）。注意：如果揀方案 2（裝 brotli），呢條 test 本來就會 XPASS → strict 會報錯，正好提醒要移標記。
- **新增 test A**：`HEADERS` 唔應該含任何未裝 decoder 嘅 encoding —— 分別對 `br`、`zstd` 各 assert 一次（urllib3 2.8 支援 zstd，但同樣要 decoder）。
- **新增 test B（最重要）**：餵一段「真 brotli 壓縮嘅 RSS bytes」俾 `fetch_feed`（fixture 檔案放 `tests/fixtures/`），assert 要麼成功 parse 出 entries、要麼明確報錯，**唔可以**靜靜回 `[]`。呢個 test 就算將來有人再加 encoding 都捉得到。
- **新增 test C**：`feedparser` bozo 時 `fetch_feed` 要 log 去 `stderr`（用 `capsys` 驗證），避免再出現「共 0 篇文章，無符合 BTC 條件」嘅假訊息。

### 4.2 P2 — `test_lightning_weather_news_rejected`

**根因**：`:89` `if any(kw in title for kw in BTC_KEYWORDS_TITLE)` —— 純 substring，冇 word boundary、冇語境。關鍵字表 `:59-70` 有 `lightning`（`:66`）同 `crypto`（`:69`）。

**實測重現**：
```
$ python probe_c.py
is_btc_related('Lightning storm hits Texas') = True
is_btc_related('Crypto exchange hacked, ETH users affected') = True
is_btc_related('Ethereum ETF inflows hit record') = False
```

**嚴重性 —— 呢度要修正 orchestrator 個 framing**：`lightning` 喺真實 feed 裏面**一次都冇命中**（見下面 `probe_f` 輸出，觸發詞統計冇 `lightning`）。真正流血嘅係**同一個 root cause 嘅兄弟**：`crypto`。

```
$ python probe_f.py   # 每個來源逐篇跑真 is_btc_related
CoinDesk          entries= 25 accepted= 16 title有BTC= 10 收咗但標題冇BTC=  6 觸發詞={'crypto': 5, 'binance': 1}
CoinTelegraph     entries= 30 accepted= 19 title有BTC=  3 收咗但標題冇BTC= 16 觸發詞={'crypto': 10, 'binance': 3, 'blockchain': 1, 'coinbase': 2}
Bitcoin Magazine  entries=  0 accepted=  0（br 死）
The Block         entries= 20 accepted= 14 title有BTC= 10 收咗但標題冇BTC=  4 觸發詞={'crypto': 4}
Decrypt           entries= 35 accepted= 15 title有BTC=  8 收咗但標題冇BTC=  7 觸發詞={'binance': 2, 'crypto': 4}
Blockworks        entries= 50 accepted= 20 title有BTC=  2 收咗但標題冇BTC= 18 觸發詞={'crypto': 10, 'coinbase': 1}
Google News       entries= 97 accepted= 97 title有BTC= 97（btc_focused=True 全收）
Google News ZH    entries=100 accepted=100 title有BTC= 92 → **8 篇標題冇 BTC 都收咗**
```

→ CoinTelegraph 收 19 篇之中 **16 篇標題冇 BTC**（84%）；Blockworks 20 篇之中 **18 篇**（90%）。呢個直接影響「BTC 每日新聞摘要」嘅相關性。

**判定**：test 本身（weather/lightning）係**學術性 canary**；但佢代表嘅 bug class（substring 比對 + 過寬關鍵字表）係**真 bug 而且係產品核心問題**。

**修法方向**：
1. 將 `lightning`、`crypto`、`cryptocurrency`、`digital asset` 由「title 出現即收」降級 —— 例如要求同時有 `bitcoin|btc|比特幣`，或者移到 body 判斷。
2. 用 word boundary（`\blightning\b`）唔會解決 `crypto` 嘅問題，真正要解嘅係**語意**：`crypto exchange hacked` 係幣圈新聞但唔係 BTC 新聞。
3. 呢個直接撞到 CONTEXT.md §10 未決問題「非 BTC 幣圈新聞應唔應該收錄」——**呢個要先等 Toby 答**，因為「收」同「唔收」係兩種唔同實作（前者只需收窄 lightning，後者要大改關鍵字表）。
4. `btc_focused=True` 全收亦要收緊：Google News ZH 實測 8/100 標題冇 BTC（USDC 成交量、ETH 行情）。建議 `btc_focused` 只豁免「標題要有 BTC」嘅檢查，唔豁免「完全唔關事」嘅檢查。

**test 改法**：
- 原本 `test_lightning_weather_news_rejected` 修好後轉普通 test。
- **新增 test**：`crypto exchange hacked`、`Ethereum ETF inflows`、`Solana outage` 呢類要 reject（或按 Toby 決定 accept，但要有明確 test 鎖住政策）。
- **新增 test**：`btc_focused=True` 嘅來源，標題完全無 `bitcoin|btc|比特幣` 都要 reject（用 Google News ZH 真實 8 篇做案例）。
- 建議加一個 **golden corpus test**：`tests/fixtures/gnews_zh_sample.xml`（100 條真實 entry，去識別化）→ assert 收錄數喺某個範圍。呢個係最有價值嘅 characterization test。

### 4.3 P3 — `test_coingecko_empty_payload_falls_back`

**根因**：`:222-224`
```
btc = data.get("bitcoin", {})
return {"price": btc.get("usd", 0), "change_24h": btc.get("usd_24h_change", 0), "source": "CoinGecko"}
```
`data` 係 `{}` 時，`btc = {}`，於是 `price=0, change_24h=0`，**直接 return，唔會 `continue` 去 Binance**。

**實測**：
```
$ python probe_c.py
fetch_btc_price() = {'price': 0, 'change_24h': 0, 'source': 'CoinGecko'}
URLs called = ['https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true']
```

**影響**：Telegram 會出 `💰 現價: $0 USD` 同 `📈 24h: +0.00%`。呢個係**比冇價格更差**嘅失敗模式 —— `format_full` 見到 `price` 唔係 `None` 就會照印（`:244`）。用戶會以為 BTC 跌到 0。嚴重性同 P1 同級，但發生機率較低（要 CoinGecko 回 200 + 空 body）。

**修法方向**：把「有 `usd` key 而且係 number」當成成功條件，否則 `continue` 落下一個 provider。同時要考慮 `usd` 有但 `usd_24h_change` 冇嘅情況（半成功），建議 change 缺失時當 0 定係當失敗，要寫入 PRD。

**test 改法**：xfail → 普通 test。**新增 test**：`{"bitcoin": {"usd": 95000}}`（缺 24h change）→ 你哋選定嘅行為；`{"bitcoin": {"usd": null}}` → fallback。

### 4.4 P4 — `test_different_articles_with_same_prefix_kept`

**根因**：`:165` `title_key = entry.get("title", "").lower()[:60]`（`fetch_feed` 內），`:203` `key = art["title"].lower()[:60]`（`fetch_news` 內）。兩處都係「標題頭 60 字」。

**實測（用真實 357 條 entry）**：
```
$ python probe_h.py
=== H1: title[:60] 碰撞清單 ===
  key='bitcoin on course to end seven-week losing streak while trai'
     [CoinDesk] Bitcoin on course to end seven-week losing streak while trailing stock rebound
     [Google News] Bitcoin on course to end seven-week losing streak while trailing stock rebound - CoinDesk
  key='btc price prediction: is a bitcoin santa rally incoming? - c'
     [Google News] BTC Price Prediction: Is a Bitcoin Santa Rally Incoming? - CoinGape
     [Google News] BTC Price Prediction: Is a Bitcoin Santa Rally Incoming? - Cryptonews.net   ← 兩篇唔同文章
  key='bitcoin price today, btc to usd live price, marketcap and ch'
     [Google News] Bitcoin price today, BTC to USD live price, marketcap and chart - CoinDesk
     [Google News] Bitcoin price today, BTC to USD live price, marketcap and chart - CoinMarketCap  ← 兩篇唔同文章
  碰撞組數 = 8 | 被吞掉嘅文章數 = 8
```

**解讀**：8 組碰撞、吞 8 篇。其中 **6 組係「真重複」**（同一篇文，Google News 版 vs 原站版 —— 呢個 merge 其實係我哋想要嘅效果），**2 組係真誤殺**（唔同 publisher 用同一標題模板）。所以 `[:60]` 嘅問題係**兩面刃**：佢做咗啲 `link` 去重做唔到嘅事（見 4.5），但用錯 key。

**影響**：中等。會漏文章，但唔會靜靜令來源死。而且 `:60` 對中文標題特別危險（60 個 UTF-16 code unit ≈ 20 個中文字，遠短過英文 60 字元嘅資訊量）。

**修法方向**：
1. 正規化再比對：title → lowercase → 去掉尾綴 `" - Publisher"` / `" - CoinDesk"` → 去標點 → collapse whitespace。
2. `link` 正規化（去 query/fragment、去尾斜線）**唔足夠**，見 4.5。
3. 中文唔應該用固定 60 字，應該用「正規化後完整字串」做 hash。
4. 兩次去重（`:165` 同 `:203`）應該合併成一次，順便解決全域 cache 問題（見 6.5）。

**test 改法**：xfail → 普通 test。**新增 test**：同一篇文章「原站標題」vs「Google News 標題（多了 ` - Publisher`）」要當成同一篇（assert 收 1 篇）；兩個唔同 publisher 同標題要收 2 篇。呢兩條一齊寫，先至鎖得住真正嘅需求。

### 4.5 P5 — `test_no_sleep_after_final_429`

**根因**：`:145-149`
```
if r.status_code == 429:
    wait = 5 * (attempt + 1)
    print(...)
    time.sleep(wait)
    continue
```
最後一次 attempt（`attempt == retries-1`）都照 sleep，之後 loop 完咗直接 return `[]` —— 白等。

**實測**：
```
$ python probe_c.py
result = [] | sleeps = [5, 10] | sum = 15
```
→ 實測係 **15 秒**（唔係 CONTEXT 寫嘅 10 秒）。而且呢個情境真實發生過：`probe_e.py` E1 跑嗰陣 Google News 真係回過 429：
```
⏳ Google News: Rate limit，等 5s 後重試
```

**影響**：低。只係拖慢 cron job，唔會漏新聞（retry 邏輯本身啱）。但 `sleep(10)` 係喺 event 之外無意義嘅延遲，而且會被 CI/test 感覺到。

**修法方向**：`if attempt < retries - 1: time.sleep(wait)`；同時 `continue` 都可以簡化（最後一次唔需要 continue）。

**test 改法**：xfail → 普通 test，`assert sum(sleeps) == 5`。**新增 test**：3 次 retry 時 sleep 序列應為 `[5, 10]`（無尾隨）。

### 4.6 邊幾條係「真 bug」／「學術性」—— 一句總結

- **真 bug、會靜靜令來源死**：P1（唯一一條）。
- **真 bug、影響內容質素**：P2（`crypto` 令 CoinTelegraph 84% 收錄文章標題冇 BTC）、P3（`$0` 價格）。
- **真 bug、影響細**：P4（8/357 誤殺）、P5（15 秒）。
- **純學術性**：冇。5 條全部對應真實可觀察行為。但如果只修 `lightning` 而唔修 `crypto`，就等於做咗學術性修復 —— 呢個係 PRD 要寫清楚嘅。

---

## 5. D. 更可靠嘅來源 / 替代方案

### 5.1 量度方法同注意

`probe_d.py`：18 個 URL，同一個瀏覽器 UA，**`Accept-Encoding: gzip, deflate`（故意唔要 br）**。原因：br 係已知環境問題，唔想佢污染「呢個 feed 好唔好」嘅判斷。副作用：呢個測試**假設咗 P1 修好**；如果唔修，其中 4 個會回 br 而死（我已在 A 節分開量度）。

更新頻率用 `published_parsed` / `updated_parsed` 嘅 max 計「最新一篇幾日前」。

### 5.2 實測結果

```
Bitcoin Magazine  https://bitcoinmagazine.com/feed            st=200 ce=gzip ent= 10 btc_title= 6 newest=0.9d bozo=F
Bitcoin Magazine  https://bitcoinmagazine.com/rss             st=200 ce=gzip ent= 10 btc_title= 6 newest=0.9d bozo=F (301→/feed)
Bitcoin Magazine  https://bitcoinmagazine.com/feed.xml        st=404 ent=0
Bitcoin Magazine  https://bitcoinmagazine.com/.rss            st=404 ent=0
Bitcoin Magazine  https://bitcoinmagazine.com/.rss/full       st=200 ent=0 bozo=T (301→文章頁，text/html)
Blockworks        https://blockworks.com/feed/                st=200 ce=gzip ent= 50 btc_title= 2 newest=325.1d bozo=F
Blockworks        https://blockworks.co/feed/                 st=200 ce=gzip ent= 50 btc_title= 2 newest=325.1d (308→.com)
CoinDesk          https://www.coindesk.com/arc/outboundfeeds/rss   st=200 ent=25 btc_title=10 newest=0.0d
CoinDesk          …/rss/（有尾斜線）                          st=200 ent=25 btc_title=10 newest=0.0d (308→無斜線)
CoinTelegraph     https://cointelegraph.com/rss               st=200 ent= 30 btc_title=  3 newest=0.1d
CoinTelegraph BTC tag  https://cointelegraph.com/rss/tag/bitcoin  st=200 ent=30 btc_title=28 newest=0.9d
The Block         https://www.theblock.co/rss.xml             st=200 ent= 20 btc_title=10 newest=0.0d
Decrypt           https://decrypt.co/feed                     st=200 ent= 35 btc_title=  8 newest=0.1d
Bitcoin.com News  https://news.bitcoin.com/feed/              st=200 ent= 10 btc_title=  6 newest=0.0d
Bitcoinist        https://bitcoinist.com/feed/                st=200 ent=  8 btc_title=  4 newest=0.2d
CryptoSlate       https://cryptoslate.com/feed/               st=200 ent= 10 btc_title=  3 newest=0.1d
Bitcoin Optech    https://bitcoinops.org/feed.xml             st=200 ent= 10 btc_title= 10 newest=1.7d
Google News BTC   （現有）                                     st=200 ent= 97 btc_title= 97 newest=0.0d
```

首頁 feed discovery（證明 `/feed` 係官方宣告，唔係我估）：
```
DISCOVER https://bitcoinmagazine.com/ 200
   link: <link rel="alternate" type="application/rss+xml" title="Bitcoin Magazine &raquo; Feed"
         href="https://bitcoinmagazine.com/feed" />
```

Bitcoin Magazine `/feed` 內容樣本（全部 2026-11-27，真係新）：
```
entries = 10 | feed title = Bitcoin Magazine
   - Binance Fully Lifts Withdrawal Suspension a Month After $6.3 Billion Hack | Fri, 27 Nov 2026 18:00:00 +0000
   - Russia’s VTB Opens Bitcoin Trading as Central Bank Finalizes Crypto Test | Fri, 27 Nov 2026 17:06:12 +0000
```

### 5.3 Blockworks 僵屍 feed（重要發現）

```
$ python probe_i.py
blockworks.com status = 200 bytes = 420754
首頁見到嘅 ISO 日期數量 = 6 | 最新 5 個 = ['2026-10-28','2026-10-29','2026-10-30','2026-11-02','2026-11-03']
首頁最新日期 = 2026-11-03 | 距今日 = 25 天
  https://blockworks.com/rss       st=200 ct=text/xml ent=50 bozo=False
  https://blockworks.com/rss.xml   st=404
  https://blockworks.com/feed.xml  st=404
  https://blockworks.com/api/rss   st=404
```

配合 `probe_e.py` E4：
```
entries = 50 | 有日期 = 50
  最新: 2026-01-07T14:00:00+00:00 (325 天前)
  最舊: 2025-12-02T15:01:15+00:00 (361 天前)
  中位: 2025-12-16T17:00:00+00:00
  最近 30 日內文章數 = 0
  feed 自身 updated/channel: 2026-11-28T16:07:15.848Z   ← channel updated 係「現在」，但文章日期係一年前
```

**結論**：Blockworks feed **最新內容停留喺 2026-01-07（325 日）**，而網站首頁見到 2026-11-03 嘅內容（首頁可能 JS render，只抽到 6 個日期，所以「網站仍更新」係**弱證據**）。`channel <updated>` 寫住「現在」係誤導 —— 好多 aggregator 會用呢個判斷 feed 健康，得個假嘅。

→ **唔建議依賴 Blockworks 做「最新新聞」來源**。如果保留，必須加 freshness filter（例如 `max_age_days=7`）。呢個發現同時帶出一個 PRD 必要條件：**每個來源要有「最新一篇幾日前」嘅健康檢查**，唔可以只睇 HTTP 200 / entries > 0。

### 5.4 建議清單（明確 add / keep / replace / drop）

| 決定 | 來源 | URL | 實測數字 | 理由 |
|------|------|-----|----------|------|
| **替換** | Bitcoin Magazine | `/.rss/full` → **`https://bitcoinmagazine.com/feed`** | 200, gzip, 10 entries, 6/10 標題有 BTC, 最新 0.9d, 首頁 `<link rel=alternate>` 宣告 | 舊路徑 301 去文章頁，已死；新路徑係官方 feed |
| **保留（改 URL）** | CoinDesk | `…/rss/` → **`…/rss`**（無尾斜線） | 200, gzip, 25 entries, 10/25 標題有 BTC, 最新 0.0d | 只係少一次 308，慳一個 round-trip；本身內容好 |
| **替換** | CoinTelegraph | `/rss` → **`https://cointelegraph.com/rss/tag/bitcoin`** | tag feed: 30 entries, **28/30** 標題有 BTC, 最新 0.9d（主 feed 只 3/30） | BTC 密度高 9 倍，大幅減少過濾負擔同雜訊。可考慮兩者都收（tag feed + 主 feed） |
| **保留** | The Block | `https://www.theblock.co/rss.xml` | 200, gzip, 20 entries, 10/20 BTC, 最新 0.0d | 健康，密度好 |
| **保留** | Decrypt | `https://decrypt.co/feed` | 200, gzip, 35 entries, 8/35 BTC, 最新 0.1d | 健康，但密度一般（要靠過濾） |
| **降級／觀察** | Blockworks | `https://blockworks.com/feed/` | 200, gzip, 50 entries, **最新 325 日前**, 最近 30 日 0 篇 | 僵屍 feed。建議 drop，或者保留 + `max_age_days` 過濾 + 健康警告 |
| **保留（有條件）** | Google News | 現有 query | 97 entries, 97/97 標題有 BTC, 最新 0.0d | 覆蓋廣但**摘要同連結冇用**（見 F 節），要當「標題聚合器」用 |
| **保留（有條件）** | Google News ZH | 現有 query | 100 entries, 92/100 標題有 BTC | 8 篇完全無 BTC（USDC/ETH）證明 `btc_focused` 全收有漏 |
| **新增** | CoinTelegraph BTC tag | 同上 | 見上 | 見上 |
| **新增** | Bitcoin.com News | `https://news.bitcoin.com/feed/` | 200, gzip, 10 entries, 6/10 BTC, 最新 0.0d | 免費、無 key、更新快、BTC 密度合理 |
| **新增（可選）** | Bitcoin Optech | `https://bitcoinops.org/feed.xml` | 200, gzip, 10 entries, **10/10 BTC**, 最新 1.7d | 純 BTC 技術向、低頻、高質；適合 `btc_focused=True`，但唔會產生「價格新聞」 |
| **不建議** | Bitcoinist | `https://bitcoinist.com/feed/` | 200, 8 entries, 4/8 BTC, 最新 0.2d | 量少、BTC 密度一半，加咗冇明顯增益 |
| **不建議** | CryptoSlate | `https://cryptoslate.com/feed/` | 200, 10 entries, **3/10** BTC | 密度太低，只會加雜訊 |
| **不建議** | Bitcoin Magazine `/rss` | | 301 → `/feed`（同樣 10 篇） | 用 canonical `/feed` 就好，唔需要多一跳 |
| **不建議** | Blockworks `.co` | | 308 → `.com` | 直接寫 `.com` |

**建議最終組合（8 → 9 個）**：
CoinDesk（無斜線）/ CoinTelegraph BTC tag / Bitcoin Magazine `/feed` / The Block / Decrypt / Google News EN / Google News ZH / Bitcoin.com News /（可選）Bitcoin Optech。
Blockworks **移出**或降級到最後 + freshness filter。

全部免費、唔需要 API key。冇一個候選需要 key。

---

## 6. E. Library / 依賴建議

（以下版本數字全部即時由 PyPI 抓）

### 6.1 `brotli` vs `brotlicffi`

| | `brotli` | `brotlicffi` |
|---|---|---|
| 最新版 | **1.2.1**（2026-10-22） | **1.2.1.0**（2026-10-22） |
| 實作 | Google 官方 C 擴充 | CFFI binding（亦可 import 做 `brotli`） |
| Author / repo | The Brotli Authors / `github.com/google/brotli` | Cory Benfield / `github.com/python-hyper/brotlicffi` |
| 我哋環境實測 | `pip install --target ./brotlitest brotli` 成功，裝到 `_brotli.cpython-314-x86_64-linux-gnu.so` | 未裝（[unverified]） |

**官方立場**（brotlicffi PyPI 頁原文）："We recommend installing the C bindings on CPython and the CFFI bindings everywhere else (PyPy, etc)"。

**建議**：
- 我哋係 **CPython 3.14 on Linux x86_64** → 用 **`brotli`**。
- **要 pin**：`brotli>=1.2.1,<2`。理由：native extension，CPython 3.14 嘅 wheel 要存在（我實測 1.2.1 有，裝到 .so）；pin minor 以免將來 ABI 變。
- **但首選其實係「唔裝」**：直接由 `HEADERS` 移除 `br`。理由：(a) 零 dependency、零 deployment 風險（CONTEXT §10 未確認部署係 host 定 Docker container，Docker/ARM 要另驗 wheel）；(b) feedparser 自己都只宣告 gzip, deflate（`http.py:111`）；(c) 頻寬差異對 8 個 RSS 冇意義（總量 < 1 MB）。**裝 brotli 只係「保住壓縮率」嘅次要優化。**
- 如果最終決定兩個都做（移除 br 之外又裝 brotli）→ 冇壞處，但屬 out of scope（新 dependency 要 Toby 批）。

### 6.2 `httpx` 值唔值得換？

- 最新 **0.29.0**，Python **>=3.10**（我哋 3.14 OK）；optional extras `brotli` / `brotlicffi` / `zstandard` / `h2`。
- 好處：自動 brotli（裝 extra 之後）、`Client` 連線池、HTTP/2、timeout 語意清楚、`response.raise_for_status()`。
- 代價：**要重寫所有網絡層 + 全部 test 嘅 mock 方式**（而家 `tests/test_fetch_btc_news.py` 全部 `monkeypatch.setattr(m.requests, "get", …)`，共 15+ 處），要重寫 `conftest.response()`。呢個係整個 repo 最大嘅 churn。
- **建議：唔換。** 呢個 project 嘅目標係「測試開發流程」，唔係技術升級；換 client 會令 PR 充滿同 bug 無關嘅 diff，而且 `requests` 完全做得到要做嘅事（我實測 redirect、gzip、timeout、retry 全部 work）。如果將來要 async 並行抓 8 個 feed（慳 ~3 秒），到時再評估。**列為 out of scope，唔好入第一階段 PRD。**

### 6.3 `feedparser` 6.x 同 redirect 處理

- 版本 6.0.14（已裝）。**redirect 唔係 feedparser 做**：我哋 `feedparser.parse(r.content)` 只交 bytes，redirect 由 `requests` 跟（實測 CoinDesk 308、Blockworks 308、Bitcoin Magazine 301 全部跟到，`r.history` 有記錄）。
- 如果將來有人改返 `feedparser.parse(url)`（CONTEXT §5 明文禁止），feedparser 會自己處理 301/302（`http.py:54-68` 有 `http_error_301/302/303/307`）**但只宣告 `gzip, deflate`（`http.py:111`），亦只有 gzip/deflate 解碼分支（`:179-194`）** → 唔會收到 br，反而避開咗呢個 bug。呢點值得寫入 PRD：**「自訂瀏覽器 header」係呢個 bug 嘅唯一誘因**。
- 6.x 冇需要升級；**唔好**用 `feedparser.parse(url)` 做 fallback。
- 建議加嘅不是 library，而是 **`feed.bozo` 判斷 + `bozo_exception` logging**。

### 6.4 retry：`tenacity` 定自己寫？

- `tenacity` 最新 **9.2.1**，Python >=3.10，Apache-2.0，月下載 4.3 億。
- 我哋嘅需求：2 次 retry、429 要等、403 唔等、最後一次唔等 —— 大約 12 行 code，已有 test 鎖住行為（而且 5 條 xfail 有 1 條就係 retry 邏輯）。
- **建議：自己寫。** 加 `tenacity` 要重寫 `test_429_backs_off_then_gives_up`、`test_timeout_retries_then_empty`、`test_no_sleep_after_final_429` 三條 test，換來嘅只係少 8 行 code。**唔值。** 而且 tenacity 嘅 decorator 會令「403 直接放棄」呢種 per-status 分支更難寫。

### 6.5 依賴建議總表

| 項目 | 建議 | 要唔要新 dependency |
|---|---|---|
| brotli 解碼 | **移除 `br` from header**（首選）；或 `brotli>=1.2.1,<2`（次選，要 pin） | 首選：**唔要**；次選：要 |
| HTTP client | 保留 `requests` | 唔要 |
| RSS parser | 保留 `feedparser` 6.0.14 | 唔要 |
| retry | 自己寫（修 P5） | 唔要 |
| （新增建議）logging | 用 stdlib `logging` 取代 `print(..., file=sys.stderr)` | 唔要 |

> 註：全部只係建議，我**冇改** `requirements.txt`（內容仍然係原本 41 bytes）。

---

## 7. F. 風險同未解問題（PRD 必須處理）

### F1. Google News 壟斷輸出（實測 100%）

```
$ python probe_e.py  E1（現況）
總數 = 10
來源分佈 = Counter({'Google News': 9, 'Google News ZH': 1})
E2（修好 br 之後）
Top10 來源 = Counter({'Google News': 7, 'CoinTelegraph': 2, 'CoinDesk': 1})
```

**風險**：`fetch_news` 純按 `published` 倒序（`:208`）。Google News 嘅 `published` 係「Google 索引時間」，幾乎永遠最新（實測 `newest=0.0d`，同一分鐘可以有兩條），所以**任何原創媒體都會被排到後面**。Top 10 有 7–9 條係聚合器二手轉載。
**PRD 要決定**：要唔要 per-source cap（例如每個來源最多 3 篇）？要唔要 `btc_focused` 來源降權？

### F2. Google News 嘅 `summary` 冇資訊（實測 90–93% 就係標題）

```
$ python probe_h.py  H4
title  : Bitcoin Price Falls as $183 Million in Liquidations Hit Ahead of $6.8 Billion Op
cleaned: Bitcoin Price Falls as $183 Million in Liquidations Hit Ahead of $6.8 Billion Options Expiry  Benzin
summary 同 title 有幾相似 = title 佔 summary 92%
```

原始 summary 係 `<a href="https://news.google.com/rss/articles/CBMi…">標題</a>&nbsp;&nbsp;來源`（`probe_f.py` 樣本）。即係 **`format_full` 嘅 `📝` 行對 Google News 文章完全係標題重複**，仲會夾住 `&nbsp;` → `_clean_summary` 只 strip HTML tag，`&nbsp;` 冇 unescape（實測 cleaned 仍然有兩個空格 + "Benzin"）。用戶睇到嘅係「標題 + 標題」。
**PRD 要決定**：Google News 文章要唔要抑制 `📝` 行？要唔要用 `entry.source.title` 顯示「原刊」？

### F3. Google News 連結去唔到原文（實測去 consent 頁）

```
$ python probe_f.py
status = 200 | final = https://consent.google.com/m?continue=https://news.google.com/rss/articles/CBMi…
history = 1 | final content-type = text/html; charset=utf-8
```
全部 97 條 link 都係 `news.google.com`（`Counter({'news.google.com': 97})`）。
**風險**：用戶㩒 `🔗` 會見到 Google consent 畫面，唔係文章。呢個係 **`🔗` 欄位功能上失效**。
**PRD 要決定**：要唔要 decode Google News 嘅 `CBMi…` base64 拎返原 URL？定係接受（並在訊息加註）？呢個要實測先確認 decode 方法可靠（我**未驗** [unverified]）。

### F4. 標題被截斷（部分證實，但同 orchestrator 描述唔完全一致）

```
$ python probe_h.py  H3
Google News:    entries=97  標題被截斷=3  含'...'=4   標題無BTC=0
Google News ZH: entries=100 標題被截斷=0  含'...'=0   標題無BTC=8
```
實測 **3/97（3.1%）** 標題喺 `" - Publisher"` 前面被截斷（例：`U.S. spot Bitcoin ETFs see record $5.78B outflo... - Pluang`）。
**我複現唔到「Top 5 全部截斷」** —— 16:07 UTC 嗰次 Top 10 冇一條以 `...` 結尾。截斷率隨時段/query 變，唔可以當常數。**[部分 unverified]**
**PRD 要處理**：截斷嘅標題唔可以當 canonical title 用（會影響去重，因為同一篇文章嘅 GN 標題可能截斷、原站唔截斷）。

### F5. `btc_focused=True` 全收 = 收咗非 BTC 新聞（實測 8/100）

Google News ZH 100 條之中 92 條標題有 BTC，8 條冇 —— 例如：
```
鉅亨買幣速報 - USDC(USDC)24小時成交量超過17.41億美元，BETA(BETA)24小時漲幅達64% - TradingView
麗盈聊幣：11.27比特幣（BTC）和以太坊（ETH）最新行情分析 - 鉅亨網
```
呢個直接撞 CONTEXT §10「非 BTC 幣圈新聞應唔應該收錄」—— **Toby 未答之前唔可以改過濾規則**。

### F6. 日期：實測冇缺失，但有兩個潛在陷阱

```
$ python probe_e.py  E3
CoinDesk          entries= 25 無 published_parsed=0 有 updated_parsed=25
CoinTelegraph     entries= 30 無 published_parsed=0 有 updated_parsed=30
The Block         entries= 20 無 published_parsed=0 有 updated_parsed=20
Decrypt           entries= 35 無 published_parsed=0 有 updated_parsed=35
Blockworks        entries= 50 無 published_parsed=0 有 updated_parsed=50
Google News       entries= 97 無 published_parsed=0 有 updated_parsed=97
Google News ZH    entries=100 無 published_parsed=0 有 updated_parsed=100
```
→ 現有 8 個來源**冇一篇缺日期**，所以「缺日期用 now」係**潛在**問題（`:113`），唔係現在嘅問題。但：
- 所有 feed 都同時有 `updated_parsed`，`parse_published_time` **只睇 published**（`:109`），如果將來某來源只有 `updated` 就會靜靜用「現在」→ 排最前。建議 fallback 次序：published → updated → 標記為 unknown（而唔係 now）。
- Google News 嘅時間係索引時間，同一分鐘可以有 2 條（實測 Top 1/2 都係 `16:07`），唔代表真實發佈時間。

### F7. 去重：link 去重對 Google News 完全冇用（實測 0 跨來源重複 link）

```
$ python probe_f.py
全部 entries（未過濾）=  357
按 link 去重後 = 357          ← 一個都冇合併
按 title[:60] 去重後 = 347     ← 合併咗 10
按完整 title 去重後 = 353      ← 合併咗 4
跨來源重複 link 數 = 0
```
原因：Google News 用自己嘅 `news.google.com/rss/articles/CBMi…` link，同原站 link 永遠唔同。
**結論**：CONTEXT §6 建議「改用 link 去重」**唔夠**，要 `link` **或** 正規化標題（去 ` - Publisher` 尾綴）雙 key。而且 4 條「完全相同標題」全部都係**同一個來源（Google News）內部**重複（`H2`），證明同一來源內部都有重複 entry。
**PRD 要寫死**：dedupe key 嘅定義，同埋「同一篇文章出現在 GN 同原站」嘅期望行為（合併？保留兩條？）。

### F8. 時區（實測 host = UTC）

```
$ cat /etc/timezone → Etc/UTC
$ echo "TZ env=[$TZ]" → TZ env=[]
```
`format_full` / `format_brief` 用 `datetime.now()`（`:233`, `:256`）→ 訊息標頭顯示 **UTC**，香港用戶會覺得「時間唔對」。而文章嘅 `time_ago` 用 UTC aware（`:117`），相對時間係啱嘅。
**PRD 要寫死**：用 `ZoneInfo("Asia/Hong_Kong")` 定係 `TZ` 環境變數？呢個要 Toby 答（cron 對齊香港時間）。

### F9. 僵屍 feed（Blockworks 325 日）

見 5.3。**PRD 要加**：每個來源要計「最新一篇 age」，超過 N 日就 (a) 唔收錄、(b) 出 warning。唔可以只靠 HTTP 200。

### F10. 靜靜失敗

`fetch_btc_news.py:178-182` 將「解析失敗」同「冇 BTC 新聞」歸為同一句 log；`:150-155` 只檢查 HTTP status 同 byte 長度（`< 200`），壓縮垃圾 7 KB 過關。**現時 4/8 來源死咗都冇任何 alert。**
**PRD 要寫死**：來源層要分三態 —— `ok` / `parse_error` / `no_match`，而且 `parse_error` 要令 exit code 或者 stderr 有明確訊號（例如全部來源 parse_error 時 exit 1）。

### F11. 全域 `cache_title_set` 跨 call 保留（實測）

```
$ python probe_c2.py
call 1 -> 1 篇
call 2（同一 feed，同一 process）-> 0 篇
cache size = 1
cache 內容 = {'bitcoin a'}

同一標題由兩個來源出現：
source A -> 1
source B（header 一樣嘅文章）-> 0
=> fetch_news 嘅第二次去重永遠唔會有嘢做（因為 fetch_feed 已經刪咗）
```
→ **同一 process 跑第二次 `fetch_news()` 會回空**。今日 cron 每次起新 process 所以唔中，但任何「一個 process 跑多次」（test、future scheduler、retry whole run）都會靜靜出 0 篇。呢個亦令 `fetch_news` 嘅第二次去重（`:201-206`）變成死 code。
**PRD 要寫死**：去重狀態唔可以係 module-level global；要大得做參數或 instance 狀態。

### F12. 429 真實發生

`probe_e.py` E1 跑嗰陣 Google News 真係回 429（`⏳ Google News: Rate limit，等 5s 後重試`）。配合 P5 嘅 `sleep(15)`，cron 有機會因為一個來源慢 15 秒。多個來源同時 429 就會累加。

### F13. 未解／需要 Toby 答（唔可以喺 PRD 假設）

- Hermes cron 幾點跑、用邊個 profile（CONTEXT §10）。
- 部署係 host skills 定 Docker container（影響 `~/.hermes/config` 路徑同 brotli wheel）。
- 非 BTC 幣圈新聞收唔收（影響 P2 全部修法）。
- Google News 仲要唔要？如果佢佔 70–100% 輸出但摘要/連結都冇用，係唔係應該降權或只留標題？（產品決定）
- Telegram 訊息格式唔可以變（CONTEXT §2），但 F2 想抑制 `📝` 行 → 直接衝突，要 Toby 裁決。

---

## 8. 我未做到嘅嘢（誠實清單）

| 項目 | 狀態 | 原因 |
|------|------|------|
| Google News `CBMi…` base64 decode 拎原 URL | **[unverified]** | 只知連結會去 consent 頁；decode 方法未實測，唔敢寫落 PRD 當事實 |
| Blockworks 網站係唔係仍然每日更新 | **弱證據** | 首頁只抽到 6 個 ISO 日期（可能 JS render），`最新 2026-11-03`。feed 最新 2026-01-07 係強證據，但「網站仍更新」係弱 |
| Production container 有冇 brotli | **未驗** | 唔准讀 secrets／唔准掂部署；只驗咗 studio-orchestrator venv（冇 brotli）同 scratch target install（裝到） |
| 多日更新頻率 | **未做** | 30 分鐘內只做單次快照；「最新一篇幾日前」係單點量度 |
| `httpx` 實際行為 | **未測** | 唔想為研究裝新 dependency 落環境 |
| brotlicffi 喺 Python 3.14 嘅 wheel | **未驗** | 只確認 brotli 1.2.1 有 3.14 wheel（實裝到 .so） |
| CoinDesk/CoinTelegraph 429 行為、長期封 IP 風險 | **未驗** | 只跑咗幾次 |
| 「Top 5 全部標題截斷」 | **複現唔到** | 實測 3/97；可能係唔同時段 |
| cron 設定 / 有冇重複 run | **未查** | 唔准 `ps`；`HISTFILE`／cron 屬其他 profile，冇掂 |

---

## 9. 附錄：如何重跑

```bash
VENV=/home/hermes/.hermes/profiles/studio-orchestrator/cache/venvs/btc-news-fetcher/bin/python
SCRATCH=/home/hermes/.hermes/profiles/researcher/cache/scratch/btcprobe

# 基線
cd /srv/projects/btc-news-fetcher && PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src:tests $VENV -m pytest tests -q -p no:cacheprovider

# A / B：8 個來源 × 3 header 組合
cd $SCRATCH && HOME=$SCRATCH/fakehome $VENV probe_a.py

# C：5 條 xfail 重現（mock，唔連網）
cd $SCRATCH && $VENV probe_c.py && $VENV probe_c2.py

# D：18 個候選 feed
cd $SCRATCH && $VENV probe_d.py

# E/F/H：真跑 + 質素量度
cd $SCRATCH && HOME=$SCRATCH/fakehome $VENV probe_e.py
cd $SCRATCH && HOME=$SCRATCH/fakehome $VENV probe_f.py
cd $SCRATCH && HOME=$SCRATCH/fakehome $VENV probe_h.py

# G：模擬裝 brotli（用 --target，唔郁 venv）
cd $SCRATCH && $VENV -m pip install --quiet --target ./brotlitest brotli
cd $SCRATCH && PYTHONPATH=./brotlitest HOME=$SCRATCH/fakehome $VENV probe_g.py
```

原始數據：`$SCRATCH/probe_a.json`、`probe_d.json`、`probe_e.json`、`probe_f.json`。

---

## 10. 一句總結俾 PRD 作者

**最大風險唔係「有 4 個來源死」，而係「4 個來源死咗，程式仍然 exit 0、log 寫『無符合 BTC 條件』、Telegram 照樣出 10 條全部來自 Google News」。** 修 brotli 只係 1 行；修「靜靜失敗」同「來源健康度」才係呢個 project 真正要交付嘅嘢。
