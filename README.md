# Онлайн-платформа продажи курсов — практики 5–8

**Задворная Валерия и Цибизов Максим, ИКБО-66-23.**

Учебный проект: два HTTP-микросервиса (пользователи и курсы), PostgreSQL/SQLite, шесть сценариев RabbitMQ, тесты и GitHub Actions. Практики 10–11 не включены. Пользовательского веб-интерфейса нет: работа через Swagger UI. Практика 6 представлена архитектурным контрактом; остальные пять контекстов не реализованы как сервисы.

## Быстрый запуск без Docker

Нужен **Python 3.12** и интернет для первой установки зависимостей. Распакуйте ZIP, откройте терминал в папке `course-platform`.

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-verified.txt
.\.venv\Scripts\python.exe run_local.py
```

Linux/macOS:

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-verified.txt
.venv/bin/python run_local.py
```

Откройте http://127.0.0.1:8001/docs (пользователи) и http://127.0.0.1:8002/docs (курсы). Дождитесь сообщения «Готово». Остановка — Ctrl+C. Данные сохраняются в `data/`. Повторный запуск — только последняя команда. Порты 8001/8002 должны быть свободны; одновременно запускать Compose и локальный режим нельзя.

| Учебный аккаунт | Роль |
|---|---|
| valeria@example.org | Автор |
| maxim@example.org | Автор |
| moderator@example.org | Модератор |

Пароль при первом запуске: `DemoPassword123!`. Можно заранее задать `DEMO_PASSWORD` (минимум 10 символов). Повторный seed не изменяет пароли существующих пользователей.

Выполните login автором и используйте `Bearer <access_token>` в защищённых операциях. Создайте курс → отправьте на модерацию → войдите модератором → опубликуйте курс. Публичный каталог показывает опубликованные курсы. Регистрация возвращает `demo_confirmation_token`; передайте его в confirm-email перед входом.

## Полный учебный стенд: PostgreSQL и RabbitMQ

Нужен работающий Docker Engine / Docker Desktop с Compose v2 (Linux containers).

```sh
docker compose up -d --build --wait
docker compose exec -T -e DEMO_PASSWORD=DemoPassword123! users-service python -m services.seed
docker compose -f compose.pr5.yaml up -d --wait
```

Те же адреса Swagger. RabbitMQ: http://127.0.0.1:15672 — `courses_lab` / `courses_lab_local`. Сценарии издателя и подписчика: [README_PR5.md](README_PR5.md). Они запускаются из Python-окружения с установленными зависимостями.

Остановка с сохранением данных:

```sh
docker compose down
docker compose -f compose.pr5.yaml down
```

Не добавляйте `-v`, если данные нужны: этот флаг удаляет тома.

## Все проверки

Используйте Python созданного окружения вместо `python` в командах ниже (например, `.venv/bin/python` или `.\.venv\Scripts\python.exe`).

```sh
python verify.py
python verify.py --full
```

Первая команда: совместимость установленных пакетов, компонентные и интеграционные тесты SQLite, настоящий HTTP-сценарий двух процессов и отказ users-service. Вторая повторяет их, собирает Docker-образы, запускает PostgreSQL и RabbitMQ, выполняет HTTP-сценарий контейнеров и все шесть live-тестов брокера. При ошибке возвращается ненулевой код. Полный сценарий оставляет стенд запущенным. Он добавляет опубликованный тестовый курс, поэтому выполняйте его на учебном стенде.

GitHub Actions: `.github/workflows/ci-cd.yml`. Проверки выполняются до доставки; публикация образов и Yandex Cloud требуют ваших секретов и `ENABLE_DELIVERY=true`, см. [CI_CD.md](CI_CD.md).

Фактические результаты подготовки этого ZIP: [VERIFICATION.md](VERIFICATION.md), логи в `verification/`.

## Границы готовности

Проект готовится как учебная реализация практик 5–8, а не коммерческая система продажи курсов. Оплата, выдача доступа, S3, Redis и остальные сервисы не реализованы. В учебном режиме email подтверждается кодом из ответа API. Без `DEMO_MODE=1` регистрация возвращает 503, поскольку почтовый адаптер не реализован. Публичные пароли стенда предназначены только для локальной работы. Для внешней эксплуатации нужны почтовый адаптер, секреты, TLS и миграции; облачное развёртывание зависит от вашего аккаунта и конфигурации.

Дополнительно: [API_Contract.md](API_Contract.md), [README_SERVICES.md](README_SERVICES.md). PDF и изображения отчёта в этот ZIP не включены.
