# Модуль 8. Observability: метрики, логи, трейсы

**Недели:** 12–13  
**Цель:** поднять полный стек наблюдения и научиться debug по телеметрии, а не по догадкам.

---

## 1. Теория

### 1.1 Monitoring vs Observability

- Monitoring: известные неизвестные (дашборды/алерты по заранее определённым симптомам)
- Observability: способность понять новое состояние системы по внешним выходам (high cardinality exploration)

Три столпа (+ непрерывный profiling как 4-й):
1. **Metrics**
2. **Logs**
3. **Traces**

### 1.2 USE / RED / Four Golden Signals

- **Golden Signals** (Google): Latency, Traffic, Errors, Saturation
- **RED** (сервисы): Rate, Errors, Duration
- **USE** (ресурсы): Utilization, Saturation, Errors

### 1.3 Метрики

Типы Prometheus:
- Counter — только растёт (requests_total)
- Gauge — вверх/вниз (queue_depth)
- Histogram — бакеты latency
- Summary — квантили на клиенте (осторожно с агрегацией)

Кардинальность labels: `user_id` в метках = смерть Prometheus. Высокая кардинальность → логи/трейсы.

### 1.4 Логи

Структурированные JSON логи > plaintext.
Поля: ts, level, service, trace_id, span_id, msg, error, ctx.
PII/секреты не логировать.

### 1.5 Трейсы

Span = единица работы; Trace = дерево span'ов.
Контекст: W3C Trace Context (`traceparent`).
Sampling: head-based / tail-based.

### 1.6 Алертинг

Принципы:
- Алерт на симптомы (user pain), не только на причины
- Каждая страница имеет runbook
- Устраняйте flapping и шум (иначе pager deafness)
- Warning vs Critical маршруты

---

## 2. Стек лаборатории

Рекомендуемый Compose-набор:
- **Prometheus** — metrics scrape
- **Grafana** — UI
- **Loki** + Promtail/Alloy — logs
- **Tempo** или **Jaeger** — traces
- **Alertmanager** — routing
- **Node exporter** + **cAdvisor** — host/container

Минимальный scrape:

```yaml
scrape_configs:
  - job_name: prometheus
    static_configs: [{ targets: ["localhost:9090"] }]
  - job_name: api
    metrics_path: /metrics
    static_configs: [{ targets: ["api:8000"] }]
  - job_name: node
    static_configs: [{ targets: ["node-exporter:9100"] }]
```

---

## 3. Что инструментировать в API

- `http_requests_total{method,route,code}`
- `http_request_duration_seconds_bucket{...}`
- `db_query_duration_seconds`
- `dependency_up{name}` или health gauges
- бизнес-SLI: `orders_created_total`

Лог с correlation:

```json
{"ts":"2026-04-01T10:00:00Z","level":"error","service":"api","trace_id":"abc","msg":"db timeout","err":"connection timed out"}
```

---

## 4. Лабораторные работы

### Lab 8.1 — Поднять observability stack

Compose up; импортируйте дашборд RED для api.

### Lab 8.2 — От метрики к причине

1. Создайте ошибку dependency
2. Увидьте error rate ↑
3. Перейдите в логи по окну времени
4. Найдите trace медленного запроса

### Lab 8.3 — Alertmanager + runbook

Alert: error rate >2% for 5m → webhook в n8n → Jira.
Runbook в Confluence/Markdown со ссылкой из аннотации алерта.

### Lab 8.4 — Recording rules + SLO dashboard

Сделайте recording rules для SLI и панель burn rate.

---

## 5. Самопроверка

1. Почему высокая кардинальность губит TSDB?
2. Чем histogram лучше summary для p99 по флоту?
3. Почему алерт «CPU > 80%» часто плохой как paging alert?
4. Зачем trace_id в логах?
5. Что такое saturation и как её мерить для Postgres?

---

## 6. Чеклист

- [ ] Prometheus+Grafana+Loki(+Tempo) работают
- [ ] RED дашборд для api
- [ ] ≥3 осмысленных алерта с runbook
- [ ] Корреляция metrics↔logs↔traces показана на демо
- [ ] SLO панели отображают бюджет
