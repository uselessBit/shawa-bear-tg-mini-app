<div align="center">

# ShawaBear (Telegram Mini App)

[English](./README.md) · **Русский**

<br />

[![React](https://img.shields.io/badge/React_19-18181B?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-18181B?style=for-the-badge&logo=typescript&logoColor=3178C6)](https://www.typescriptlang.org/)
[![Chakra UI](https://img.shields.io/badge/Chakra_UI_v3-18181B?style=for-the-badge&logo=chakraui&logoColor=319795)](https://chakra-ui.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-18181B?style=for-the-badge&logo=fastapi&logoColor=009688)](https://fastapi.tiangolo.com/)
[![Aiogram 3](https://img.shields.io/badge/Aiogram_3-18181B?style=for-the-badge&logo=telegram&logoColor=26A5E4)](https://docs.aiogram.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15-18181B?style=for-the-badge&logo=postgresql&logoColor=4169E1)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis_7-18181B?style=for-the-badge&logo=redis&logoColor=DC382D)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-18181B?style=for-the-badge&logo=docker&logoColor=2496ED)](https://www.docker.com/)

</div>

---

Telegram Mini App для заказа еды прямо внутри Telegram. Фронтенд написан на React 19, TypeScript и Chakra UI v3, бэкенд на FastAPI, SQLAlchemy и PostgreSQL, а бот на Aiogram 3.

## Реализованный функционал

### Фронтенд (`frontend/`)
- **Меню и категории:** просмотр блюд по категориям, карточки с описанием и ценами.
- **Корзина:** добавление, удаление и изменение количества позиций.
- **Оформление заказа:** форма доставки с маской ввода телефона и отправкой заказа.
- **Интеграция с Telegram:** `@telegram-apps/sdk` и интерфейс на Chakra UI v3.

### Бэкенд (`backend/`)
- **REST API:** эндпоинты для меню, категорий и заказов на FastAPI.
- **База данных и миграции:** PostgreSQL, асинхронный SQLAlchemy и миграции Alembic.
- **Админ-панель и фоновые задачи:** SQLAdmin и связка Celery + Redis.

### Telegram-бот (`bot/`)
- **Точка входа:** команда `/start` с кнопкой запуска Web App внутри Telegram.
- **Уведомления:** подтверждения заказов и обновления статусов.

## Структура проекта

```text
shawa-bear-tg-mini-app/
├── backend/                # FastAPI API, модели SQLAlchemy, Alembic, SQLAdmin
├── bot/                    # Telegram-бот на Aiogram 3
├── frontend/               # Mini App на React 19 + TypeScript + Chakra UI v3
└── docker-compose.yml      # PostgreSQL, Redis, Backend, Bot, Adminer
```

---

## Локальный запуск

### 1. Переменные окружения

Создайте файл `.env` в корне проекта с настройками базы данных и токеном бота (например, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `BOT_TOKEN`).

### 2. Запустите бэкенд, бота, PostgreSQL и Redis

```bash
docker compose up --build
```

- **Backend API и Swagger:** `http://localhost:8000/docs`
- **Adminer (веб-интерфейс БД):** `http://localhost:8080`

### 3. Запустите фронтенд

```bash
cd frontend
npm install
npm run dev
```

Dev-сервер запустится на `http://localhost:5173`. Для продакшен-сборки:

```bash
npm run build
```
