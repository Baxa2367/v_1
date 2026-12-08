# Lumina — Gamified Learning System

Lumina — платформа для обучения с курсами, заданиями, игровой прогрессией и социальной частью. Интерфейс доступен на казахском, русском и английском языках.

## Возможности

| Раздел | Что доступно |
| --- | --- |
| Курсы | Создание курсов, модулей, уроков и материалов |
| Задания | Тесты, задачи и проверка ответов |
| Геймификация | XP, уровни, серии, достижения, магазин комбинаций и валюта |
| Сообщество | Команды, рейтинг, профиль и активность |
| Аналитика | Прогресс обучения и статистика |
| Роли | Ученик, преподаватель и администратор |
| AI-помощник | Подсказки и помощь в учебном процессе |

## Технологии

- Backend: C++20, Drogon, PostgreSQL, Redis, WebSocket.
- Frontend: React, TypeScript, Vite, Tailwind CSS.
- Инфраструктура: CMake, Ninja, Docker Compose.

## Быстрый запуск в Windows

Ниже приведён вариант для PowerShell и MSYS2 UCRT64. Установите MSYS2, затем в терминале **UCRT64** установите зависимости:

```bash
pacman -Syu
pacman -S --needed mingw-w64-ucrt-x86_64-toolchain \
  mingw-w64-ucrt-x86_64-cmake \
  mingw-w64-ucrt-x86_64-ninja \
  mingw-w64-ucrt-x86_64-drogon \
  mingw-w64-ucrt-x86_64-postgresql \
  mingw-w64-ucrt-x86_64-hiredis \
  mingw-w64-ucrt-x86_64-redis \
  git nodejs npm
```

### 1. Подготовить PostgreSQL

Первый запуск:

```powershell
initdb -D C:\lumina_pgdata -U postgres --auth=trust --encoding=UTF8 --locale=C
pg_ctl -D C:\lumina_pgdata -o "-p 5433" start
psql -p 5433 -U postgres -c "CREATE ROLE lumina LOGIN PASSWORD 'lumina' SUPERUSER;"
psql -p 5433 -U postgres -c "CREATE DATABASE lumina OWNER lumina;"
```

Для следующих запусков достаточно:

```powershell
pg_ctl -D C:\lumina_pgdata -o "-p 5433" start
```

### 2. Настроить окружение и собрать backend

Скопируйте `.env.example` в `.env` и при необходимости измените параметры. Для стандартной локальной базы используйте:

```env
DATABASE_URL=postgresql://lumina:lumina@127.0.0.1:5433/lumina
PORT=8080
PUBLIC_DIR=frontend/dist
APP_TIMEZONE=Asia/Qyzylorda
```

В PowerShell добавьте MSYS2 UCRT64 в `PATH` (замените имя пользователя при необходимости):

```powershell
$env:PATH = "C:\Users\<ваш-пользователь>\msys64\ucrt64\bin;$env:PATH"
cmake -S backend -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
```

Если MSYS2 установлен в `C:\msys64`, используйте путь `C:\msys64\ucrt64\bin`.

### 3. Инициализировать данные и запустить приложение

```powershell
.\build\lumina_migrator.exe
.\build\lumina_seeder.exe

cd frontend
npm install
npm run build
cd ..

.\build\lumina_server.exe
```

Откройте [http://127.0.0.1:8080](http://127.0.0.1:8080).

## Запуск через Docker

Если установлен Docker Desktop:

```bash
docker compose -f docker/docker-compose.yml up --build
```

## Демонстрационные учётные записи

| Логин | Пароль | Роль |
| --- | --- | --- |
| `alisher` | `Lumina2026!` | Ученик |
| `aruzhan` | `Lumina2026!` | Ученик |
| `aigerim` | `Lumina2026!` | Преподаватель |
| `admin` | `Lumina2026!` | Администратор |

Эти данные предназначены только для локальной демо-базы. Перед развёртыванием измените пароли и секреты.

## Проверка проекта

```powershell
ctest --test-dir build --output-on-failure

cd frontend
npm run typecheck
cd ..

node scripts/demo.mjs
```

## Структура репозитория

```text
backend/       C++ API, миграции, сиды и сервисы
frontend/      React-приложение
docs/          Архитектура, API и инструкции
docker/        Docker Compose и контейнеры
scripts/       Вспомогательные сценарии и demo-проверка
```

## Полезные команды

| Команда | Назначение |
| --- | --- |
| `cmake --build build` | Собрать backend |
| `ctest --test-dir build --output-on-failure` | Запустить backend-тесты |
| `npm run build` в `frontend` | Собрать клиент |
| `npm run typecheck` в `frontend` | Проверить TypeScript |
| `node scripts/demo.mjs` | Выполнить сценарий проверки демо-версии |

## Документация

- [Архитектура](docs/ARCHITECTURE.md)
- [API](docs/API.md)
- [База данных](docs/DATABASE.md)
- [Развёртывание](docs/DEPLOYMENT.md)
- [Руководство пользователя](docs/USER_GUIDE.md)

## Важно

Проект рассчитан на локальную разработку. Для production-развёртывания настройте безопасные пароли, переменные окружения, HTTPS, резервное копирование базы данных и ограничение доступа к административным маршрутам.
