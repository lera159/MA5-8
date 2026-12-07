# ПР5. Онлайн-платформа продажи курсов

Задворная Валерия и Цибизов Максим, ИКБО-66-23.

## Назначение и границы

Шесть учебных сценариев RabbitMQ из задания преподавателя. События согласованы с практиками 1–4: публикация курса, подтверждение оплаты, одобрение возврата. Обработчик пока выводит событие и имитирует нагрузку; он не выдаёт доступ к реальному курсу и не списывает деньги. Бизнес-обработчики с Outbox, идемпотентностью и очередью ошибок относятся к последующей реализации, здесь не заявлены как готовые.

Номер варианта по билету не известен, поэтому приведены все варианты. В коде общий префикс `ikbo-66-23_zadvornaya_tsibizov`; для индивидуальной демонстрации строго по шаблону преподавателя используйте `--prefix ikbo-66-23_zadvornaya` либо `--prefix ikbo-66-23_tsibizov` во всех командах сценария.

## Подготовка

Требуются Python 3.12 и Docker с Compose. Из каталога проекта:

```console
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate
python -m pip install -r requirements-pr5.txt
python -m pip install pytest==8.3.5
docker compose -f compose.pr5.yaml up -d --wait
```

RabbitMQ Management: http://localhost:15672, пользователь `courses_lab`, пароль `courses_lab_local`. Это публичные учебные реквизиты локального стенда; оба порта привязаны к localhost. Для удалённого стенда задайте собственный `AMQP_URL` с экранированием специальных символов URL. Не используйте чужой сервер из методички без доступа преподавателя.

## 1. Exclusive

В терминале A:

```console
python -m pr5.lab consume exclusive
```

Дождаться READY; в терминале B:

```console
python -m pr5.lab publish exclusive --message "Курс Python опубликован"
```

Очередь существует только пока открыто создавшее её соединение. Другой издатель может отправлять в неё сообщения, но не может владеть или потреблять её. После Ctrl+C в A очередь удаляется. Издатель намеренно не повторяет объявление exclusive из другого соединения.

## 2. Durable и сохранение сообщения

После завершения предыдущего сценария:

```console
python -m pr5.lab setup durable
python -m pr5.lab publish durable --key payment.confirmed --message "Оплата заказа order-demo-001 подтверждена"
docker compose -f compose.pr5.yaml restart rabbitmq
docker compose -f compose.pr5.yaml up -d --wait
python -m pr5.lab consume durable
```

Ожидается получение сохранённого сообщения, затем ACK. Не запускайте потребителя до перезапуска: иначе сообщение уже будет обработано. И очередь, и сообщение настроены для сохранения; volume сохраняет данные контейнера. Publisher confirm подтверждает приём брокером, а не завершение бизнес-операции. После Ctrl+C удалить пустую очередь перед сменой типа:

```console
python -m pr5.lab delete durable
```

`delete` откажется удалять очередь с сообщениями или потребителем. Не используйте `down -v` при проверке сохранности: команда удаляет данные volume.

## 3. Auto-delete

В A запустить `python -m pr5.lab consume auto-delete`; в B — `python -m pr5.lab publish auto-delete --message "Курс отправлен на модерацию"`. После Ctrl+C в A очередь удаляется, поскольку отключился последний потребитель. Это не удаление по таймеру. Перед запуском очередь с прежним несовместимым типом должна быть удалена.

## 4. Fanout, нагрузка символом #

В разных терминалах:

```console
python -m pr5.lab consume fanout --subscriber orders
python -m pr5.lab consume fanout --subscriber access
python -m pr5.lab publish fanout --key payment.confirmed --message "Оплата подтверждена ###"
```

Каждый подписчик получает свою копию сообщения; каждый обрабатывает её три секунды. Очереди постоянные, сообщения persistent. Для проверки offline-доставки сначала создайте обе очереди через `setup fanout --subscriber ...`, затем публикуйте без потребителей. Очередь должна быть привязана до публикации. Fanout здесь демонстрирует рассылку; целевая доменная фильтрация описана в topic.

## 5. Direct, нагрузка символом *

```console
python -m pr5.lab consume direct --subscriber access --bind payment.confirmed
python -m pr5.lab consume direct --subscriber payments --bind refund.approved
python -m pr5.lab publish direct --key payment.confirmed --message "Выдать доступ после оплаты **"
python -m pr5.lab publish direct --key refund.approved --message "Выполнить возврат *"
```

Получатель выбирается по точному ключу. Сообщения этого варианта transient; сохранение при перезапуске не обещается. Очереди оставлены durable для совместимости и предсказуемой настройки.

## 6. Topic, нагрузка символом -

```console
python -m pr5.lab consume topic --subscriber catalog --bind "course.*"
python -m pr5.lab consume topic --subscriber orders --bind "payment.#"
python -m pr5.lab publish topic --key course.published --message "Курс опубликован ---"
python -m pr5.lab publish topic --key payment.confirmed --message "Оплата подтверждена --"
```

`course.*` принимает ровно одно слово после course; `payment.#` — любое число слов после payment, включая ноль. Символы шаблона относятся к ключу привязки, а `-` в тексте задаёт секунды нагрузки. Очереди и сообщения постоянные. При неизвестном маршруте publisher confirmation + mandatory дают ошибку вместо ложного сообщения об успехе.

## Проверки и реальные ограничения

```console
python -m pytest pr5/test_lab.py -q
# Linux/macOS:
RUN_RABBITMQ_TESTS=1 python -m pytest pr5/test_broker_live.py -v
# PowerShell:
$env:RUN_RABBITMQ_TESTS="1"
python -m pytest pr5/test_broker_live.py -v
```

Локальные проверки используют mock канала и не подтверждают работу брокера. Live-проверки проверяют fanout/direct/topic, запрет чужого потребления exclusive, auto-delete и возврат сообщения без ACK. Сохранение при перезапуске проверяется отдельным ручным сценарием выше. Тесты используют уникальные очереди и удаляют их; не направляйте их в производственный брокер.

Нормальное поведение при повторной доставке — возможный повтор обработки. В реальном платёжном процессе необходимы идемпотентность по event_id и проверка состояния заказа, в том числе запрет восстановления доступа после полного возврата. Учебный обработчик ПР5 эти операции не выполняет.

## Зафиксированный статус

19 локальных тестов выполнены успешно 14.11.2026. Docker/RabbitMQ в среде подготовки отсутствуют, поэтому live-проверки и рестарт брокера пока не выполнялись. Сценарии выше описывают ожидаемый результат целевого стенда. RabbitMQ 4.1 — фиксированная учебная ветка; обновление тега требует повторной проверки сценариев.

## Документация

- https://www.rabbitmq.com/tutorials/tutorial-two-python
- https://www.rabbitmq.com/tutorials/tutorial-three-python
- https://www.rabbitmq.com/tutorials/tutorial-five-python
- https://www.rabbitmq.com/docs/queues
- https://pika.readthedocs.io/en/stable/examples/blocking_delivery_confirmations.html
