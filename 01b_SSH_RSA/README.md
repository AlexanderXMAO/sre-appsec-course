# Модуль 1b. SSH, RSA и криптография ключей в приложениях

**Недели:** встраивается в недели 2–4 (параллельно Linux/сетям)  
**Цель:** понять, как устроены асимметричные ключи (RSA и альтернативы), протокол SSH и где те же идеи применяются в приложениях (TLS, JWT, Git, CI).

---

## 1. Теория: симметрия vs асимметрия

### 1.1 Два мира криптографии

| | Симметричная | Асимметричная |
|-|--------------|---------------|
| Ключи | один общий секрет | пара: public + private |
| Скорость | быстро | медленнее |
| Примеры алгоритмов | AES, ChaCha20 | RSA, ECDSA, Ed25519 |
| Задача | шифрование большого трафика | обмен ключами, подпись, аутентификация |

На практике почти всегда **гибрид**: асимметрией договариваются / аутентифицируются, симметрией шифруют поток (так устроены TLS и SSH).

### 1.2 Хеши и MAC (нужны рядом)

- **Хеш** (SHA-256, SHA-512): необратимый «отпечаток» данных. Не секрет.
- **HMAC**: хеш с ключом — целостность + аутентичность сообщения при общем секрете.
- **Цифровая подпись**: хеш данных + асимметричный private key → проверка public key.

Целостность без ключа ≠ защита от злоумышленника (он пересчитает хеш). Нужны HMAC или подпись.

### 1.3 RSA — как это работает концептуально

RSA опирается на трудность факторизации больших чисел.

1. Генерируется пара простых чисел → модуль `n`, открытая экспонента `e`, секретная `d`.
2. **Public key** ≈ `(n, e)` — можно распространять.
3. **Private key** ≈ `(n, d)` — только у владельца.

Операции:
- **Шифрование для владельца:** отправитель шифрует public → только владелец private расшифрует.
- **Подпись владельцем:** владелец «шифрует хеш» private → любой проверяет public.

В современной практике RSA чаще для **подписей и TLS-сертификатов**, а не для прямого шифрования больших данных. Длина ключа: **2048 бит минимум**, лучше **3072/4096** для долгоживущих ключей.  
Для SSH сейчас предпочтительнее **Ed25519** (быстрее, короче, меньше ошибок конфигурации), RSA всё ещё массово встречается в корпоративных системах и старых приложениях.

### 1.4 ECDSA / Ed25519 (кратко)

- Эллиптические кривые: та же идея пары ключей, другая математика.
- **Ed25519** — современный дефолт для SSH-ключей пользователя.
- **ECDSA P-256** — часто в TLS/JWT.

SRE-смысл: алгоритм должен совпадать у клиента, сервера и политики (`PubkeyAcceptedAlgorithms`, cipher suites).

### 1.5 Что компрометируется при утечке

| Утекло | Последствия | Действие |
|--------|-------------|----------|
| Private SSH key | вход на все хосты, где лежит public | revoke из `authorized_keys`, ротация |
| TLS private key | MITM / расшифровка (с оговорками по PFS) | перевыпуск сертификата, revoke |
| JWT signing key (RSA/HMAC secret) | подделка токенов | ротация + invalidate sessions |
| Password / API token | прямой доступ | revoke + rotate |

**Perfect Forward Secrecy (PFS):** даже украв долгоживущий серверный ключ позже, прошлый трафик не расшифровать, если использовался ephemeral key exchange (ECDHE и т.п.). В TLS 1.3 это норма.

---

## 2. SSH изнутри

### 2.1 Зачем SSH инженеру

- Админский доступ к ВМ/бастиону
- `git+ssh` к GitLab
- Деплой из CI по SSH
- Туннели: `-L` / `-R` / `-D` (port forwarding)
- `scp` / `sftp` / `rsync` over SSH

SSH ≠ «просто логин»: это защищённый канал + сильная аутентификация + возможность туннелировать произвольный TCP.

### 2.2 Версии и компоненты

- Протокол **SSH-2** (SSH-1 запрещён исторически)
- Сервер: `sshd` (OpenSSH)
- Клиент: `ssh`
- Ключи пользователя: `~/.ssh/id_ed25519` + `.pub`
- Known hosts: `~/.ssh/known_hosts` — защита от MITM при повторных подключениях
- Authorized keys на сервере: `~/.ssh/authorized_keys` (или централизованно)

### 2.3 Как проходит SSH-сессия (упрощённо)

```
1) TCP connect :22
2) Version exchange (SSH-2.0-...)
3) Algorithm negotiation (kex, host key, cipher, MAC)
4) Key exchange (обычно ECDH) → появляются session keys (симметрия)
5) Проверка host key сервера (known_hosts / TOFU)
6) User authentication:
     - publickey (предпочтительно)
     - password / keyboard-interactive
     - certificate (OpenSSH CA) / GSSAPI (корп.)
7) Channel open: shell / exec / subsystem (sftp) / forwardings
8) Данные шифруются session keys
```

**Host key** — идентичность **сервера** (не путать с ключом пользователя).  
При первом коннекте клиент спрашивает fingerprint (Trust On First Use). Если host key внезапно сменился — возможен MITM или переустановка ОС.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
ssh-keygen -R hostname   # удалить старый host key из known_hosts
```

### 2.4 Аутентификация по ключу (пошагово)

1. Клиент имеет private key (файл или agent).
2. Сервер хранит соответствующий public в `authorized_keys`.
3. Сервер отправляет challenge.
4. Клиент подписывает challenge private key.
5. Сервер проверяет подпись public key → доступ разрешён.

Пароль private key (passphrase) защищает ключ at rest; **ssh-agent** держит расшифрованный ключ в памяти.

```bash
ssh-keygen -t ed25519 -a 100 -C "sre@lab"
# если корпоративно требуют RSA:
ssh-keygen -t rsa -b 4096 -a 100 -C "sre@lab-rsa"

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
```

Форматы ключей:
- OpenSSH private key (`-----BEGIN OPENSSH PRIVATE KEY-----`)
- PEM/PKCS#8 (часто в приложениях и старых инструментах)
- `.pub` — одна строка: `algorithm key-comment`

### 2.5 Важные настройки sshd (lab hardening)

Файл: `/etc/ssh/sshd_config` и drop-in `/etc/ssh/sshd_config.d/*.conf`

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
AllowUsers sre deploy
# UseDNS no          # если медленный логин из-за reverse DNS
# MaxAuthTries 3
# AllowTcpForwarding no   # если не нужны туннели
```

Проверка и reload:

```bash
sudo sshd -t && sudo systemctl reload ssh
# или sshd на некоторых дистрибутивах: systemctl reload sshd
```

Права критичны (иначе sshd игнорирует ключи):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### 2.6 SSH-туннели (очень полезны SRE)

```bash
# Local forward: локальный 5432 → через bastion → db:5432
ssh -L 5432:db.internal:5432 user@bastion

# Remote forward: опубликовать локальный порт на сервере (осторожно)
ssh -R 8080:localhost:3000 user@bastion

# Dynamic SOCKS proxy
ssh -D 1080 user@bastion

# Фоновый туннель
ssh -fN -L 8443:127.0.0.1:443 user@bastion
```

`ProxyJump` / `~/.ssh/config`:

```text
Host bastion
  HostName 192.168.56.10
  User sre
  IdentityFile ~/.ssh/id_ed25519

Host lab-internal
  HostName 10.10.2.20
  User sre
  ProxyJump bastion
```

### 2.7 SSH certificates (OpenSSH CA) — уровень выше

Вместо раздачи raw public keys:
- CA подписывает user key на срок (например 8 часов)
- Серверы доверяют CA (`TrustedUserCAKeys`)
- Удобно для short-lived access, аудита, централизованного revoke

Это близко по духу к корпоративным access-системам (Teleport и аналоги).

---

## 3. RSA/ключи в приложениях — где встречается каждый день

### 3.1 Карта применений

| Область | Что за ключ | Зачем |
|---------|-------------|--------|
| SSH на серверы | Ed25519/RSA user keys | вход людей и automation |
| GitLab/GitHub | SSH ключ в профиле или Deploy Key | `git clone/push` |
| CI/CD deploy | Deploy key / SSH private в CI variable | выкат на ВМ |
| TLS/HTTPS | RSA/ECDSA private + cert X.509 | HTTPS, mTLS |
| JWT (RS256) | RSA private у issuer, public у сервисов | проверка access token без shared secret |
| JWT (HS256) | симметричный secret | проще, хуже для микросервисов |
| Webhooks | HMAC secret (симметрия) | проверка подлинности callback |
| Package signing | GPG/RSA | целостность артефактов |
| Disk/secrets | age/sops + асимметрия | шифрование секретов в Git |

### 3.2 TLS снова через призму ключей

Сервер HTTPS предъявляет **сертификат** (public key + identity + подпись CA) и доказывает владение **private key** в handshake.  
Клиент не «логинится RSA-паролем» — он проверяет цепочку доверия.  
Связка с модулем сетей (`02_Networks`, HTTPS).

### 3.3 JWT RS256 в API

```text
Header:  {"alg":"RS256","typ":"JWT"}
Payload: {"sub":"user-1","exp":...}
Signature = RSA_Sign( private_issuer, hash(header.payload) )
```

Сервисы хранят **только public** issuer'а и проверяют подпись.  
Утечка private issuer = полная компрометация аутентификации API.

Практика:
- Короткий `exp`
- `iss` / `aud` проверять обязательно
- Ротация ключей через `kid` в header JWKS

### 3.4 Git и SSH

```bash
ssh -T git@gitlab.com
# или self-hosted:
ssh -T git@gitlab.lab.local
```

Deploy Key — read-only (часто) ключ на конкретный репозиторий для CI/CD.  
Не используйте личный ключ человека как deploy key надолго.

### 3.5 Приложение «логинится» на сервер (automation)

Паттерны:
1. **CI runner → SSH → host**: private key в protected variable / secret manager
2. **App → SFTP**: ключ в volume/secret, passphrase отдельно
3. **Ansible**: `ansible_ssh_private_key_file`
4. **Machine users**: отдельный аккаунт `deploy` с минимальными sudo правами

Антипаттерны:
- Private key в образе Docker
- Один ключ на все среды (prod+dev)
- Ключ без passphrase в общем chat/Confluence
- Root login по ключу с ноутбука разработчика

### 3.6 Сравнение SSH key vs TLS client cert vs API token

| Механизм | Идентифицирует | Типичный TTL | Отзыв |
|----------|----------------|--------------|-------|
| SSH publickey | пользователя/бота на OS | годы (плохо) / cert hours (хорошо) | удалить из authorized_keys |
| mTLS client cert | сервис/клиента | месяцы | CRL/OCSP/короткий TTL |
| API token / PAT | приложение | дни–месяцы | revoke в IdP |
| OAuth access token | сессию/клиента | минуты–час | revoke refresh / короткий exp |

---

## 4. Команды и практика OpenSSL/SSH

```bash
# Генерация
ssh-keygen -t ed25519 -C "lab"
ssh-keygen -t rsa -b 4096 -C "lab-rsa"

# Отпечатки
ssh-keygen -lf ~/.ssh/id_ed25519.pub
ssh-keygen -lf ~/.ssh/id_ed25519.pub -E md5   # иногда просят MD5 fingerprint

# Конвертация / просмотр RSA PEM (приложение/TLS)
openssl genrsa -out app.key 2048
openssl rsa -in app.key -pubout -out app.pub
openssl req -new -key app.key -out app.csr -subj "/CN=demo-app"
openssl x509 -req -in app.csr -signkey app.key -days 365 -out app.crt

# Проверка соответствия key и cert
openssl x509 -noout -modulus -in app.crt | openssl md5
openssl rsa  -noout -modulus -in app.key | openssl md5

# Подпись файла и проверка (модель «как у JWT/пакетов»)
openssl dgst -sha256 -sign app.key -out file.sig file.txt
openssl dgst -sha256 -verify app.pub -signature file.sig file.txt
```

Отладка SSH:

```bash
ssh -vvv user@host
# на сервере:
sudo journalctl -u ssh -f
# права:
namei -l ~/.ssh/authorized_keys
```

---

## 5. Лабораторные работы

### Lab S1 — Ключи и вход без пароля

1. Сгенерируйте Ed25519 и RSA-4096.
2. Установите public на lab-ВМ, отключите password auth.
3. Сравните fingerprint и размер ключей.
4. Сломайте права на `.ssh` (755 на private) и посмотрите, как клиент/агент реагирует; верните 600.

### Lab S2 — Bastion и ProxyJump

1. Две ВМ: bastion (NAT) + internal (host-only).
2. Настройте `~/.ssh/config` с `ProxyJump`.
3. Поднимите `-L` туннель к сервису на internal и откройте его с хоста.

### Lab S3 — Deploy key для Git

1. Создайте отдельный ключ `deploy_lab`.
2. Добавьте в GitLab как Deploy Key read-only.
3. Склонируйте репозиторий на ВМ через этот ключ (`IdentityFile` в config для Host `gitlab`).

### Lab S4 — RSA в мини-приложении

1. Сгенерируйте RSA-пару PEM.
2. Напишите скрипт (Python) который:
   - подписывает payload private key;
   - проверяет подпись public key;
3. Покажите, что после порчи payload проверка падает.
4. (Опционально) соберите простейший JWT RS256 библиотекой и проверьте `aud`/`exp`.

### Lab S5 — Инцидент «утекли ключи»

Сценарий tabletop + практика:
1. Считаем, что private SSH ключ попал в публичный gist.
2. Удалите ключ из `authorized_keys` / GitLab keys.
3. Выпустите новый, обновите CI variables.
4. Проверьте auditd/auth лог на входы этим ключом (по возможности).
5. Напишите runbook «Compromise of deploy key».

---

## 6. Самопроверка

1. Чем public key отличается от private? Что можно публиковать?
2. Почему SSH использует и асимметрию, и симметрию в одной сессии?
3. Чем host key отличается от user key?
4. Зачем `known_hosts` и что значит предупреждение о changed host key?
5. Почему Ed25519 часто лучше RSA для SSH, но RSA всё ещё важен?
6. Как RS256 JWT позволяет микросервисам проверять токены без shared secret?
7. Какие права должны быть у `authorized_keys` и почему?
8. Чем Deploy Key лучше личного SSH-ключа разработчика в CI?

---

## 7. Чеклист

- [ ] Вход на lab только по ключу, password auth выключен
- [ ] Понимаю handshake SSH на уровне шагов
- [ ] Умею делать ProxyJump и local port forward
- [ ] Различаю SSH keys / TLS certs / JWT signing keys
- [ ] Есть runbook ротации скомпрометированного ключа
- [ ] Собрал демо подписи RSA (скрипт или JWT)
