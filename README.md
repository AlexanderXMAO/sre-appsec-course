# Курс: Инженер SRE + AppSec (Senior Track)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Duration](https://img.shields.io/badge/duration-6%20months-blue.svg)](resources/WEEKLY_PLAN.md)
[![Level](https://img.shields.io/badge/level-middle%20→%20senior-purple.svg)](14_Senior_Interview/README.md)

Практический self-study курс по **Site Reliability Engineering** и **AppSec**: Linux, сети, HTTP/HTTPS, SSH/PKI, **HAProxy**, Docker, SLO/инциденты, observability, GitLab CI/CD, Jira/Confluence, API, LLM-агенты.

| | |
|-|-|
| **Длительность** | 24–26 недель (≈ **6 месяцев**) |
| **Нагрузка** | 12–16 ч/неделя |
| **Формат** | теория + лаборатории на своих ВМ |
| **Результат** | стенд-портфолио + готовность к senior-собеседованиям |

**Редактирование:** [`CONTRIBUTING.md`](CONTRIBUTING.md) · **Публикация на GitHub:** [`PUBLISH_GITHUB.md`](PUBLISH_GITHUB.md)

> Лаборатории и сканирование — **только на своих стендах**. GitLab изучается внутри курса как CI-тренажёр; этот репозиторий рассчитан на GitHub.

---

## Кому подходит

- Системные администраторы, DevOps, backend-разработчики
- Специалисты ИБ → AppSec / DevSecOps
- Middle-инженеры, которым нужен системный senior baseline и портфолио

## Что получите на выходе

1. Воспроизводимый lab-стенд: гипервизор → ВМ → Docker → **HAProxy** → observability → n8n → GitLab CI  
2. Умение проектировать SLO/SLI/Error Budget и вести инциденты  
3. Глубокое понимание Linux, сети, HTTP/HTTPS, SSH/PKI, балансировки  
4. AppSec в SDLC: threat model, SAST/DAST/SCA, hardened pipeline  
5. Автоматизацию через n8n и AI-агентов  
6. Capstone + **Interview Track** с банком вопросов и system design  

---

## Карта модулей

| № | Модуль | Недели | Часы | Папка |
|---|--------|--------|------|-------|
| 0 | Онбординг и методология | 0.5 | 6 | `resources/` |
| 1 | Linux: ядро, процессы, FS, auditd, troubleshooting | 1–3 | 45 | `01_Linux/` |
| 1b | SSH, RSA и ключи в приложениях | 2–4 | 16 | `01b_SSH_RSA/` |
| 2 | Сети + HTTP/HTTPS углублённо | 3–5 | 35 | `02_Networks/` |
| 2b | **Балансировка: HAProxy и аналоги (Senior)** | 5–7 | 35 | `02b_LoadBalancing_HAProxy/` |
| 3 | Виртуализация и ВМ | 6–8 | 25 | `03_Virtualization/` |
| 4 | Docker и Docker Compose | 8–10 | 30 | `04_Docker/` |
| 5 | n8n: оркестрация | 10–11 | 18 | `05_n8n/` |
| 6 | Архитектура приложений | 11–12 | 22 | `06_Architecture/` |
| 7 | SRE Core: SLO, инциденты, хаос | 12–14 | 30 | `07_SRE_Core/` |
| 8 | Observability | 14–15 | 22 | `08_Observability/` |
| 9 | GitLab, Jira, Confluence, CI/CD | 15–17 | 28 | `09_DevOps_Toolchain/` |
| 10 | AppSec / DevSecOps | 17–19 | 28 | `10_AppSec/` |
| 11 | API | 19–20 | 16 | `11_API/` |
| 12 | LLM и AI-агенты | 20–21 | 22 | `12_AI_Agents/` |
| 13 | Capstone | 21–23 | 35 | `13_Capstone/` |
| 14 | **Senior Interview Track** | 23–26 | 30 | `14_Senior_Interview/` |

**Итого:** ≈ **440+** академических часов при полной проработке (6 месяцев).

---

## Календарный план (26 недель / 6 месяцев)

### Месяц 1 — Фундамент Linux и криптодоступ (нед. 1–4)

| Нед | Фокус | Практикум |
|-----|-------|-----------|
| 1 | Linux: процессы, память, systemd, права | ВМ + hardening |
| 2 | auditd, troubleshooting-кейсы, bash | ausearch + diag drill |
| 3 | Сети L2/L3/TCP/DNS; старт SSH/RSA | tcpdump, ключи, ProxyJump |
| 4 | HTTP/HTTPS углублённо; SSH в приложениях | openssl/curl, JWT/TLS keys demo |

### Месяц 2 — Edge, LB, виртуализация (нед. 5–8)

| Нед | Фокус | Практикум |
|-----|-------|-----------|
| 5 | HAProxy L4/L7, ACL, health, timeouts | Compose: HAProxy + 3 backend |
| 6 | Canary, stick-table, TLS на LB, Runtime API | drain/canary labs |
| 7 | Keepalived/VIP, сравнение Nginx/Envoy, GameDay edge | failover VIP / chaos |
| 8 | Виртуализация Proxmox/VBox, cloud-init, сети VM | reproducible templates |

### Месяц 3 — Контейнеры и архитектура (нед. 9–12)

| Нед | Фокус | Практикум |
|-----|-------|-----------|
| 9 | Docker internals, images, networks | multi-stage + cgroup limits |
| 10 | Compose prod-like + HAProxy в стеке | proxy+api+db+redis+lb |
| 11 | n8n автоматизации | alert/ticket workflows |
| 12 | Архитектура: CAP, resilience, failure modes | C4 + ADR + chaos app |

### Месяц 4 — SRE и наблюдаемость (нед. 13–16)

| Нед | Фокус | Практикум |
|-----|-------|-----------|
| 13 | SLI/SLO/SLA, error budget, toil | SLO документ сервиса |
| 14 | Инциденты, postmortem, GameDay | war room drill |
| 15 | Prometheus/Grafana/Loki/Tempo | RED + burn-rate |
| 16 | Алерты + runbooks + связь с HAProxy metrics | paging-ready alerts |

### Месяц 5 — Toolchain, AppSec, API, AI (нед. 17–21)

| Нед | Фокус | Практикум |
|-----|-------|-----------|
| 17 | GitLab CI/CD, runners | build→test→scan→deploy |
| 18 | Jira + Confluence процессы | E2E Issue↔MR↔Deploy |
| 19 | AppSec: threat model, SAST/DAST/SCA | secure pipeline gates |
| 20 | API design/security + LLM intro | OpenAPI + RAG hello |
| 21 | AI-агенты + n8n | alert→LLM→Jira draft |

### Месяц 6 — Capstone и Senior Interview (нед. 22–26)

| Нед | Фокус | Практикум |
|-----|-------|-----------|
| 22–23 | Capstone: полный стенд + документация | demo-ready platform |
| 24 | Interview theory drill (40+ Q) | ответы вслух |
| 25 | System design sessions | 4 дизайна |
| 26 | Mock interviews + закрытие gap’ов | финальная готовность |

---

## Лабораторная инфраструктура (минимум)

### Хост

- CPU: 4+ ядер (лучше 8)  
- RAM: 16 GB (лучше 32)  
- Disk: 100+ GB SSD  

### Рекомендуемый стенд

```
[Hypervisor]
 └── vm-linux-lab (Ubuntu 24.04, 8 GB RAM+)
      └── Docker Compose
           ├── haproxy (+ optional keepalived на 2-й ВМ)
           ├── demo-api × N
           ├── postgres / redis
           ├── prometheus + grafana + loki + alertmanager
           ├── n8n
           └── (optional) ollama
```

Подробности: [`labs/LAB_SETUP.md`](labs/LAB_SETUP.md)  
HAProxy: [`02b_LoadBalancing_HAProxy/`](02b_LoadBalancing_HAProxy/) + [`labs/haproxy/`](labs/haproxy/)

---

## Как учиться под Senior

1. Теория → лаба → **объяснение вслух за 3 минуты** (как на собесе).  
2. Каждый модуль заканчивайте ADR или runbook.  
3. Ведите lab journal: symptom → evidence → fix → prevention.  
4. Раз в месяц — GameDay.  
5. Месяц 6 не пропускайте: без interview drill знания «не упаковываются».

---

## Оценка прогресса

| Checkpoint | Когда | Критерий |
|------------|-------|----------|
| A | нед. 4 | Linux/HTTP/SSH triage без шпаргалки |
| B | нед. 7 | HAProxy canary + drain + разбор 502/504 |
| C | нед. 12 | Compose-платформа + architecture failure table |
| D | нед. 16 | SLO + дашборды + paging alerts |
| E | нед. 21 | Secure CI/CD + AI triage agent |
| F | нед. 26 | Capstone demo + mock senior interview pass |

---

## Структура репозитория

```
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── PUBLISH_GITHUB.md
├── 01_Linux/
├── 01b_SSH_RSA/
├── 02_Networks/
├── 02b_LoadBalancing_HAProxy/
├── 03_Virtualization/
├── 04_Docker/
├── 05_n8n/
├── 06_Architecture/
├── 07_SRE_Core/
├── 08_Observability/
├── 09_DevOps_Toolchain/
├── 10_AppSec/
├── 11_API/
├── 12_AI_Agents/
├── 13_Capstone/
├── 14_Senior_Interview/
├── labs/
├── deploy/
└── resources/
```

---

## Рекомендуемая литература

См. [`resources/BOOKS_AND_LINKS.md`](resources/BOOKS_AND_LINKS.md).  
Дополнительно для LB: HAProxy Configuration Manual, Keepalived/VRRP, Envoy concepts (сравнение).
