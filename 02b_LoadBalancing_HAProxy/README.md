# Модуль 2b. Балансировка нагрузки: HAProxy и аналоги (Senior)

**Недели:** 5–7 (в 6‑месячной программе)  
**Цель:** спроектировать, настроить, диагностировать и объяснить на собеседовании L4/L7 балансировку на уровне senior SRE: HAProxy как эталон, сравнение с Nginx/Envoy/cloud LB, HA самого балансировщика, failure modes.

---

## 0. Почему это must-have для Senior SRE

На собеседованиях senior почти гарантированно спрашивают:
- L4 vs L7, где терминировать TLS
- health checks (active/passive), что будет при flapping
- sticky sessions и почему они — запах архитектуры
- retries, timeouts, queueing, overload
- как сделать HA для самого LB (VIP/VRRP/Anycast/DNS)
- разница HAProxy / Nginx / Envoy / ALB/NLB
- как мерить и алертить edge

Этот модуль закрывает эти темы практикой на стенде.

---

## 1. Теория балансировки (углублённо)

### 1.1 Задачи load balancer

1. **Распределить** трафик по пулу бэкендов  
2. **Исключить** больные инстансы (health)  
3. **Защитить** бэкенды (лимиты, очереди, circuit-like поведение)  
4. **Терминировать/пробрасывать** TLS  
5. **Маршрутизировать** по Host/path/header (L7)  
6. **Дать наблюдаемость** edge (RPS, errors, latency, backend status)

LB — часть **data plane**. Control plane (как обновляются upstream’ы) может быть статическим файлом, Consul/DNS, Kubernetes Endpoints, cloud API.

### 1.2 L4 vs L7

| | L4 (TCP/UDP) | L7 (HTTP/gRPC) |
|-|--------------|----------------|
| Решение | по IP:port / 5-tuple | по Host, path, header, cookie, method |
| Видит HTTP? | нет | да |
| TLS | обычно passthrough или отдельный TLS LB | terminate / re-encrypt |
| Производительность | выше, проще | больше CPU (парсинг, crypto) |
| Примеры | HAProxy TCP mode, NLB, IPVS | HAProxy HTTP mode, Nginx, Envoy, ALB |

**Паспорт собеседования:**  
«L4 быстрее и универсальнее для не-HTTP; L7 нужен для canary по header, path-based routing, WAF-подобных ACL, умных ретраев».

### 1.3 Алгоритмы балансировки

| Алгоритм | Идея | Когда | Риски |
|----------|------|-------|-------|
| roundrobin | по кругу | примерно равные инстансы | неравномерность при разных RTT/весах |
| leastconn | меньше активных conn | долгие запросы, разная длительность | нужно корректное понимание «conn» |
| first / static-rr | упрощённые варианты | редкие кейсы | — |
| source / `balance source` | hash client IP | нужна stickiness без cookie | NAT → все на один backend |
| uri / hdr / cookie hash | hash по HTTP-атрибуту | cache locality, sticky | перекос ключей |
| random + consistent hashing | современные схемы | большие пулы | зависит от реализации |

**Weights:** `server s1 10.0.0.1:80 weight 100` — для canary 5%/95% или машин разной мощности.

### 1.4 Health checks: active vs passive

**Active:** LB сам периодически спрашивает backend (`OPTION /health`, TCP connect, HTTP GET).  
**Passive:** LB смотрит на реальные ошибки клиентов (5xx, timeout) и временно выводит сервер.

Senior-нюансы:
- `/health/live` vs `/health/ready` — для LB почти всегда **ready** (с осторожностью к cascade: ready не должен тяжёло бить DB на каждом check без кэша)
- Интервал / timeout / fall / rise — слишком агрессивно = flapping
- **Slow start** после возврата сервера в пул
- Health check с другого интерфейса/VLAN
- Не путать «process up» и «dependency ready»

### 1.5 Sticky sessions

Нужны, если состояние сессии только в памяти одного инстанса.  
Лучший senior-ответ: «предпочту externalize session (Redis) и остаться stateless; sticky — временный костыль».

Механизмы:
- cookie insert (`SERVERID`)
- cookie prefix/rewrite
- stick-table по IP / header / tls session

### 1.6 Timeouts — самая частая причина «мистики» на edge

Минимальный набор (ментальная модель HAProxy):
- `timeout connect` — установка TCP к backend
- `timeout client` — тишина на стороне клиента
- `timeout server` — тишина на стороне сервера
- `timeout http-request` — время на получение целого HTTP request headers
- `timeout queue` — сколько ждать свободный server/connection
- `timeout tunnel` — для WebSocket/TCP tunnel после upgrade

**Правило цепочки:** client_timeout ≥ edge ≥ app ≥ upstream dependency (с запасом на сетевую дисперсию). Иначе получите 504 на LB при живом приложении.

### 1.7 Retries, queueing, overload protection

- Retries на **идемпотентных** методах и при connect error / empty response — осторожно с POST
- `maxconn` на frontend/backend/server — защита от перегруза
- Очередь запросов: лучше shed load (503) чем бесконечно копить latency
- Rate limit / connection limit по stick-table

### 1.8 TLS на балансировщике

Режимы:
1. **Passthrough (L4)** — LB не видит HTTP; SNI-based routing возможен ограниченно  
2. **Terminate** — TLS на LB, до backend HTTP  
3. **Re-encrypt** — TLS→LB→TLS backend (часто требование ИБ)  
4. **mTLS к backend** — LB как клиент с клиентским сертификатом  

Сертификаты: файл PEM, directory, runtime API / ACME integrations.  
Нужен мониторинг expiry.

### 1.9 Высокая доступность самого LB

Один HAProxy = SPOF. Паттерны:

| Паттерн | Суть | Плюсы | Минусы |
|---------|------|-------|--------|
| Active/Passive + VIP (Keepalived/VRRP) | плавающий IP | просто, классика on-prem | failover seconds, split-brain риск |
| Active/Active + ECMP/DNS | несколько LB | выше ёмкость | сложнее session affinity |
| Anycast | один IP на многих узлах | быстрый failover в DC | нужна зрелая сеть |
| Cloud NLB/ALB | managed | меньше ops | меньше контроля, стоимость |
| DNS round-robin | несколько A-записей | просто | медленный failover (TTL), клиентский кэш |

**Keepalived:** VRRP выбирает MASTER; VIP назначается на интерфейс; health script может снимать priority если HAProxy мёртв.

### 1.10 Сравнение реализаций (таблица для собеса)

| Решение | Сильные стороны | Слабые / ниша |
|---------|-----------------|---------------|
| **HAProxy** | эталон L4/L7, ACL, stick-table, предсказуемые таймауты, runtime API | UI беднее; HTTP/3/экосистема mesh слабее Envoy |
| **Nginx** | web server + reverse proxy, кэш, огромная база знаний | меньше «чистого LB» feature (в OSS) чем HAProxy; логика в конфиге своеобразна |
| **Envoy** | data plane cloud-native, xDS, gRPC, observability first | сложность ops |
| **Traefik** | автодискавери Docker/K8s | для тяжёлого edge иногда менее предсказуем |
| **IPVS/LVS** | очень быстрый L4 в ядре | нет L7 |
| **Cloud ALB/NLB** | managed, scale | vendor lock, лимиты, диагностика «внутри облака» |
| **kube-proxy / Service** | внутренний k8s LB | не замена edge ingress |

---

## 2. Архитектура HAProxy

### 2.1 Ключевые объекты конфига

```
global        — процесс, ulimit, logs, stats socket, ssl defaults
defaults      — общие timeout/mode/options
frontend      — где слушаем клиентов (bind), ACL, routing
backend       — пул серверов, balance, health checks
listen        — frontend+backend в одном блоке (часто для stats/TCP)
peers         — синхронизация stick-tables между нодами
resolvers     — DNS для динамических server
```

Режимы: `mode tcp` / `mode http`.

### 2.2 Процессная модель

- Master + worker(s) (в современных версиях multithread / nbthread)
- `maxconn` ограничивает одновременные соединения
- Stats socket / Runtime API — менять servers weight, disable server без reload
- Reload: soft-reload с draining старых worker’ов (важно для zero-ish downtime)

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg   # проверка конфига
systemctl reload haproxy                 # мягкая перезагрузка
```

### 2.3 Минимальный L7 пример

```haproxy
global
    log stdout format raw local0
    maxconn 4096
    stats socket /var/run/haproxy/admin.sock mode 660 level admin
    tune.ssl.default-dh-param 2048

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    option  forwardfor
    option  http-server-close
    timeout connect 5s
    timeout client  30s
    timeout server  30s
    timeout http-request 10s
    timeout queue 10s
    retries 2
    retry-on conn-failure empty-response

frontend fe_web
    bind *:80
    bind *:443 ssl crt /etc/haproxy/certs/lab.pem alpn h2,http/1.1
    http-request redirect scheme https unless { ssl_fc }

    acl is_api hdr(host) -i api.lab.local
    acl is_api_path path_beg /api
    use_backend be_api if is_api || is_api_path
    default_backend be_static

backend be_api
    balance leastconn
    option httpchk GET /health/ready
    http-check expect status 200
    cookie SRV insert indirect nocache
    server s1 10.10.2.11:8000 check cookie s1 weight 100 maxconn 200
    server s2 10.10.2.12:8000 check cookie s2 weight 100 maxconn 200
    server s3 10.10.2.13:8000 check cookie s3 weight 10 maxconn 50   # canary

backend be_static
    balance roundrobin
    server static1 10.10.2.20:8080 check
```

PEM для `crt`: `cat fullchain.pem privkey.pem > lab.pem` (порядок: cert + chain + key — уточняйте под версию; часто cert+key(+chain)).

### 2.4 TCP/L4 пример (Postgres / произвольный TCP)

```haproxy
frontend fe_pg
    bind *:5432
    mode tcp
    option tcplog
    default_backend be_pg

backend be_pg
    mode tcp
    balance roundrobin
    option tcp-check
    tcp-check connect
    server pg1 10.10.2.31:5432 check
    server pg2 10.10.2.32:5432 check backup
```

`backup` — сервер только если основные down (active/passive на уровне backend).

### 2.5 ACL — язык маршрутизации

```haproxy
acl is_canary hdr(X-Canary) -i true
acl is_admin  path_beg /admin
acl bad_ua    hdr_sub(User-Agent) -i sqlmap
http-request deny if bad_ua
use_backend be_canary if is_canary
```

Типичные матчеры: `path`, `path_beg`, `path_reg`, `hdr`, `hdr_beg`, `method`, `src`, `ssl_fc`, `nbsrv(backend)`.

### 2.6 Stick-table: rate limit и антибрут

```haproxy
frontend fe_web
    bind *:80
    stick-table type ip size 100k expire 30s store http_req_rate(10s)
    http-request track-sc0 src
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }
    default_backend be_api
```

Другие store: `conn_cur`, `conn_rate`, `bytes_out`, `http_err_rate`.  
С `peers` таблицы можно синхронизировать между двумя HAProxy.

### 2.7 Stats и Runtime API

```haproxy
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats auth admin:labpass
```

```bash
# Runtime
echo "show servers state" | sudo socat stdio /var/run/haproxy/admin.sock
echo "disable server be_api/s1" | sudo socat stdio /var/run/haproxy/admin.sock
echo "set weight be_api/s3 50" | sudo socat stdio /var/run/haproxy/admin.sock
echo "show stat" | sudo socat stdio /var/run/haproxy/admin.sock | column -t -s,
```

На собеседовании ценится: «могу вывести сервер из балансировки без редеплоя конфига (drain)».

### 2.8 Логирование

`option httplog` даёт богатую строку: client, frontend, backend, server, timers (`Tq/Tc/Tr/Tt`), status, bytes.  
Умение читать timers — senior skill:

| Таймер | Смысл |
|--------|-------|
| Tq | время ожидания полного request |
| Tc | connect к server |
| Tr | ожидание заголовков ответа server |
| Tt | total |

Большой `Tc` → сеть/перегруз backend accept.  
Большой `Tr` → приложение медленно думает.  
Большой `Tq` → медленный клиент или атака slowloris.

### 2.9 Prometheus metrics

Экспортёр `haproxy/haproxy` native prometheus endpoint (в новых версиях) или `prometheus/haproxy_exporter`.

Ключевые метрики:
- `haproxy_frontend_http_responses_total{code=...}`
- `haproxy_backend_response_time_average_seconds`
- `haproxy_backend_up` / server status
- `haproxy_backend_current_queue`
- `haproxy_backend_connection_errors_total`
- `haproxy_backend_retry_warnings_total`

Алерты: backend down, queue > N, 5xx rate, cert expiry, maxconn saturation.

---

## 3. Keepalived + HAProxy (классика on-prem)

### 3.1 Схема

```
VIP 10.10.1.100
   ├── haproxy-a (MASTER) + keepalived
   └── haproxy-b (BACKUP) + keepalived
          ↓
    backends s1..sN
```

### 3.2 keepalived.conf (эскиз)

```conf
vrrp_script chk_haproxy {
    script "/usr/bin/killall -0 haproxy"
    interval 2
    weight 20
    fall 2
    rise 2
}

vrrp_instance VI_1 {
    state MASTER
    interface eth1
    virtual_router_id 51
    priority 110
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass labsecret
    }
    virtual_ipaddress {
        10.10.1.100/24
    }
    track_script {
        chk_haproxy
    }
}
```

На BACKUP `priority 100`, `state BACKUP`.  
Проверка: `ip a show eth1`, `tcpdump vrrp`.

**Риски:** split-brain при асимметрии сети; нужен fencing/корректный health; firewall не должен резать VRRP multicast.

---

## 4. Паттерны выката через LB (Senior)

| Паттерн | Как на LB |
|---------|-----------|
| Blue/Green | два backend pool, переключение ACL/weight 0↔100 |
| Canary | weight 5 на canary server/pool + header override |
| Drain | `disable server` / weight 0 + дождаться conn=0 |
| Maintenance | `http-request return status 503` с телом |
| Shadow | копия трафика (осторожно; чаще на Envoy/спец. решениях) |

Canary без метрик = театр. Связка: LB weights + RED dashboard + error budget.

---

## 5. Failure modes (обязательно к рассказу)

| Failure | Симптом | Что делать |
|---------|---------|------------|
| Все health check fail | 503 | проверить ready endpoint, сеть LB→backend, security group |
| Flapping health | нестабильный routing | поднять fall/rise, стабилизировать app |
| Timeout mismatch | 504 | согласовать timeout client/server/app |
| Retry storm | вторичный outage | ограничить retries, budget, circuit |
| maxconn hit | очередь/503 | scale backend или поднять лимит осознанно |
| VIP на двух нодах | intermittent blackhole | чинить VRRP/сеть |
| Sticky + 1 dying node | часть пользователей в аду | убрать sticky / failover session store |
| Cert expired на FE | TLS errors | мониторинг NotAfter, авторотация |

---

## 6. Docker Compose lab: HAProxy + 3 backend

`compose.haproxy.yml` (учебный):

```yaml
services:
  haproxy:
    image: haproxy:2.9
    ports:
      - "8080:80"
      - "8443:443"
      - "8404:8404"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
      - ./certs:/etc/haproxy/certs:ro
    networks: [lbnet]

  app1:
    image: hashicorp/http-echo:1.0
    command: ["-text=app1", "-listen=:8000"]
    networks: [lbnet]
  app2:
    image: hashicorp/http-echo:1.0
    command: ["-text=app2", "-listen=:8000"]
    networks: [lbnet]
  app3:
    image: hashicorp/http-echo:1.0
    command: ["-text=app3", "-listen=:8000"]
    networks: [lbnet]

networks:
  lbnet:
```

Упрощённый `haproxy.cfg` для echo (без real health path — используйте `option tcp-check` или поставьте demo-api с `/health`).

Для серьёзной лабы замените echo на ваш demo-api из курса.

---

## 7. Nginx vs HAProxy — шпаргалка для собеса

| Тема | HAProxy | Nginx |
|------|---------|-------|
| Роль | load balancer first | web server + proxy |
| ACL/routing | очень выразительные ACL | `location` + `if` (осторожно с if) |
| Stick tables | сильная сторона | слабее из коробки |
| Active health | first-class | в OSS ограничено (plus — полноценно) |
| Caching | не цель | сильная сторона |
| Конфиг mental model | frontend/backend | server/upstream/location |

Senior может эксплуатировать оба; для «чистого» LB часто берут HAProxy, для static+proxy — Nginx, для mesh — Envoy.

---

## 8. Вопросы собеседования (с каркасом ответов)

**Q1. L4 или L7 для gRPC?**  
A: Нужен L7/HTTP2-aware proxy (Envoy/HAProxy modern/Nginx) с поддержкой HTTP/2 end-to-end; простой TCP LB тоже «сработает», но без умной маршрутизации и observability на method/path.

**Q2. Что будет, если health check бьёт в тяжёлый /health с запросом в DB?**  
A: При outage DB LB выкосит все инстансы → полный down вместо degraded. Ready должен быть дешёвым или кэшировать статус зависимости; иногда разделяют checks.

**Q3. Почему sticky по IP плох за NAT/CGNAT/office egress?**  
A: Тысячи пользователей = один source IP → перекос на один backend.

**Q4. Как деплоить без дропа соединений?**  
A: Добавить новую версию в pool → soft drain старой (`disable`/weight 0) → ждать обнуления сессий → убрать. Reload HAProxy soft. Для длинных WS — отдельная политика.

**Q5. Чем 502 отличается от 504 на HAProxy/Nginx?**  
A: 502 — плохой/обрыв ответа upstream; 504 — не дождались (timeout). Дальше смотреть Tc/Tr в логах и таймауты.

**Q6. Как защититься от перегруза одного медленного backend?**  
A: `timeout server`, `maxconn` per server, leastconn, queue timeout, circuit/retry limits, shed 503, автоскейл по saturation.

**Q7. Keepalived split-brain — что произойдёт?**  
A: VIP на двух нодах, дубли ARP, непредсказуемая доставка пакетов. Нужны корректные health, приоритеты, иногда unicast VRRP, мониторинг дубликатов VIP.

**Q8. Где хранить сессии при горизонтальном scale?**  
A: Redis/DB/JWT stateless; sticky — временная мера.

---

## 9. Лабораторные работы

### Lab LB1 — Round robin и leastconn

1. 3 backend + HAProxy HTTP  
2. Нагрузите `hey`/`wrk`/`ab`  
3. Сравните распределение при равных и при искусственно медленном backend (`delay`)

### Lab LB2 — Health checks и flapping

1. Настройте HTTP check на `/health/ready`  
2. Уроните ready на одном инстансе → трафик ушёл  
3. Сделайте flapping (то up то down) → подберите `fall`/`rise`/`inter`

### Lab LB3 — Canary 10%

1. Weight 10 vs 90  
2. Header `X-Canary: true` → 100% на canary  
3. Свяжите с дашбордом ошибок

### Lab LB4 — Timeouts → 504

1. Backend sleep 10s, `timeout server 3s` → зафиксируйте 504 и лог timers  
2. Выровняйте цепочку таймаутов

### Lab LB5 — Stick-table rate limit

1. Лимит req/s с одного IP → 429  
2. Проверьте, что легитимный второй IP проходит

### Lab LB6 — TLS terminate + re-encrypt (упрощённо)

1. HTTPS на frontend  
2. HTTP до backend, затем HTTPS до backend с self-signed + `verify none`/`ca-file`  
3. Проверьте SNI и ALPN (`h2`)

### Lab LB7 — Drain через Runtime API

1. Под нагрузкой `disable server`  
2. Дождитесь нуля conn  
3. Обновите backend и `enable server`

### Lab LB8 — Keepalived VIP failover (2 ВМ)

1. Два HAProxy + Keepalived  
2. Убейте MASTER / остановите haproxy  
3. Измерьте downtime клиента до VIP на BACKUP  
4. Опишите риски split-brain

### Lab LB9 — Сравнение Nginx upstream vs HAProxy

1. Тот же пул за Nginx  
2. Сравните удобство health/drain/stats  
3. ADR: что выберете для edge lab и почему

### Lab LB10 — Chaos на edge (GameDay)

Сценарии: kill backend, blackhole netem, expire cert, maxconn storm.  
Postmortem обязателен.

---

## 10. Чеклист Senior-ready по балансировке

- [ ] Объясняю L4/L7, algorithms, sticky без шпаргалки  
- [ ] Читаю httplog timers (Tq/Tc/Tr/Tt)  
- [ ] Проектирую timeout chain  
- [ ] Настраиваю ACL routing + canary weights  
- [ ] Использую Runtime API для drain  
- [ ] Поднял stats + prometheus метрики + алерты  
- [ ] Собрал VIP failover или чётко объяснил cloud-аналог  
- [ ] Есть ADR сравнения HAProxy/Nginx/Envoy  
- [ ] Закрыл ≥8 lab из списка  
- [ ] Могу разобрать 502/503/504 end-to-end до root cause  

---

## 11. Домашнее чтение

- Официальная документация HAProxy (Configuration Manual вашей мажорной версии)  
- HAProxy Runtime API reference  
- Keepalived / VRRP overview  
- Google SRE / Production Engineering: load balancing chapters  
- Envoy docs — для сравнения mental model (listeners/clusters/routes)
