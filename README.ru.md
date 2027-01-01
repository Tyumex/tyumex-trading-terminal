<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-banner-ru-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/hero-banner-ru-light.png">
  <img alt="Tyumex Flow 4.6.0 — Торговый order-flow терминал для Windows" src="docs/media/hero-banner-ru-dark.png" width="100%">
</picture>

<br>

**Профессиональный order-flow терминал для Windows: авторские зоны Tyumex Zone, кластерный объём, секундные свечи 20s/30s, авто-стоп по 4 свечам, симулятор Replay, журнал сделок, Pine Script v5/v6, 15+ бирж и до 7 счетов MT4/MT5.**

<br>

[![Живое демо](https://img.shields.io/badge/Живое_демо-Открыть_в_браузере-E5B96A?style=for-the-badge&logo=googlechrome&logoColor=07090F)](https://www.tyumextrading.pro/showcase/)
[![Скачать v4.17.0](https://img.shields.io/badge/Скачать-v4.17.0_Windows-2EACBC?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Сайт](https://img.shields.io/badge/Сайт-tyumextrading.pro-1F2937?style=for-the-badge)](https://tyumextrading.pro/)
[![Документация](https://img.shields.io/badge/Руководство-Flow_Docs-334155?style=for-the-badge)](https://tyumextrading.pro/docs.html)
[![Telegram](https://img.shields.io/badge/Telegram-@Tyumex__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Tyumex_bot)

[![GitHub Stars](https://img.shields.io/github/stars/Tyumex/tyumex-trading-terminal?style=flat-square&color=E5B96A)](https://github.com/Tyumex/tyumex-trading-terminal/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/Tyumex/tyumex-trading-terminal?style=flat-square&label=релиз&color=2EACBC)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Tyumex/tyumex-trading-terminal/total?style=flat-square&label=скачивания&color=10B981)](https://github.com/Tyumex/tyumex-trading-terminal/releases)
[![Platform](https://img.shields.io/badge/платформа-Windows_10_%2F_11_x64-1F2937?style=flat-square)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![License](https://img.shields.io/badge/лицензия-Proprietary-374151?style=flat-square)](LICENSE)

<br>

[🇺🇸 English version](README.md) · [Живая витрина](#-посмотреть-в-браузере-без-установки) · [Tyumex Zone](#-новый-авторский-индикатор-tyumex-zone) · [Галерея](#-галерея-возможностей) · [Биржи и MT5](#-рынки-и-источники-данных) · [Скачать](#-скачать-и-проверить) · [FAQ](#-частые-вопросы)

<br>

[![Tyumex Flow в работе на живых данных](docs/demo-live.gif)](https://www.tyumextrading.pro/showcase/)

<sub>Запись витрины Tyumex Flow: потоки ETHUSDT 1m, Finam CME NQ@XCME 30s и BTCUSDT 15m с кластерами и зонами Tyumex Zone. Нажмите на превью, чтобы открыть витрину в браузере.</sub>

</div>

---

> **Примечание:** В этом репозитории публикуются официальный установщик **Tyumex Flow** для Windows, контрольные суммы SHA-256, документация, журнал релизов и трекер сообщества. Исходный код приложения и закрытые алгоритмы зон не входят в публичный пакет (см. [LICENSE](LICENSE)).

---

## ⚡ Почему трейдеры выбирают Tyumex Flow

**Tyumex Flow 4.17.0** — торговый терминал для Windows 10 и 11 (x64).

- **[Руководство 4.6.0 в PDF](https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v4.6.0/TyumexFlowGuide.pdf)**. В 19 главах на 30 страницах собраны пошаговые инструкции и 23 снимка интерфейса. В [веб-версии](https://tyumextrading.pro/docs.html) работает поиск.
- **[Tyumex Premium](https://tyumextrading.pro/guide-charts.html#chap-7)** применяет оформление и набор индикаторов к выбранному графику. В режиме «Просмотр» меняется оформление, премиальные индикаторы остаются выключены.
- **[Bybit и OKX](https://tyumextrading.pro/guide-connections.html#chap-4)**. Для регистрации или подключения откройте «Настройки → Брокеры и биржи». Проверка [партнёрского доступа](https://tyumextrading.pro/flow-access.html) выполняется отдельно для каждого UID.
- **[Скринер USDT](https://tyumextrading.pro/guide-indicators.html#chap-12)** сравнивает оборот, ход свечи и долю комиссий на Binance, Bybit, OKX и Gate. Оценка объёма для мейкера зависит от очереди и встречных сделок.
- **[Торговля фьючерсами](https://tyumextrading.pro/guide-connections.html#chap-4)** доступна через API этих четырёх бирж. Начните с тестовой сети. Проверьте права ключа, рынок, плечо и наличие защитной заявки на стороне биржи.
- **[Линии и комиссии](https://tyumextrading.pro/guide-risk.html#chap-13)** помогают оценить расходы до входа. Для снятия отложенной заявки нажмите × у шкалы цены.
- **[Сейф и выход ½](https://tyumextrading.pro/guide-risk.html#chap-14)** сохраняют исходную цель и плановый RR. Метки SL и TP показывают расчётный итог всей сделки с учётом закрытой части.
- **[Оповещения на линиях](https://tyumextrading.pro/guide-risk.html#chap-15)** — выделите линию или луч, нажмите колокольчик и выберите направление пересечения. При переносе рисунка оповещение следует за ним.
- **[История сделок](https://tyumextrading.pro/guide-journal.html#chap-17)** — выбранный счёт сохраняется между вкладками до конца сеанса. Кнопка в строке сделки переводит график к входу и показывает все выходы, включая частичные. Повторное нажатие возвращает обычный вид.
- **15+ бирж + до 7 терминалов MT4/MT5** — Binance Spot/Futures, Bybit, OKX, Kraken, Coinbase, Gate.io, MEXC, Finam (CME / COMEX / MOEX), Alpaca, Oanda, Polymarket и до 7 локальных счетов MetaTrader 4/5 в одном окне.
- **Мгновенные секундные свечи (`1s`–`30s`) и кластеры** — тиковые бары, футпринт с POC, дисбалансами, аномалиями и выделением супермаксимумов (`bodySuperMaximum`).
- **Авторские индикаторы Tyumex** — **Tyumex Zone (`ZZ/zz`)**, **Кластерный объём**, **Молот** и **Импульсная свеча** со свёрнутой легендой и быстрыми настройками.
- **Торговый модуль** — настройте подтверждение заявок, автостоп по четырём свечам и частичный выход. До входа настройте SL и TP на графике.
- **[Роботы EE и стратегии](https://tyumextrading.pro/guide-ee.html#chap-19)** охватывают пять систем MT5 и три биржевых сценария. В режиме «Просмотр» доступны сигналы. На реальном счёте автоматическое исполнение требует отдельного разрешения для соответствующего счёта MT5 или UID биржи.
- **[Pine Script v5/v6](https://tyumextrading.pro/guide-indicators.html#chap-12)** — добавьте индикатор через «Индикаторы → + Скрипт Pine» или выберите «Стратегии → Импорт Pine» для теста на истории. Поддерживается часть функций Pine. Сделки в тестере виртуальные.
- **Симулятор Replay и журнал сделок** — отработка сделок по истории, учёт всех операций с кривой капитала и тепловой картой сессий.
- **До 13 дней бесплатно** — 3 дня сразу без регистрации + 5 дней за привязку кабинета + 5 дней за Telegram (`@Tyumex_bot`).

---

## 🎯 Новый авторский индикатор: Tyumex Zone

<div align="center">
  <img src="docs/media/feature-tyumex-zone.png" alt="Tyumex Zone, Кластерный объём, Молот и Импульс в Tyumex Flow" width="100%">
</div>

- **Старшие и младшие зоны (`ZZ` / `zz`)** — автоматическое построение зон ликвидности с градиентом тени и снятием при пробое.
- **[Сила зон](https://tyumextrading.pro/guide-indicators.html#chap-10)** — показывайте сильные (`+`), обычные (без знака) и слабые (`−`) зоны в любом сочетании. Для каждой группы можно отдельно выбрать цвета покупок и продаж.
- **Сессионные уровни и уровни дня** — разметка границ **Asia**, **Europe**, **America**, **Pacific** и `MAX / MIN` предыдущего дня.
- **Оповещения о касании** срабатывают только для видимых зон. Фильтр не меняет работу робота EE.

---

## 📸 Галерея возможностей

<table>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-multichart.png" alt="Мультичарт ETHUSDT, NQ@XCME, BTCUSDT" width="100%">
      <p align="center"><b>Мультичарт 3L</b> — ETHUSDT 1m, CME NQ@XCME 30s и BTCUSDT 15m в одном окне</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-tyumex-zone.png" alt="Tyumex Zone и кластеры" width="100%">
      <p align="center"><b>Tyumex Zone и кластеры</b> — зоны ZZ/zz, уровни сессий и объёмы внутри свечей</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-trading.png" alt="Авто-стоп и линии сделки" width="100%">
      <p align="center"><b>Торговый модуль</b> — перетаскиваемые линии Вход/SL/TP, авто-лот и Safe Mode</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-replay-journal.png" alt="Симулятор Replay и Журнал сделок" width="100%">
      <p align="center"><b>Replay и Журнал сделок</b> — кривая доходности, Profit Factor и карта активности</p>
    </td>
  </tr>
</table>

---

## 🌐 Рынки и источники данных

| Источник | Рынки | Секундные ТФ | Кластеры и стакан | Торговля |
|---|---|---|---|---|
| **Binance** | Spot и USD-M Futures | `1s`–`30s` из тиков | Кластеры + DOM и хитмап | Фьючерсы по API, Replay |
| **Bybit / OKX / Gate** | Спот и фьючерсы | Из тиков / агрегация | Кластеры + стакан | Фьючерсы по API, Replay |
| **Kraken / Coinbase / MEXC** | Spot и бессрочные фьючерсы | Из тиков / агрегация | Кластеры + стакан | Анализ, Replay, API-ключи |
| **Finam (CME / COMEX / MOEX)** | `NQ@XCME`, `ES@XCME`, `GC@XCEC`, `6E@XCME`, MOEX | `20s` / `30s` серверные | Кластеры + уровни | Анализ, Replay, токен |
| **MetaTrader 4 и 5** | До 7 локальных терминалов брокера | Из тиков + M1 | Уровни глубины (MT5) | Прямые заявки и риск-контроль |
| **Alpaca / Oanda / Polymarket** | Акции США, Форекс, рынки прогнозов | M1+ | Стакан / котировки | Анализ и Replay |

---

## 🖥 Посмотреть в браузере без установки

Откройте живую витрину **Tyumex Flow**:
👉 **[https://www.tyumextrading.pro/showcase/](https://www.tyumextrading.pro/showcase/)**

- **Рабочее пространство (`ETH · NQ · BTC`):** `ETHUSDT 1m` (полые свечи + торговый модуль), `NQ@XCME` (`1m` / `30s`), `BTCUSDT 15m` со свёрнутыми индикаторами и кластерами.
- **8 доступных инструментов:** `ETHUSDT`, `BTCUSDT`, `XAUUSDT`, `QQQUSDT` (Binance Futures) и `NQ@XCME`, `ES@XCME`, `GC@XCEC`, `6E@XCME` (Finam CME/COMEX).
- **Виртуальный счёт `$10 000`:** честный расчёт лота от стопа (`20` минут на сеанс, до `20` гостей).

---

## 📥 Скачать и проверить

Скачайте актуальный установщик из [**Releases → v4.17.0**](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest) или с сайта [tyumextrading.pro](https://tyumextrading.pro/#download):

| Файл | Платформа | Размер | SHA-256 |
|---|---|---|---|
| `TyumexFlowSetup-4.17.0.exe` | Windows 10 / 11 (x64) | 160,1 МиБ | `94e933bed78ea3d6acb9bd0dd186caaf6db8b139d58cd7f376acbb6c369abc55` |

Проверка контрольной суммы в PowerShell перед запуском:

```powershell
Get-FileHash .\TyumexFlowSetup-4.17.0.exe -Algorithm SHA256
```

## Быстрый старт в Flow 4.6.0

1. Установите Flow. В настройках графика включите торговый модуль и выберите **Бумажный счёт**.
2. Во вкладке **Комиссия** задайте сумму за лот за полный круг или ставки мейкера и тейкера за исполнение. Для моделирования спреда, плеча и проскальзывания откройте **Replay → Настройки бэктеста**.
3. Откройте **Линии**. Перенос стопа восстанавливает заданный RR. Для ручной цели последним переместите TP. Проверьте расходы и подтвердите вход кнопкой **Выставить**.
4. После частичного закрытия сравните **SL итог** и **TP итог**. В истории проверьте комиссию и чистый результат. Фактическое исполнение может отличаться от расчёта.
5. Для биржевой торговли подключите тестовую сеть в **Настройки → Брокеры и биржи**. Убедитесь, что стоп принят биржей. Локальное сопровождение зависит от подключения Flow. Резервный выход по рынку может исполниться по тарифу тейкера.


---

## ❓ Частые вопросы

<details>
<summary><b>Сколько стоит Tyumex Flow и как работает бесплатный период?</b></summary>
<p>Сразу после установки доступно 3 дня полного доступа без регистрации. Привязка личного кабинета добавляет ещё 5 дней, а подключение Telegram-бота — ещё 5 дней (итого до 13 дней бесплатно).</p>
</details>

<details>
<summary><b>Нужен ли MetaTrader для просмотра графиков Binance или CME?</b></summary>
<p>Нет. Криптобиржи и потоки Finam CME/COMEX/MOEX работают сразу из коробки. MT4/MT5 подключаются только если вы хотите отправлять реальные или демо-заявки своему брокеру прямо с графика.</p>
</details>

<details>
<summary><b>Где найти подробную инструкцию?</b></summary>
<p><a href="https://tyumextrading.pro/docs.html">Руководство с поиском по 19 главам</a> · <a href="https://github.com/Tyumex/tyumex-trading-terminal/releases/download/v4.6.0/TyumexFlowGuide.pdf">PDF 4.6.0 (RU)</a></p>
</details>

---

<div align="center">

Если **Tyumex Flow** полезен в вашей торговле, поставьте репозиторию ⭐ **Star** — это помогает развитию проекта!

</div>
