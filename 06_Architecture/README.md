# Модуль 6. Архитектура приложений для SRE

**Недели:** 9–10  
**Цель:** читать и проектировать архитектуры с точки зрения надёжности, масштабирования и failure modes.

---

## 1. Теория

### 1.1 Зачем SRE архитектура

SRE не только «тушит пожары»: влияет на design review, capacity, rollback, blast radius, observability hooks.
Вопрос инженера: **как система деградирует**, а не только как работает в happy path.

### 1.2 Стили архитектуры

| Стиль | Суть | Сильные стороны | Слабые |
|-------|------|-----------------|--------|
| Монолит | один деплой-артефакт | простота ops на старте | scaling/owner boundaries |
| Модульный монолит | границы модулей внутри одного деплоя | компромисс | дисциплина границ |
| Микросервисы | независимые сервисы | scale teams/deploy | сеть, данные, сложность |
| Event-driven | события/очереди | развязка во времени | eventual consistency |
| Serverless | functions + managed | меньше ops железа | cold start, vendor limits |

### 1.3 CAP, PACELC и согласованность

- **CAP**: при Partition выбираете Consistency или Availability
- Практика: большинство веб-систем — AP + eventual consistency на краях, CP для денег/инвентаря
- **PACELC**: даже без partition есть tradeoff Latency vs Consistency

Уровни изоляции БД (READ COMMITTED, REPEATABLE READ, SERIALIZABLE) влияют на аномалии и latency.

### 1.4 Синхрон vs асинхрон

- Sync HTTP/gRPC: проще ментально, cascading failures
- Async queues (RabbitMQ, Kafka, NATS, SQS): буфер пиков, сложнее семантика доставки

Семантики:
- at-most-once
- at-least-once (нужна идемпотентность)
- exactly-once (дорого/ограниченно; часто «effectively once» через outbox+idempotency keys)

### 1.5 Паттерны устойчивости (resilience)

| Паттерн | Идея |
|---------|------|
| Timeout | всегда ограниченное ожидание |
| Retry + exponential backoff + jitter | против транзиентных сбоев |
| Circuit breaker | не бить уже мёртвый dependency |
| Bulkhead | изоляция пулов ресурсов |
| Rate limit / load shedding | защита себя |
| Cache | снизить нагрузку (stale tradeoff) |
| CQRS / read replicas | разделение чтения/записи |
| Outbox / Inbox | надёжная интеграция |
| Saga | распределённые транзакции через компенсации |
| Graceful degradation | урезанный функционал лучше hard-down |

### 1.6 Данные

- OLTP vs OLAP
- Шардирование, партиционирование
- Миграции схемы: expand/contract
- Backup/Restore RPO/RTO как архитектурное требование
- Single writer vs multi-master

### 1.7 Границы сервисов

Признаки плохого разреза:
- chatty RPC (латентность ↑)
- shared DB между сервисами
- циклические зависимости
- нет owner/team

Правило: сервис = граница данных + команда + SLO.

### 1.8 Edge и входной путь

Client → CDN → WAF/LB → API Gateway → Services → Data stores

Где терминировать TLS, где authn, где rate limit — решения architecture review.

### 1.9 12-Factor (кратко для эксплуатации)

Config via env, disposable processes, logs as event streams, backing services as attached resources — напрямую стыкуется с контейнерами и CI/CD.

---

## 2. Failure Mode Analysis (обязательный навык)

Для каждого компонента заполняйте:

| Компонент | Failure | Детекция | Impact | Mitigation |
|-----------|---------|----------|--------|------------|
| Postgres primary | disk full | disk alert, errors | write outage | disk watermark, failover |
| Redis | OOM | metrics | cache miss storm | memory limit + eviction policy + app fallback |
| Upstream API | 5xx/timeout | RED metrics | user errors | circuit breaker + stale cache |
| Queue | lag ↑ | lag SLO | delay processing | autoscale consumers / shed load |

---

## 3. Лабораторные работы

### Lab 6.1 — Разбор demo-системы

Нарисуйте C4 (Context/Container/Component) для вашего compose-стека.

### Lab 6.2 — Cascading failure demo

1. API → slow dependency (timeout большой)
2. Увеличьте concurrency
3. Наблюдайте исчерпание workers/пула соединений
4. Внедрите timeout+circuit breaker и сравните

### Lab 6.3 — Idempotent consumer

Сделайте обработчик очереди (или HTTP retry) с idempotency key в Redis/DB.

### Lab 6.4 — Architecture Decision Record (ADR)

Напишите ADR: «Почему Postgres, а не SQLite для n8n/prod lab» и «Почему reverse proxy на edge».

---

## 4. Самопроверка

1. Когда монолит лучше микросервисов?
2. Почему retries без идемпотентности опасны?
3. Чем cache stampede отличается от обычного cache miss?
4. Что такое blast radius и как его уменьшать?
5. Как связать архитектурный паттерн с SLO?

---

## 5. Чеклист

- [ ] C4-диаграмма lab-системы
- [ ] Таблица failure modes ≥8 строк
- [ ] ≥1 ADR
- [ ] Демо resilience-паттерна в коде/прокси
- [ ] Понимаю CAP на примерах своих компонентов
