<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-banner-ru-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/hero-banner-ru-light.png">
  <img alt="Tyumex Standard Dual — Торговый и аналитический терминал для Windows" src="docs/media/hero-banner-ru-dark.png" width="100%">
</picture>

<br>

**Торговля и аналитика в одном приложении для Windows: секундные свечи из тиков, кластерный объём, стакан на 300 уровней, симулятор реплея, исполнение через MetaTrader 4/5 и Bybit и Telegram-оповещения.**

<br>

[![Живое демо](https://img.shields.io/badge/Живое_демо-Открыть_в_браузере-2EACBC?style=for-the-badge&logo=googlechrome&logoColor=white)](https://demo.tyumextrading.pro/)
[![Скачать v1.0.262](https://img.shields.io/badge/Скачать-v1.0.262_Windows-D4A14B?style=for-the-badge&logo=windows&logoColor=05080F)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Сайт](https://img.shields.io/badge/Сайт-tyumextrading.pro-1F2937?style=for-the-badge)](https://tyumextrading.pro/)
[![Telegram](https://img.shields.io/badge/Telegram-@Tyumex__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Tyumex_bot)
[![Обсуждения](https://img.shields.io/badge/Сообщество-Discussions-6E40C9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tyumex/tyumex-trading-terminal/discussions)

[![GitHub Stars](https://img.shields.io/github/stars/Tyumex/tyumex-trading-terminal?style=flat-square&color=D4A14B)](https://github.com/Tyumex/tyumex-trading-terminal/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/Tyumex/tyumex-trading-terminal?style=flat-square&label=релиз&color=2EACBC)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Tyumex/tyumex-trading-terminal/total?style=flat-square&label=скачивания&color=10B981)](https://github.com/Tyumex/tyumex-trading-terminal/releases)
[![Platform](https://img.shields.io/badge/платформа-Windows_10_%2F_11_x64-1F2937?style=flat-square)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)
[![License](https://img.shields.io/badge/лицензия-Proprietary-374151?style=flat-square)](LICENSE)

<br>

[🇺🇸 English version](README.md) · [Живое демо](#-посмотреть-без-установки) · [Два пространства](#-два-пространства-в-одном-приложении) · [Источники данных](#-рынки-и-источники-данных) · [Скачать](#-скачать-и-проверить) · [Безопасность](#-безопасность-и-приватность) · [FAQ](#-частые-вопросы) · [Discussions](https://github.com/Tyumex/tyumex-trading-terminal/discussions)

<br>

[![Tyumex Standard Dual в работе на живых данных](docs/demo-live.gif)](https://demo.tyumextrading.pro/)

<sub>Это реальная запись публичного демо, а не макет: живые биржевые потоки, кластерный объём внутри свечи, зоны Tyumex и стакан на 300 уровней. Щелчок по картинке открывает терминал в браузере.</sub>

</div>

---

> **Примечание:** В этом репозитории публикуются официальный установщик для Windows, контрольные суммы SHA-256, документация, журнал релизов и трекер сообщества. Исходный код приложения является проприетарным и не входит в публичный пакет (см. [LICENSE](LICENSE)).

---

## ⚡ Два пространства в одном приложении

**Tyumex Standard Dual** объединяет быстрый торговый терминал и отдельное аналитическое пространство в одной программе (в версии `v1.0.262` по умолчанию включён обновлённый Pro-интерфейс):

| Пространство | Для чего создано | Основные возможности |
|---|---|---|
| **Торговый терминал** | Внутридневная торговля, анализ потока ордеров и работа с брокерами | Мультичарт (1–8 панелей), секундные свечи **20s / 30s**, **кластерный объём**, **стакан на 300 уровней**, зоны Tyumex, торговля через **MT4 / MT5 и Bybit**, риск-планер от стопа, серверный лимит убытка на день, копировщик сделок и **Telegram-оповещения** |
| **Аналитика** | Структура рынка, индикаторы и разбор сценариев | Независимая вкладка с графиками, техническими индикаторами и анализом истории — остаётся доступной даже в режиме просмотра |

---

## 📸 Галерея возможностей

<table>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-dual.png" alt="Два пространства: Торговля и Аналитика" width="100%">
      <p align="center"><b>Два пространства</b> — мгновенное переключение между торговлей и аналитикой</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-orderflow.png" alt="Кластерный объём, секундные свечи и стакан 300 уровней" width="100%">
      <p align="center"><b>Кластеры и стакан</b> — свечи 20s/30s, объём внутри бара и стакан 300 уровней</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/media/feature-trading.png" alt="Торговый модуль и расчёт риска" width="100%">
      <p align="center"><b>Торговый модуль</b> — компактная панель, лот от стоп-лосса и Safe Mode</p>
    </td>
    <td width="50%">
      <img src="docs/media/feature-replay.png" alt="Симулятор реплея истории" width="100%">
      <p align="center"><b>Симулятор реплея</b> — отработка входов по истории с биржевым плечом</p>
    </td>
  </tr>
</table>

---

## 🌐 Рынки и источники данных

На каждую панель в одном окне можно вывести свой источник, инструмент и таймфрейм:

| Источник | Инструменты | Секундные свечи (`20s` / `30s`) | Кластеры и стакан | Торговля | Настройка |
|---|---|---|---|---|---|
| **Binance** | Spot и USD-M Futures | Из тиков + достройка из M1 | Кластеры + стакан 300 уровней | Анализ и реплей | Работает сразу |
| **Bybit** | Spot и USDT Perpetual | Из тиков + достройка из M1 | Кластеры + стакан | Реальные заявки (ключ в DPAPI) | Опционально API-ключ |
| **Биржевой API** | CME (напр. `NQ@XCME`) и MOEX | Из тиков + достройка из M1 | Кластеры + уровни глубины | Личный токен (опционально) | Работает сразу |
| **MetaTrader 5** | До 4 локальных терминалов брокера | Из тиков + достройка из M1 | Уровни в стиле стакана | Полная торговля с графика | Путь к `terminal64.exe` |
| **MetaTrader 4** | До 4 локальных терминалов брокера | Из потока + M1 | — (в MT4 нет стакана) | Полная торговля с графика | Путь к `terminal.exe` |

---

## 🛠 Ключевые возможности

### 📊 Графики и поток ордеров
- **Независимые панели** — от 1 до 8 графиков в одном окне; каталог инструментов кэшируется на диск для быстрого поиска.
- **Мгновенный старт на секундных ТФ** — свечи `20s` и `30s` строятся из тиков и сразу достраиваются из минутной истории при открытии.
- **Полная линейка таймфреймов** — `20s`, `30s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1D`, а также структурные режимы Renko / Range.
- **Кластерный объём и стакан** — объём по ценам внутри каждой свечи с автоподбором подписей, сессионные уровни, зоны Tyumex и стакан на 300 уровней.
- **12 инструментов разметки** — трендовая, луч, горизонталь, вертикаль, прямоугольник, эллипс, треугольник, стрелка, текст, измеритель, выделение и ластик. Разметка привязана к цене и времени.
- **Встроенные индикаторы** — `SMA`, `EMA`, `RSI`, `MACD`, `Bollinger Bands`, а также **Robot EE** и настройка цветовых палитр.

### 🎯 Торговля, риск-контроль и реплей
- **Сделки прямо с графика** — рыночные и перетаскиваемые отложенные ордера для **MetaTrader 4/5** и **Bybit** (Spot без займов и USDT Perpetual).
- **Планировщик от стоп-лосса** — задайте стоп на графике (или по экстремуму 3 последних свечей / фиксированным пунктам), и лот пересчитается от процента депозита, суммы в деньгах или фиксированного объёма.
- **Защита позиций** — SL и TP до отправки заявки, автоперевод в **безубыток**, **Safe Mode**, частичное и полное закрытие с графика.
- **Серверный дневной лимит убытка** — лимит для реального счёта фиксируется на сервере; сбросить его локально нельзя. Блокировка останавливает только новые входы, закрытие и защита продолжают работать.
- **Копировщик сделок** — зеркалирование сделок с мастер-счёта на счета-последователи с пересчётом объёма под баланс и риск каждого счёта.
- **Симулятор реплея** — прогон истории по свечам с биржевым расчётом комиссии, плеча и риска.

### 🔔 Оповещения и Robot EE
- **Telegram-алерты и звук** — мгновенные уведомления в [@Tyumex_bot](https://t.me/Tyumex_bot) при пересечении ценой уровня или касании зоны Tyumex; звук на компьютере настраивается отдельно.
- **Robot EE** — откройте **«Индикаторы» → Robot EE**, чтобы видеть потенциальные точки входа на закрытых свечах (все сигналы или по одной виртуальной позиции, со звуковым алертом).

<div align="center">

[![Robot EE — Разбор сделок на Nasdaq и доработка с ИИ](docs/media/robot-ee-card.png)](https://youtu.be/gAj_rxBEuRc)

<sub>🎬 <b>Смотреть на YouTube:</b> разбор сделок на Nasdaq, доработка Robot EE с ИИ и проверка сигналов на истории.</sub>

</div>

---

## 🌍 Посмотреть без установки

Публичное демо работает прямо в браузере, без скачивания и регистрации:

👉 **[demo.tyumextrading.pro](https://demo.tyumextrading.pro/)** *(также встроено на главной странице [tyumextrading.pro](https://tyumextrading.pro/))*

- **Три окна на живых данных:** `BTCUSDT 1m` (стакан 300 уровней + кластеры), `XAUUSDT 1m` (торговый модуль) и `NQ@XCME 30s` (биржевой API).
- **Настоящий риск-планер:** считает лот от риска и выставляет SL/TP на графике (на отправку ордера отвечает «доступно в платной версии» — реальные заявки не уходят).
- **Условия сеанса:** 20 минут, до 20 посетителей одновременно; место освобождается через 90 секунд после закрытия вкладки.

---

## 📦 Скачать и проверить

| Параметр | Значение |
|---|---|
| **Версия** | `1.0.262` (Standard Dual) |
| **Установщик** | `TyumexStandardDualSetup-1.0.262.exe` |
| **Размер** | `138.2 MB` |
| **Платформа** | Windows 10 / 11 (64-бит) |
| **SHA-256** | `9F4CFA7BFD45EE2F83DF7B0007735B5150E29C28217CAAA74C0043553E150C68` |

👉 **[Скачать последний релиз (`v1.0.262-standard-dual`)](https://github.com/Tyumex/tyumex-trading-terminal/releases/latest)**

Проверьте целостность файла в PowerShell перед запуском:

```powershell
Get-FileHash .\TyumexStandardDualSetup-1.0.262.exe -Algorithm SHA256
```

Хеш должен точно совпасть с `9F4CFA7BFD45EE2F83DF7B0007735B5150E29C28217CAAA74C0043553E150C68`.

### Быстрая установка
1. Скачайте `TyumexStandardDualSetup-1.0.262.exe` и сверьте контрольную сумму SHA-256.
2. Запустите установщик (путь по умолчанию: `%LOCALAPPDATA%\Programs\Tyumex Standard Dual`). Отдельные Python или Node.js не требуются.
3. Запустите **Tyumex Standard Dual** и активируйте персональный код из [@Tyumex_bot](https://t.me/Tyumex_bot) или [личного кабинета](https://tyumextrading.pro/cabinet.html).
4. **Криптобиржи и API:** просто выберите источник и тикер в шапке графика — котировки пойдут сразу.
5. **MetaTrader 4 / 5:** откройте настройки и укажите путь к запущенному и авторизованному `terminal64.exe` (MT5) или `terminal.exe` (MT4).

> В Standard Dual (`v1.0.253+`) встроена проверка подписанных обновлений. Установка новой версии поверх текущей сохраняет все настройки и раскладки.

---

## 🔑 Режимы доступа

Терминал открывается и без кода, но загрузка новых котировок и отправка заявок требуют действующего кода доступа (выдаётся на 28 дней через [@Tyumex_bot](https://t.me/Tyumex_bot), либо 7-дневный триал на [tyumextrading.pro](https://tyumextrading.pro/)).

| Режим | Что доступно |
|---|---|
| **Полный** | Все графики, кластеры, реплей и торговля на демо-счетах |
| **Партнёр** | Всё из Полного режима + один привязанный реальный счёт брокера |
| **Просмотр** | Только минутные графики; торговля и закрытые функции отключены (вкладка Аналитика остаётся доступной) |

> **Гарантия безопасности:** Уже открытые позиции **всегда** можно закрыть и защитить даже при истёкшем коде — ключ никогда не запирает вас в сделке.

---

## 🔒 Безопасность и приватность

- **Только `127.0.0.1`:** локальный интерфейс не открывается в локальную сеть и интернет.
- **Защита от веб-атак:** проверка DNS-rebinding, заголовки `Content-Security-Policy` и CSRF-защита не пускают сторонние сайты к локальному серверу.
- **Шифрование Windows DPAPI:** ключи API и данные брокера шифруются средствами Windows и привязаны к вашей учётной записи. Ключи Bybit не требуют прав на вывод средств.
- **Приватность:** логины, номера счетов и локальные пути не покидают ваш компьютер.
- **Подписанные обновления:** оболочка проверяет RSA-подпись манифеста перед обновлением.

Подробнее о политике безопасности — в [SECURITY.md](SECURITY.md).

---

## ❓ Частые вопросы

<details>
<summary><b>Можно ли попробовать терминал бесплатно?</b></summary>
Да. Вы можете открыть живое демо в браузере на <a href="https://demo.tyumextrading.pro/">demo.tyumextrading.pro</a> без регистрации или оформить 7-дневный пробный доступ на <a href="https://tyumextrading.pro/">tyumextrading.pro</a>.
</details>

<details>
<summary><b>Почему в репозитории нет исходного кода приложения?</b></summary>
Tyumex Standard Dual — проприетарный коммерческий продукт. В репозитории публикуются проверенные установщики для Windows, контрольные суммы, документация и площадка для обратной связи сообщества.
</details>

<details>
<summary><b>Как устроена торговля через MetaTrader 4 / 5?</b></summary>
Ваш локальный терминал MT4 или MT5 остаётся запущенным и авторизованным на ПК. Логины и пароли брокера остаются внутри MetaTrader, а Tyumex отправляет заявки локально в выбранный слот.
</details>

<details>
<summary><b>Что будет, если код доступа истечёт при открытой сделке?</b></summary>
Вы всегда сможете закрыть, частично закрыть или сопроводить уже открытые позиции. На паузу встают только новые входы и загрузка новых котировок.
</details>

<details>
<summary><b>Это сигнальный сервис или торговый робот?</b></summary>
Нет. Это рабочее место трейдера. Индикатор Robot EE подсвечивает возможные сигналы на закрытых свечах, но все торговые решения и ответственность остаются за вами.
</details>

<details>
<summary><b>Есть ли версия для macOS или Linux?</b></summary>
Нет, десктопный терминал выпускается для Windows 10 и 11 (64-бит). При этом живое демо в браузере и личный кабинет работают с любого устройства.
</details>

---

## 🌐 Официальный сайт и обзоры возможностей

- [Официальный сайт Tyumex Terminal](https://tyumextrading.pro/) · [English version](https://tyumextrading.pro/en.html)
- [Кластерный объём и футпринт](https://tyumextrading.pro/cluster-volume.html)
- [Секундные свечи 20s/30s, Renko и Range](https://tyumextrading.pro/second-candles.html)
- [Торговля в MetaTrader 4 и 5 с графика и контроль риска](https://tyumextrading.pro/metatrader-trading.html)
- [Парный симулятор реплея истории](https://tyumextrading.pro/replay-simulator.html)
- [Брокеры-партнёры (Tickmill и RoboForex)](https://tyumextrading.pro/brokers.html)

---

## 💬 Сообщество, поддержка и лицензия

- **Обсуждения и идеи:** [GitHub Discussions](https://github.com/Tyumex/tyumex-trading-terminal/discussions) — вопросы по настройке, идеи функций и обмен опытом.
- **Сообщить об ошибке:** [Создать Issue](https://github.com/Tyumex/tyumex-trading-terminal/issues/new/choose) *(не публикуйте номера счетов, API-ключи и коды доступа)*.
- **Коды доступа и поддержка:** [@Tyumex_bot](https://t.me/Tyumex_bot) · [tyumextrading.pro](https://tyumextrading.pro/).
- **Лицензия:** Проприетарное коммерческое ПО. Полный текст условий — в [LICENSE](LICENSE).

<div align="center">

<br>

### ⭐ Если проект полезен для вашей торговли — поддержите репозиторий звездой!

<a href="https://star-history.com/#Tyumex/tyumex-trading-terminal&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Tyumex/tyumex-trading-terminal&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Tyumex/tyumex-trading-terminal&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Tyumex/tyumex-trading-terminal&type=Date" width="640" />
  </picture>
</a>

</div>
