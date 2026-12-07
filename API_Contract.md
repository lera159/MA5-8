# ПР6. Проектирование API онлайн-платформы продажи курсов

Авторы: Задворная Валерия, Цибизов Максим, ИКБО-66-23.

## Границы реализации

Практики 1–4 задают семь ограниченных контекстов. Ниже спроектирован API всей системы. В учебном фрагменте ПР7 реализованы только сервис пользователей и основной сценарий сервиса курсов, по пять бизнес-маршрутов. Остальные маршруты имеют статус «проект», а не «работают». Технические /health, /docs и /openapi.json не относятся к бизнес-маршрутам.

Клиент передаёт `Authorization: Bearer <access_token>` для защищённых операций. В минимальном фрагменте токен непрозрачный, хранится на сервере в виде SHA-256, действует один час. Сервис курсов пересылает заголовок в users-service на GET /api/users/me; только после успешной проверки применяет правила роли и владельца. Сессии минимального стенда хранятся в users_db; Redis из архитектуры 1–4 остаётся целевым механизмом и здесь не выдаётся за реализованный.

UUID — строковый идентификатор ресурса. Время — UTC ISO 8601. Денежные суммы — десятичные значения, не float; для реализованного фрагмента валюта RUB, точность два знака. API принимает цену строкой, например `"1990.00"`; текущий FastAPI без отдельной модели ответа сериализует Decimal в JSON number. Заказ обязан сохранять снимок цены на момент покупки.

Основные ошибки: 400 — недействительный код/команда; 401 — отсутствующая или недействительная сессия; 403 — недостаточно прав; 404 — ресурс отсутствует или скрыт; 409 — конфликт состояния/уникальности; 422 — неверные поля; 503 — зависимый сервис недоступен. Реализованные ошибки имеют тело `{"detail":"Описание"}`; для 422 FastAPI возвращает массив ошибок в detail.

## Анализ функций и владельцев

| Контекст | Ответственность | Связь с практиками 1–4 |
|---|---|---|
| Учётные записи | Регистрация, подтверждение почты, вход, профиль, блокировка | Уникальный email; пароль не хранится открыто |
| Управление курсами | Подготовка программы и материалов, модерация, публикация, изменение цены | Редактирует автор своего курса, публикует модератор |
| Заказы | Выбор курса, снимок цены, ожидание и результат оплаты | Только подтверждённая почта; срок оплаты 15 минут — проектное допущение |
| Платежи | Подтверждение списания и исполнение возврата | Финансовый факт отделён от заказа и доступа |
| Доступ и обучение | Выдача доступа, уроки, задания, прогресс, сертификат | Два агрегата: право доступа и результат обучения |
| Отзывы и рейтинги | Отзыв, оценка, агрегированный рейтинг | Один отзыв на пару пользователь/курс; доступ и начатое обучение |
| Возвраты | Заявка пользователя, решение поддержки | Решение поддержки отделено от фактического возврата денег |

## Реализованный API пользователей

| Метод и путь | Запрос / переменные | Успех | Правило |
|---|---|---|---|
| POST /api/users/register | JSON email, name, password | 201: user, confirmation_delivery, demo_confirmation_token | Только роль student; повтор email → 409; DEMO_MODE=1 обязателен до подключения почтового адаптера |
| POST /api/users/confirm-email | JSON token | 200: confirmed=true | Одноразовый код на 24 часа, привязан к аккаунту; повтор/истечение → 400 |
| POST /api/users/login | JSON email, password | 200: access_token, token_type, expires_in | Неверный пароль/блокировка → 401; почта не подтверждена → 403 |
| GET /api/users/me | Bearer token | 200: объект User | Только действующая сессия |
| GET /api/users/{user_id} | user_id, Bearer token | 200: объект User | Сам пользователь либо модератор; чужой профиль → 403 |

### Переменные пользователей

| Переменная | Тип / ограничение | Назначение |
|---|---|---|
| email | Строка EmailStr, хранение в нижнем регистре | Уникальный адрес учётной записи |
| name | Строка 1–100 символов | Отображаемое имя |
| password | При регистрации 10–128 символов | Пароль; хранится соль и PBKDF2-HMAC-SHA256, 600000 итераций |
| user_id / User.id | Строка UUID | Идентификатор пользователя |
| User.role | student, author или moderator в учебном фрагменте | Права; author/moderator создаются административной командой seed |
| User.confirmed | boolean | Подтверждение электронной почты |
| token | Случайная строка 20–200 символов | Одноразовый код подтверждения; в БД только хеш |
| demo_confirmation_token | Строка | Код в ответе ТОЛЬКО учебного режима; не является реальной отправкой email |
| access_token | Случайная строка | Непрозрачный токен сессии |
| token_type | Строка bearer | Способ передачи токена |
| expires_in | Целое 3600 | Срок сессии в секундах |
| confirmation_delivery | Строка demo | Явно указывает демонстрационную выдачу кода |

Пример запроса регистрации:

```json
{"email":"student@example.org","name":"Студент платформы","password":"StudyPassword123!"}
```

Пароль в примере предназначен только для локального учебного стенда. Публичная регистрация с полем role отклоняется с 422. Производственная доставка почты не подключена: при DEMO_MODE=0 регистрация возвращает 503 до изменения БД.

## Реализованный API курсов

| Метод и путь | Запрос / переменные | Успех | Правило |
|---|---|---|---|
| POST /api/courses | JSON title, description, syllabus, price; Bearer | 201: Course | Подтверждённый автор; author_id определяется по сессии, статус draft |
| GET /api/courses | Query limit=20, offset=0 | 200: items, limit, offset | Только опубликованные курсы; доступен без входа |
| GET /api/courses/{course_id} | course_id; Bearer при просмотре черновика | 200: Course | Опубликованный доступен всем; черновик — автору или модератору; иначе 404 |
| POST /api/courses/{course_id}/submit | course_id, Bearer, без тела | 200: Course | Только свой курс автора; draft → pending_moderation; повтор → 409 |
| POST /api/courses/{course_id}/publish | course_id, Bearer, без тела | 200: Course | Модератор одобряет и публикует только pending_moderation; иное состояние → 409 |

### Переменные курсов

| Переменная | Тип / ограничение | Назначение |
|---|---|---|
| course_id / Course.id | Строка UUID | Идентификатор курса |
| author_id | Строка UUID | Владелец; из users-service, не из пользовательского JSON |
| title | Строка 3–200 символов | Название курса |
| description | Строка 10–10000 символов | Описание содержания |
| syllabus | Строка 10–10000 символов | Программа курса |
| price | Decimal ≥0, не более 12 цифр, 2 после точки | Базовая цена каталога |
| currency | Строка RUB | Валюта минимального стенда |
| status | draft / pending_moderation / published | Состояние учебного сценария |
| approved_by | UUID либо null | Модератор, одобривший публикацию |
| limit | Целое 1–100 | Максимальное число курсов страницы |
| offset | Целое ≥0 | Сколько курсов пропустить |
| items | Массив Course | Результаты каталога, упорядоченные по id |

Пример создания курса:

```json
{"title":"Основы Python","description":"Практический курс для начинающих","syllabus":"Переменные, функции и классы","price":"1990.00"}
```

Состояние «одобрен» из полной модели 1–4 в минимальной реализации проходит внутри одной операции модератора вместе с публикацией; факт одобрения сохраняет approved_by. Раздельное одобрение, отклонение, исправление, уроки, материалы, изменение цены и список желаемого остаются спроектированными расширениями.

## Проект API остальных функций

Все строки этого раздела — проект. Параметры пути обозначены фигурными скобками; поля запроса относятся к JSON, если не указано Query. Идентификатор действующего пользователя всегда берётся из сессии, а не доверенного поля user_id клиента. Номинальный успех показан в таблице; стандартные ошибки применяются по правилам выше.

| Контекст | Метод и путь | Запрос / назначение | Успешный ответ |
|---|---|---|---|
| Аккаунты | PATCH /api/users/me | name — новое имя | 200 User |
| Аккаунты | POST /api/users/{user_id}/block | reason — причина, только поддержка | 200 status=blocked |
| Аккаунты | POST /api/users/me/payment-methods | provider_token — токен шлюза, не номер карты | 201 payment_method_id, last4 |
| Курсы | PATCH /api/courses/{course_id} | title, description, syllabus — изменения своего черновика | 200 Course |
| Курсы | POST /api/courses/{course_id}/reject | reason — замечания модератора | 200 status=rejected |
| Курсы | PUT /api/courses/{course_id}/price | amount, currency — новая базовая цена | 200 price, currency |
| Курсы | POST /api/courses/{course_id}/lessons | title, position, required — урок программы | 201 lesson_id |
| Курсы | POST /api/courses/{course_id}/materials | object_key, filename, content_type — ранее загруженный объект S3 | 201 material_id |
| Курсы | PUT /api/users/me/wishlist/{course_id} | Без тела; добавить желание пользователя | 200 course_id |
| Курсы | DELETE /api/users/me/wishlist/{course_id} | Без тела | 204 |
| Заказы | POST /api/orders | course_id — покупаемый курс; Idempotency-Key | 201 Order |
| Заказы | GET /api/orders/{order_id} | Свой заказ либо поддержка | 200 Order |
| Заказы | GET /api/orders | Query limit, offset; только свои | 200 items |
| Заказы | POST /api/orders/{order_id}/cancel | Причина reason; до оплаты | 200 Order |
| Платежи | POST /api/payments | order_id, payment_method_id; Idempotency-Key | 201 payment_id, status, redirect_url |
| Платежи | GET /api/payments/{payment_id} | Свой платёж либо поддержка | 200 Payment |
| Платежи | POST /api/payments/webhooks/provider | provider_event_id, provider_payment_id, status, amount, currency; подпись шлюза | 200 accepted=true |
| Доступ | GET /api/access | Query limit, offset; права текущего пользователя | 200 items |
| Доступ | GET /api/access/{course_id} | Проверка своего права | 200 active, purchase_ids |
| Обучение | POST /api/learning/{course_id}/start | Без тела; требуется активный доступ | 200 progress_id, status |
| Обучение | PUT /api/learning/{course_id}/lessons/{lesson_id}/completion | completed=true — завершение урока | 200 progress_percent |
| Обучение | POST /api/learning/{course_id}/assignments/{assignment_id}/submissions | object_key, comment — работа | 201 submission_id, status |
| Обучение | POST /api/submissions/{submission_id}/grade | passed, feedback — оценка назначенного преподавателя | 200 status |
| Обучение | GET /api/learning/{course_id}/progress | Свой прогресс | 200 completed_lesson_ids, status, progress_percent |
| Обучение | POST /api/learning/{course_id}/certificate | Без тела; выполнены требования и сертификат предусмотрен | 201 certificate_id, download_url |
| Отзывы | POST /api/courses/{course_id}/reviews | rating 1–5, text; доступ и начатое обучение | 201 review_id |
| Отзывы | PATCH /api/reviews/{review_id} | rating, text; только свой отзыв | 200 Review |
| Отзывы | GET /api/courses/{course_id}/reviews | Query limit, offset | 200 items, average_rating |
| Возвраты | POST /api/refunds | order_id, reason, requested_amount; Idempotency-Key | 201 Refund |
| Возвраты | GET /api/refunds/{refund_id} | Автор заявки либо поддержка | 200 Refund |
| Возвраты | POST /api/refunds/{refund_id}/decision | approved, approved_amount, comment; поддержка | 200 Refund |

### Общие переменные проектных ресурсов

| Поле | Тип | Значение и правило |
|---|---|---|
| order_id, payment_id, refund_id | UUID | Идентификаторы своих агрегатов; не взаимозаменяемы |
| lesson_id, assignment_id, submission_id, review_id | UUID | Идентификаторы урока, задания, сдачи работы и отзыва |
| Order | Объект | id, buyer_id, course_id, price_snapshot, currency, status, expires_at |
| Payment | Объект | id, order_id, amount, currency, status, provider_payment_id |
| Refund | Объект | id, order_id, requester_id, reason, requested_amount, approved_amount, status |
| Review | Объект | id, user_id, course_id, rating, text, created_at |
| amount, requested_amount, approved_amount | Decimal >0 | Суммы в валюте покупки; совокупный возврат не больше подтверждённой оплаты |
| price_snapshot | Decimal ≥0 | Неизменяемая стоимость в заказе |
| expires_at, created_at | UTC datetime | Срок оплаты / момент создания |
| status | Строковое перечисление агрегата | Заказ: awaiting_payment/paid/cancelled/expired; платёж: pending/confirmed/failed/refunded; возврат: requested/approved/rejected/completed |
| reason, comment, feedback, text | Строка | Причина, пояснение, обратная связь, текст отзыва соответственно |
| required, completed, passed, approved, active | boolean | Обязательность урока, завершение, зачёт, решение, действие доступа |
| position, progress_percent, rating | Целое | Позиция ≥1, прогресс 0–100, оценка 1–5 |
| object_key | Строка | Идентификатор объекта в S3; сервис проверяет владельца и разрешённый префикс |
| filename, content_type | Строка | Имя и MIME-тип материала; обязательна проверка допустимых типов |
| payment_method_id, provider_token | Строка | Ссылка на сохранённый платёжный инструмент / токен шлюза |
| last4 | Строка из 4 цифр | Маскированное представление, не полные реквизиты |
| provider_event_id, provider_payment_id | Строка | Идентификаторы внешнего события и операции для сверки и защиты от дублей |
| Idempotency-Key | Заголовок, уникальная строка | Повтор одной команды возвращает ранее созданный результат; другое тело с тем же ключом → 409 |
| purchase_ids, completed_lesson_ids | Массив UUID | Основания доступа / завершённые уроки |
| progress_id, certificate_id, material_id | UUID | Идентификаторы прогресса, сертификата, материала |
| redirect_url, download_url | HTTPS URL | Адрес шлюза / краткоживущая подписанная ссылка после проверки доступа |
| average_rating | Decimal 1–5 либо null | Средняя оценка; null при отсутствии отзывов |

## Внутренние взаимодействия

Заказы читают опубликованный курс по REST и сохраняют цену; платежи читают заказ; отзывы проверяют доступ и начало обучения; возвраты читают заказ. Это связи полной архитектуры 1–4. В минимальном коде добавлена техническая REST-проверка личности courses-service → users-service.

Доменная шина RabbitMQ передаёт payment.confirmed → заказы и доступ; refund.approved → платежи; payment.refunded с признаком полного возврата → отзыв доступа по конкретной покупке. course.published используется для уведомления заинтересованных подписчиков. Конверт проектного события: event_id, event_type, occurred_at, aggregate_id, aggregate_version, payload. В PR5 используется упрощённый учебный JSON и имитация нагрузки.

Запись изменения агрегата и Outbox должна быть одной транзакцией. Получатель сохраняет event_id и результат обработки атомарно; повтор не меняет состояние второй раз. После ограниченных повторов ошибка попадает в отдельную очередь. Для доступа хранится терминальное состояние возвращённой покупки: позднее payment.confirmed не снимает запрет. Правило и механизмы спроектированы, но два реализованных сервиса не выполняют платёжный процесс и не содержат готовый Outbox.

## Проверяемый контракт реализации

Точные схемы реализованных запросов выгружены из FastAPI в `openapi/users.json` и `openapi/courses.json`. Таблицы выше дополняют автоматически сформированные схемы бизнес-правилами и ответами; на этом этапе ответы возвращаются словарями и OpenAPI не задаёт их строгую модель. При развитии проекта следует добавить response_model для каждого ответа.
