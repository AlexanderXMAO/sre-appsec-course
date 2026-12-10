# Модуль 13. Capstone: итоговый проект SRE + AppSec

**Недели:** 18–20  
**Цель:** собрать единый воспроизводимый стенд и защитить его как портфолио-проект.

---

## 1. Постановка

Постройте систему **«SRE Lab Platform»**:

1. Демо-приложение (API + DB + Redis) за **HAProxy** (L7, health checks, canary weight)
2. Observability: Prometheus, Grafana, Loki, Alertmanager (+ метрики HAProxy)
3. CI/CD в GitLab: build → test → scan → deploy staging
4. Документация: Jira-процесс + Confluence/Markdown KB
5. n8n автоматизации + AI-агент triage алертов
6. AppSec controls в pipeline и hardening runtime
7. (Опционально senior+) Keepalived VIP на двух LB-ВМ

Всё должно подниматься на вашей виртуализации (VirtualBox/Proxmox) с Docker Compose.

---

## 2. Обязательные deliverables

### 2.1 Инфраструктура

- [ ] ≥1 Linux VM (лучше 2–3: platform + LB-B/Keepalived + optional GitLab)
- [ ] IP-план и схемы сетей
- [ ] HAProxy на edge: health checks, canary/weights, stats/metrics
- [ ] `docker compose` mono-repo или набор compose-файлов
- [ ] Скрипт `make up` / `./scripts/bootstrap.sh`
- [ ] Snapshot/backup инструкция

### 2.2 Надёжность

- [ ] Документ SLO/SLI/Error Budget
- [ ] Дашборды RED + host saturation
- [ ] ≥5 алертов с runbooks
- [ ] Один проведённый GameDay + postmortem

### 2.3 Поставка

- [ ] GitLab pipeline зелёный на `main`
- [ ] Deploy staging из CI
- [ ] Связка Jira issue ↔ MR ↔ deploy

### 2.4 Безопасность

- [ ] Threat model
- [ ] Secret scan + SAST + image scan как gate
- [ ] Non-root containers, минимальные publish ports
- [ ] Security incident runbook

### 2.5 AI автоматизация

- [ ] n8n: alert → Jira draft → notify
- [ ] LLM summary с RAG по runbooks
- [ ] Политика human-in-the-loop

### 2.6 Документация защиты

- [ ] Architecture C4
- [ ] README «как поднять с нуля за N минут»
- [ ] Видео/скринпрохождение 5–10 мин (опционально)
- [ ] Список известных ограничений

---

## 3. Критерии оценки (самооценка / ментор)

| Критерий | Вес | 0–2 балла |
|----------|-----|-----------|
| Воспроизводимость стенда | 20% | поднимается по доке |
| Observability + SLO | 15% | алерты осмысленные |
| Edge / HAProxy | 10% | health, canary/drain, разбор 5xx |
| CI/CD + процесс | 10% | E2E изменение прослеживается |
| AppSec | 15% | gates и hardening |
| Архитектура и failure modes | 10% | есть анализ |
| AI/n8n автоматизация | 10% | реальная польза, безопасная |
| Качество документации | 10% | ясность и полнота |

**Проходной уровень:** ≥ 14/20.  
**Сильный middle-портфолио:** ≥ 17/20 + хаос-день + eval агента.

---

## 4. План двух недель Capstone

### Неделя 19 — Сборка

День 1–2: стабилизация compose + сети + proxy  
День 3–4: метрики/логи/алерты  
День 5–6: GitLab CI + deploy  
День 7: Jira/Confluence структура

### Неделя 20 — Усиление и защита

День 1–2: AppSec gates + hardening  
День 3–4: n8n + AI agent  
День 5: GameDay  
День 6: документация  
День 7: dry-run защиты / demo script

---

## 5. Скрипт демо (10 минут)

1. Показать архитектуру
2. `compose up`, health green
3. Grafana SLO dashboard
4. Сломать dependency → алерт → n8n → Jira draft → LLM summary
5. Показать pipeline scans
6. Rollback/deploy из GitLab
7. Итоги error budget и action items

---

## 6. После курса — куда расти

- Kubernetes (k3s) и операторы
- Service mesh / Gateway API
- FinOps и capacity на облаке
- Platform engineering (Internal Developer Platform)
- Specialized AppSec (pentester track) или Reliability eng deep dive
- Сертификации: по желанию (CKA, AWS/GCP, GIAC) — не замена практике
