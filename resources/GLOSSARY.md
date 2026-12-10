# Глоссарий курса

| Термин | Смысл |
|--------|-------|
| SLI | Service Level Indicator — измеряемый показатель надёжности |
| SLO | Service Level Objective — целевое значение SLI |
| SLA | Контракт с последствиями при нарушении уровня сервиса |
| Error Budget | Допустимая доля ошибок = 1 − SLO |
| Toil | Рутинная операционная работа, подлежащая автоматизации |
| Blast radius | Масштаб ущерба при отказе компонента |
| MTTR | Mean Time To Restore — среднее время восстановления |
| MTTD | Mean Time To Detect — среднее время обнаружения |
| Golden signals | Latency, Traffic, Errors, Saturation |
| RED | Rate, Errors, Duration |
| USE | Utilization, Saturation, Errors |
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration / Delivery/Deployment |
| SAST | Static Application Security Testing |
| DAST | Dynamic Application Security Testing |
| SCA | Software Composition Analysis (зависимости) |
| SBOM | Software Bill of Materials |
| BOLA | Broken Object Level Authorization (API) |
| ADR | Architecture Decision Record |
| RAG | Retrieval-Augmented Generation |
| Human-in-the-loop | Человек подтверждает действия агента |
| Idempotency | Повтор операции не меняет результат |
| Circuit breaker | Прерыватель: временно не вызывать больной dependency |
| Canary | Частичный выкат новой версии на малый % трафика |
| Blue/Green | Два окружения, переключение трафика атомарно |
| Runbook | Пошаговая инструкция реакции на алерт/инцидент |
| Postmortem | Разбор инцидента без обвинений |
| Namespace | Изоляция ресурсов ядра Linux для контейнеров |
| cgroup | Лимиты ресурсов процессов/контейнеров |
| Overlay network | Виртуальная сеть поверх физической |
| Sidecar | Вспомогательный контейнер рядом с приложением |
| OIDC | OpenID Connect — слой идентификации над OAuth2 |
| mTLS | Взаимный TLS между сервисами |
| auditd | Демон Linux Audit: запись security-событий по правилам |
| ausearch | Поиск событий в логах audit |
| Host key | Ключ идентичности SSH-сервера (known_hosts) |
| User key | Пара ключей пользователя для SSH publickey auth |
| Passphrase | Пароль на private key at rest |
| ssh-agent | Держит расшифрованные ключи в памяти |
| RSA | Асимметричный алгоритм (шифр/подпись); ключи 2048+ бит |
| Ed25519 | Современный алгоритм SSH-ключей на эллиптических кривых |
| SAN | Subject Alternative Name в TLS-сертификате |
| SNI | Server Name Indication — имя хоста в TLS ClientHello |
| PFS | Perfect Forward Secrecy — прошлый трафик не раскрывается утечкой долгого ключа |
| JWKS | Набор публичных ключей для проверки JWT |
| Deploy Key | Отдельный SSH-ключ на репозиторий для CI/автоматизации |
| HAProxy | Высокопроизводительный L4/L7 load balancer и proxy |
| Frontend (HAProxy) | Точка приёма клиентского трафика (`bind`) |
| Backend (HAProxy) | Пул серверов + алгоритм + health checks |
| ACL | Access Control List — условия маршрутизации/фильтрации |
| Stick-table | Таблица состояний HAProxy (rate limit, stickiness) |
| Drain | Мягкий вывод сервера из балансировки |
| VRRP | Протокол выбора мастера для плавающего VIP (Keepalived) |
| VIP | Virtual IP — адрес, «плавающий» между LB-нодами |
| leastconn | Алгоритм: меньше активных соединений |
| roundrobin | Алгоритм: по кругу (с весами) |
| Canary | Частичный выкат на малый % трафика |
| Runtime API | Управление HAProxy через stats socket без полного redeploy |
| ALB/NLB | Cloud load balancers (L7 / L4) |
| IPVS | L4 балансировка в ядре Linux |
