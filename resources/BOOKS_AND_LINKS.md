# Литература и ссылки

## SRE и надёжность

- Google — *Site Reliability Engineering* (бесплатно онлайн)
- Google — *The Site Reliability Workbook*
- *Practical Site Reliability Engineering* / доп. статьи от Google CRE
- DORA State of DevOps reports (ежегодные)

## Linux

- man pages: `man 7 signal`, `man 7 cgroups`, `man systemd`
- *How Linux Works* (Brian Ward)
- *The Linux Programming Interface* (Michael Kerrisk) — выборочно
- Brendan Gregg — blog/books по performance (`USE` method)

## Сети

- *TCP/IP Illustrated, Volume 1* (Stevens) — главы по IP/TCP/ICMP
- Cloudflare Learning Center / AWS networking primers
- Wireshark University / практические pcap лаборатории

## Балансировка и edge

- HAProxy Configuration Manual (версия вашего релиза) — читать как справочник
- HAProxy Runtime API / stats socket docs
- Keepalived & VRRP overview
- Nginx reverse proxy / upstream docs (для сравнения)
- Envoy Proxy docs: listeners, clusters, routes (mental model cloud-native LB)
- Cloud: AWS ALB vs NLB / GCP URL map vs TCP LB (обзорно)

## Контейнеры

- Официальная документация Docker + Compose specification
- *Container Security* (Liz Rice)
- OCI image/runtime specs (обзорно)

## Архитектура

- *Designing Data-Intensive Applications* (Martin Kleppmann)
- *Release It!* (Michael Nygard) — resilience patterns
- ADR templates (Michael Nygard / ThoughtWorks)

## Observability

- Prometheus docs + *Prometheus: Up & Running*
- Grafana Labs docs (Loki, Tempo, Alloy)
- OpenTelemetry documentation

## CI/CD и процессы

- GitLab CI/CD reference
- Atlassian docs: Jira + Confluence best practices
- *Accelerate* (Forsgren, Humble, Kim) — DORA

## AppSec

- OWASP Top 10, OWASP ASVS, OWASP API Security Top 10
- OWASP Testing Guide (выборочно)
- *Secure by Design* / NIST SSDF overview
- CIS Docker Benchmark (ориентир hardening)

## API

- OpenAPI Specification
- RFC 7807 Problem Details
- OAuth 2.0 / OIDC спецификации (обзорно)

## LLM и агенты

- Документация выбранного провайдера API (tool calling)
- OWASP Top 10 for LLM Applications
- Статьи по RAG (chunking, embeddings, evaluation)
- n8n docs: workflows, credentials, webhook security

## Русскоязычные дополнения

- Официальные man/docs на русском где доступны
- Практикумы по Astra/Alt (если целевая ОС совпадает с работой) — пакеты docker/podman, systemd

---

## Учебные стенды (только локально)

- OWASP Juice Shop — для AppSec практики на своём хосте
- DVWA — классика web уязвимостей (изолированно)
- Fake SMTP / Mailhog — для уведомлений в lab
