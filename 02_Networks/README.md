# Модуль 2. Компьютерные сети для SRE

**Недели:** 3–5  
**Цель:** понимать путь пакета end-to-end, диагностировать сетевые инциденты и проектировать связность сервисов.

---

## 1. Теория (углублённо)

### 1.1 Модели и слои

**OSI (7)** vs **TCP/IP (4)** — SRE мыслит практическими слоями:

| Слой | Что | Примеры артефактов | Типичные сбои |
|------|-----|--------------------|---------------|
| L1/L2 | Физика + кадры | Ethernet, MAC, VLAN, ARP | duplex mismatch, storm |
| L3 | IP-маршрутизация | IP, ICMP, OSPF/BGP (в DC) | blackhole, asymmetric routing |
| L4 | Транспорт | TCP/UDP, порты | SYN flood, port exhaust |
| L7 | Приложения | HTTP, DNS, gRPC, TLS | 5xx, timeouts, TLS handshake fail |

### 1.2 Ethernet, MAC, ARP, VLAN

- **MAC** — адрес L2. Коммутатор учит таблицу MAC→порт.
- **ARP**: «кто имеет IP X?» → MAC. Отравление ARP — риск в плоских сетях.
- **VLAN (802.1Q)** — логическая сегментация L2; tag 12 бит (0–4095).
- **Broadcast domain** vs **collision domain**.

SRE-смысл: контейнеры/ВМ в одном L2-сегменте без фильтрации — широкий blast radius.

### 1.3 IPv4 / IPv6

- IPv4: `A.B.C.D/mask`, private ranges RFC1918: `10/8`, `172.16/12`, `192.168/16`
- CIDR: `/24` = 256 адресов (254 хоста), `/32` = хост
- NAT/PAT — маскировка частных адресов; усложняет трассировку
- IPv6: 128 бит, часто без NAT; link-local `fe80::/10`

**Маршрутизация:** longest prefix match. Default route `0.0.0.0/0`.

### 1.4 ICMP и path MTU

- Echo request/reply (`ping`)
- Destination unreachable, Time exceeded (`traceroute`)
- **PMTU discovery**: DF-бит + ICMP fragmentation needed. Сломанный ICMP → «чёрные дыры» MTU (часто VPN).

### 1.5 TCP глубоко

Жизненный цикл:
1. **3-way handshake**: SYN → SYN-ACK → ACK
2. Передача с seq/ack, window, congestion control (CUBIC/BBR)
3. Закрытие: FIN/ACK или RST

Важные таймеры и параметры:
- **RTO** — retransmission timeout
- **CWND / RWND** — congestion / receive window
- **TIME_WAIT** — нормален после активного закрытия; массовый TIME_WAIT ≠ всегда баг
- **Ephemeral ports** — исчерпание исходящих портов при огромном числе коротких соединений
- **Keepalive** vs application heartbeats

**Latency budget:** DNS + TCP + TLS + TTFB + body. Для SRE измеряйте каждый этап.

### 1.6 UDP

Без соединения, без гарантий порядка. Используется в DNS, QUIC (HTTP/3 поверх UDP), метриках, VPN (WireGuard), media.

### 1.7 DNS

Иерархия: stub resolver → recursive resolver → root → TLD → authoritative.

Записи: `A/AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SRV`, `PTR`.  
TTL влияет на скорость failover.  
Сбои: NXDOMAIN, SERVFAIL, split-horizon, stale cache, search domains.

### 1.8 HTTP глубоко

HTTP — протокол запрос/ответ поверх TCP (или QUIC для HTTP/3). Для SRE это основной «язык» user-facing и service-to-service трафика.

#### Модель сообщения

```
Запрос:
METHOD /path?query HTTP/1.1
Host: api.example.com
Header-Name: value
<пустая строка>
[body]

Ответ:
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 15
<пустая строка>
{"ok":true}
```

**Методы и семантика (важно для ретраев и кэша):**

| Метод | Идемпотентен? | Safe? | Типичное применение |
|-------|---------------|-------|---------------------|
| GET | да | да | чтение |
| HEAD | да | да | метаданные без body |
| PUT | да | нет | полная замена ресурса |
| DELETE | да | нет | удаление |
| POST | нет | нет | создание/действие |
| PATCH | обычно нет | нет | частичное изменение |
| OPTIONS | да | да | CORS preflight |

Идемпотентность = повтор того же запроса не меняет результат сверх первого успешного применения.  
**Правило SRE:** автоматические retries допустимы на GET/HEAD и на POST только с `Idempotency-Key`.

#### Заголовки, которые обязан знать SRE

| Заголовок | Смысл |
|-----------|--------|
| `Host` | виртуальный хост (обязателен в HTTP/1.1) |
| `User-Agent` | клиент (не доверять для безопасности) |
| `Content-Type` / `Accept` | формат тела |
| `Content-Length` / `Transfer-Encoding: chunked` | фрейминг тела |
| `Connection: keep-alive` / `close` | судьба TCP-соединения |
| `Cache-Control` / `ETag` / `If-None-Match` | кэширование |
| `Authorization` / `Cookie` | аутентификация |
| `X-Forwarded-For` / `Forwarded` / `X-Real-IP` | IP клиента за proxy (подделываемы без trust edge) |
| `X-Request-ID` / `traceparent` | корреляция |
| `Strict-Transport-Security` | HSTS — только HTTPS |
| `Location` | куда редирект |

#### Коды ответа — эксплуатационный смысл

| Код | Кто «виноват» чаще | Действие SRE |
|-----|--------------------|--------------|
| 200/201/204 | OK | — |
| 301/302/307/308 | редиректы | проверить петли, смешение http/https |
| 400 | клиент/валидация | рост = баг клиента или контракта |
| 401/403 | authn/z | всплеск = ключи/IdP/RBAC |
| 404 | маршрут/ресурс | после деплоя = сломан routing |
| 408/429 | timeout клиента / rate limit | ёмкость и лимиты |
| 499 | клиент закрыл (часто nginx) | медленный upstream или нетерпеливый клиент |
| **502** | proxy получил невалидный ответ upstream | смотреть upstream/app |
| **503** | нет ёмкости / maintenance | scale, health, overload |
| **504** | proxy не дождался upstream | latency, timeouts, DB locks |

Цепочка таймаутов должна быть согласована: **client > edge proxy > app > DB/dependency** (каждый внутренний меньше внешнего — иначе получите 504 без понятного app-лога).

#### HTTP/1.1 vs HTTP/2 vs HTTP/3

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|-|----------|--------|--------|
| Транспорт | TCP | TCP | QUIC (UDP) |
| Мультиплекс | ограничен (pipelining плох) | streams в одном TCP | streams в QUIC |
| Head-of-line | на уровне TCP при loss | TCP HOL остаётся | лучше при потерях |
| Сжатие заголовков | нет | HPACK | QPACK |
| TLS | отдельно | practically required | встроен в QUIC |

Диагностика версии:

```bash
curl -sI --http1.1 https://example.com | head
curl -sI --http2 https://example.com | head
curl --http3 -sI https://example.com 2>/dev/null | head   # если собран с HTTP/3
```

#### Keep-alive, пулы соединений, «тихое» исчерпание

- Короткоживущие соединения → много handshake → latency↑, TIME_WAIT↑
- Огромный пул исходящих без лимита → file descriptor / ephemeral port exhaustion
- Idle timeout на LB короче, чем у клиента → неожиданные обрывы длинных запросов

```bash
ss -s
ss -tan | awk 'NR>1{print $1}' | sort | uniq -c
# смотрите ESTAB / TIME-WAIT / CLOSE-WAIT
```

`CLOSE-WAIT` часто = приложение не закрывает сокет (баг/утечка).

#### Прокси, Host и абсолютные URL

За reverse proxy приложение должно уважать:
- внешнюю схему (`X-Forwarded-Proto`)
- внешний host (`X-Forwarded-Host`)
иначе генерирует неправильные редиректы/`Location` на внутренний HTTP.

---

### 1.9 HTTPS / TLS углублённо

HTTPS = HTTP поверх TLS. TLS даёт: **конфиденциальность**, **целостность**, **аутентификацию сервера** (и опционально клиента — mTLS).

#### Что происходит при открытии `https://api.example.com`

1. DNS → IP  
2. TCP handshake (HTTP/1.1 и HTTP/2)  
3. **TLS handshake**  
4. HTTP запрос уже в encrypted tunnel  

**TLS 1.2 (упрощённо):** ClientHello → ServerHello+Certificate(+ServerKeyExchange) → ключи → Finished → Application Data.  
**TLS 1.3:** меньше round-trip, только AEAD-шифры, 0-RTT (осторожно с replay).

Критичные расширения:
- **SNI** — какой сертификат отдать на одном IP
- **ALPN** — выбор `h2` / `http/1.1`
- **OCSP stapling** — статус отзыва сертификата

#### Сертификаты X.509 (цепочка доверия)

```
Leaf (api.example.com)
  ↑ подписан
Intermediate CA
  ↑ подписан
Root CA (в trust store ОС/браузера/контейнера)
```

Поля leaf, которые ломают прод чаще всего:
- `CN` / `SAN` (DNS names) — не совпал с именем
- `Not Before` / `Not After` — истечение или clock skew
- Key usage / EKU (Server Auth)
- Цепочка неполная (отдали только leaf без intermediate)

```bash
# Полный разбор handshake + цепочка
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null

# Только даты
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer

# SAN
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName
```

#### Где терминировать TLS

| Место | Плюсы | Минусы |
|-------|-------|--------|
| Edge LB / Ingress | централизованно, удобный cert management | до backend трафик в DC часто plaintext |
| На приложении | end-to-end | сложнее ротация cert |
| mTLS service-to-service | сильная идентичность сервисов | PKI ops overhead |

Let's Encrypt / internal CA / ACME / cert-manager — разные операционные модели; для lab достаточно self-signed + корректный trust или публичный staging cert.

#### Типичные HTTPS-инциденты

| Симптом | Частая причина |
|---------|----------------|
| `certificate has expired` | забыли ротацию / мониторинг Not After |
| `certificate signed by unknown authority` | нет intermediate / нет CA в trust store контейнера |
| `Hostname mismatch` | неверный SAN / нет SNI |
| Работает curl с хоста, не работает из контейнера | разные CA bundles |
| Периодические 502 на edge | upstream TLS с неверным SNI/cipher |
| Медленный TTFB на TLS | полный handshake без session resume; нехватка CPU на crypto |

Мониторинг: алерт за **N дней до expiry** по всем внешним и внутренним сертификатам (не только публичным).

#### HSTS, редиректы HTTP→HTTPS, mixed content

- Редирект 80→443 на edge
- HSTS (`Strict-Transport-Security`) — после первого HTTPS браузер не пойдёт на HTTP
- Mixed content: HTTPS-страница тянет HTTP-ресурсы → блокировки в браузере

#### mTLS (кратко)

Клиент тоже предъявляет сертификат. Используется для service mesh, admin API, партнёрских интеграций.  
Ошибки: клиентский cert expired, wrong CA, не проброшен client cert через proxy (`ssl_verify_client` / `X-SSL-Client-*` — только если proxy доверенный).

#### Практическая диагностика HTTPS одной лентой

```bash
URL=https://example.com

# Latency budget
curl -w "dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} code=%{http_code}\n" \
  -o /dev/null -s "$URL"

# Заголовки и редиректы
curl -sI -L --max-redirs 5 "$URL"

# TLS детали
openssl s_client -connect example.com:443 -servername example.com -tls1_2 </dev/null 2>/dev/null | head -n 30
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null 2>/dev/null | head -n 30
```

---

### 1.10 Балансировка и прокси

| Тип | Слой | Примеры | Плюсы/минусы |
|-----|------|---------|--------------|
| L4 LB | TCP/UDP | IPVS, NLB, HAProxy TCP | быстро, без HTTP-awareness |
| L7 LB | HTTP | HAProxy HTTP, Nginx, Envoy, Traefik, ALB | routing по path/header, retries |
| Reverse proxy | L7 | Nginx/Caddy | TLS terminate, cache, WAF |
| Service mesh | L7 sidecar | Istio/Linkerd | mTLS, traffic policy (сложность↑) |

Паттерны: round-robin, least-conn, consistent hashing, active/passive failover.  
**Retries без бюджета** усиливают outage (retry storm).

> Полный senior-разбор HAProxy, Keepalived, canary, drain, stick-table и вопросы собеса — в модуле [`02b_LoadBalancing_HAProxy`](../02b_LoadBalancing_HAProxy/README.md).

### 1.11 Firewall, NAT, conntrack

- Stateful firewall: conntrack table
- Типичный Linux: nftables/iptables, ufw как обёртка
- Симптомы: `nf_conntrack: table full`, asymmetric routing ломает state
- Security groups в облаке = distributed firewall

### 1.12 VPN и туннели (обзор)

- Site-to-site / remote access
- IPsec, OpenVPN, WireGuard
- Overlay в контейнерах: VXLAN, WireGuard (k8s CNI)

### 1.13 Сети контейнеров (связка с модулем 4)

- bridge, host, none, macvlan, overlay
- DNAT published ports: `0.0.0.0:8080->80/tcp`
- DNS внутри Docker: `127.0.0.11`
- Hairpin NAT и проблемы доступа контейнера к published port хоста

---

## 2. Команды и диагностика

```bash
# Интерфейсы и маршруты
ip -br a
ip r show table all
ip route get 1.1.1.1

# Сокеты
ss -s
ss -tulpn
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c

# DNS
resolvectl status          # systemd-resolved
dig @1.1.1.1 example.com A +trace
dig example.com SOA
getent hosts example.com

# Путь и MTU
ping -M do -s 1472 1.1.1.1 # проверка DF/MTU (Linux)
traceroute -n target
mtr -rwzc 100 target       # статистика потерь

# Захват
tcpdump -i eth0 -nn host 10.0.0.5 and port 443 -w cap.pcap
tshark -r cap.pcap -q -z conv,tcp

# Firewall
nft list ruleset
iptables -L -n -v
ufw status verbose
```

**Методика triage сетевого инцидента:**
1. Локально ли резолвится DNS?
2. Есть ли L3 reachability (`ping`/`ip route get`)?
3. Открыт ли порт (`ss`/`nc -vz`)?
4. TLS/handshake (`openssl s_client -connect host:443 -servername host`)?
5. HTTP уровень (`curl -v` / коды LB)?
6. Есть ли packet loss / MTU / conntrack?

---

## 3. Лабораторные работы

### Lab 2.1 — Три ВМ и маршрутизация

Топология:
```
[client-vm] --- (net-a 10.10.1.0/24) --- [router-vm] --- (net-b 10.10.2.0/24) --- [server-vm]
```

1. Включите IP forwarding на router: `sysctl net.ipv4.ip_forward=1`
2. Пропишите маршруты на client/server
3. Разрешите FORWARD в firewall
4. Проверьте `ping` и HTTP с client на server
5. Снимите `tcpdump` на router и объясните кадры

### Lab 2.2 — DNS и TTL failover (эмуляция)

1. Поднимите `dnsmasq` или bind в Docker
2. Отдайте A-запись с маленьким TTL
3. Смените адрес «бэкенда», измерьте время переключения клиентов с разным TTL

### Lab 2.3 — HTTP latency budget и версии протокола

```bash
curl -w "dns=%{time_namelookup}\nconnect=%{time_connect}\ntls=%{time_appconnect}\nttfb=%{time_starttransfer}\ntotal=%{time_total}\n" -o /dev/null -s https://example.com
```

Сравните HTTP/1.1 vs HTTP/2 (`--http1.1` / `--http2`). Зафиксируйте, где «съедается» время: DNS, TCP, TLS или TTFB.

### Lab 2.4 — HTTPS на своём reverse proxy

1. Поднимите Nginx/Caddy/Traefik с self-signed или mkcert сертификатом на lab-ВМ.
2. Откройте HTTP и HTTPS виртуальные хосты.
3. Проверьте цепочку `openssl s_client -servername ...`.
4. Сделайте редирект 80→443 и проверьте заголовки (`curl -sI`).
5. Намеренно сломайте: просроченный cert / неверный SAN / отсутствующий intermediate — снимите симптомы клиентом.

### Lab 2.5 — Коды 502/503/504 на практике

За nginx/traefik:
1. Upstream down → зафиксируйте код и логи proxy vs app.
2. Upstream sleep > proxy timeout → 504.
3. Upstream возвращает мусор/обрыв → 502.
4. Опишите таблицу: действие → код → где искать.

### Lab 2.6 — Симуляция нижнеуровневых проблем

На lab-стенде (только свои ВМ!):
- Закройте порт firewall → получите timeout vs reset
- Уменьшите MTU на интерфейсе → поймайте «частично работает»
- Исчерпайте conntrack лимитами в тестовой netns (осторожно)

---

## 4. Самопроверка

1. Чем TCP retransmission отличается от application timeout?
2. Почему retries на неидемпотентных POST опасны?
3. Что означает 502 и где искать причину (upstream vs proxy)? Чем 502 отличается от 504?
4. Зачем нужен SNI? Что будет без правильного SAN в сертификате?
5. Чем L4 LB отличается от L7 при sticky sessions?
6. Как проявляется conntrack table full?
7. Какие заголовки нельзя слепо доверять за proxy (`X-Forwarded-For` и др.)?
8. Почему контейнер может не доверять сертификату, которому доверяет хост?
9. Как согласовать цепочку таймаутов client → edge → app → DB?

---

## 5. Чеклист

- [ ] Собираю сетевой triage за 10–15 минут
- [ ] Понимаю TCP handshake и TLS в Wireshark/tcpdump
- [ ] Разбираю HTTP-метод/код/заголовки в контексте retries и LB
- [ ] Поднял HTTPS на своём proxy и ломал cert осознанно
- [ ] Таблица симптомов 502/503/504 заполнена по lab
- [ ] Поднята lab-топология из ≥2 подсетей
- [ ] Умею объяснить DNS resolution path
- [ ] Знаю разницу bridge/host/overlay на уровне идей
