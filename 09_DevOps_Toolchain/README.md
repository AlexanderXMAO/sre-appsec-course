# Модуль 9. GitLab, Jira, Confluence и CI/CD

**Недели:** 13–15  
**Цель:** выстроить процесс поставки: задача → код → pipeline → артефакт → деплой → документация.

---

## 1. Теория процессов

### 1.1 Цепочка ценности

```
Idea → Jira Issue → Branch → MR/GitLab → CI Pipeline → Review
  → Merge → CD Deploy → Observe → Confluence Runbook/Postmortem
```

DORA metrics:
- Deployment Frequency
- Lead Time for Changes
- Change Failure Rate
- Time to Restore Service

### 1.2 GitLab: модель

- Project / Group
- Protected branches (`main`)
- Merge Requests (MR) + approvals
- CI Runners (shared/specific, shell/docker/k8s executor)
- Container Registry
- Environments + Deployments
- Variables / Protected / Masked / File secrets

### 1.3 CI vs CD

- **CI**: build, unit/integration tests, lint, SAST, unit security gates
- **CD**: доставка в staging/prod (continuous delivery ≠ всегда auto-prod; continuous deployment — авто в prod)

Стадии классика: `build → test → scan → package → deploy → verify`

### 1.4 Jira

Сущности: Epic / Story / Task / Bug / Sub-task  
Поля SRE: Severity, Affected SLO, Incident link, Change window  
Workflow: To Do → In Progress → Review → Done (+ Blocked)

Связки: Issue ↔ MR ↔ Pipeline ↔ Deployment.

### 1.5 Confluence

База знаний:
- Architecture / ADR
- Runbooks
- Incident postmortems
- On-call schedules / contacts
- RFC / Design docs

Правило: если знание только в чате — его нет.

---

## 2. GitLab CI глубоко

### 2.1 Минимальный `.gitlab-ci.yml`

```yaml
stages: [build, test, scan, package, deploy]

variables:
  IMAGE: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

default:
  image: docker:27
  services: [docker:27-dind]
  before_script:
    - docker info

build:
  stage: build
  script:
    - docker build -t "$IMAGE" .
    - docker push "$IMAGE"
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

unit-test:
  stage: test
  image: python:3.12-slim
  script:
    - pip install -r requirements.txt -r requirements-dev.txt
    - pytest -q
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# заготовки под AppSec (модуль 10)
sast:
  stage: scan
  script:
    - echo "run semgrep/bandit/gitleaks here"
  allow_failure: true

deploy-staging:
  stage: deploy
  script:
    - echo "docker compose pull && docker compose up -d"
  environment:
    name: staging
    url: https://staging.example.local
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### 2.2 Важные конструкции

- `needs:` — DAG вместо строгого stage-only
- `rules:` / `workflow:rules`
- `artifacts:` / `cache:`
- `parallel:matrix`
- `resource_group` — сериализация деплоев
- `dotenv` artifacts для передачи переменных
- Parent-child / multi-project pipelines

### 2.3 Runners

```bash
# регистрация runner (упрощённо)
gitlab-runner register \
  --url https://gitlab.example.com/ \
  --token $REGISTRATION_TOKEN \
  --executor docker \
  --docker-image docker:27
```

Для lab: GitLab.com + shared runners **или** self-hosted GitLab CE в ВМ (тяжёлый по RAM).

### 2.4 Качество MR

Checklist в шаблоне MR:
- [ ] Тесты
- [ ] Миграции обратимы / expand-contract
- [ ] Метрики/алерты обновлены
- [ ] Runbook нужен?
- [ ] Security impact?

---

## 3. Jira практика для SRE

Типы задач:
- **Incident** — с полями Sev, Start/End, SLO impact
- **Change** — change calendar, risk, rollback plan
- **Problem** — корневая причина после серии инцидентов
- **Toil ticket** — на автоматизацию

Автоматизация (через n8n или Jira Automation):
- Alert → create Incident
- MR merged → transition Story
- Sev1 → создать Confluence postmortem draft

---

## 4. Confluence практика

Пространства:
- `SRE` — runbooks, oncall
- `Architecture` — ADR, C4
- `Incidents` — postmortems
- `AppSec` — threat models, ASVS gaps

Шаблон runbook:

```markdown
# Runbook: HighErrorRateAPI
## Symptoms
## Impact / SLO
## Diagnosis steps
## Mitigation
## Escalation
## Dashboards / queries
```

---

## 5. Лабораторные работы

### Lab 9.1 — Репозиторий и MR flow

1. Создайте проект в GitLab
2. Protected `main`, MR approvals ≥1 (можно сам с собой + fake reviewer policy)
3. Шаблон MR + pipeline на MR

### Lab 9.2 — Runner и деплой в lab

Pipeline деплоит на lab-ВМ по SSH или через агент:
- `docker compose pull && docker compose up -d`
- smoke test `curl /health`

### Lab 9.3 — Jira проект SRE

Создайте board, issue types, связку «Incident → Postmortem page».

### Lab 9.4 — Confluence knowledge base

Минимум 5 страниц: Architecture, SLO, Runbook HighErrors, How to deploy, On-call.

### Lab 9.5 — End-to-end трассировка изменения

Одна фича: Jira Story → branch → MR → pipeline → deploy staging → Grafana verify → комментарий в Jira.

---

## 6. Самопроверка

1. Чем continuous delivery отличается от continuous deployment?
2. Почему masked variable в GitLab не равна secret manager?
3. Зачем `resource_group` на prod deploy?
4. Что должно быть в runbook, чего не должно?
5. Как DORA метрики связаны с error budget?

---

## 7. Чеклист

- [ ] GitLab проект с рабочим pipeline
- [ ] Деплой в staging из CI
- [ ] Jira board для lab
- [ ] Confluence (или Markdown KB) с runbooks
- [ ] Прослеживаемость Issue↔MR↔Deploy
