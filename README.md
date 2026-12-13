# Bookmark Manager — Frontend

**[Открыть демо на bookmarks.krealf.com](https://bookmarks.krealf.com/)**

Клиентская часть приложения для организации, категоризации и быстрого поиска закладок. Построена на React, TypeScript и
Redux Toolkit.

[![React](https://img.shields.io/badge/React-19.x-blue?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2.x-purple?logo=redux)](https://redux-toolkit.js.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-yellow?logo=vite)](https://vitejs.dev/)

---

## Скриншоты интерфейса

|          Главная панель с закладками           |                Модальное окно добавления                |
| :--------------------------------------------: | :-----------------------------------------------------: |
| ![Dashboard](./docs/screenshots/dashboard.png) | ![Create Bookmark](./docs/screenshots/create-modal.png) |

|      Фильтрация по категориям и тегам      |          Темная тема / Мобильный вид          |
| :----------------------------------------: | :-------------------------------------------: |
| ![Filters](./docs/screenshots/filters.png) | ![Mobile View](./docs/screenshots/mobile.png) |

---

## Связанные репозитории

- [Backend API](https://github.com/Krealf/bookmark-manager-be)
- [Сборка и запуск всего приложения](https://github.com/Krealf/bookmark-manager-infra)

---

## Стек технологий

- **Фреймворк/Библиотека:** React v19.2
- **Язык:** TypeScript v6.0
- **Сборщик:** Vite v8.1
- **Стейт-менеджмент:** Redux Toolkit (createAsyncThunk, createSelector)
- **Стилизация:** CSS Modules
- **Маршрутизация:** React Router v8.3
- **HTTP-клиент:** Axios v1.19

---

## Особенности интерфейса

- Адаптивный дизайн для мобильных устройств, планшетов и десктопов.
- Управление состоянием аутентификации с автоматическим обновлением access токена.
- Поиск по названию, описанию и URL на клиенте без учёта регистра.
- Сортировка по дате добавления, частоте переходов и алфавиту.

---

## Быстрый старт

### Требования

- Node.js >= 20.x
- npm / yarn / pnpm

### Установка и запуск

### Вариант 1. Полноценный запуск (Backend + DB + Frontend)

Для полноценного запуска вместе с MongoDB и фронтендом используйте главный
репозиторий [bookmark-manager-infra](https://github.com/krealf/bookmark-manager-infra).

### Вариант 2. Локальная разработка

1. Клонируйте репозиторий:

```bash
git clone https://github.com/Krealf/bookmark-manager-fe.git
cd bookmark-manager-fe
```

2. Установите зависимости:

```bash
pnpm install
```

3. Настройте файл переменных окружения:

```bash
cp .env.example .env
```

Отредактируйте `.env`:

```env
VITE_API_PORT=3000
VITE_API_URL="/api"
```

4. Запустите сервер в режиме разработки:

```bash
pnpm run dev
```

Приложение будет доступно по адресу `http://localhost:3000`.
