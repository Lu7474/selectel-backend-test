# Отчёт по отладке приложения [Мусаев Махач Маратович]

## Шаг 1: Анализ и запуск(Баг №1)

**Что сделал:** Изучил структуру проекта, запустил `docker compose up --build`.

**Проблема:** Сборка Docker-образа завершалась ошибкой `pip install` из-за некорректной зависимости.

**Решение:** Удалил строку `fastapi==999.0.0; python_version < "3.8"` из `requirements.txt` — версия `999.0.0` не существует, строка была лишней.

<!-- СКРИНШОТ: ошибка при первом запуске docker compose up --build -->
![Ошибка сборки](image-6.png)

---

## Баг №2 — Опечатка в дефолтном URL базы данных

- **Файл:** `app/core/config.py:13`
- **Код до:** `"postgresql+asyncpg://postgres:postgres@db:5432/postgres_typo"`
- **Код после:** `"postgresql+asyncpg://postgres:postgres@db:5432/postgres"`
- **Причина:** Опечатка `postgres_typo` в имени базы данных приводила к ошибке подключения при использовании дефолтного значения.

---

## Баг №3 — Опечатка в имени переменной окружения

- **Файл:** `app/core/config.py:14`
- **Код до:** `validation_alias="DATABSE_URL"`
- **Код после:** `validation_alias="DATABASE_URL"`
- **Причина:** Из-за опечатки в алиасе настройка не читала `DATABASE_URL` из `.env` и использовала дефолтный URL с `postgres_typo`. Баги №1 и №2 работали в связке.

---

## Баг №4 — Планировщик запускался каждые 5 секунд вместо 5 минут

- **Файл:** `app/services/scheduler.py:13`
- **Код до:** `seconds=settings.parse_schedule_minutes`
- **Код после:** `minutes=settings.parse_schedule_minutes`
- **Причина:** Значение `parse_schedule_minutes=5` передавалось в параметр `seconds`, что приводило к запуску задачи каждые 5 секунд вместо 5 минут.

---

## Баг №5 — HTTP-клиент не закрывался после парсинга

- **Файл:** `app/services/parser.py:31`
- **Код до:** `client = httpx.AsyncClient(timeout=timeout)`
- **Код после:** `async with httpx.AsyncClient(timeout=timeout) as client:`
- **Причина:** Клиент создавался без контекстного менеджера — ресурсы не освобождались при завершении или ошибке, что приводило к утечке соединений.

---

## Баг №6 — Падение парсинга при вакансии без города

- **Файл:** `app/services/parser.py:42`
- **Код до:** `"city_name": item.city.name.strip()`
- **Код после:** `"city_name": item.city.name.strip() if item.city else None`
- **Причина:** Некоторые вакансии имеют `"city": null`. Обращение к `.name` у `None` вызывало `AttributeError` и прерывало парсинг.

---

## Баг №7 — Неправильный тип пустого множества

- **Файл:** `app/crud/vacancy.py:72`
- **Код до:** `existing_ids = {}`
- **Код после:** `existing_ids = set()`
- **Причина:** `{}` создаёт пустой словарь (`dict`), а не множество (`set`). Семантически неверный тип для хранения набора ID.

---

## Баг №8 — Неверный тип ответа при дубликате вакансии

- **Файл:** `app/api/v1/vacancies.py:52`
- **Код до:**
  ```python
  return JSONResponse(
      status_code=status.HTTP_200_OK,
      content={"detail": "Vacancy with external_id already exists"},
  )
  ```
- **Код после:**
  ```python
  raise HTTPException(
      status_code=status.HTTP_409_CONFLICT,
      detail="Vacancy with external_id already exists",
  )
  ```
- **Причина:** `JSONResponse` обходил `response_model` и возвращал HTTP 200 вместо корректного 409 Conflict. В FastAPI ошибки должны возвращаться через `HTTPException`.

---

## Итог

- Все 8 багов выявлены и исправлены.
- Приложение успешно запускается через `docker compose up --build`.
- Парсинг работает корректно — при старте загружено 22 вакансии.
- Фоновый планировщик запускается каждые 5 минут.
- Все CRUD-эндпоинты работают корректно.

<!-- СКРИНШОТ: успешный запуск приложения (логи docker compose) -->
![Успешный запуск](image-7.png)

<!-- СКРИНШОТ: Swagger UI с выполненными запросами -->
![Swagger UI](image-2.png)

<!-- СКРИНШОТ: GET /api/v1/vacancies/ — список вакансий -->
![GET вакансии](image.png)

<!-- СКРИНШОТ: POST /api/v1/vacancies/ — создание вакансии -->
![POST вакансия](image-1.png)

<!-- СКРИНШОТ: PUT /api/v1/vacancies/{id} — обновление -->
![PUT вакансия](image-3.png)
![PUT вакансия 2](image-4.png)

<!-- СКРИНШОТ: DELETE /api/v1/vacancies/{id} — удаление -->
![DELETE вакансия](image-5.png)
