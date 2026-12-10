# Модуль 10. AppSec / DevSecOps

**Недели:** 15–16  
**Цель:** встроить безопасность в SDLC и эксплуатацию: от threat modeling до secure pipeline.

> Важно: все практики безопасности — только на своих стендах и учебном коде. Никаких атак на чужие системы.

---

## 1. Теория

### 1.1 AppSec в роли рядом с SRE

SRE отвечает за надёжность; AppSec — за устойчивость к злоумышленнику и дефектам безопасности.
Пересечение (DevSecOps): секреты, supply chain, hardened CI/CD, runtime controls, инцидент response security.

### 1.2 Модели угроз

**STRIDE** (на компонент):
- Spoofing
- Tampering
- Repudiation
- Information Disclosure
- Denial of Service
- Elevation of Privilege

**Attack surface**: внешние HTTP API, admin panels, webhooks, CI runners, container escapes, зависимости.

Метод:
1. Диаграмма потоков данных (DFD)
2. Trust boundaries
3. STRIDE по каждому элементу
4. Риски → требования контроля → тесты

### 1.3 OWASP Top 10 (web) — ориентиры

Классические классы дефектов:
- Broken Access Control
- Cryptographic Failures
- Injection
- Insecure Design
- Security Misconfiguration
- Vulnerable Components
- Authn Failures
- Software/Data Integrity Failures
- Logging/Alerting Failures
- SSRF

Для API отдельно: **OWASP API Security Top 10** (BOLA/IDOR, Broken Auth, Excessive Data Exposure…).

### 1.4 ASVS и security requirements

OWASP ASVS даёт уровни требований (L1/L2/L3). Для lab цель — L1/L2 на demo-api:
- authn/z
- validation
- session/token
- files/admin
- logging security events

### 1.5 Secure SDLC controls

| Стадия | Контроль |
|--------|----------|
| Design | threat model, ADR security section |
| Code | secure coding, code review checklist |
| Build | dependency scan (SCA), secret scan, SAST |
| Test | DAST, fuzzing (базово), contract tests |
| Release | signed artifacts, provenance |
| Deploy | least privilege, network policies, secrets inject |
| Operate | WAF/rate limit, detection, patching, IR |

### 1.6 Секреты

Плохо: в Git, в образах, в CI логах, в screenshot Confluence.
Лучше: vault/secret manager, OIDC to cloud, short-lived tokens, sealed secrets / native runtime inject.
Ротация и break-glass процедуры.

### 1.7 Supply chain

- Pin versions + lockfiles
- Verify checksums/signatures где возможно
- Private proxy для пакетов (опционально)
- SBOM (Syft) + vulnerability scan (Grype/Trivy)
- Защита branch + signed commits (по зрелости)

### 1.8 Контейнерная безопасность

- Non-root
- Read-only root FS + tmpfs
- Drop capabilities
- No privileged / docker.sock в проде без крайней нужды
- Минимальный base image
- Регулярный rescan образов

### 1.9 CI/CD как attack vector

Риски: poisoned pipeline execution, секреты на shared runners, злоумышленный MR с `curl|bash`, незащищённые webhooks.
Контрмеры: protected variables, MR pipelines без секретов prod, review app изоляция, allowlist образов.

---

## 2. Инструменты учебного пайплайна

| Тип | Инструменты (примеры) |
|-----|------------------------|
| Secret scan | gitleaks, trufflehog |
| SAST | semgrep, bandit (Python) |
| SCA | pip-audit, npm audit, Trivy fs |
| Image scan | Trivy, Grype |
| DAST | OWASP ZAP baseline |
| IaC scan | checkov (если есть Terraform) |

Пример job:

```yaml
gitleaks:
  stage: scan
  image: zricethezav/gitleaks:v8
  script:
    - gitleaks detect --source . --verbose --redact
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

semgrep:
  stage: scan
  image: returntocorp/semgrep
  script:
    - semgrep scan --config p/owasp-top-ten --error
  allow_failure: false

trivy-image:
  stage: scan
  script:
    - trivy image --exit-code 1 --severity CRITICAL "$IMAGE"
```

---

## 3. Hardening checklist demo-api

- [ ] Authn: JWT/OIDC / session с безопасными cookie флагами
- [ ] Authz: проверка владельца ресурса (анти-BOLA)
- [ ] Валидация input (длина, тип, allowlist)
- [ ] Параметризованные SQL-запросы
- [ ] Rate limit на login и публичные API
- [ ] Security headers (CSP, HSTS на HTTPS)
- [ ] CORS минимальный
- [ ] CSRF для cookie-session форм
- [ ] Централизованный error handler без stacktrace наружу
- [ ] Аудит логин/админ действий
- [ ] TLS everywhere на edge

---

## 4. Лабораторные работы

### Lab 10.1 — Threat model demo-системы

DFD + STRIDE таблица ≥10 угроз с митигациями.

### Lab 10.2 — Secret scanning gate

Вставьте тестовый fake secret в ветку → pipeline должен упасть → удалите историю/файл правильно.

### Lab 10.3 — SAST + SCA в GitLab CI

Настройте semgrep + pip-audit/trivy fs; разберите findings, отделите false positives.

### Lab 10.4 — ZAP baseline против staging

Запустите ZAP против своего стенда; заведите Jira tickets на реальные проблемы.

### Lab 10.5 — Container harden

Пересоберите api non-root, read-only, drop caps; проверьте, что приложение живо.

### Lab 10.6 — Security incident tabletop

Сценарий: «утекли CI переменные». План: revoke, rotate, audit logs, postmortem.

---

## 5. Самопроверка

1. Чем SAST отличается от DAST?
2. Что такое BOLA и как тестировать?
3. Почему docker.sock в контейнере — почти root на хосте?
4. Как threat model связан с SLO/DoS?
5. Что должно блокировать merge в `main` обязательно?

---

## 6. Чеклист

- [ ] Threat model документ
- [ ] Secret/SAST/SCA/image scan в pipeline
- [ ] ≥5 исправленных finding'ов
- [ ] Hardened container run
- [ ] Security runbook (утечка секрета, компрометация зависимости)
