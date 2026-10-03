# Установка интеграции
**1. Скачайте файлы [Stream.Box.Main.sb](https://github.com/dev-cmde/Stream.Box/blob/main/Stream.Box.Main.sb) и [StreamBoxBridge.dll](https://github.com/dev-cmde/Stream.Box/blob/main/StreamBoxBridge.dll)**
- Файл StreamBoxBridge.dll нужно положить в папку dlls внутри вашей папки со Streamer.Bot
- Файл Stream.Box.Main.sb импортируйте в Streamer.Bot через меню Import

**2. Создайте экшены или отредактируйте старые, назначьте триггеры**
- Готовые примеры экшенов находятся в файле [Stream.Box.Examples.sb](https://github.com/dev-cmde/Stream.Box/blob/main/Stream.Box.Examples.sb) - можете также импортировать и использовать
<br/>

> [!IMPORTANT]
> **Включите Auto Connect клиента в Streamer.Bot:**\
> Боковое меню - Servers/Clients - Custom WebSocket Clients. Откройте настройки клиента "StreamBox Main", включите Auto Connect и Reconnect

> [!NOTE]
> Триггеры автоматически появятся в разделе Custom при запуске Stream.Box


---

# Использование данных в Streamer.Bot

## 📁 VK Видео Live

| Триггер | Аргумент | Описание |
|---------|----------|----------|
| **VKLive Подписка (бесплатная)** | `%userName%` | Имя пользователя |
| **VKLive Подписка (платная)** | `%userName%` | Имя пользователя |
| | `%tier%` | Уровень подписки |
| | `%duration%` | Длительность (1 мес., 3 мес.) |
| **VKLive Рейд** | `%userName%` | Имя стримера |
| | `%viewers%` | Количество зрителей |
| **Награда: {название}** | `%userName%` | Имя пользователя |
| | `%rewardName%` | Название награды |
| | `%rewardPrice%` | Стоимость в баллах |
| | `%message%` | Сообщение пользователя |

> ⚠️ **Статус:** Награды — протестированы. Подписки (бесплатная/платная) и рейды — требуют проверки.

---

## 📁 Донаты

> Все донатные сервисы используют **одинаковый набор аргументов**.

| Триггер | Аргумент | Описание |
|---------|----------|----------|
| **Любой донатный триггер** | `%userName%` | Имя пользователя |
| | `%daAmount%` | Сумма в валюте доната * |
| | `%daAmountMain%` | Сумма в рублях |
| | `%daCurrency%` | Валюта доната (RUB/USD/EUR) |
| | `%daMessage%` / `%message%` | Сообщение к донату |

> `*` — `%daAmount%` может быть суммой в другой валюте (у DA), а `%daAmountMain%` конвертация в рубли. Остальные сервисы работают с рублями, поэтому `%daAmount%` = `%daAmountMain%`

---

## 📁 MemeAlerts

> MemeAlerts имеет три типа событий: донаты в рублях, пополнение коинов и отправка стикеров. Донаты работают как остальные, просто находятся во вкладке MemeAlerts для простоты.

### Пополнение коинов

| Триггер | Аргумент | Описание |
|---------|----------|----------|
| **MemeAlerts Пополнение коинов** | `%userName%` | Имя покупателя |
| | `%amount%` | Количество купленных коинов |
| | `%price%` | Потрачено рублей |
| | `%priceCurrency%` | Валюта покупки (RUB) |
| | `%currencyName%` | Название коинов канала (Мемчиков, Мемчика, ...) |

### Стикеры

| Триггер | Аргумент | Описание |
|---------|----------|----------|
| **MemeAlerts Стикер** | `%userName%` | Имя отправителя |
| | `%stickerName%` | Название стикера |
| | `%stickerType%` | Тип: `STICKER` / `FULLSCREEN_STICKER` / `MEME_CANNON` |
| | `%stickerCount%` | Количество (только для `MEME_CANNON`) |
| | `%amount%` | Цена в коинах |
| | `%currency%` | Название коинов в нужном склонении (Мемчиков, Мемчика, ...) |

> **Типы стикеров:**
> - `STICKER` — обычный стикер.
> - `FULLSCREEN_STICKER` — стикер на весь экран.
> - `MEME_CANNON` — мем-пушка с количеством (поле `%stickerCount%`).

> ⚠️ **Донаты коинами** относятся к трате внутренней валюты, а не к реальным деньгам. Поэтому в стримербот не отправляются.

---

## ⌛ Разное
**Boosty** - нет нормального API, подписки связаны с VK Видео Live. Когда-нибудь сделают нормально (нет).

---

## 📝 Примеры шаблонов

| Тип | Шаблон |
|-----|--------|
| **Донат** | `%userName% поддержал на %daAmount% %daCurrency%` |
| **Донат** | `%userName% - %daAmountMain% руб. %message%` |
| **MemeAlerts — донат в рублях** | `%userName% закинул %daAmount% %daCurrency%. %message%` |
| **MemeAlerts — пополнение коинов** | `%userName% купил %amount% %currencyName% за %price% руб. Спасибо!` |
| **MemeAlerts — стикер** | `%userName% прилепил стикер "%stickerName%" за %amount% %currency%` |
| **MemeAlerts — фуллскрин** | `%userName% показал на весь экран "%stickerName%"` |
| **MemeAlerts — мем-пушка** | `%userName% запустил мем-пушку "%stickerName%" x%stickerCount%!` |
| **VK подписка (платная)** | `%userName% оформил %tier% - %duration%!` |
| **VK награда** | `%userName% активировал награду "%rewardName%" за %rewardPrice% баллов! %message%` |
| **VK рейд** | `Рейд от %userName% (%viewers% зрителей)!` |
