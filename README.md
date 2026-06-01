# UniInbox

**Омниканальный клиентский инбокс**, который объединяет Telegram, email и веб-чат в
один тредовый вид переписки и надёжно **синхронизирует контакты с CRM** через
очередь с поддержкой повторов. Создан для небольших команд поддержки и продаж,
тонущих в разрозненных каналах.

> Заметка для портфолио: архитектура ports & adapters, идемпотентный приём и
> детерминированная очередь **retry / backoff / dead-letter** — самая сложная часть
> любого реального интеграционного продукта.

## Стек

- **TypeScript** (strict, `noUncheckedIndexedAccess`) · **Node 22**
- **Fastify** (HTTP) · **zod** (валидация payload)
- **Jest** (unit + интеграционные) · **Docker** · **GitHub Actions**

## Архитектура

```
src/
  domain/          каналы, переписки, сообщения, ошибки
  application/     InboxService (приём/тред/ответ), обработчик CRM-синка, порты
  infrastructure/
    channels/      адаптеры Telegram / Email / Webchat (валидация zod)
    in-memory.repos.ts   адаптеры (в проде меняются на Postgres)
    job-queue.ts         очередь retry/backoff/dead-letter (меняется на BullMQ)
    fakes.ts             in-memory CRM + транспорт каналов
  http/            Fastify-сервер (вебхуки, переписки, ответ)
```

### Почему это надёжно

- **Идемпотентный приём** — каждое сообщение провайдера несёт стабильный id; повторный
  вебхук никогда не создаёт дубликат сообщения или вторую CRM-задачу.
- **Надёжный CRM-синк** — неудачные синки повторяются с экспоненциальным backoff и
  попадают в dead-letter список после `maxAttempts`. CRM-upsert идемпотентен по
  `(org, channel, externalId)`, поэтому повторные задачи сходятся к одному контакту.
- **Изоляция каналов** — payload каждого провайдера парсится и валидируется в своём
  адаптере за единым портом `ChannelAdapter`; добавление WhatsApp — это новый адаптер,
  остальное не меняется.

В продакшене in-memory части заменяются — Postgres для репозиториев,
**BullMQ + Redis** для очереди, реальные SDK провайдеров для транспорта — всё за
существующими портами.

## Запуск

```bash
npm install
npm run start:dev      # http://localhost:3000
```

### Попробовать

```bash
# Входящий вебхук Telegram
curl -X POST localhost:3000/webhooks/org_demo/telegram -H 'content-type: application/json' -d '{
  "message":{"message_id":555,"date":1700000000,"text":"Do you have availability?",
  "from":{"id":42,"first_name":"Jane","last_name":"Doe"}}
}'

curl localhost:3000/organizations/org_demo/conversations
curl -X POST localhost:3000/conversations/<ID>/reply -H 'content-type: application/json' \
  -d '{"body":"Yes, mornings are open!","authorName":"Agent"}'
```

## Гейты качества

```bash
npm run typecheck   # tsc --strict
npm test            # jest unit + интеграционные
npm run build
```

## Дорожная карта

- [ ] Postgres-репозитории + адаптер очереди BullMQ/Redis
- [ ] Реальные транспорты провайдеров (Telegram Bot API, SMTP/IMAP, виджет веб-чата)
- [ ] Адаптер канала WhatsApp
- [ ] Назначение агентов, SLA-таймеры и шаблоны ответов
- [ ] Исходящие CRM-вебхуки (двусторонний синк)

## Лицензия

MIT
