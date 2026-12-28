# FastAPI JWT Auth

Учебный REST API для практики аутентификации по Bearer JWT и разделения приложения на HTTP-слой, сервисы, репозиторий и модуль безопасности.

## Возможности

- Вход по имени пользователя и паролю с выдачей JWT access token.
- Получение профиля текущего пользователя по Bearer-токену.
- Проверка пароля через bcrypt, учет блокировки пользователя.
- Модели ответа Pydantic без хеша пароля.
- OpenAPI/Swagger UI и health check.

## Стек

Python 3.10+, FastAPI, Uvicorn, Pydantic, pydantic-settings, python-jose, bcrypt. Репозиторий пользователей хранит данные в памяти, база данных не подключена.

## Локальный запуск

```bash
git clone https://github.com/Vegas30/fastapi_jwt_auth.git
cd fastapi_jwt_auth
python -m venv .venv
```

Активируйте окружение: Windows PowerShell — `.venv\Scripts\Activate.ps1`; Linux/macOS — `source .venv/bin/activate`.

```bash
python -m pip install -r requirements.txt email-validator
```

`email-validator` нужен для типа `EmailStr` в модели пользователя и пока не указан в requirements.txt.

Создайте локальный файл `.env`, задав собственный секрет JWT:

```dotenv
JWT_SECRET=замените_на_собственный_случайный_секрет
```

Например, сгенерировать случайный секрет можно через `python -c "import secrets; print(secrets.token_urlsafe(32))"`. Не публикуйте `.env` и реальные токены; этот файл уже исключен в `.gitignore`.

```bash
python -m uvicorn main:app --reload
```

Swagger UI: http://127.0.0.1:8000/docs

## API

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/` | Информация о сервисе |
| GET | `/health` | Проверка доступности |
| POST | `/auth/login` | Получение JWT по логину/паролю |
| GET | `/users/me` | Профиль текущего пользователя (Bearer JWT) |

Пример последовательности проверки через Swagger или HTTP-клиент: сначала `POST /auth/login` с тестовыми учетными данными, затем `GET /users/me` с заголовком `Authorization: Bearer <access_token>`. Без действительного токена защищенный маршрут должен вернуть 401.

## Структура

```text
main.py          создание приложения
app/configs/     настройки окружения
app/repository/  модели и хранилище пользователей
app/services/    логика входа и профиля
app/routers/     HTTP-маршруты
app/security/    проверка пароля и JWT
```

## Статус и ограничения

Демонстрационная реализация с заранее заданными учебными пользователями в памяти. Регистрация, постоянное хранение, refresh-токены, автоматические тесты и production-настройки в текущей версии не представлены. Запуск и проверка API на чистом окружении остаются отдельным шагом.
