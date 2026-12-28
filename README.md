### Самвел Товмасян — Инженерная автоматизация бизнеса (`BuznesRadar`)

Самозанятый разработчик-автоматизатор (НПД, договор, чеки). Проектирую автономные контуры автоматизации для малого и среднего бизнеса в РФ и работаю по White Label с digital-агентствами — без привязки к зарубежным конструкторам и скрытых подписок.

#### Основной стек и направления
- **[Боты для Telegram и мессенджера MAX](https://buznesradar.ru/boty-max-telegram/):** Python (`aiogram 3`, `maxapi`), Docker, PostgreSQL/SQLite, приём оплат ЮKassa, очереди доставки без потери сообщений (Zero-Drop Outbox).
- **[Telegram Mini Apps (TMA) + CRM](https://buznesradar.ru/telegram-mini-app/):** нативные веб-приложения внутри Telegram с серверной защитой от двойного бронирования (`BEGIN IMMEDIATE` / `Advisory Locks`) и синхронизацией с CRM.
- **[Отказоустойчивые интеграции CRM](https://buznesradar.ru/integraciya-crm-n8n/):** self-hosted `n8n` + `PostgreSQL` на российских VPS — передача заявок с сайтов (Tilda, WordPress, OpenCart, HTML) и ботов в **amoCRM** и **Битрикс24** без дублей, с антиспамом и алертами при сбоях API.
- **[Перенос расчётов из Excel в PostgreSQL](https://buznesradar.ru/excel-v-postgresql/):** детерминированные расчёты в коде, роли доступа, журнал правок и привычная выгрузка в `.xlsx` / PDF.
- **152-ФЗ и отказоустойчивость:** размещение контуров в РФ, шифрованные оффсайт-бэкапы БД (`age` + Яндекс.Диск / РФ S3).

#### Живые стенды и открытые материалы
- Сайт и техразборы: [buznesradar.ru](https://buznesradar.ru) · **[Все кейсы и живые стенды](https://buznesradar.ru/cases/)**
- Открытая архитектура буферной очереди: [safe-buffer-architecture](https://github.com/Samvel-cyber1/safe-buffer-architecture)
- Open-source стартер (Python stdlib, MIT): [outbox-hmac-webhook-starter](https://github.com/Samvel-cyber1/outbox-hmac-webhook-starter) — SQLite WAL Outbox + `HMAC-SHA256` (`±300s`) + защита от дублей и переплат
- Живое демо **Telegram Mini App + Live CRM**: [@DentalClinDemoBot](https://t.me/DentalClinDemoBot) · [Виджет](https://buznesradar.ru/tma/) · [CRM-пульт](https://buznesradar.ru/crm/)
- Бот-шоурум в российском мессенджере **MAX**: [max.ru/se13290172_1_bot](https://max.ru/se13290172_1_bot)
- Бот-шоурум и PDF-гайды в **Telegram**: [@BuznesRadar_Bot](https://t.me/BuznesRadar_Bot)

### Живой двухдоменный E-commerce стенд (OpenCart 3 → HMAC-SHA256 → Outbox + Live CRM)
- Магазин OpenCart 3 (виджет подбора + реальная корзина): https://www.megafaza.ru/
- Отдельная принимающая система (буфер Outbox + read-only Live CRM): https://buznesradar.ru/ecom-crm/

Что можно проверить руками: имитация сбоя CRM (`HTTP 503`), повторная отправка того же `event_id` (раздельные счётчики попыток и дублей), подписанная HMAC-оплата прямо из виджета, инвариант `paid_rub <= total_rub` (`overpayment_review`), сценарий «оплата пришла раньше сделки» (`pending_match -> matched_delayed`) и Sandbox вебхука эквайринга для любых заказов, включая `OC-*` из корзины OpenCart.

#### Площадки и контакты
- **Яндекс Карты / Яндекс Бизнес:** [BuznesRadar (46132605670)](https://yandex.ru/maps/org/buznesradar/46132605670/)
- **Яндекс Услуги:** [SamvelTovmasyan-3501274](https://uslugi.yandex.ru/profile/SamvelTovmasyan-3501274)
- **Freelance.ru:** [freelance.ru/heardbigod](https://freelance.ru/heardbigod)
- **Workspace.ru (кейсы):** [workspace.ru/id/samvel-tovmasyan](https://workspace.ru/id/samvel-tovmasyan/)
- **Kwork:** [kwork.ru/user/samoto81](https://kwork.ru/user/samoto81)
- **Telegram:** [@pomogator911](https://t.me/pomogator911)
- **Email:** samvel@buznesradar.ru
