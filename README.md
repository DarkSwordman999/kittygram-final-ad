<div align="center">

# Kittygram

**Фотоальбом питомцев с REST API: фотографии, карточки и достижения котиков.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-3.2.3-092E20?logo=django)
![DRF](https://img.shields.io/badge/DRF-3.12.4-A30000)
![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-infrastructure-2496ED?logo=docker&logoColor=white)

Учебный fullstack-проект курса «Python-разработчик» Яндекс Практикума.

</div>

## О проекте

Kittygram объединяет одностраничный интерфейс React и Django REST Framework. После регистрации пользователь входит по токену, просматривает каталог питомцев и открывает отдельные карточки. В карточке хранятся имя, окрас, год рождения, фотография и достижения котика. Возраст рассчитывается на стороне API.

### Что реализовано

| Возможность | Реализация |
|---|---|
| Регистрация и вход | Djoser и TokenAuthentication |
| Каталог котиков | REST API с постраничной выдачей (по 10 записей) |
| Добавление и изменение карточек | React-формы, сериализатор Django |
| Фотографии | ImageField, загрузка Base64-изображений |
| Окрас | Преобразование HEX-цвета в именованный цвет |
| Достижения | Общий справочник и связь многие-ко-многим |
| Администрирование | Django Admin |

## Архитектура

```mermaid
flowchart LR
    UI["React SPA"] --> API["Django REST Framework"]
    UI --> Auth["Djoser / токены"]
    Auth --> API
    API --> ORM["Django ORM"]
    ORM --> DB[("SQLite")]
    API --> Media["Файлы фотографий"]
    Nginx["Nginx · планируемый gateway"] -.-> UI
    Nginx -.-> API
    DB -.-> PG[("PostgreSQL · планируемая конфигурация")]
```

Текущая конфигурация использует SQLite; в Docker Compose также предусмотрен отдельный PostgreSQL-сервис, но он ещё не подключён к настройкам Django. Frontend обращается к относительным URL `/api/`, поэтому для совместной работы в браузере требуется gateway, обслуживающий UI и API с одного адреса.

### Модель данных

```mermaid
erDiagram
    User ||--o{ Cat : owns
    Cat ||--o{ AchievementCat : has
    Achievement ||--o{ AchievementCat : belongs_to
    Cat {
        string name
        string color
        int birth_year
        string image
    }
    Achievement {
        string name
    }
```

## REST API

Для защищённых запросов используется заголовок `Authorization: Token <token>`.

| Метод | URL | Назначение |
|---|---|---|
| POST | `/api/users/` | Регистрация |
| POST | `/api/token/login/` | Получить токен |
| POST | `/api/token/logout/` | Завершить сессию |
| GET | `/api/users/me/` | Текущий пользователь |
| GET | `/api/cats/?page=1` | Список карточек с пагинацией |
| POST | `/api/cats/` | Создать карточку |
| GET, PUT, PATCH, DELETE | `/api/cats/{id}/` | Операции с карточкой |
| GET | `/api/achievements/` | Справочник достижений |

## Стек и структура

- **Бэкенд:** Python, Django 3.2.3, Django REST Framework 3.12.4, Djoser 2.1.0, Pillow.
- **Фронтенд:** React 17, React Router 5, JavaScript, CSS Modules.
- **Данные:** Django ORM, SQLite в текущих настройках; PostgreSQL 13 указан в Compose.
- **Инфраструктура:** Docker Compose, образы Node 18 и Nginx 1.22.1, заготовленные инфраструктурные тесты.

```text
backend/
├── cats/                 # модели, сериализаторы, ViewSet, миграции и тесты
├── kittygram_backend/    # настройки Django и маршруты
├── manage.py
└── requirements.txt
frontend/
├── src/components/       # страницы, формы, карточки и UI-компоненты
├── src/utils/            # обращения к REST API
├── package.json
└── Dockerfile
nginx/
├── nginx.conf
└── Dockerfile
tests/                    # проверки учебной инфраструктуры
docker-compose.yml
```

## Локальный запуск

### API

Рекомендуется отдельное окружение с Python 3.9/3.10 для совместимости со старым учебным набором зависимостей.

```bash
git clone https://github.com/DarkSwordman999/kittygram-final-ad.git
cd kittygram-final-ad/backend
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

API доступен на `http://127.0.0.1:8000/api/`. Для администрирования создайте локального суперпользователя командой `python manage.py createsuperuser`.

### Интерфейс

```bash
cd frontend
npm ci
npm run build
```

`npm start` запускает отдельный dev-сервер React; для полноценного взаимодействия с API нужен настроенный прокси или Nginx, поскольку адрес REST API относительный.

## Проверки и CI/CD

В бэкенде есть тест доступности списка карточек для аутентифицированного пользователя:

```bash
cd backend
python manage.py test cats
```

Корневые тесты `tests/` относятся к учебной задаче по контейнеризации и проверяют наличие Dockerfile, файлов развёртывания и workflow. Они не означают, что весь CI/CD уже настроен.

### Статус инфраструктуры

- [x] Бэкенд Django и React-интерфейс
- [x] Dockerfile для frontend и Nginx, каркас Docker Compose
- [ ] Dockerfile бэкенда и подключение PostgreSQL к Django
- [ ] Настройка proxy_pass, раздачи media и статических файлов
- [ ] GitHub Actions для тестирования, сборки и публикации образов

**Контейнерный запуск в текущем main ещё не завершён.** Не следует использовать существующие настройки `DEBUG=True` и учебный ключ Django для публичного сервера. Перед развёртыванием также нужны переменные окружения, проверка прав владельца карточки на уровне API и постоянное хранилище фотографий.

## Об авторе

Владислав Фураев · [GitHub](https://github.com/DarkSwordman999).
