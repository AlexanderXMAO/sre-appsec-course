# Модуль 5. n8n: оркестрация и автоматизация

**Недели:** 8–9  
**Цель:** поднять n8n в Docker/Compose и автоматизировать SRE/операционные процессы без ручного toil.

---

## 1. Теория

### 1.1 Что такое n8n

n8n — workflow automation (fair-code): визуальные сценарии из узлов (nodes), триггеров и интеграций.
Близкие аналоги: Zapier, Make, Temporal (другой класс), Airflow (data-oriented).

Для SRE n8n полезен как:
- клей между GitLab / Jira / Alertmanager / Slack / Confluence / LLM
- оркестратор runbook-автоматизации (с осторожностью!)
- прототип AI-агента с tool calling через HTTP nodes

### 1.2 Архитектура n8n

- **Main process** — UI, API, orchestration
- **Workers** (queue mode) — выполнение при масштабировании
- **DB** — Postgres рекомендуется (SQLite только для демо)
- **Redis** — очередь в queue mode
- Credentials хранятся зашифрованно (нужен `N8N_ENCRYPTION_KEY`)

Режимы:
| Режим | Когда |
|-------|-------|
| Regular (in-process) | lab, малые объёмы |
| Queue mode | prod-like, параллелизм, устойчивость |

### 1.3 Модель workflow

- Trigger: Webhook, Cron, Email, Kafka, Manual…
- Nodes: HTTP Request, IF/Switch, Code, Function, Set, Merge
- Data: JSON items (массив элементов проходит по графу)
- Error workflows / Error Trigger
- Idempotency и retries — проектируйте явно

### 1.4 Безопасность автоматизации

- Least privilege tokens (Jira/GitLab scopes)
- Webhook auth (HMAC/header secret)
- Не выполнять произвольные shell на проде без строгих guardrails
- Audit: кто менял workflow
- Secrets только в Credentials store / env, не в нодах plaintext

---

## 2. Поднятие n8n через Docker Compose

```yaml
services:
  n8n:
    image: n8nio/n8n:1.72.1
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - NODE_ENV=production
      - WEBHOOK_URL=http://localhost:5678/
      - GENERIC_TIMEZONE=Asia/Yekaterinburg
      - N8N_ENCRYPTION_KEY=change-me-to-long-random
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=n8n-db
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=n8n
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      n8n-db:
        condition: service_healthy
    networks: [automation]

  n8n-db:
    image: postgres:16
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: n8n
      POSTGRES_DB: n8n
    volumes:
      - n8n_pg:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n -d n8n"]
      interval: 5s
      retries: 10
    networks: [automation]

volumes:
  n8n_data:
  n8n_pg:

networks:
  automation:
```

```bash
docker compose -f compose.n8n.yml up -d
# UI: http://localhost:5678
```

За reverse proxy (Traefik/Nginx) добавьте TLS и basic auth/SSO на edge.

---

## 3. Учебные сценарии автоматизации

### 3.1 Alert → Ticket → Notify

```
Webhook (Alertmanager) → IF severity>=critical
  → HTTP create Jira issue
  → HTTP post Slack/Telegram
  → (optional) Confluence page from template
```

Поля webhook: alertname, instance, summary, startsAt.

### 3.2 GitLab pipeline failed → разбор

```
GitLab webhook (Pipeline Hook)
  → Filter status=failed
  → HTTP get job logs (урезанно)
  → LLM summarize (модуль 12)
  → Comment to MR + Jira link
```

### 3.3 Nightly health report

```
Cron 08:00 → HTTP Prometheus API (query)
  → Code node: format SLO burn
  → Email/Telegram report
```

### 3.4 Inventory sync

```
Cron → HTTP CMDB/API → Transform → Update Confluence table
```

---

## 4. Практика узлов

### HTTP Request node
- Методы GET/POST/PUT/PATCH/DELETE
- Auth: Header / OAuth2 / Generic Credential
- Pagination
- Expression mode: `{{$json.body.alerts[0].labels.alertname}}`

### Code node (JavaScript)
```javascript
// пример нормализации алерта
const a = items[0].json;
return [{
  json: {
    title: `[${a.status}] ${a.labels.alertname}`,
    host: a.labels.instance,
    sev: a.labels.severity || 'warning'
  }
}];
```

### IF / Switch
Ветвление по severity, project, environment.

### Error handling
- Retry on fail (с backoff)
- Continue on fail + Error Workflow
- Dead-letter: писать в таблицу/чат «ручной разбор»

---

## 5. Лабораторные работы

### Lab 5.1 — Поднять n8n + Postgres

Создайте пользователя admin, сохраните encryption key в password manager.

### Lab 5.2 — Webhook hello

1. Webhook trigger → Set → Respond to Webhook
2. Проверьте `curl -X POST URL -d '{"msg":"hi"}' -H 'Content-Type: application/json'`

### Lab 5.3 — Cron + HTTP health

Каждые 5 минут дергайте `/health` demo-api; при fail отправляйте сообщение в Telegram/email.

### Lab 5.4 — Мини-интеграция с GitLab/Jira (cloud или self-hosted)

Создайте issue из webhook; приложите labels `sre-lab`, `auto`.

### Lab 5.5 — Идемпотентность

Сделайте защиту от дублей: ключ `alertname+instance+fingerprint` в static data / Redis / DB.

---

## 6. Самопроверка

1. Почему SQLite плох для параллельных workflow?
2. Зачем `N8N_ENCRYPTION_KEY` и что будет при его потере?
3. Чем автоматизация runbook опасна без guardrails?
4. Как обеспечить секрет для webhook?
5. Когда нужен queue mode?

---

## 7. Чеклист

- [ ] n8n поднят через Compose с Postgres
- [ ] ≥3 рабочих workflow
- [ ] Credentials не захардкожены в nodes
- [ ] Есть error-path
- [ ] Описаны сценарии для Capstone (алерты/Jira/LLM)
