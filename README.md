> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Market Radar · dsh-market-radar

Track gold, A-shares, Hong Kong stocks, US stocks and CNY exchange rates right inside the DeepSeek Harness desktop app. Pin up to 3 watchlist symbols to the bottom ticker bar; open the dashboard to see multi-period charts, the gold onshore/offshore spread, position P&L, market events and economic data, and to configure desktop pop-up alerts — or let the AI in a DSH conversation query live quotes directly through read-only tools.

[English](#english) · [Plugin directory](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/blob/main/data/plugins/alwayXXX__dsh-market-radar.yml) · [npm](https://www.npmjs.com/package/dsh-market-radar) · [GitHub Releases](https://github.com/alwayXXX/dsh-market-radar/releases)

## Feature overview

- **Five-market watchlist and gold premium/discount**: Supports gold (`XAU`, `AU9999`), A-shares, Hong Kong stocks (individual stocks plus HSI / Hang Seng Tech / HSCEI), US stocks and CNY exchange rates (`USDCNH`, `USDCNY`); the gold detail page automatically converts London gold into a CNY-per-gram price using the `USD/CNH` rate and shows the real-time onshore/offshore spread for Shanghai gold.
- **Multi-period charts, relative-strength comparison and sparklines**: Charts from 1 day through Max (with mouse hover, arrow-key readout, and an overlay that normalizes a benchmark to `0%` for relative-strength comparison plus excess `Δ%`); US stock daily bars come primarily from Yahoo Finance and fall back automatically to Tencent Finance forward-adjusted daily bars when unavailable; list sparklines with zero extra network requests can be enabled in settings.
- **Multi-currency position summary and privacy shield**: Set a cost basis and optional quantity on any watchlist item to compute per-symbol return and unrealized P&L, and get a "multi-currency position overview" at the top of the list that converts automatically using live `USD/CNH` and `HKD/CNY` (switchable between `CNY`/`USD`); also includes a "bottom-bar anti-peek minimal mode" and a "hide position amounts and P&L" toggle.
- **Advanced alerts and AI collaboration**: Price alerts, change-direction alerts, **Shanghai gold onshore/offshore spread (± CNY/gram)** alerts, and **one-shot alerts that disable themselves after firing**, plus system desktop notifications; registers the read-only tool `market_radar_query` with the DSH Agent so quotes can be queried inside a conversation, or lets you manually write a quote snapshot into the conversation draft.

## Installation

Host requirements: **DSH `>=0.2.1-rc.1 <0.4.0-0`**, **Node.js `>=24.9.0`**.

- **Desktop install**: Search and install directly from the DSH "Plugins" page, or download the `.tgz` matching your current host from [GitHub Releases](https://github.com/alwayXXX/dsh-market-radar/releases) and use local install on the "Plugins" page.
- **CLI install**: Fully quit DSH first (including the tray), replace the install directory in the example below with your actual path, run it, then reopen DSH:

```powershell
& '你的安装目录\resources\runtime\cli\bin\dsh.cmd' plugin --profile desktop add 'dsh-market-radar'
```

When installing a local package, replace `dsh-market-radar` with the absolute path to the `.tgz` file; to pin a version, write `dsh-market-radar@版本号`.

## Usage guide

1. **Manage your watchlist and custom groups**
   Click the bottom ticker bar (or the back entry point in the top-right corner) to open the dashboard, click `+` to add a symbol, and click the pin icon to pin it to the bottom bar; click "Groups" in the toolbar to create, switch or delete custom groups (the `···` menu at the end of each row lets you reorder, move into a group, set an alert or remove). In "Settings" you can enable "low-frequency auto-rotation in the bottom bar" as needed (pauses on hover, and also applies in anti-peek mode).
   - **Gold**: `XAU` (USD/oz), `AU9999` (CNY/gram).
   - **A-shares**: Enter a 6-digit code to search exchange candidates, or type a prefixed code directly (e.g. `sh600519`, `sz000001`, `sh000001`).
   - **Hong Kong stocks**: 5-digit numeric codes (e.g. `00700` or `700`) as well as the Hang Seng Index `HSI`, Hang Seng Tech `HSTECH` and HSCEI `HSCEI`.
   - **US stocks**: Individual stocks and ETFs (e.g. `AAPL`, `VOO`), dotted share classes (e.g. `BRK.B`) and major indices (`.INX`, `.DJI`, `.IXIC`, `.NDX`).
   - **FX and macro**: `USDCNH` (USD/offshore CNY), `USDCNY` (USD/onshore CNY), `DXY` (US dollar index) and `US10Y` (10-year Treasury yield).

2. **Price charts, time zones and the gold spread**
   - **US stocks, FX and macro**: US stocks support New York time, along with `DXY`/`US10Y` (Yahoo Finance 5-minute intraday and multi-period history, with a Sina Finance quote fallback for `DXY`).
   - **Relative-strength overlay**: Above the chart on the detail page you can pick a benchmark index (SSE Composite, Hang Seng Index, S&P 500, international gold, US dollar index) or any watchlist symbol for a two-line strength comparison normalized to `0%` at the start point, with real-time excess change calculated (`Δ%`; cross-time-zone comparisons are automatically limited to 5-day-or-longer daily/long-period data).
   - **Enable list sparklines**: Turn on "show sparklines in list" in "Settings" and they render only from already-cached or already-collected intraday points, triggering no extra network requests.
   - **Gold onshore/offshore spread**: Opening the `XAU` or `AU9999` detail automatically shows the onshore/offshore spread converted at the offshore CNY rate.

3. **Multi-currency position summary and anti-peek settings**
   Expand "Position cost and P&L" in a symbol's detail to enter a cost basis (quantity optional); a collapsible "Position overview (`CNY` / `USD`)" then appears at the top of the watchlist, converting each market's total value, cumulative/daily unrealized P&L and position weight in real time using Sina Finance reference rates (no trade records are ever stored). In "Settings" you can turn on at any time:
   - **Bottom-bar anti-peek minimal mode**: The bottom bar shows only shortened codes and grayscale numbers, hiding Chinese names and the red/green up/down colors;
   - **Hide position amounts and P&L**: Masks cost and P&L consistently across the list, detail page and AI snapshots.

4. **Market events and economic data**
   - A-share details show recent releases from the National Bureau of Statistics; US stock and gold details show Federal Reserve announcements and the next scheduled US CPI release time; Hong Kong stock details let you switch between the two.
   - At the bottom of the watchlist dashboard you can expand "Economic data" to view **China manufacturing PMI**, **China CPI YoY**, US nonfarm payrolls monthly change and US CPI YoY, with optional on-demand interpretation generated by the DSH model.

5. **Advanced alerts, desktop notifications and shortcuts**
   Supports "price above/below", "daily gain/loss/absolute change reaches", and a "**Shanghai gold onshore/offshore spread (± CNY/gram)**" alert for `XAU`/`AU9999`, all with an optional "**one-shot alert**" checkbox (fires once, then disables itself and is persisted to disk so it won't bother you again). With "system desktop notification alerts" enabled in "Alerts" or "Settings" and authorized by the OS, newly triggered alerts also pop a desktop notification. When DSH has focus, press **Ctrl+Shift+F9** (Windows) or **Command+Shift+F9** (macOS) to hide the UI and force-mute all alerts.

6. **AI research workbench and conversation tools (`market_radar_query` 2.0)**
   If plugin tools are enabled for the current conversation, the AI in DSH can call the read-only tool `market_radar_query` to look up watchlist quotes (`watchlist`), a single symbol's quote and chart (`quote`), official events and China/US indicators (`events`), or use `briefing` to assemble a "pre-market briefing / post-market review" context in one call (including multi-symbol period strength, multi-currency position summary, macro events and data-source diagnostics, strictly protected by the "hide position amounts and P&L" masking); inside the dashboard you can also click "Prepare key watchlist snapshot", "Pre-market briefing" or "Post-market review" to preview them and drop them into the conversation draft. Legacy (`v1`) local configs are losslessly auto-upgraded to `v2` on `0.3.0` startup, with a `.v1-backup` backup retained.

## Data sources and mechanisms

| Purpose | Source |
| --- | --- |
| A 股、港股、美股报价与分时；A 股/港股日线；美股日线备用源；在岸人民币备用日线 | 腾讯财经（`qt.gtimg.cn`、`web.ifzq.gtimg.cn`） |
| 黄金与汇率报价、`XAU` 分时和日线、外汇日线、`DXY` 备用报价 | 新浪财经（`hq.sinajs.cn`、`stock2.finance.sina.com.cn`、`vip.stock.finance.sina.com.cn`） |
| 美股五日及日线主源、`DXY` / `US10Y` 报价与走势 | Yahoo Finance（`query1.finance.yahoo.com`） |
| `Au99.99` 日线 | 上海黄金交易所（`www.sge.com.cn`） |
| A 股市场事件与**中国制造业 PMI / CPI** | 国家统计局数据发布 RSS（`www.stats.gov.cn`） |
| 美股及黄金市场事件 | 美联储（`www.federalreserve.gov`）、美国劳工统计局（`www.bls.gov`）、纽约联储（`www.newyorkfed.org`） |
| 美国经济数据 | 美国劳工统计局公开 API（`api.bls.gov`，受限时自动回退圣路易斯联储 `fred.stlouisfed.org` 官方镜像） |

- **刷新与时段**：看板打开或有提醒规则启用时通常每 15 秒刷新一次，其余时间每 60 秒刷新一次；过期报价不触发提醒。内置 A 股（2026）、港股（2026–2027 含半日市）与美股（2026–2027 含 13:00 ET 提前收市）官方节假日日历（直接标注「节假日休市」或「半日提前休市」，未收录年份自动回退周历），支持 A 股/港股/美股报价主源异常时自动切至新浪财经备用源，并在「设置 -> 连接与数据源诊断」中展示切源与故障状态。
- **本地与隐私**：行情与宏观数据由本机 DSH 宿主直连官方/公开接口，无需 API Key。自选、持仓与提醒保存在本机当前 profile；AI 解读与只读工具仅在用户主动触发或对话调用时传输行情上下文。

## 卸载与免责声明

在 DSH「插件」页直接卸载，或退出桌面端后用 CLI 执行 `plugin --profile desktop remove 'dsh-market-radar'`（建议先在「设置」导出 JSON 备份）。

本插件仅供个人查看行情与公开信息参考，不构成投资建议、交易建议或收益承诺。第三方行情、折溢价估算与 AI 判断可能存在延迟、误差或中断，请以交易所及相关官方机构为准并自行承担投资风险。

[问题反馈](https://github.com/alwayXXX/dsh-market-radar/issues) · [MIT 许可证](https://github.com/alwayXXX/dsh-market-radar/blob/main/LICENSE)

## English

DSH Market Radar brings gold, China A-share, Hong Kong stock, US stock, and RMB FX quotes to the DeepSeek Harness desktop app.

### Key Capabilities
- **Multi-market watchlist & Macro anchors**: Track gold (`XAU`, `AU9999`), China A-shares (`sh`/`sz`/`bj`), HK stocks and indices (`00700`, `HSI`, `HSTECH`, `HSCEI`), US equities/ETFs/indices (`AAPL`, `VOO`, `BRK.B`, `.INX`, `.DJI`, `.IXIC`, `.NDX`), RMB FX (`USDCNH`, `USDCNY`), and global macro anchors (`DXY` US Dollar Index, `US10Y` 10Y US Treasury Yield). Gold details show live domestic/international spread (`Au99.99` vs `XAU` converted via `USD/CNH`).
- **Resilient charts, benchmark overlay & sparklines**: View 1D–Max charts, overlay a `0%`-indexed benchmark curve (`Δ%` excess return across shared timeframes), toggle zero-request watchlist sparklines, inspect official exchange holiday/half-day statuses and auto-failover source diagnostics in Settings, and fall back seamlessly across Tencent/Sina/Yahoo sources.
- **Holdings, portfolio FX summary & alerts**: Enter cost basis and shares per instrument, view multi-currency **Portfolio Overview** converted via live `USD/CNH` and `HKD/CNY` (`CNY`/`USD`), toggle **Hide holdings** or **Minimal bottom bar**, and configure one-shot or gold domestic/international spread (`±CNY/g`) threshold alerts alongside desktop notifications (`Ctrl/Cmd+Shift+F9` hides and mutes).
- **DSH AI Research Workbench**: Exposes a read-only `market_radar_query` agent tool supporting `watchlist`, `quote`, `events`, and comprehensive `briefing` mode (with interval performance comparison, portfolio weighting strictly redacted under `hideHoldings`, CN/US macro indicators, and source health diagnostics), plus custom watchlist groups, optional bottom-bar low-frequency carousel, and lossless `v1 → v2` config migration with `.v1-backup`.

### Install, Data & Disclaimer
- Requires DSH `>=0.2.1-rc.1 <0.4.0-0` and Node.js `>=24.9.0`. Install from the DSH Plugins page, [GitHub Releases](https://github.com/alwayXXX/dsh-market-radar/releases), or CLI.
- All data is fetched directly from Tencent Finance, Sina Finance, Yahoo Finance, Shanghai Gold Exchange, NBS, Federal Reserve, BLS, and NY Fed without API keys; configs stay local per DSH profile.
- For personal informational reference only—not investment or trading advice.


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
