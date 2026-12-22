# Vilibrity — технические заметки

Дополнение к клиентскому кейсу [`CASE_STUDY.md`](./CASE_STUDY.md) и странице [`index.html`](./index.html). Для технических собеседований и обсуждения архитектуры.

---

## 1. Цифры проекта

| Метрика | Значение |
|---|---|
| HTTP + WebSocket эндпоинтов | 198 (196 REST + 2 WS) |
| API-модулей | 20 |
| Таблиц PostgreSQL | 104 (91 users + 13 anime) |
| Идемпотентных SQL-миграций | 43+ |
| Строк кода | ~53 000 (backend ~20k, frontend ~29k, collector ~4k) |
| Файлов кода | ~225 (72 Python, 148 TS/TSX) |
| Клиентских маршрутов | 33 |
| Пасхалок и ивентов | 15 + 3 |
| Промо-клипов в конвейере | 6 |

---

## 2. Стек

**Frontend:** React 19, TypeScript, Vite 8, React Router 7, hls.js, Framer Motion, lucide-react

**Backend:** FastAPI, SQLAlchemy 2 (async), asyncpg, Pydantic v2, JWT в HttpOnly cookie, APScheduler, WebSockets, Web Push (VAPID)

**Данные:** PostgreSQL × 2 (users / anime), идемпотентный `schema_guard`, идемпотентные upsert'ы коллектора

**Контент-пайплайн:** Python + asyncpg, Shikimori GraphQL, Kodik, AniList, AnimeThemes (через `curl-cffi` из-за Cloudflare), ffmpeg

**Инфраструктура:** Docker Compose, Nginx (rate limiting по зонам, security-заголовки), systemd, VPS

**Интеграции:** Telegram Bot (aiogram 3), Platega (платежи), «Мой налог» (чеки), Web Push

**Промо-конвейер:** Playwright (HTML-сториборд → кадры), ffmpeg, процедурная музыка и SFX, ducking под озвучку, MP4 1080×1920

---

## 3. Архитектура

```
                 ┌──────────────────────────────┐
                 │  React 19 + TS + Vite        │
                 │  hls.js · Framer · Router 7  │
                 └──────────────┬───────────────┘
                                │ HTTPS / WSS
                 ┌──────────────▼───────────────┐
                 │  Nginx                       │
                 │  rate-limit · security hdr   │
                 │  статика · прокси API        │
                 └──────┬───────────────┬───────┘
                        │               │
          ┌─────────────▼─────┐   ┌─────▼──────────────┐
          │ FastAPI (uvicorn) │──▶│ WebSocket Rooms    │
          │ 20 API-модулей    │   │ live-sync плеера   │
          └───┬───────────┬───┘   └────────────────────┘
              │           │
   ┌──────────▼──┐   ┌────▼─────────────┐      ┌─────────────────────┐
   │ users DB    │   │ anime DB         │◀─────│ Collector v4        │
   │ 91 таблица  │   │ 13 таблиц        │      │ Shikimori→Kodik→    │
   └─────────────┘   └──────────────────┘      │ AniList→AnimeThemes │
                                                └──────────┬──────────┘
                                                           │
                                                ┌──────────▼──────────┐
                                                │ /static/anime/<id>/ │
                                                │ poster · banner ·   │
                                                │ opening · frames    │
                                                └─────────────────────┘
```

**Почему две БД:** пользовательские данные и тяжёлый каталог обновляются с разной частотой и разными воркерами коллектора. Разделение даёт независимые миграции, предсказуемые блокировки и отдельный деплой.

---

## 4. Детали ключевых решений

### Real-time комнаты

- Инварианты: `playback_time`, `updated_at`, `is_playing`; live-позиция = `playback_time + (NOW() − updated_at)` при воспроизведении.
- Рассылка `player_sync` раз в 10 секунд с `server_time` мс; клиент компенсирует RTT.
- Grace-период 20 секунд, фоновая зачистка каждые 5 секунд; явный выход удаляет участника сразу.
- Короткоживущая сессия БД на каждое WS-сообщение — пул не удерживается на всё время жизни сокета.
- Права хоста: смена эпизода/озвучки, передача роли, кик, бан. Бан-лист в БД.
- Состояние в памяти процесса → `uvicorn --workers 1`. Масштабирование: Redis Pub/Sub + sticky sessions.

### Коллектор

- Shikimori (GraphQL + REST) → Kodik (обязательная проверка озвучек, кроме `announced`) → AniList (баннер, fallback постера) → AnimeThemes (опенинги).
- Медиа: `backend/static/anime/<id>/poster|banner|opening|<episode>.ext`; в БД — `/static/anime/...`.
- Режимы: `--full`, `--update`, `--media-only`, `--smart`; флаги `--no-images`, `--no-opening`.
- Лимиты: количество/объём опенингов, минимальный свободный диск, целевая высота 720p, фильтры по году и рейтингу.
- Приоритет `--update`: онгоинги → популярные/рекомендуемые → свежие.
- Идемпотентные upsert'ы, чекпоинты, `collector_log`.
- 18+ контент: отдельные таблицы `hentai_*`, `age_rating` и `is_adult` в `anime`.

### Профиль вкусов

- Источники: коллекция (`watched` 1.0, `watching` 0.7, `planned` 0.15, `on_hold` 0.4, `dropped` 0.25), накопленные секунды просмотра, оценки (≥8 усиливают сигнал).
- Измерения: жанр, студия, год, формат.
- Recency decay: `0.5 ** (дней / 90)`, нижняя граница 0.05.
- `TASTE_ALGO_VERSION = 3`; порог готовности — 5 сигналов.
- Хранение: `user_taste_profile` (агрегат) + `user_taste_signals` (аудит). Анонимные просмотры не учитываются.

### ViliWave

- Соло-игра, плейлисты, игра дня, дуэли 1 на 1 (5 раундов по 15 секунд, очередь 180 секунд, TTL дуэли 45 минут), бот Уголёк.
- Результаты, раунды и ELO-рейтинги — в PostgreSQL (`opening_duels`, `opening_duel_rounds`, `opening_duel_ratings`, `opening_solo_ratings`, `opening_daily_game`).
- Пул опенингов — из anime-БД и плейлистов через mappings.

### Экономика и платежи

- Двойная запись: `user_balances` + `transactions`, идемпотентные начисления/списания.
- ViliPrime: тарифы, подписки, ежедневные награды (APScheduler, cron 00:00 МСК), in-app уведомления.
- Магазин: рамки (сезонные, анимированные), фоны, скины плеера, гардероб Vili (слоты, зоны, покрытие).
- Platega callback + «Мой налог»; рефералы (`referral_links`, `referrals`, `referral_rewards`), партнёрские начисления и выводы.
- Уведомления: in-app с actions, Web Push (VAPID), Telegram.

### Безопасность и эксплуатация

- JWT в HttpOnly cookie; access/refresh; `is_online` и `last_seen_at` для presence.
- Nginx: отдельные зоны rate limiting (general, admin, apidocs), security-заголовки, скрытие чувствительных путей через 404.
- `schema_guard` при старте backend + `ensure_anime_schema` + `ensure_taste_schema` — идемпотентно.
- Возрастной гейт 18+, согласие в настройках, бан по IP.
- Runbook деплоя: `pull → миграция → restart → build → smoke-check`.

---

## 5. Что бы я улучшил дальше (технический роадмап)

- Вынести состояние комнат и дуэлей в Redis + sticky sessions для горизонтального масштабирования.
- Наблюдаемость: Sentry, Prometheus-метрики, алерты по ошибкам и latency.
- CI/CD: typecheck, тесты, сборка, миграции и деплой по push.
- Покрыть критические сценарии E2E-тестами (Playwright): комната, плеер, оплата.
- Медиа в объектное хранилище + CDN, транскодирование в HLS.
- A/B-оценка рекомендаций и ивентов по реальным метрикам удержания.

---

## 6. Темы для технического интервью

- Почему храним команды, а не тики; как работает компенсация RTT и grace-период.
- Границы применимости `--workers 1` и путь к горизонтальному масштабированию WebSocket.
- Идемпотентность: миграции, начисления, upsert'ы коллектора.
- Как устроен recency decay и почему версионируется алгоритм.
- Компромиссы между скоростью запуска solo и «правильной» инфраструктурой.
