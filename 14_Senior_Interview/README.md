# Модуль 14. Senior Interview Track (SRE + AppSec)

**Недели:** 23–26 (финальный месяц 6‑месячной программы)  
**Цель:** систематизировать знания до уровня уверенного прохождения собеседований Senior SRE / Senior DevOps / Platform / DevSecOps.

---

## 1. Что отличает Senior на интервью

| Middle | Senior |
|--------|--------|
| Знает инструменты | Выбирает инструмент и объясняет trade-off |
| Чинит инцидент по runbook | Проектирует detection, mitigation, prevention |
| Настраивает мониторинг | Строит SLO, алерты по user pain, снижает шум |
| Деплоит | Проектирует rollout/rollback, blast radius |
| Слышал про security | Встраивает controls в SDLC и edge |
| Перечисляет паттерны | Связывает паттерн с failure mode и метрикой |

Формула ответа: **Context → Options → Trade-offs → Decision → How to measure → How it fails**.

---

## 2. Карта тем собеседования ↔ модули курса

| Тема интервью | Модуль |
|---------------|--------|
| Linux troubleshooting, CPU/IO/mem, systemd | `01_Linux` |
| auditd, IR на хосте | `01_Linux` |
| SSH, ключи, PKI basics, JWT/TLS keys | `01b_SSH_RSA` |
| TCP, DNS, HTTP/HTTPS, 502/504 | `02_Networks` |
| HAProxy, L4/L7, Keepalived, canary | `02b_LoadBalancing_HAProxy` |
| VM, cloud-init, сеть гипервизора | `03_Virtualization` |
| Docker internals, cgroups, compose | `04_Docker` |
| Автоматизация toil | `05_n8n`, `12_AI_Agents` |
| CAP, resilience, queues | `06_Architecture` |
| SLO/error budget/postmortem | `07_SRE_Core` |
| Metrics/logs/traces, PromQL | `08_Observability` |
| GitLab CI, DORA, Jira/Confluence | `09_DevOps_Toolchain` |
| OWASP, threat model, supply chain | `10_AppSec` |
| API authn/z, idempotency | `11_API` |
| Сквозной дизайн стенда | `13_Capstone` |

---

## 3. Банк вопросов (тренируйте вслух)

### 3.1 Linux & Host

1. Load average 40 при 8 CPU и низком `%us` — что проверяете первым?  
2. Чем RSS отличается от PSS? Как искать утечку в контейнере?  
3. Процесс в `D` state — возможные причины и действия.  
4. `df` 100%, `du` не сходится — как найти виновника?  
5. Как работает OOM killer и как защитить критичный процесс?  
6. Зачем auditd и какие watches поставите на bastion?

### 3.2 Networks & HTTP/TLS

7. Разберите latency budget HTTPS-запроса.  
8. Почему без SNI ломается виртуальный хостинг на одном IP?  
9. 502 vs 503 vs 504 — цепочка расследования.  
10. Как проявляется conntrack table full?  
11. MTU/PMTU black hole — симптомы.

### 3.3 Load Balancing

12. Когда L4 достаточно, а когда нужен L7?  
13. Спроектируйте canary 5% на HAProxy.  
14. Как сделать drain без потери длинных соединений?  
15. Keepalived split-brain — риски и детект.  
16. Sticky sessions: когда допустимы и какая альтернатива?

### 3.4 Containers

17. Namespace vs cgroup — что изолируют?  
18. Почему privileged + docker.sock = почти root на хосте?  
19. Multi-stage build: что выигрываете по security/size?  
20. Как ограничить CPU/memory и что увидит приложение?

### 3.5 SRE Core

21. SLI/SLO/SLA/error budget — определения и пример.  
22. Multi-window burn-rate alerting — зачем?  
23. Blameless postmortem: обязательные секции.  
24. Toil: как измерить и свести ниже 50%?  
25. DORA metrics и связь с error budget policy.

### 3.6 Observability

26. RED vs USE — где что применять.  
27. Почему нельзя класть `user_id` в Prometheus labels?  
28. Как коррелировать metrics ↔ logs ↔ traces?  
29. Какой paging-алерт хороший, какой плохой?

### 3.7 CI/CD & Process

30. Continuous delivery vs deployment.  
31. Как защитить pipeline от утечки prod secrets на MR из fork?  
32. Rollback vs fix-forward — критерии выбора.  
33. Что должно быть в runbook алерта.

### 3.8 AppSec

34. STRIDE на вашем compose-стенде (устно).  
35. SAST vs DAST vs SCA.  
36. BOLA на API — как тестировать.  
37. Supply chain: от commit до image digest.

### 3.9 Architecture & API

38. Идемпотентность POST и Idempotency-Key.  
39. Circuit breaker vs retry vs timeout — как сочетать.  
40. CAP на примере «корзина + оплата».

### 3.10 SSH/Crypto

41. Host key vs user key.  
42. RS256 JWT vs HS256 — trade-offs.  
43. Что делать при утечке deploy key.

---

## 4. System Design для SRE (обязательный формат)

Тренируйте дизайны на 30–45 минут:

1. **HTTPS API 10k RPS** с LB, autoscale, SLO 99.9%, p99 latency  
2. **GitLab runners** безопасный fleets  
3. **Централизованные логи** 1TB/day  
4. **Multi-AZ Postgres** глазами SRE (не как DBA deep dive)  
5. **Feature canary платформы**  
6. **Secret management** для 50 сервисов  
7. **On-call и инцидент-менеджмент** для 24/7 продукта  

Шаблон ответа:
1. Requirements (functional/non-functional)  
2. SLIs/SLOs  
3. High-level diagram  
4. Data plane / control plane  
5. Failure modes + mitigations  
6. Observability & alerts  
7. Security  
8. Rollout plan  
9. Cost/complexity trade-offs  

---

## 5. Behavioral / leadership (Senior)

- Расскажите инцидент, где вы снизили MTTR системно (не героизмом).  
- Конфликт с разработкой из‑за freeze по error budget — как решали.  
- Как приоритизируете toil vs features.  
- Пример RFC/ADR, который продавили данными.  
- Как менторите middle инженеров.

Метод STAR: Situation → Task → Action → Result (цифры!).

---

## 6. План подготовки на 4 недели (месяц 6)

| Неделя | Фокус | Действие |
|--------|-------|----------|
| 23 | Theory drill | 40 вопросов вслух, запись диктофоном |
| 24 | System design | 4 дизайна + диаграммы в Confluence/Markdown |
| 25 | Hands-on recall | Без шпаргалки поднять LB+SLO+alert+CI scan |
| 26 | Mock interviews | 2–3 полных мок-сессии + разбор слабых мест |

Ежедневно: 1 troubleshooting кейс + 1 design bullet + 1 security question.

---

## 7. Чеклист «готов к Senior»

- [ ] 30+ вопросов закрываете связным ответом 2–4 минуты  
- [ ] 4 system design с диаграммами  
- [ ] Capstone стенд поднимается по вашей доке  
- [ ] Можете live разобрать HAProxy лог и PromQL  
- [ ] Есть 2–3 сильных инцидент-истории с метриками  
- [ ] Понимаете, чего *не* знаете (k8s deep/networking DC) и как закрываете gap  

---

## 8. Типичные gap’ы после курса (куда расти дальше)

- Kubernetes глубоко (scheduling, CNI, controllers)  
- eBPF networking/observability  
- Cloud networking (TGW, PrivateLink, IAM)  
- Database reliability internals  
- Formal chaos programs at scale  

Их можно учить *после* оффера; курс закрывает широкий senior baseline + сильное портфолио.
