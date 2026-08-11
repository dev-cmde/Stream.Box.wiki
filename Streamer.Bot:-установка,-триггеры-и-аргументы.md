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

# Использование данных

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
| | `%daAmount%` | Сумма в валюте доната ** |
| | `%daAmountMain%` | Сумма в рублях |
| | `%daCurrency%` | Валюта доната (RUB/USD/EUR) |
| | `%daMessage%` / `%message%` | Сообщение к донату |
| | `%daCommission%` | Комиссия покрыта (true/false) * |
| | `%daMediaTitle%` | Название клипа * |
| | `%daMediaUrl%` | URL клипа * |

> `*` — доступно для DonationAlerts.\
> `**` — `%daAmount%` может быть суммой в другой валюте (у DA), а `%daAmountMain%` конвертация в рубли. Остальные сервисы работают с рублями, поэтому `%daAmount%` = `%daAmountMain%`

---

## 📁 Разное

| Триггер | Аргумент | Описание |
|---------|----------|----------|
| **Boosty Подписка** | `%userName%` | Имя пользователя |
| | `%tier%` | Уровень подписки |
| | `%amount%` | Сумма подписки |
| | `%currency%` | Валюта подписки |
| | `%period%` | Период подписки (1 мес., 3 мес.) |
| **Memealerts** | `%message%` | например, "Memealerts: Фокусник купил 5 Мемчиков" |
| **Trula Музыка** | `%message%` | Исполнитель - Название|

> У Boosty нет нормального API, поэтому используется источник данных DonationAlerts

---

## 📝 Примеры шаблонов

| Тип | Шаблон |
|-----|--------|
| **Донат** | `%userName% - %daAmount% %daCurrency%` |
| **Донат** | `%userName% - %daAmountMain% руб. - %message%` |
| **VK подписка (платная)** | `%userName% оформил %tier% - %duration%!` |
| **VK награда** | `%userName% активировал награду "%rewardName%" за %rewardPrice% баллов! %message%` |
| **VK рейд** | `Рейд от %userName% (%viewers% зрителей)!` |
| **Boosty** | `%userName% подписался на Boosty (%tier%) - %amount% %currency% (%period%)` |
| **Memealerts** | `%message%` |
| **Trula Музыка** | `🎵 %message%` |

