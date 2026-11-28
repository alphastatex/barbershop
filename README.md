# 💈 BRUTAL STYLE — Барбершоп с Telegram-интеграцией

> Современный лендинг барбершопа с брутальным дизайном, автоматической отправкой заявок в Telegram и нативным Mini App внутри мессенджера.

**Live Demo:** https://alphastatex.github.io/barbershop/

---

## 📸 Скриншоты

|          Главный экран          |          Форма бронирования          |
| :-----------------------------: | :----------------------------------: |
| ![Главный экран](docs/hero.png) | ![Форма бронирования](docs/form.png) |

|      Mini App в Telegram       |          Заявка в Telegram           |
| :----------------------------: | :----------------------------------: |
| ![Mini App](docs/mini-app.png) | ![Заявка](docs/telegram-message.png) |

## 🏗 Архитектура и Безопасность

Проект использует связку **GitHub Pages (Frontend)** + **Cloudflare Workers (Backend)**.

### 🛡️ Почему это безопасно? (Zero Trust)

Ранее проект использовал открытый прокси, что позволяло любому желающему спамить сообщениями от имени бота. Теперь архитектура построена по принципу **Zero Trust**:

1. **Защита от спама (Cloudflare Turnstile)**: Форма бронирования защищена от ботов. Токен генерируется на клиенте (виджет адаптирован под темную тему сайта) и строго валидируется на сервере перед сохранением заявки.
2. **Никаких секретов на клиенте**: Токен бота (`BOT_TOKEN`), ID чата (`ADMIN_CHAT_ID`) и секретный ключ Turnstile (`TURNSTILE_SECRET`) хранятся в зашифрованных секретах Cloudflare (`wrangler secret`). В коде фронтенда их нет.
3. **Валидация `initData` (с умным фоллбэком)**: Cloudflare Worker проверяет криптографическую подпись (HMAC-SHA256), которую генерирует Telegram.
   - Если заявка пришла из Telegram — проверяется подпись и извлекается `@username`.
   - Если заявка пришла из обычного браузера (без Telegram) — она **не блокируется**, а помечается как `🌐 Из браузера (без Telegram)`.
   - Если заявка пришла из Telegram Desktop (где прокси может исказить данные) — она **не блокируется**, а помечается как `⚠️ Невалидный Telegram`.
4. **Защита от XSS**: Сервер экранирует HTML-теги во всех полях ввода (имя, комментарий) перед отправкой в Telegram.
5. **Формирование текста на сервере**: Клиент отправляет только сырые данные, а Worker сам собирает красивое сообщение и отправляет его на жестко заданный ID админа (клиент не может подменить получателя).
6. **Обход блокировок РКН**: Домен `api.telegram.org` заблокирован в РФ. Cloudflare Worker выступает прокси — запросы идут через edge-серверы Cloudflare, которые не заблокированы.

---

## 📱 Telegram Mini App

Сайт работает как **нативное приложение внутри Telegram**:

- 📱 Открывается по кнопке в боте (без перехода в браузер)
- 👤 **Имя пользователя подставляется автоматически** из Telegram-профиля
- 🔴 Нативная кнопка **MainButton** внизу экрана Telegram
- 🎨 Адаптируется под тёмную/светлую тему пользователя
- ⚡ Мгновенная загрузка

### 🔧 Обход блокировки SDK

Так как домен `telegram.org` в РФ часто недоступен, мы **не используем CDN Telegram**. Файл `telegram-web-apps.js` установлен локально через npm (`@twa-dev/sdk`) и подключён в `index.html` как локальный скрипт. Это гарантирует, что Mini App загрузится и получит валидный `initData` даже при жестких блокировках.

---

## 🛠 Стек технологий

| Категория        | Технологии                                            |
| ---------------- | ----------------------------------------------------- |
| **Frontend**     | HTML5, CSS3, Vanilla JavaScript, GSAP (ScrollTrigger) |
| **Типизация**    | TypeScript через JSDoc (`@ts-check`) + `types.d.ts`   |
| **Бэкенд**       | Cloudflare Workers (прокси + валидация)               |
| **Безопасность** | Cloudflare Turnstile (Anti-spam), Zero Trust          |
| **Тесты**        | Vitest (юнит) + Playwright (E2E)                      |
| **Линтинг**      | Biome                                                 |
| **Деплой**       | GitHub Pages (статика) + Wrangler (воркер)            |
| **API**          | Telegram Bot API + Telegram Web App SDK               |

---

## ✨ Ключевые фичи

### 🎨 Дизайн и Анимации

- **Брутализм** — чёрный фон, красный акцент, моноширинный шрифт Space Mono
- **Кастомный курсор** — ножницы с анимацией "snip" при клике и скрытием на тач-устройствах
- **Bento Grid** — современная асимметричная сетка (видео, соцдоказательство, отзыв и CTA) вместо устаревших бегущих строк.
- **Kinetic Ribbon (GSAP)** — интерактивная лента с текстом, движение которой напрямую зависит от скорости скролла пользователя (параллакс-эффект).
- **Custom WebP Graphic** — кастомная опасная бритва, встроенная в кинетическую ленту (реализована через `invert` и `mix-blend-mode: screen`).
- **Spring Physics** — пружинные анимации (`cubic-bezier`) при наведении на карточки и кнопки для премиальной тактильности.
- **Scroll-reveal анимации** — элементы появляются при скролле
- **Счётчики** — анимированный подсчёт статистики

### 📋 Функционал

- **12 мастеров** с подробными профилями в модалках
- **Единая сетка мастеров** — кнопка "Показать всех 12 мастеров" раскрывает карточки в идеальную сетку без «одиноких» элементов в последнем ряду.
- **Адаптив под новые iPhone** — фикс переполнения шрифтов и блоков статистики на экранах iPhone 14/15/16 Pro.
- **Форма бронирования** с:
  - **Защитой от спама** (невидимая капча Cloudflare Turnstile с темной темой)
  - Маской телефона `+7 (XXX) XXX-XX-XX`
  - Валидацией всех полей
  - Выбором услуги и мастера
- **Telegram-уведомления** — заявка приходит мгновенно с пометкой источника (Telegram или браузер).
- **Mini App** — сайт работает внутри Telegram.

### 🧪 Качество кода

- **13 автотестов** (7 юнит + 6 E2E)
- **Строгий линтинг** через Biome
- **JSDoc типизация** для TypeScript-совместимости
- **Модульная архитектура** — чистые функции в `utils.js`
- **Собственные типы** (`types.d.ts`) для внешних SDK и GSAP

---

## 📂 Структура проекта

```text
barbershop/
├── index.html              # Разметка (подключение локального SDK и GSAP)
├── styles.css              # Стили (брутализм, Bento, пружины)
├── app.js                  # Логика фронтенда + Telegram Mini App + GSAP
├── telegram-web-apps.js    # Локальная копия SDK Telegram (обход блокировок)
├── utils.js                # Чистые функции (маска телефона)
├── utils.test.js           # Юнит-тесты
├── types.d.ts              # Типы для Telegram Web App SDK и GSAP
├── tsconfig.json           # Конфиг TypeScript для JSDoc
├── libs/                   # Локальные библиотеки (gsap.min.js, ScrollTrigger.min.js)
├── images/                 # Графика (razor.webp, фотографии барберов)
├── tests/
│   └── smoke.spec.js       # E2E-тесты Playwright
├── docs/                   # Скриншоты для README
├── biome.json              # Конфиг линтера
├── vitest.config.js        # Конфиг Vitest
├── playwright.config.js    # Конфиг Playwright
├── package.json
└── tg-barbershop-proxy/    # Бэкенд (Cloudflare Worker)
    ├── src/
    │   └── worker.js       # Логика валидации initData, Turnstile и отправки в TG
    ├── wrangler.jsonc      # Конфиг воркера
    └── package.json
```

---

## 🚀 Быстрый старт

### 1. Фронтенд (Локально)

```bash
# Клонировать репозиторий
git clone https://github.com/alphastatex/barbershop.git
cd barbershop

# Установить зависимости
npm install

# Запустить локально
npx serve .

# Запустить тесты
npm test          # Vitest
npm run e2e       # Playwright

# Линтинг
npx @biomejs/biome check .
```

### 2. Бэкенд (Cloudflare Worker)

Для деплоя воркера вам понадобится аккаунт Cloudflare и Wrangler CLI.

```bash
cd tg-barbershop-proxy

# Авторизация в Cloudflare
npx wrangler login

# Добавление секретов (Токен бота, ID чата и ключ капчи)
npx wrangler secret put BOT_TOKEN
npx wrangler secret put ADMIN_CHAT_ID
npx wrangler secret put TURNSTILE_SECRET

# Деплой воркера в облако
npx wrangler deploy
```

---

## 🔗 Полезные ссылки

- **Live Demo:** https://alphastatex.github.io/barbershop/
- **Cloudflare Worker:** https://tg-barbershop-proxy.alphastatex.workers.dev
- **Документация Telegram Web App:** https://core.telegram.org/bots/webapps
- **Документация Cloudflare Workers:** https://developers.cloudflare.com/workers/

MIT © 2026 alphastatex
