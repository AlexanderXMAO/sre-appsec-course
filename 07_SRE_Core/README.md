# Модуль 7. SRE Core: надёжность, инциденты, хаос

**Недели:** 10–12  
**Цель:** применять язык и практики Google SRE / industry SRE на своём стенде.

---

## 1. Теория

### 1.1 SRE vs DevOps vs классический ops

- **DevOps** — культура/практики совместной поставки
- **SRE** — инженерный подход к надёжности с количественными целями (SLO) и устранением toil
- Общее: автоматизация, CI/CD, IaC, blameless culture

### 1.2 Availability математика

Availability ≈ uptime / (uptime + downtime).

| Класс | Availability | Downtime / month | Downtime / year |
|-------|--------------|------------------|-----------------|
| 2 nines | 99% | ~7.3 h | ~3.65 d |
| 3 nines | 99.9% | ~43.8 m | ~8.8 h |
| 4 nines | 99.99% | ~4.4 m | ~52.6 m |
| 5 nines | 99.999% | ~26 s | ~5.3 m |

Важно: availability сервиса ≠ availability всех зависимостей. Считайте путь пользователя.

### 1.3 SLI / SLO / SLA / Error Budget

- **SLI** — количественная мера (доля успешных запросов, latency p99, freshness)
- **SLO** — целевое значение SLI за окно (30 дней)
- **SLA** — контракт с последствиями (обычно слабее внутреннего SLO)
- **Error Budget** = 1 − SLO. Бюджет на ошибки/риски/релизы

Пример:
- SLI: доля HTTP не-5xx за 30 дней
- SLO: 99.9%
- Budget: 0.1% ≈ 43 мин «полного простоя» эквивалента

**Burn rate**: скорость расхода бюджета. Multi-window multi-burn-rate алерты (Google SRE Workbook) — стандарт де-факто.

### 1.4 Toil

Toil — ручная, повторяющаяся, автоматизируемая работа без долгосрочной ценности.
Цель: держать toil ограниченным (ориентир Google — <50% времени), остальное — инженерия.

### 1.5 Инцидент-менеджмент

Роли:
- **Incident Commander (IC)**
- **Communications**
- **Subject Matter Experts**

Фазы: Detect → Triage → Mitigate → Resolve → Follow-up.

Severity matrix (пример):
| Sev | Impact | Response |
|-----|--------|----------|
| SEV1 | полный outage prod / data loss | немедленно, war room |
| SEV2 | серьёзная деградация | быстрый response |
| SEV3 | ограниченный impact | в рабочие часы |
| SEV4 | косметика | backlog |

### 1.6 Blameless postmortem

Обязательные поля:
- timeline
- impact (user + SLI)
- root cause(s) / contributing factors
- what went well / poorly
- action items с владельцами и сроками
- detection gaps

Запрещено: персональные обвинения. Разрешено: системные причины.

### 1.7 Change management

- Progressive delivery: canary, blue/green, feature flags
- Rollback быстрее fix-forward, если нет уверенности
- Change fail rate / DORA metrics как зеркало процесса

### 1.8 Capacity & demand

- Forecasting по saturation метрикам
- Load testing (k6, vegeta) перед пиками
- Headroom policy (например, CPU <70% на пике)

### 1.9 Chaos engineering

Гипотеза → эксперимент → наблюдение → улучшение.
Начинайте с staging/lab. Примеры: kill pod/container, inject latency, block dependency, fill disk.

---

## 2. Практика расчёта SLO

Для demo-api:

```text
SLI_success = successful_requests / total_valid_requests
SLO = 99.5% over 28d rolling

SLI_latency = requests with latency <= 300ms / total
SLO_latency = 99% over 28d
```

PromQL эскиз:

```promql
sum(rate(http_requests_total{code!~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

Alert burn rate (идея):

```promql
# пример мысли, не копипаст «как есть» без окон
1 - (
  sum(rate(http_requests_total{code!~"5.."}[1h]))
  /
  sum(rate(http_requests_total[1h]))
) > 14 * (1 - 0.995)
```

---

## 3. Лабораторные работы

### Lab 7.1 — Определите SLO для своего сервиса

Документ: user journeys, SLI, окна, бюджет, исключения (maintenance).

### Lab 7.2 — Incident game day

1. Сценарий: «диск БД заполнен» или «dependency timeout»
2. Назначьте IC
3. Ведите timeline в Confluence/Markdown
4. Почините, напишите postmortem

### Lab 7.3 — Error budget policy

Напишите правила: при бюджете <20% — freeze рисковых релизов; при burn критический — page on-call.

### Lab 7.4 — Chaos day

В lab: `docker kill` redis / добавляете `tc netem delay 500ms` в netns / заполняете диск.
Сверьте, сработали ли алерты и runbook.

---

## 4. Шаблоны

### Postmortem (минимум)

```markdown
# Postmortem: <title>
Date / Authors / Severity / Status
## Summary
## Impact
## Timeline (UTC)
## Root causes
## Lessons
## Action items
| ID | Action | Owner | Due | Status |
```

### On-call handoff

```markdown
## Active incidents
## Risky changes
## SILENT failures / weak alerts
## Capacity notes
```

---

## 5. Самопроверка

1. Почему SLA ≠ SLO?
2. Что такое burn rate и зачем multi-window?
3. Чем mitigation отличается от root cause fix?
4. Когда fix-forward предпочтительнее rollback?
5. Как измерить toil?

---

## 6. Чеклист

- [ ] SLO документ утверждён «для себя»
- [ ] Проведён ≥1 game day
- [ ] Есть шаблон postmortem
- [ ] Error budget policy записана
- [ ] Список toil и план автоматизации (n8n/агенты)
