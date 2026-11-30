# Московские события — интерактивный граф связей

Веб-интерфейс для просмотра связей между **артистами**, **площадками** и **событиями** в виде интерактивного графа. По клику на узел открывается карточка с подробной информацией об объекте.

В качестве бекенда используется готовый Docker-образ из репозитория [nelkor/moscow-events](https://github.com/nelkor/moscow-events).

## Стек

- **Бекенд:** FastAPI + PostgreSQL/PostGIS (образ `ghcr.io/nelkor/moscow-events`)
- **Фронтенд:** HTML + JavaScript + библиотека [vis-network](https://visjs.github.io/vis-network/docs/network/) для отрисовки графа
- **Веб-сервер фронтенда:** nginx (с проксированием запросов к API)
- **Оркестрация:** Docker Compose

## Запуск

1. Убедитесь, что установлен **Docker Desktop** (с включённым WSL 2 на Windows).
2. В корне проекта выполните:
   ```bash
   docker compose up -d