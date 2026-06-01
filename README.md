# UniInbox

An **omnichannel customer inbox** that unifies Telegram, email and web-chat into
one threaded conversation view, and reliably **syncs contacts to a CRM** through
a retry-aware background queue. Built for small support and sales teams that are
drowning in scattered channels.

> Portfolio note: ports & adapters architecture, idempotent ingestion, and a
> deterministic **retry / backoff / dead-letter** queue — the hard part of any
> real integration product.

## Stack

- **TypeScript** (strict, `noUncheckedIndexedAccess`) · **Node 22**
- **Fastify** (HTTP) · **zod** (payload validation)
- **Jest** (unit + integration) · **Docker** · **GitHub Actions**

## Architecture

```
src/
  domain/          channels, conversations, messages, errors
  application/     InboxService (ingest/thread/reply), CRM-sync handler, ports
  infrastructure/
    channels/      Telegram / Email / Webchat adapters (zod-validated)
    in-memory.repos.ts   adapters (swap for Postgres in prod)
    job-queue.ts         retry/backoff/dead-letter queue (swap for BullMQ)
    fakes.ts             in-memory CRM + channel transport
  http/            Fastify server (webhooks, conversations, reply)
```

### Why it is robust

- **Idempotent ingestion** — every provider message carries a stable id; a
  retried webhook never creates a duplicate message or a second CRM job.
- **Reliable CRM sync** — failed syncs retry with exponential backoff and land
  in a dead-letter list after `maxAttempts`. CRM upsert is idempotent by
  `(org, channel, externalId)`, so repeated jobs converge to one contact.
- **Channel isolation** — each provider's payload shape is parsed and validated
  in its own adapter behind a single `ChannelAdapter` port; adding WhatsApp is a
  new adapter, nothing else changes.

In production the in-memory pieces are replaced — Postgres for repositories,
**BullMQ + Redis** for the queue, real provider SDKs for the transport — all
behind the existing ports.

## Run

```bash
npm install
npm run start:dev      # http://localhost:3000
```

### Try it

```bash
# Inbound Telegram webhook
curl -X POST localhost:3000/webhooks/org_demo/telegram -H 'content-type: application/json' -d '{
  "message":{"message_id":555,"date":1700000000,"text":"Do you have availability?",
  "from":{"id":42,"first_name":"Jane","last_name":"Doe"}}
}'

curl localhost:3000/organizations/org_demo/conversations
curl -X POST localhost:3000/conversations/<ID>/reply -H 'content-type: application/json' \
  -d '{"body":"Yes, mornings are open!","authorName":"Agent"}'
```

## Quality gates

```bash
npm run typecheck   # tsc --strict
npm test            # jest unit + integration
npm run build
```

## Roadmap

- [ ] Postgres repositories + BullMQ/Redis queue adapter
- [ ] Real provider transports (Telegram Bot API, SMTP/IMAP, web-chat widget)
- [ ] WhatsApp channel adapter
- [ ] Agent assignment, SLA timers, and canned replies
- [ ] Outbound CRM webhooks (two-way sync)

## License

MIT
