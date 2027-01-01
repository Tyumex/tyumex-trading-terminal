<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/hero-banner-light.png">
  <img alt="Tyumex Flow 4.6.0 — Native Windows Order-Flow Trading Terminal" src="docs/media/hero-banner-dark.png" width="100%">
</picture>

<br>

**Native Windows order-flow terminal — proprietary Tyumex Zones, intra-bar cluster volume, 20s/30s tick candles, 4-candle auto-stop, bar replay, trade journal, Pine Script v5/v6, 15+ exchanges & up to 7 MT4/MT5 terminals.**

<br>

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_in_Browser-E5B96A?style=for-the-badge&logo=googlechrome&logoColor=07090F)](https://www.tyumextrading.pro/showcase/)
[![Download v4.17.0](https://img.shields.io/badge/Download-v4.17.0_Windows-2EACBC?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Website](https://img.shields.io/badge/Website-tyumextrading.pro-1F2937?style=for-the-badge)](https://tyumextrading.pro/)
[![Docs](https://img.shields.io/badge/Docs-Flow_Guide-334155?style=for-the-badge)](https://tyumextrading.pro/docs.html)
[![Telegram](https://img.shields.io/badge/Telegram-@Tyumex__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Tyumex_bot)

[![GitHub Stars](https://img.shields.io/github/stars/Tyumex/tyumex-trading-terminal?style=flat-square&color=E5B96A)](https://github.com/Tyumex/tyumex-trading-terminal/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/Tyumex/tyumex-trading-terminal?style=flat-square&label=release&color=2EACBC)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Tyumex/tyumex-trading-terminal/total?style=flat-square&color=10B981)](https://github.com/Tyumex/tyumex-trading-terminal/releases)
[![Platform](https://img.shields.io/badge/platform-Windows_10_%2F_11_x64-1F2937?style=flat-square)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary-374151?style=flat-square)](LICENSE)

<br>

[🇷🇺 Русская версия](README.ru.md) · [Live Demo](#-try-it-live-in-your-browser) · [Tyumex Zone](#-new-author-indicator-tyumex-zone) · [Showcase](#-visual-showcase) · [Exchanges & MT5](#-markets--data-sources) · [Download](#-download--verify) · [Security](#-security--privacy) · [FAQ](#-faq)

<br>

[![Tyumex Flow running on live market data](docs/demo-live.gif)](https://www.tyumextrading.pro/showcase/)

<sub>Recorded directly from the live public showcase, not a mockup: real-time ETHUSDT 1m, Finam CME NQ@XCME 30s, and BTCUSDT 15m streams with intra-bar clusters and Tyumex Zones. Click the preview to open the live browser showcase.</sub>

</div>

---

> **Note:** This repository publishes the official **Tyumex Flow** Windows installer, SHA-256 release checksums, documentation, changelog, and community issue/discussion tracker. Application source code and proprietary zone algorithms are closed and not included in the public repository (see [LICENSE](LICENSE)).

---

## ⚡ Why Traders Star Tyumex Flow

**Tyumex Flow 4.17.0** is a trading terminal for Windows 10 and 11 (x64).

- **[Russian PDF guide for 4.6.0](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v4.6.0/TyumexFlowGuide.pdf)**. The 30-page manual covers 19 chapters with 23 interface screenshots. A [searchable edition](https://tyumextrading.pro/docs.html) is available online.
- **[Tyumex Premium](https://tyumextrading.pro/guide-charts.html#chap-7)** applies a chart style and editable studies to the selected pane. Viewer applies the style while premium studies remain disabled.
- **[Bybit](https://tyumextrading.pro/bybit-en.html) and [OKX](https://tyumextrading.pro/okx-en.html)**. Open Settings → Brokers and exchanges to register or connect an account. [Partner approval](https://tyumextrading.pro/flow-access-en.html) applies to each exchange UID separately.
- **[USDT screener](https://tyumextrading.pro/guide-indicators.html#chap-12)** compares turnover, average candle range and estimated fees on Binance, Bybit, OKX and Gate. Maker capacity depends on the queue and recent trades.
- **[Futures trading](https://tyumextrading.pro/guide-connections.html#chap-4)** connects to these four exchanges via API. Start on a test network. Verify key permissions, market, leverage and protective orders on the exchange.
- **[Order lines and fees](https://tyumextrading.pro/guide-risk.html#chap-13)** show estimated costs before entry. Use × beside the price scale to cancel a pending order.
- **[Half exits](https://tyumextrading.pro/guide-risk.html#chap-14)** keep the original target and planned reward-to-risk ratio. SL and TP labels include realized profit or loss in the projected total.
- **[Line alerts](https://tyumextrading.pro/guide-risk.html#chap-15)** — select a line or ray, click the bell and choose a crossing direction. The alert follows the drawing when you move it.
- **[Trade history](https://tyumextrading.pro/guide-journal.html#chap-17)** keeps your account across tabs for the session. Jump to one trade to see its entry and partial exits. Click again to restore your usual chart markers.
- **15+ Exchanges + Up to 7 MT4/MT5 Terminals** — Mix Binance Spot/Futures, Bybit, OKX, Kraken, Coinbase, Gate.io, MEXC, Finam (CME / COMEX / MOEX), Alpaca, Oanda, Polymarket, and up to 7 local MetaTrader 4/5 accounts in one window.
- **Instant Second Charts (`1s`–`30s`) & Cluster Volume** — Tick-built second candles and intra-bar footprint clusters with POC, imbalance highlights, anomaly detection, and `bodySuperMaximum` markers.
- **Proprietary Author Indicators** — **Tyumex Zone (`ZZ/zz`)**, **Cluster Volume**, **Hammer**, and **Impulse** candles tuned for structural liquidity and session reactions.
- **Chart trading** supports order confirmations, a four-candle auto-stop, partial exits and draggable SL and TP lines.
- **[EE robots and strategies](https://tyumextrading.pro/guide-ee.html#chap-19)** cover five MT5 systems and three exchange setups. Signals are available in Viewer. Live automation requires separate permission for each MT5 account or exchange UID.
- **[Pine Script v5/v6](https://tyumextrading.pro/guide-indicators.html#chap-12)** — add an indicator from the Indicators menu or import a strategy in Strategies. Review simulated fills and drawdown at candle close. Flow supports a subset of Pine.
- **Replay Simulator & Trade Journal** — Rehearse setups bar-by-bar and log every execution with equity curve & session heatmap.
- **Up to 13 Days Free** — 3 days out of the box without registration + 5 days for linking your web cabinet + 5 days for Telegram (`@Tyumex_bot`).

---

## 🎯 New Author Indicator: Tyumex Zone

<div align="center">
  <img src="docs/media/feature-tyumex-zone.png" alt="Tyumex Zone, Cluster Volume, Hammer and Impulse in Tyumex Flow" width="100%">
</div>

- **Higher & Lower Tier Zones (`ZZ` / `zz`)** — Highlights untested structural supply/demand zones with wick-gradient fills and automatic invalidation on break.
- **[Zone strength](https://tyumextrading.pro/guide-indicators.html#chap-10)** — show any combination of strong (`+`), normal (no sign) and weak (`−`) zones. Set buy and sell colors independently for each group.
- **Session & Previous-Day Liquidity** — Plots **Asia**, **Europe**, **America**, and **Pacific** session highs/lows alongside previous-day `MAX / MIN` levels.
- **Touch alerts** only apply to visible zones. The filter leaves EE trading rules unchanged.

---

## 📸 Visual Showcase

<table>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-multichart.png" alt="Multi-venue workspace: ETHUSDT, NQ@XCME, BTCUSDT" width="100%">
      <p align="center"><b>Multi-Venue 3L Workspace</b> — ETHUSDT 1m, CME NQ@XCME 30s &amp; BTCUSDT 15m in one dark Obsidian window</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-tyumex-zone.png" alt="Tyumex Zone and Cluster Volume" width="100%">
      <p align="center"><b>Tyumex Zone &amp; Order Flow</b> — ZZ/zz zones, session liquidity &amp; intra-bar volume numbers</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-trading.png" alt="4-candle auto-stop and draggable SL/TP lines" width="100%">
      <p align="center"><b>Risk-First Execution</b> — Draggable Entry / SL / TP lines, auto-lot sizing &amp; Safe Mode</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-replay-journal.png" alt="Bar Replay Simulator and Trade Journal" width="100%">
      <p align="center"><b>Replay &amp; Trade Journal</b> — Equity curve, Profit Factor, winrate &amp; UTC session heatmap</p>
    </td>
  </tr>
</table>

---

## 🌐 Markets & Data Sources

| Source | Markets | Second Bars | Clusters &amp; DOM | Execution |
|---|---|---|---|---|
| **Binance** | Spot &amp; USD-M Futures | `1s`–`30s` tick-built | Cluster volume + live DOM &amp; heatmap | Futures via API, Replay |
| **Bybit / OKX / Gate** | Spot &amp; futures | Tick-built / resampled | Cluster volume + order book | Futures via API, Replay |
| **Kraken / Coinbase / MEXC** | Spot &amp; Perpetuals | Tick-built / resampled | Cluster volume + order book | Analysis, Replay &amp; API keys |
| **Finam / CME / COMEX / MOEX** | `NQ@XCME`, `ES@XCME`, `GC@XCEC`, `6E@XCME`, MOEX | `20s` / `30s` server feed | Cluster volume + depth levels | Analysis, Replay &amp; token |
| **MetaTrader 4 &amp; 5** | Up to 7 local broker terminals | Tick-built + M1 backfill | Depth levels (MT5) | Direct chart trading &amp; risk guards |
| **Alpaca / Oanda / Polymarket** | US Equities, FX, Prediction Markets | M1+ | Depth / order book | Analysis &amp; Replay |

---

## 🖥 Try It Live in Your Browser

Launch the live web showcase powered by **Tyumex Flow**:
👉 **[https://www.tyumextrading.pro/showcase/](https://www.tyumextrading.pro/showcase/)**

- **Workspace (`ETH · NQ · BTC`):** `ETHUSDT 1m` (hollow candles + floating trade pill), `NQ@XCME` (`1m` / `30s`), `BTCUSDT 15m` — all with live clusters and collapsed indicator legends.
- **8 Whitelisted Instruments:** `ETHUSDT`, `BTCUSDT`, `XAUUSDT`, `QQQUSDT` (Binance Futures) and `NQ@XCME`, `ES@XCME`, `GC@XCEC`, `6E@XCME` (Finam CME/COMEX).
- **Virtual `$10,000` Account:** Test stop-loss lot calculation honestly (`20 min` per guest, `20` concurrent slots).

---

## 📥 Download &amp; Verify

Download the latest Windows installer from [**Releases → v4.17.0**](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest) or directly from [tyumextrading.pro](https://tyumextrading.pro/#download):

| File | Platform | Size | SHA-256 |
|---|---|---|---|
| `TyumexFlowSetup-4.17.0.exe` | Windows 10 / 11 (x64) | 160.1 MiB | `94e933bed78ea3d6acb9bd0dd186caaf6db8b139d58cd7f376acbb6c369abc55` |

Verify integrity in PowerShell before installing:

```powershell
Get-FileHash .\TyumexFlowSetup-4.17.0.exe -Algorithm SHA256
```

## Getting started with Flow 4.6.0

1. Install Flow, enable the chart trading panel and select the paper account.
2. Under Fees, enter a round-trip amount per lot or maker and taker rates per fill. Open Replay settings to model leverage, spread and slippage.
3. Use Lines to plan a pending order. Moving the stop restores the configured reward-to-risk ratio. Drag TP last to set a custom target. Review the cost estimate and confirm the order.
4. After a partial exit, compare the projected SL and TP totals. Check fees and the net result in History. Actual fills may differ from estimates.
5. For exchange trading, connect a test network under Settings → Brokers and exchanges. Verify that the exchange accepted the stop. Local management requires Flow to stay connected. A fallback market exit can incur taker fees.


---

## 🔒 Security &amp; Privacy

- **Local Key Vault:** Flow uses Windows **DPAPI** to protect saved exchange credentials on this PC. Use trading keys with withdrawals disabled.
- **No Telemetry or Cloud Custody:** Market streams connect directly from your terminal (or via signed read-only marketdata relay for CME/second archives).
- **Server-Side Zone Engine:** Proprietary **Tyumex Zone** calculations in the public web showcase run strictly server-side (`POST /api/zones`).

---

## ❓ FAQ

<details>
<summary><b>How much does Tyumex Flow cost and how does the trial work?</b></summary>
<p>You get 3 days of full access immediately after installation with no registration. Linking your free web cabinet adds 5 days, and connecting Telegram adds 5 more days (13 days total).</p>
</details>

<details>
<summary><b>Does it require MetaTrader to view Binance or CME charts?</b></summary>
<p>No. Crypto exchanges and Finam CME/COMEX/MOEX work out of the box. Connect MT4/MT5 only if you want to route live broker orders from the chart.</p>
</details>

<details>
<summary><b>Where is the full documentation?</b></summary>
<p><a href="https://tyumextrading.pro/docs.html">Search the 19 chapters of the user guide</a> · <a href="https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v4.6.0/TyumexFlowGuide.pdf">PDF 4.6.0 (RU)</a></p>
</details>

---

<div align="center">

If **Tyumex Flow** helps your trading workflow, consider giving this repository a ⭐ **Star** — it helps other order-flow traders discover the project!

</div>
