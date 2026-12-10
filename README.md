<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/hero-banner-light.png">
  <img alt="Tyumex Standard Dual — Trading & Analytics Desktop Terminal for Windows" src="docs/media/hero-banner-dark.png" width="100%">
</picture>

<br>

**Trading and analytics in one native Windows workspace — tick-built second candles, cluster volume, 300-level order book, bar replay, MetaTrader 4/5 & Bybit execution, and Telegram alerts.**

<br>

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_in_Browser-2EACBC?style=for-the-badge&logo=googlechrome&logoColor=white)](https://demo.tyumextrading.pro/)
[![Download v1.0.262](https://img.shields.io/badge/Download-v1.0.262_Windows-D4A14B?style=for-the-badge&logo=windows&logoColor=05080F)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Website](https://img.shields.io/badge/Website-tyumextrading.pro-1F2937?style=for-the-badge)](https://tyumextrading.pro/)
[![Telegram](https://img.shields.io/badge/Telegram-@Tyumex__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Tyumex_bot)
[![Discussions](https://img.shields.io/badge/Community-Discussions-6E40C9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tyumex/tyumex-trading-terminal/discussions)

[![GitHub Stars](https://img.shields.io/github/stars/Tyumex/tyumex-trading-terminal?style=flat-square&color=D4A14B)](https://github.com/Tyumex/tyumex-trading-terminal/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/Tyumex/tyumex-trading-terminal?style=flat-square&label=release&color=2EACBC)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Tyumex/tyumex-trading-terminal/total?style=flat-square&color=10B981)](https://github.com/Tyumex/tyumex-trading-terminal/releases)
[![Platform](https://img.shields.io/badge/platform-Windows_10_%2F_11_x64-1F2937?style=flat-square)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary-374151?style=flat-square)](LICENSE)

<br>

[🇷🇺 Русская версия](README.ru.md) · [Live Demo](#-try-it-live-in-your-browser) · [Dual Workspaces](#-two-workspaces-one-application) · [Data Sources](#-markets--data-sources) · [Download](#-download--verify) · [Security](#-security--privacy) · [FAQ](#-faq) · [Discussions](https://github.com/Tyumex/tyumex-trading-terminal/discussions)

<br>

[![Tyumex Standard Dual running on live market data](docs/demo-live.gif)](https://demo.tyumextrading.pro/)

<sub>Recorded directly in the live public demo, not a mockup: real-time exchange streams, intra-bar cluster volume, Tyumex Zones, and a 300-level order book. Click the preview to launch the terminal in your browser.</sub>

</div>

---

> **Note:** This repository publishes the official Windows installer, release checksums, documentation, and community issue/discussion tracker. Application source code is proprietary and not included in the public distribution (see [LICENSE](LICENSE)).

---

## ⚡ Two Workspaces, One Application

**Tyumex Standard Dual** unites a fast order-flow trading workspace and an independent technical analytics workspace inside a single desktop shell (`v1.0.262` with the new Pro UI by default):

| Workspace | Built For | Core Capabilities |
|---|---|---|
| **Trading Workspace** | Active intraday execution, order flow & multi-broker routing | Multi-pane layouts (1–8 charts), **20s / 30s** tick-built candles, intra-bar **cluster volume**, **300-level DOM**, Tyumex Zones, **MT4 / MT5 & Bybit** execution, stop-loss risk planner, server-pinned daily loss limit, trade copier, and **Telegram alerts** |
| **Analytics Workspace** | Broader market structure, indicators & strategy review | Dedicated charting tab with technical indicators, custom scripts, multi-timeframe analysis, and bar-by-bar review — remains accessible even in Viewer mode |

---

## 📸 Visual Showcase

<table>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-dual.png" alt="Dual Workspaces: Trading and Analytics" width="100%">
      <p align="center"><b>Dual Workspaces</b> — Switch between live Trading and Analytics in one window</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-orderflow.png" alt="Cluster Volume, Second Bars and 300-Level DOM" width="100%">
      <p align="center"><b>Order Flow &amp; DOM</b> — 20s/30s tick candles, intra-bar clusters &amp; 300-level depth</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-trading.png" alt="Stop-Loss Risk Planner and Order Execution" width="100%">
      <p align="center"><b>Risk-First Execution</b> — Compact trade panel, SL-based lot sizing &amp; Safe Mode</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-replay.png" alt="Bar Replay Simulator" width="100%">
      <p align="center"><b>Bar Replay Simulator</b> — Rehearse entries bar-by-bar with exchange leverage</p>
    </td>
  </tr>
</table>

---

## 🌐 Markets & Data Sources

Mix any supported feed across independent panes in the same workspace — each pane keeps its own symbol, timeframe, indicators, and execution link:

| Source | Markets | Second Bars (`20s` / `30s`) | Clusters & DOM | Order Execution | Setup |
|---|---|---|---|---|---|
| **Binance** | Spot & USD-M Futures | Tick-built + M1 backfill | Cluster volume + 300-level DOM | Analysis & Replay | Out of the box |
| **Bybit** | Spot & USDT Perpetual | Tick-built + M1 backfill | Cluster volume + DOM | Real orders via DPAPI-encrypted key | Optional API key |
| **Exchange API** | CME (e.g. `NQ@XCME`) & MOEX | Tick-built + M1 backfill | Cluster volume + depth levels | Personal token (optional) | Out of the box |
| **MetaTrader 5** | Up to 4 local broker terminals | Tick-built + M1 backfill | Depth-style levels | Full chart trading & risk guards | Point to `terminal64.exe` |
| **MetaTrader 4** | Up to 4 local broker terminals | Live stream + M1 backfill | — (MT4 has no DOM) | Full chart trading & risk guards | Point to `terminal.exe` |

---

## 🛠 Key Features

### 📊 Charts & Order Flow
- **Multi-pane workspaces** — Run up to 8 independent charts simultaneously; instrument catalog is cached locally on disk for instant search.
- **Instant second-level charts** — `20s` and `30s` candles built from ticks, pre-filled from M1 history on load so you never stare at an empty chart.
- **Full timeframe stack** — `20s`, `30s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1D`, plus structural Renko / Range modes.
- **Cluster volume & DOM** — Intra-bar volume at price with auto-scaling labels, session overlays, Tyumex Zones, and a 300-level depth ladder.
- **12 shared drawing tools** — Trend line, ray, horizontal/vertical lines, rectangle, ellipse, triangle, arrow, text, measure, selector, and eraser; drawings anchor to price & time across symbol/timeframe switches.
- **Built-in indicators** — `SMA`, `EMA`, `RSI`, `MACD`, `Bollinger Bands`, plus **Robot EE** and custom color palettes.

### 🎯 Execution, Risk Control & Replay
- **Direct chart trading** — Market and draggable pending orders for **MetaTrader 4/5** and **Bybit** (Spot without borrowing & USDT Perpetual).
- **Stop-loss trade planner** — Draw your stop on the chart (or snap to the last 3-candle extremum / fixed points) and lot size automatically scales to your fixed lot, `%` of deposit, or cash risk.
- **Protection & guards** — Pre-order SL/TP, automated **Break-even** shift, **Safe Mode**, and partial/full position closing from the chart.
- **Server-pinned daily loss limit** — Once a live account hits its daily loss limit, new entries lock for the day (cannot be bypassed locally); closing and protective management stay active.
- **Cross-account trade copier** — Mirror every executed action from a master account to follower accounts while recalculating volume from each follower's own balance and risk %.
- **Bar replay simulator** — Replay historical candles with exchange-native sizing and leverage to drill setups risk-free.

### 🔔 Alerts & Robot EE
- **Telegram & desktop alerts** — Get instant [@Tyumex_bot](https://t.me/Tyumex_bot) notifications when price crosses a level or touches a Tyumex zone; configure desktop sound independently.
- **Robot EE** — Open **Indicators → Robot EE** to highlight potential buy/sell entries on closed candles (show all signals or filter to one virtual position at a time, with optional sound alerts).

<div align="center">

[![Robot EE — Nasdaq Case Study & AI Refinement](docs/media/robot-ee-card.png)](https://youtu.be/gAj_rxBEuRc)

<sub>🎬 <b>Watch on YouTube (in Russian):</b> Walking through Nasdaq trades used to refine Robot EE with AI and checking signals on historical data.</sub>

</div>

---

## 🌍 Try It Live in Your Browser

Test **Tyumex Terminal** right now with zero downloads or registration:

👉 **[demo.tyumextrading.pro](https://demo.tyumextrading.pro/)** *(also embedded on [tyumextrading.pro](https://tyumextrading.pro/))*

- **3 live panes:** `BTCUSDT 1m` (300-level DOM + cluster volume), `XAUUSDT 1m` (trading module active), and `NQ@XCME 30s` (live Exchange API).
- **Real risk planner:** Calculates lot size from risk and places SL/TP visually on the chart (order submission replies *"available in the paid version"* — nothing is ever executed).
- **Session rules:** 20-minute sessions, up to 20 concurrent visitors; a seat frees up 90 seconds after closing the tab. Demo UI is in Russian.

---

## 📦 Download & Verify

| Property | Value |
|---|---|
| **Version** | `1.0.262` (Standard Dual) |
| **Installer** | `TyumexStandardDualSetup-1.0.262.exe` |
| **Size** | `138.2 MB` |
| **Platform** | Windows 10 / 11 (64-bit) |
| **SHA-256** | `9F4CFA7BFD45EE2F83DF7B0007735B5150E29C28217CAAA74C0043553E150C68` |

👉 **[Download the latest release (`v1.0.262-standard-dual`)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)**

Verify the installer integrity in PowerShell before running it:

```powershell
Get-FileHash .\TyumexStandardDualSetup-1.0.262.exe -Algorithm SHA256
```

The output hash must match `9F4CFA7BFD45EE2F83DF7B0007735B5150E29C28217CAAA74C0043553E150C68`.

### Quick Installation
1. Download `TyumexStandardDualSetup-1.0.262.exe` and verify its SHA-256 checksum.
2. Run the installer (default path: `%LOCALAPPDATA%\Programs\Tyumex Standard Dual`). No separate Python or Node.js runtime is required.
3. Launch **Tyumex Standard Dual** and activate your personal access code via [@Tyumex_bot](https://t.me/Tyumex_bot) or your [client cabinet](https://tyumextrading.pro/cabinet.html).
4. **Crypto & Exchange API:** pick a source and symbol in the chart header — works immediately.
5. **MetaTrader 4 / 5:** open Settings, specify the path to your running, logged-in `terminal64.exe` (MT5) or `terminal.exe` (MT4).

> Signed in-app updates are built into Standard Dual (`v1.0.253+`). Installing a newer release over your existing folder preserves all settings and layouts.

---

## 🔑 Access Modes

The terminal launches without a key, but live data loading and new orders require an active personal access code (issued for 28 days via [@Tyumex_bot](https://t.me/Tyumex_bot), or a 7-day trial via [tyumextrading.pro](https://tyumextrading.pro/)).

| Mode | Access Scope |
|---|---|
| **Full** | All charts, order flow, bar replay, and trading on demo accounts |
| **Partner** | Everything in Full + one linked live broker account |
| **Viewer** | Minute+ charts only; trading and closed features disabled (Analytics tab stays available) |

> **Safety guarantee:** Existing positions can **always** be closed and protected even without an active code — an expired key never traps you in a trade.

---

## 🔒 Security & Privacy

- **Localhost-only UI:** Serves strictly on `127.0.0.1` — nothing is exposed to your local network.
- **Web attack protection:** Built-in DNS-rebinding checks, `Content-Security-Policy` headers, and CSRF validation block external browser access.
- **Hardware-bound encryption:** Broker credentials and API secrets are encrypted via **Windows DPAPI** (bound to your Windows user account). Bybit keys require no withdrawal permissions.
- **Zero credential leakage:** Logins, account numbers, and local terminal paths never leave your machine.
- **Signed update manifests:** Standard Dual verifies RSA-signed update manifests before applying updates.

See [SECURITY.md](SECURITY.md) for vulnerability reporting guidelines.

---

## ❓ FAQ

<details>
<summary><b>Can I try Tyumex Standard Dual for free?</b></summary>
Yes. You can test the live browser demo at <a href="https://demo.tyumextrading.pro/">demo.tyumextrading.pro</a> with no account, or register on <a href="https://tyumextrading.pro/">tyumextrading.pro</a> for a 7-day Full trial.
</details>

<details>
<summary><b>Why is the application source code not in this repository?</b></summary>
Tyumex Standard Dual is proprietary commercial software. This repository distributes the verified Windows installer, checksums, documentation, and hosts community bug reports and Discussions.
</details>

<details>
<summary><b>How does trading through MetaTrader 4 / 5 work?</b></summary>
Your local MT4 or MT5 terminal stays running and logged in on your PC. Broker credentials never leave MetaTrader; Tyumex routes chart orders locally to your chosen terminal slot.
</details>

<details>
<summary><b>What happens if my access code expires while I have an open trade?</b></summary>
You can always close, partially close, or adjust protection on already open positions. Only new entries and live data loading pause until renewal.
</details>

<details>
<summary><b>Is Tyumex Standard Dual a signal service or automated trading bot?</b></summary>
No. It is a professional charting, order-flow, and execution workspace. Robot EE highlights potential setups on closed candles, but all trading decisions and outcomes are yours.
</details>

<details>
<summary><b>Are macOS or Linux builds available?</b></summary>
No. The desktop terminal targets 64-bit Windows 10 and 11. However, the live browser demo and client cabinet work from any OS.
</details>

---

## 🌐 Official Website & Feature Guides

- [Official Website (EN)](https://tyumextrading.pro/en.html) · [Русская версия](https://tyumextrading.pro/)
- [Cluster Volume & Footprint Charts](https://tyumextrading.pro/cluster-volume-en.html)
- [20s & 30s Second Candles, Renko & Range](https://tyumextrading.pro/second-candles-en.html)
- [MetaTrader 4 & 5 Chart Trading & Risk Control](https://tyumextrading.pro/metatrader-trading-en.html)
- [Dual-Chart Bar Replay Simulator](https://tyumextrading.pro/replay-simulator-en.html)
- [Partner Brokers (Tickmill & RoboForex)](https://tyumextrading.pro/brokers-en.html)

---

## 💬 Community, Support & License

- **Discussions & Ideas:** [GitHub Discussions](https://github.com/Tyumex/tyumex-trading-terminal/discussions) — ask questions, share setups, and vote on upcoming features.
- **Bug Reports:** [Open an Issue](https://github.com/Tyumex/tyumex-trading-terminal/issues/new/choose) *(never post account numbers, API keys, or license codes)*.
- **Access Codes & Direct Support:** [@Tyumex_bot](https://t.me/Tyumex_bot) · [tyumextrading.pro](https://tyumextrading.pro/).
- **License:** Proprietary commercial software. See [LICENSE](LICENSE) for full terms.

<div align="center">

<br>

### ⭐ If Tyumex Standard Dual helps your trading workflow, consider starring this repository!

<a href="https://star-history.com/#Tyumex/tyumex-trading-terminal&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Tyumex/tyumex-trading-terminal&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Tyumex/tyumex-trading-terminal&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Tyumex/tyumex-trading-terminal&type=Date" width="640" />
  </picture>
</a>

</div>
