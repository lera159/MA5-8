# CI/CD практик 5–8

Конфигурация `.github/workflows/ci-cd.yml` предназначена для репозитория, в корень которого помещено содержимое course-platform. Практики 10–11 и инструменты для них не включены.

## Порядок выполнения

1. При push в main, pull request или ручном запуске устанавливается проверенный набор Python-зависимостей.
2. Выполняются тесты и сценарий двух настоящих HTTP-процессов; JUnit сохраняется как артефакт.
3. На GitHub runner поднимаются два контейнера и PostgreSQL. После создания учебных аккаунтов check_compose.py проверяет публикацию курса. Затем запускается RabbitMQ и шесть live-тестов.
4. Только после успешных предыдущих этапов разрешены доставка и развёртывание. На pull request они не выполняются. Переменная репозитория ENABLE_DELIVERY=true включает эти этапы после настройки учётных данных.
5. users-service собирается и отправляется в DockerHub. courses-service собирается в Yandex Container Registry и используется новой ревизией Serverless Containers. Образы помечаются SHA коммита.

## Настройка репозитория

| Имя | Где хранить | Содержание |
|---|---|---|
| DOCKERHUB_USERNAME | GitHub Secrets | Логин DockerHub |
| DOCKERHUB_TOKEN | GitHub Secrets | Токен с правом записи в нужный репозиторий |
| YC_KEYS | GitHub Secrets | JSON авторизованного ключа сервисного аккаунта доставки |
| YC_REGISTRY_ID | GitHub Secrets | Идентификатор Container Registry |
| YC_FOLDER_ID | GitHub Secrets | Каталог Yandex Cloud |
| YC_SA_ID | GitHub Secrets | Сервисный аккаунт запуска контейнера |
| YC_NETWORK_ID | GitHub Secrets | Сеть с доступом к внешней PostgreSQL |
| YC_DB_SECRET_ID | GitHub Secrets | Идентификатор Lockbox-секрета |
| YC_DB_SECRET_VERSION | GitHub Secrets | Конкретная версия секрета |
| USERS_PUBLIC_URL | GitHub Variables | Доступный контейнеру HTTPS-адрес users-service без завершающего / |
| ENABLE_DELIVERY | GitHub Variables | true после настройки внешней среды |

В Lockbox ключ COURSES_DATABASE_URL содержит `postgresql+psycopg://...` для отдельной базы courses_db. Пароль URL-кодируется; параметры TLS задаются согласно настройкам PostgreSQL. Аккаунт доставки должен иметь права записи образов, развёртывания контейнера и использования аккаунта запуска. Аккаунт запуска — чтение образа и чтение нужного секрета Lockbox. Сетевые правила должны разрешать соединение с БД и users-service.

## Особенности serverless

Приложение слушает переменную PORT через services/run.py. SERVICE=courses выбирает правильный модуль. REQUIRE_POSTGRES=1 запрещает случайный запуск на локальном SQLite: файловая система контейнера не является постоянной базой. Все экземпляры используют внешнюю PostgreSQL. Перед первым развёртыванием требуется подготовить базу/схему; для учебной демонстрации первый экземпляр может создать таблицы, но одновременный первый запуск нескольких экземпляров следует исключить.

users-service должен быть отдельно запущен из доставленного образа на сервере с доступной базой users_db и опубликованным HTTPS-адресом. Имя Compose `users-service` и localhost не подходят для обращения из Яндекс Облака. Доставка образа в DockerHub сама по себе не запускает сервис. Настройка конкретного домена, сервера и доступов зависит от предоставленного стенда.

Для демонстрационного публичного доступа к courses-service настройте разрешение вызова контейнера в Яндекс Облаке. Бизнес-операции всё равно проверяют Bearer token в приложении. Автоматическое предоставление публичного доступа в workflow не выполняется.

## Проверка и статус

Подготовлены конфигурация, точка запуска и скрипт проверки контейнерного стенда. Локально проверяются YAML, импорт Python и существующие тесты. Репозиторий и облачные доступы не предоставлены: публикация образов, GitHub runner, PostgreSQL в Docker и ревизия Yandex Cloud ещё не запускались. Изображения предполагаемой облачной среды не подтверждают фактический запуск.

## Источники

- https://github.com/yc-actions/yc-sls-container-deploy
- https://github.com/docker/login-action
- https://github.com/docker/build-push-action
- https://yandex.cloud/en/docs/serverless-containers/concepts/runtime
- https://yandex.cloud/en/docs/serverless-containers/operations/lockbox-secret-transmit
