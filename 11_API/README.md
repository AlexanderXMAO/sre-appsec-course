# Модуль 11. API: проектирование, эксплуатация и безопасность

**Недели:** 16–17  
**Цель:** проектировать и эксплуатировать API так, чтобы их можно было наблюдать, версионировать и защищать.

---

## 1. Теория

### 1.1 Стили API

| Стиль | Когда |
|-------|-------|
| REST/JSON over HTTP | публичные и внутренние CRUD/бизнес API |
| RPC (gRPC) | внутренние low-latency сервисы |
| GraphQL | гибкие клиентские выборки (сложнее кэш/authz) |
| Webhooks | server-to-server callbacks |
| Async API (events) | интеграция через брокер |

### 1.2 REST-практика для SRE

- Ресурсы и глаголы HTTP
- Идемпотентность: GET/PUT/DELETE идемпотентны; POST — нет (нужен Idempotency-Key)
- Коды: правильная семантика 2xx/4xx/5xx
- Пагинация, фильтрация, сортировка
- Проблемные детали RFC 7807 (`application/problem+json`)

### 1.3 Контракты

- OpenAPI 3.x как source of truth
- Contract testing (Pact) между сервисами
- Совместимость: backward compatible changes
- Версионирование: URI (`/v1`) vs header — главное политика deprecation

### 1.4 Authn / Authz

- Authn: кто ты (API keys, JWT, mTLS, OAuth2/OIDC)
- Authz: что тебе можно (RBAC/ABAC, scopes)
- Service-to-service: mTLS или short-lived JWT от identity
- Для пользователей: Authorization Code + PKCE; client credentials для M2M

Опасности JWT: длинный TTL без revoke, путаница `alg=none`, неверная валидация `aud`/`iss`.

### 1.5 Надёжность API

- Timeouts на клиенте и сервере
- Лимиты размера тела
- Rate limiting / quota
- Bulkheads на пулы исходящих соединений
- Graceful shutdown: перестать брать новые запросы, дождаться inflight
- Health endpoints: `/health/live`, `/health/ready` (ready проверяет зависимости осторожно)

### 1.6 Наблюдаемость API

RED metrics по route template (не по raw URL с id!).
Пример плохого label: `/users/123` → взрыв кардинальности.
Хороший: `/users/{id}`.

### 1.7 API Security (связка AppSec)

- BOLA/IDOR
- Mass assignment
- Excessive data exposure
- Injection
- SSRF на webhook URL / URL fetchers
- Inventory: теневые API и устаревшие версии

---

## 2. Практика OpenAPI (фрагмент)

```yaml
openapi: 3.0.3
info:
  title: Demo API
  version: 1.0.0
paths:
  /v1/items:
    get:
      summary: List items
      parameters:
        - in: query
          name: page
          schema: { type: integer, minimum: 1 }
      responses:
        "200":
          description: OK
    post:
      summary: Create item
      parameters:
        - in: header
          name: Idempotency-Key
          required: true
          schema: { type: string, format: uuid }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ItemCreate"
      responses:
        "201": { description: Created }
        "409": { description: Conflict }
components:
  schemas:
    ItemCreate:
      type: object
      required: [name]
      properties:
        name: { type: string, minLength: 1, maxLength: 100 }
```

---

## 3. Лабораторные работы

### Lab 11.1 — Спецификация и mock

Опишите OpenAPI для demo-api; сгенерируйте клиентов/доку.

### Lab 11.2 — Idempotency-Key

Реализуйте POST с ключом; повторите запрос — без дубля сущности.

### Lab 11.3 — Ready vs Live

Смоделируйте падение БД: liveness OK, readiness FAIL; LB перестаёт слать трафик.

### Lab 11.4 — Rate limit

Ограничьте `/login` и публичный GET; проверьте 429 и заголовки лимита.

### Lab 11.5 — Контракт в CI

В pipeline добавьте валидацию OpenAPI + тесты, что handlers соответствуют схемам (базово).

---

## 4. Самопроверка

1. Почему raw URL path плох как label метрики?
2. Чем ready отличается от live?
3. Когда нужен Idempotency-Key?
4. Чем API key хуже OAuth2 client credentials для M2M?
5. Как версионировать breaking change безопасно?

---

## 5. Чеклист

- [ ] OpenAPI актуален
- [ ] Есть authn/z модель
- [ ] Rate limit и timeouts настроены
- [ ] RED метрики по шаблонам маршрутов
- [ ] Webhook/SSRF риски учтены
