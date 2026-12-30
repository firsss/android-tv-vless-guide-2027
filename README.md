# Ключ для Android TV и Smart TV в 2027: настройка Happ TV и INCY TV Relay с пульта без ввода длинных ссылок

> Независимый технический справочник по подключению телевизоров и ТВ-приставок (**Android TV**, **Google TV**, **Mi Box / Mi Stick**, **Яндекс ТВ**, **Samsung Tizen / LG webOS / Hisense VIDAA**) через клиенты **Happ** и **INCY**.

[![GitHub Pages](https://img.shields.io/badge/Docs-GitHub%20Pages-f59e0b?style=flat-square)](https://firsss.github.io/android-tv-vless-guide-2027/)
[![Teletype](https://img.shields.io/badge/Статьи-Teletype-0ea5e9?style=flat-square)](https://teletype.in/@vigilone)

## Почему ввод ссылки с пульта — худший способ

Набирать длинный ключ подписки с пульта телевизора неудобно и почти всегда приводит к опечатке (`404` или «Пустой список»). В 2027 году есть два нормальных способа за 2 минуты:
1. **INCY TV Relay** — телевизор показывает 8-значный код, вы вводите его на телефоне, и подписка прилетает на ТВ автоматически.
2. **Happ TV (QR / импорт с телефона)** — сканируете QR-код в приложении Happ на смартфоне или отправляете ссылку через локальную сеть.

---

## Где взять ключ подписки для телевизора (1 ключ на ТВ + 4 устройства)

Отдельную подписку на телевизор покупать не нужно: один ключ работает одновременно до **5 устройств** (телевизор + смартфоны + ПК), оплата разовая по СБП или карте РФ без Telegram и скрытых автосписаний:

- **Витрина под Happ TV / Android TV (СБП / карта РФ):** [gethapp.win/access](https://gethapp.win/access?utm_source=github&utm_medium=parasite&utm_campaign=gh_tv_2027)
- **Витрина под INCY TV Relay (СБП / карта РФ):** [incykey.sbs/access](https://incykey.sbs/access?utm_source=github&utm_medium=parasite&utm_campaign=gh_tv_2027)

| Тариф (5 устройств, 2 ТБ/мес) | Цена | За месяц |
|---|---:|---:|
| 1 месяц | **299 ₽** | 299 ₽ |
| 3 месяца (оптимально) | **749 ₽** | **250 ₽** |
| 6 месяцев | **1 399 ₽** | 233 ₽ |
| 12 месяцев | **2 499 ₽** | 208 ₽ |

---

## Пошаговая настройка на Android TV / Google TV / Mi Box

### Вариант 1 — через INCY (самый быстрый, по 8-значному коду)
1. Установите клиент **INCY** из Google Play (или APK с официального GitHub INCY-DEV) на ТВ-приставку/телевизор.
2. Откройте раздел **TV Relay** — на экране телевизора появится 8-значный код.
3. Откройте страницу активации на телефоне, введите код с экрана ТВ и вставьте свою ссылку-подписку ([подробнее на incykey.sbs/incy-na-televizor](https://incykey.sbs/incy-na-televizor?utm_source=github&utm_medium=parasite&utm_campaign=gh_tv_2027)).
4. Список серверов появится на телевизоре автоматически — выберите ближайшую локацию и подключитесь.

### Вариант 2 — через Happ (Android TV)
1. Скачайте свежий APK Happ для Android TV ([инструкция и загрузки на gethapp.win/skachat-happ](https://gethapp.win/skachat-happ?utm_source=github&utm_medium=parasite&utm_campaign=gh_tv_2027)).
2. Установите через Downloader / Send Files to TV / USB-флешку.
3. Передайте ссылку-подписку с телефона через QR/локальный импорт в Happ, выберите сервер и включите туннель.

### Samsung (Tizen), LG (webOS) и Hisense (VIDAA)
В закрытые ОС телевизоров напрямую Xray-клиенты не ставятся. Рабочие варианты:
- Подключить недорогую приставку **Android TV / Google TV** (Xiaomi Mi Stick 4K, Google Chromecast, Realme Stick) и поставить Happ или INCY — самое стабильное решение.
- Подробнее про ограничения и схемы подключения: [incykey.sbs/incy-na-smart-tv-samsung-lg](https://incykey.sbs/incy-na-smart-tv-samsung-lg?utm_source=github&utm_medium=parasite&utm_campaign=gh_tv_2027) и [incykey.sbs/incy-na-hisense-vidaa](https://incykey.sbs/incy-na-hisense-vidaa?utm_source=github&utm_medium=parasite&utm_campaign=gh_tv_2027).

---

## Частые проблемы на телевизоре

- **Видео буферизуется или не грузит 4K:** переключитесь на ближайшую европейскую локацию и убедитесь, что ТВ подключён к Wi-Fi 5 ГГц или по кабелю Ethernet.
- **«Превышен лимит устройств» (HWID):** удалите неиспользуемые устройства в личном кабинете (`client.vigils.ru`, вход по коду из почты заказа) и обновите подписку на ТВ.
- **Сбросилось время после отключения розетки:** включите «Дата и время сети» в настройках Android TV (расхождение >30 сек ломает TLS).
