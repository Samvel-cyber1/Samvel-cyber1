### Самвел Товмасян — Инженерная автоматизация бизнеса (`BuznesRadar`)

Самозанятый разработчик-автоматизатор (НПД, договор, чеки). Проектирую автономные контуры автоматизации для малого и среднего бизнеса в РФ и работаю по White Label с digital-агентствами — без привязки к зарубежным конструкторам и скрытых подписок.

#### Основной стек и направления
- **Боты для Telegram и мессенджера MAX:** Python (`aiogram 3`, `maxapi`), Docker, PostgreSQL/SQLite, приём оплат ЮKassa, очереди доставки без потери сообщений (Zero-Drop Outbox).
- **Telegram Mini Apps (TMA) + CRM:** нативные веб-приложения внутри Telegram с серверной защитой от двойного бронирования (`BEGIN IMMEDIATE` / `Advisory Locks`) и синхронизацией с CRM.
- **Отказоустойчивые интеграции CRM:** self-hosted `n8n` + `PostgreSQL` на российских VPS — передача заявок с сайтов (Tilda, WordPress, HTML) и ботов в **amoCRM** и **Битрикс24** без дублей, с антиспамом и алертами при сбоях API.
- **Перенос расчётов из Excel в PostgreSQL:** детерминированные расчёты в коде, роли доступа, журнал правок и привычная выгрузка в `.xlsx` / PDF.
- **152-ФЗ и отказоустойчивость:** размещение контуров в РФ, шифрованные оффсайт-бэкапы БД (`age` + Яндекс.Диск / РФ S3).

#### Живые стенды и открытые материалы
- Сайт и техразборы: [buznesradar.ru](https://buznesradar.ru)
- Открытая архитектура буферной очереди: [safe-buffer-architecture](https://github.com/Samvel-cyber1/safe-buffer-architecture)
- Живое демо **Telegram Mini App + Live CRM**: [@DentalClinDemoBot](https://t.me/DentalClinDemoBot) · [Виджет](https://buznesradar.ru/tma/) · [CRM-пульт](https://buznesradar.ru/crm/)
- Бот-шоурум в российском мессенджере **MAX**: [max.ru/se13290172_1_bot](https://max.ru/se13290172_1_bot)
- Бот-шоурум и PDF-гайды в **Telegram**: [@BuznesRadar_Bot](https://t.me/BuznesRadar_Bot)

#### Площадки и контакты
- **Workspace.ru (кейсы):** [workspace.ru/id/samvel-tovmasyan](https://workspace.ru/id/samvel-tovmasyan/)
- **Kwork:** [kwork.ru/user/samoto81](https://kwork.ru/user/samoto81)
- **Telegram:** [@pomogator911](https://t.me/pomogator911)
- **Email:** samvel@buznesradar.ru
