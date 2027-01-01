# Changelog

All notable releases of **Tyumex Flow** (`Tyumex/tyumex-trading-terminal`) are documented in this file.

---

## [v4.17.0](https://github.com/Tyumex/tyumex-trading-terminal/releases/tag/v4.17.0) — 2027-01-01

- Load historical ticks faster in the EE tester and Replay. Reuse price groups when zooming footprint charts.
- Compare up to 18 exit plans on the same historical data in the EE exchange strategy tester.
- Render the order book heatmap with WebGL 2 when available. Hardware acceleration can be disabled in Appearance.
- New charts use 72% candle height for auto scaling by default. Existing preferences are preserved.

## [v4.6.0] — 2026-12-22

- Use the editable Tyumex Premium preset and retain confirmed opposing cluster signals after a refresh.
- Register or connect Bybit and OKX. Check a partner account by its exchange and UID.
- Load BTW-USDT-SWAP history from the server and review exchange fills in the journal.
- Hide balances across accounts and Replay. Manage live EE permissions per MT5 account or exchange UID.
- [Search the manual (RU)](https://tyumextrading.pro/docs.html) · [Download the 30-page PDF (RU)](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v4.6.0/TyumexFlowGuide.pdf)

## [v4.4.0] — 2026-12-21

- Trade supported futures through Binance, Bybit, OKX and Gate. Configure paper and exchange profiles separately.
- Compare USDT markets by turnover, average candle range, estimated maker capacity and fees.
- Plan pending entries on the chart. The cancel control takes priority over price alerts.
- Keep the original target and planned reward-to-risk ratio after a half exit. SL and TP estimates include the realized portion.
- Set fees, leverage, spread and slippage in Replay. Review commissions in History.
- [User guide (Russian)](https://www.tyumextrading.pro/guide-risk.html#chap-13) · [PDF](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v4.4.0/TyumexFlowGuide.pdf#page=12)

## [v3.9.18] — 2026-12-20

- Select a line or ray and click the bell to set a crossing alert. The alert follows the drawing when you move it.
- Pin favorite intervals to the toolbar, edit drawings on the chart and undo deletions.
- Replay updates clusters on the current candle. Paper account history is kept for 30 days.
- [Line alerts (Russian)](https://www.tyumextrading.pro/guide-risk.html#chap-15) · [PDF](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v3.9.18/TyumexFlowGuide.pdf#page=11)

**Windows 10/11 x64** · TyumexFlowSetup-3.9.18.exe · 140.2 MiB

## [v3.9.13] — 2026-12-19

- Filter Tyumex Zone by strength and choose separate buy and sell colors for each group.
- Update the chart without recalculating history. Only visible zones trigger touch alerts. EE trading rules are unchanged.
- [Zone settings (Russian)](https://www.tyumextrading.pro/guide-indicators.html#chap-10) · [PDF](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v3.9.13/TyumexFlowGuide.pdf)

**Windows 10/11 x64** · TyumexFlowSetup-3.9.13.exe · 140.1 MiB

SHA-256 5bbc2bbaf1be472f41c6e7849f19c9eb61d122d03b4b3f192c801461d9eaef8f

---

## [v3.9.11] — 2026-12-19

- Render Pine boxes, lines, labels and markers across loaded chart history. Adjust inputs in the legend and jump to the latest drawing.
- Import Pine strategies, inspect simulated trades and review drawdown at candle close. No broker orders are submitted.
- Show saved scripts immediately, flag duplicate code and display script diagnostics. Reuse repeated calculations.
- [Pine guide (Russian)](https://www.tyumextrading.pro/guide-indicators.html#chap-12) · [PDF](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v3.9.11/TyumexFlowGuide.pdf)

**Windows 10/11 x64** · TyumexFlowSetup-3.9.11.exe · 140.1 MiB

SHA-256 7fabac1f651541fc57ce7ab67824938ac1a92558eeedefa6391662a497e17d9c

---

## [v3.9.3] — 2026-12-16

- Keep the selected history account across tabs for the session. Show one trade on the chart, including partial exits, then restore the previous marker settings.
- Zoom smoothly with the wheel. Hold Ctrl to keep the point under the pointer in place.
- Hover over a country flag to read upcoming news. Vertical lines have a separate switch.
- Open indicator details directly. RM Multi now marks combinations of at least two signals on a closed candle.
- [User guide (Russian)](https://www.tyumextrading.pro/docs.html) · [PDF](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v3.9.3/TyumexFlowGuide.pdf)

**Windows 10/11 x64** · TyumexFlowSetup-3.9.3.exe · 139.5 MiB

SHA-256 8732975e89bfaa93fa091fbfe0e818b10ea3f9b25a4f9605aa8e15f8646f3d43

---

## [v3.8.1] — 2026-12-16

- Test five EE systems on MT5 ticks or three exchange setups on volume profiles. Each signal sets its own stop, target and holding period.
- Recalculate a fully covered backtest with a different deposit or risk without loading ticks again.
- Use markers, backtests, paper trading and MT5 demo accounts outside Viewer mode. Live robot entries require separate permission and a linked partner account.

### Installer
- `TyumexFlowSetup-3.8.1.exe` (Windows 10/11 x64, 134.6 MiB)
- SHA-256 `23e3a6c74bfe9e3966be5139e47304b253cbb2aaf6131b1512b2bf788561ee1d`

---

## [v3.1.2] — 2026-12-14

### Highlights
- **1-Click Scalping & Breakeven (`BU`):** Instant market BUY/SELL, close, and order cancellation without confirmation popups; one-click **Breakeven** button on the trade pill; persistent MT5 Safe/Partial exit management with draggable SL/TP/Safe lines.
- **Session Cluster Cache & Preserved Zoom:** Intra-bar cluster volume survives symbol and timeframe switches during the session, and chart `barSpacing` zoom is preserved across timeframe changes.
- **MT5 History Sync & Crosshair Fix:** Eliminated MT5 `1m` cold-sync candle gaps via live-tick staleness checks and gap-aware cache invalidation; synchronized crosshair timestamps with the X-axis timezone across Finam and MT5; fixed MT5 session deals & local-date Trade Journal filtering.
- **Crypto Feeds & Performance:** Multi-batch `30s` candles on Binance Futures, live cluster fallback on OKX/Gate.io, prioritized Bybit symbol catalog, DuckDB memory limits, and faster chunked MT5 footprint loading.

### Installer
- `TyumexFlowSetup-3.1.2.exe` (Windows 10/11 x64, 129.8 MB)
- SHA-256: `484259bae07481a80648c5d826333b1f34fe452ada8f6e9eb9ab138901b99402`

---

## [v3.1.0] — 2026-12-13

### Highlights
- **Tyumex Flow 3.1.0:** Next-generation native Windows trading terminal replacing Standard Dual with a unified Obsidian & Gold dark workspace, collapsed indicator legends, and faster multi-chart rendering.
- **Author Indicators Suite:** **Tyumex Zone (`ZZ` / `zz`)**, **Cluster Volume** (`bodySuperMaximum`), **Hammer**, and **Impulse** candles.
- **15+ Exchanges & up to 7 MT4/MT5 Terminals:** Unified order routing, 4-candle auto-stop, risk-based lot sizing, Safe Mode, bar-by-bar Replay Simulator, Trade Journal, and Pine Script v6 Studio.
- **Live Browser Showcase:** Upgraded public web showcase powered by Tyumex Flow 3.1.0 with server-side zone calculation.

### Installer
- `TyumexFlowSetup-3.1.0.exe` (Windows 10/11 x64, 130.4 MB)
- SHA-256: `505e3875e00b64be0823985c50df4e309517136198b8b91627c5f558568ba374`

---

## [v1.0.262-standard-dual] — 2026-12-08

### Highlights
- **Pro UI by default:** Updated desktop shell and Pro theme layout enabled across the Trading workspace.
- **Compact trading panel:** Trading controls streamlined by ~30% in footprint for cleaner multi-chart setups.
- **Telegram alert relay & HiDPI:** Improved reliability of Telegram alert delivery and crisp HiDPI scaling across Windows displays.
- **Performance & security:** Faster cluster rendering, disk/network cache improvements, and additional security hardening for local endpoints, license import, and indicator loading.

### Installer
- `TyumexStandardDualSetup-1.0.262.exe` (Windows 10/11 x64)
- SHA-256: `9F4CFA7BFD45EE2F83DF7B0007735B5150E29C28217CAAA74C0043553E150C68`

---

## [v1.0.255-standard-dual] — 2026-12-04

- **Standard Dual launch:** Combined Trading and Analytics workspaces inside one unified Windows application.
- **Telegram & sound alerts:** Instant Telegram alerts when price crosses a user-defined level or touches a Tyumex zone; independent desktop sound controls.
- **Signed auto-update support:** Built-in signed update verification (`v1.0.253+`).

---

## Earlier Standard Milestones

- **v1.0.240** (2026-11-26) — Stability and feed synchronization updates.
- **v1.0.224 – v1.0.231** (2026-11-19 – 2026-11-22) — Server-pinned daily risk control and indicator refinements.
- **v1.0.205** (2026-11-08) — Custom indicator updates and price/zone alerts.
- **v1.0.179** (2026-10-16) — Dual chart enhancements and 4 GB local history cache.
- **v1.0.175** (2026-10-01) — Adaptive Renko/Range modes, POC/VAH/VAL profiles, background tick loading, and second-based archive replay.
- **v1.0.158** (2026-09-23) — Bybit Spot & USDT Perpetual trading, unified stop planner, tick-built second candles.
- **v1.0.154** (2026-09-20) — Durable crypto history caching and refreshed live web demo.
- **v1.0.146** (2026-09-14) — Automatic trade screenshots.
- **v1.0.144** (2026-09-13) — Date-based bar replay and dedicated settings window.
- **v1.0.140** (2026-09-11) — Live chart streaming, replay, and risk control fixes.
