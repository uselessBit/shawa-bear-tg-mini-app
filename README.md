<div align="center">

# ShawaBear (Telegram Mini App)

**English** · [Русский](./README.ru.md)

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

A Telegram Mini App for ordering food directly inside Telegram. Built with a React 19 + TypeScript + Chakra UI v3 frontend, a FastAPI + SQLAlchemy + PostgreSQL backend, and an Aiogram 3 Telegram bot.

## Implemented Features

### Frontend (`frontend/`)
- **Menu & Categories:** browse dishes by category with item details and prices.
- **Cart:** add, remove, and update item quantities.
- **Checkout:** delivery details form with phone input masking and order submission.
- **Telegram Integration:** built with `@telegram-apps/sdk` and Chakra UI v3.

### Backend (`backend/`)
- **REST API:** menu, categories, and order management endpoints built with FastAPI.
- **Database & Migrations:** PostgreSQL with async SQLAlchemy and Alembic migrations.
- **Admin Panel & Tasks:** SQLAdmin dashboard and Celery + Redis support.

### Telegram Bot (`bot/`)
- **Entry Point:** `/start` command with a Web App button to open the Mini App inside Telegram.
- **Notifications:** order confirmations and status updates.

## Project Structure

```text
shawa-bear-tg-mini-app/
├── backend/                # FastAPI API, SQLAlchemy models, Alembic, SQLAdmin
├── bot/                    # Aiogram 3 Telegram bot
├── frontend/               # React 19 + TypeScript + Chakra UI v3 Mini App
└── docker-compose.yml      # PostgreSQL, Redis, Backend, Bot, Adminer
```

---

## Local Setup

### 1. Environment Variables

Create a `.env` file in the project root with your database and Telegram bot credentials (e.g. `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `BOT_TOKEN`).

### 2. Start Backend, Bot, PostgreSQL, and Redis

```bash
docker compose up --build
```

- **Backend API & Swagger:** `http://localhost:8000/docs`
- **Adminer (DB UI):** `http://localhost:8080`

### 3. Start Frontend

```bash
cd frontend
npm install
npm run dev
```

The dev server runs at `http://localhost:5173`. To build for production:

```bash
npm run build
```
