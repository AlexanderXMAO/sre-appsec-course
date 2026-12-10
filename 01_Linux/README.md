# Модуль 1. Linux для SRE (углублённо)

**Недели:** 1–3  
**Цель:** уверенно администрировать Linux-хосты, диагностировать инциденты и автоматизировать рутину shell/systemd.

---

## 1. Теория: как устроена ОС

### 1.1 Ядро и пользовательское пространство

Linux разделяет:
- **Kernel space** — планировщик, память, драйверы, сеть, VFS
- **User space** — процессы приложений, shell, демоны

Переход user→kernel через **syscall** (`read`, `write`, `open`, `clone`, `mmap`, `ioctl`…).  
SRE-смысл: медленный I/O, thrashing, D-state — почти всегда следствие ядра/ресурсов, а не «магии приложения».

Ключевые подсистемы ядра:
| Подсистема | За что отвечает | Типичные симптомы |
|------------|-----------------|-------------------|
| Scheduler (CFS) | CPU time | high load, latency spikes |
| MM (memory mgmt) | RAM, swap, OOM | OOMKiller, page faults |
| VFS + block I/O | диски, FS | await↑, iowait↑ |
| Networking stack | TCP/IP, sockets | retransmits, conntrack full |
| cgroups / namespaces | изоляция (Docker) | лимиты контейнеров |

### 1.2 Процессы и потоки

- **PID** — идентификатор процесса; **PPID** — родитель
- Потоки (NPTL) разделяют адресное пространство; в `/proc/<pid>/task/` видны TID
- Состояния: `R` running, `S` sleep, `D` uninterruptible (часто диск), `Z` zombie, `T` stopped
- `fork`/`clone` + `execve` — модель создания процессов
- **Zombie**: процесс завершился, но родитель не сделал `wait` — утечка слотов PID

**Load average** — среднее число runnable + uninterruptible процессов за 1/5/15 мин.  
Не путать с «% CPU»: load 8 на 4 ядрах = перегруз; load 8 на 64 ядрах = норма.

### 1.3 Память

- Virtual memory: страницы обычно 4 KiB (есть huge pages)
- RSS / VSZ / PSS — разные метрики потребления
- **Page cache** — кэш файлов в RAM (это «свободная» память, которую можно отдать)
- **Swap** — медленный запас; постоянный swap-in = проблема
- **OOM Killer** выбирает жертву по `oom_score`
- cgroup (control group) — механизм ядра Linux, который группирует процессы и ставит им лимиты и учёт ресурсов.

Без cgroup процессы на хосте делят всю RAM/CPU «как получится».
С cgroup можно сказать: «эта группа (сервис/контейнер) может максимум 512 MB RAM и 1 CPU».

Что контролирует
Ресурс	Примеры
memory
hard limit → при упирании часто cgroup OOM
cpu
доли/квоты, throttling
pids
максимум процессов/потоков
io
лимиты диска (в зависимости от версии/настройки)
rdma / devices
реже, спец. случаи
Плюс accounting: сколько реально съела группа (метрики для Prometheus/docker stats).

Связь с контейнерами и Docker
Контейнер — это в основном:

namespaces — изоляция видимости (PID, сеть, mount, hostname…)
cgroups — изоляция ресурсов (сколько можно взять)
Поэтому:

namespaces → процесс «не видит» чужие процессы/сеть
cgroups → даже root в контейнере не может съесть всю RAM хоста, если задан memory limit
Именно это имелось в виду под cgroup-изоляцией: БД/приложение сидят в своей группе с лимитом, и OOM чаще убивает внутри группы, а не валит весь сервер.

cgroup v1 vs v2 (кратко)
v1 — отдельные иерархии (memory, cpu, …)
v2 — одна иерархия, современный стандарт (Ubuntu новых версий, systemd, k8s)
SRE на практике чаще видит лимиты так:

Docker: mem_limit / deploy.resources.limits.memory
systemd: MemoryMax=
Kubernetes: resources.limits.memory
Под капотом всё равно cgroup.

Как посмотреть

# где живёт процесс
cat /proc/self/cgroup
# пример для Docker
docker stats
# systemd
systemctl show nginx -p MemoryMax -p MemoryCurrent
Мини-формула

namespaces  = "не видишь чужое"
cgroups     = "не можешь забрать больше лимита"

### 1.4 Файловые системы и FHS

Критичные точки FHS для SRE:
- `/etc` — конфиги
- `/var/log` — логи
- `/var/lib` — данные приложений/БД
- `/tmp`, `/var/tmp` — временные
- `/proc`, `/sys` — интерфейсы ядра
- `/dev` — устройства

Типы FS: ext4, xfs, btrfs; сетевые: nfs. 
Локальные
ext4
Классика Linux (Ubuntu и др.). Надёжная, предсказуемая, хорошо для root//var, общих дисков. Журналируемая. Для большинства lab/серверов — дефолтный выбор.

xfs
Сильна на больших объёмах и параллельной записи. Часто на RHEL/CentOS для data-дисков. Быстро растёт/хорошо тянет много файлов. Минус: уменьшение раздела почти не делают (только увеличивают).

btrfs
«Продвинутая»: снимки (snapshots), checksums, subvolumes, иногда RAID-фичи на уровне FS. Удобна для бэкап-сценариев и экспериментов. В проде требуют аккуратности: сложнее ops, важна версия/зрелость под ваш дистрибутив.

Сетевая
nfs (Network File System)
ФС не на локальном диске, а по сети с NFS-сервера. Несколько хостов монтируют один каталог. Плюс — общий storage. Минусы для SRE: latency сети, зависания в D-state при проблемах NFS, нюансы locking/soft vs hard mount. БД обычно не ставят на NFS; для shared uploads/configs — иногда да.

Как выбрать одной фразой
root и обычные серверы → ext4
большие data-тома (особенно RHEL-мир) → xfs
snapshots/фичи «из коробки» → btrfs (осознанно)
общий каталог по сети → nfs

Inode exhaustion: «диск есть место, а писать нельзя» — классика `/var`.
Что происходит
У файловой системы два «лимита»:

Блоки — место в байтах (df -h)
Inode’ы — слоты под файлы/каталоги/симлинки (df -i)
Каждый файл ≈ минимум 1 inode, даже если он 0 байт.
Inode exhaustion = inode’ы закончились, а свободные гигабайты ещё есть.

Симптом:


No space left on device
при том что df -h показывает свободное место.

Классика в /var: миллионы мелких файлов — сессии, кэш, почтовый spool, контейнерные слои/оверлеи, логи по одному файлу на запрос, CI-артефакты.

Как отличить от «диск полный»

df -h /var          # байты
df -i /var          # inode'ы  ← смотрите IUse% / IFree
Картина	Диагноз
Use% ~100%, IUse% низкий
кончились байты
Use% нормальный, IUse% ~100%
кончились inode’ы
оба высокие
и то и другое
Troubleshooting
1. Подтвердить


df -i /var
df -i /
2. Найти каталог-виновник (много мелких файлов):


# топ каталогов по числу inode'ов (может быть долго)
find /var -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -rn | head
Или поэтапно:


for d in /var/*; do
  echo -n "$d: "
  find "$d" -xdev -type f 2>/dev/null | wc -l
done
Частые виновники:
/var/spool, /var/cache, /var/tmp, /var/lib/docker, /var/log (если ротация плохая и куча мелких), mail queue, PHP sessions.

3. Почистить осознанно


# пример: старый кэш/tmp (только если понимаете, что удаляете)
sudo find /var/tmp -type f -mtime +7 -delete
# docker (если это он)
docker system df
docker system prune   # осторожно
4. Проверить приложение
Почему плодятся файлы: нет TTL у session/cache, bug пишет файл на каждый request, не крутится logrotate.

5. Долгосрочно

ротация/TTL для кэша и сессий
отдельный раздел под /var или data
мониторинг df -i (не только df -h)
при создании FS иногда увеличивают число inode’ов (на уже созданной FS обычно не нарастить — только новая FS/раздел)
Мини-шпаргалка

писать нельзя + df -h ок  →  df -i
IUse% = 100%              →  искать каталог с миллионами мелких файлов
почистить + найти источник →  алерт на inode usage

### 1.5 systemd

systemd — init + менеджер сервисов, сокетов, таймеров, mounts, cgroups.
Единица (unit): `.service`, `.timer`, `.socket`, `.mount`, `.target`.

Ключевые концепции:
- **dependency graph** (`Requires`, `Wants`, `After`)
- **journal** — структурированные логи
- **cgroup delegation** — лимиты CPU/Memory на сервис

### 1.6 Права и безопасность хоста

- UID/GID, sticky/SUID/SGID
- ACL (`setfacl`), capabilities (`cap_net_bind_service`)
- umask, владельцы файлов
- sudoers, least privilege
- SELinux/AppArmor (на Astra/RHEL — SELinux; Ubuntu — AppArmor)

---

## 2. Команды Linux с пояснениями

### 2.1 Навигация и файлы

```bash
pwd                          # текущий каталог
ls -lah                      # список: скрытые, human-size, подробности
cd /var/log                  # переход
tree -L 2 /etc               # дерево (если установлен)
cp -a src dst                # копировать с атрибутами
mv old new                   # переименовать/переместить
rm -rf dir                   # удалить рекурсивно (опасно!)
mkdir -p a/b/c               # создать вложенные каталоги
find /var -type f -size +100M  # файлы >100MB
du -sh /* 2>/dev/null | sort -h  # размер каталогов корня
df -hT                       # свободное место и тип FS
stat file                    # inode, права, timestamps
ln -s /path/to/real link     # симлинк
```

**Пояснение SRE:** `du` vs `df` — если файл удалён, но процесс держит FD, `df` покажет занятое место, а в каталоге файла уже нет. Ищите через `lsof +L1` / `find /proc/*/fd -ls`.

### 2.2 Просмотр и текст

```bash
cat file                     # весь файл
less /var/log/syslog         # постранично
tail -f /var/log/app.log     # follow в реальном времени
tail -n 100 file             # последние 100 строк
head -n 20 file
grep -RIn "ERROR" /var/log   # рекурсивный поиск с номерами строк
grep -E "5[0-9]{2}" access.log  # regex
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
sed -n '10,20p' file         # строки 10–20
cut -d: -f1 /etc/passwd
wc -l file                   # число строк
jq '.status' response.json   # JSON (установите jq)
```

### 2.3 Процессы и ресурсы

```bash
ps auxf                      # процессы + дерево
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head
top                          # интерактивно
htop                         # удобнее (если есть)
pidstat -u 1                 # CPU по PID каждую секунду
pstree -p
kill -15 PID                 # SIGTERM (мягко)
kill -9 PID                  # SIGKILL (жёстко, только если нужно)
pkill -f "python app.py"     # по имени команды
nice -n 10 cmd               # понизить приоритет
renice -n 5 -p PID
```

```bash
free -h                      # RAM/swap
vmstat 1                     # procs, memory, io, cpu
iostat -xz 1                 # дисковая статистика (sysstat)
iotop                        # кто грузит диск
uptime                       # load average
nproc                        # число CPU
lscpu
```

**Интерпретация `vmstat`:**
- `r` — runnable queue
- `b` — blocked (часто I/O)
- `si/so` — swap in/out (плохо, если постоянно >0)
- `us/sy/id/wa/st` — user/system/idle/iowait/steal

### 2.4 Сеть на хосте

```bash
ip a                         # интерфейсы и адреса
ip r                         # таблица маршрутов
ip neigh                     # ARP cache
ss -tulpn                    # слушающие сокеты (замена netstat)
ss -tan state established
ping -c 4 8.8.8.8
traceroute example.com       # или mtr
dig example.com +short       # DNS
curl -vI https://example.com # HTTP заголовки
tcpdump -i any port 443 -nn  # захват пакетов
nmap -sV -p 22,80,443 host   # сканирование (только свои стенды!)
```

### 2.5 Пользователи, права, пакеты

```bash
id                           # ваш uid/gid/groups
whoami
sudo -l                      # ваши sudo-права
useradd -m -s /bin/bash alice
passwd alice
usermod -aG sudo alice
chmod 640 file               # rw-r-----
chown root:adm file
getfacl file; setfacl -m u:alice:r file

# Debian/Ubuntu
apt update && apt install -y htop curl jq sysstat
apt show package

# RHEL/Astra-подобные
dnf install -y htop curl jq sysstat   # или yum/apt в зависимости от дистрибутива
```

### 2.6 systemd и логи

```bash
systemctl status nginx
systemctl start|stop|restart|reload nginx
systemctl enable --now nginx          # автозапуск + старт
systemctl list-units --failed
systemctl cat nginx.service           # итоговый unit
journalctl -u nginx -f                # follow логов сервиса
journalctl --since "1 hour ago" -p err
journalctl -b -1                      # логи прошлой загрузки
timedatectl status
hostnamectl
```

Минимальный unit для своего сервиса:

```ini
[Unit]
Description=Demo API
After=network.target

[Service]
User=app
WorkingDirectory=/opt/demo
ExecStart=/opt/demo/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000
Restart=on-failure
RestartSec=3
EnvironmentFile=/etc/demo/env

[Install]
WantedBy=multi-user.target
```

### 2.7 Архивы, передача, SSH

```bash
tar -czf backup.tgz /etc/nginx
tar -xzf backup.tgz -C /tmp
rsync -aHAX --info=progress2 src/ dst/
scp file user@host:/path/
ssh user@host
ssh-keygen -t ed25519 -C "sre-lab"
ssh-copy-id user@host
ssh-keygen -t ed25519 -C "sre-lab"

Создаёт новую пару SSH-ключей алгоритма Ed25519.

private key — обычно ~/.ssh/id_ed25519 (никому не отдавать)
public key — ~/.ssh/id_ed25519.pub (можно копировать на серверы)
-C "sre-lab" — просто комментарий (метка), чтобы отличать ключи
После команды спросит passphrase (пароль на сам ключ) — можно задать или оставить пустым в lab.

ssh-copy-id user@host
Копирует ваш public key на сервер в:

~user/.ssh/authorized_keys

После этого можно входить:


ssh user@host
по ключу, без пароля пользователя (если на сервере разрешён PubkeyAuthentication).

По сути это удобная замена ручному: «добавь строку из .pub в authorized_keys и поправь права на .ssh».

```

### 2.8 Диски и LVM (обзор)

```bash
lsblk -f
fdisk -l
mount | column -t
# осторожно на проде:
# pvcreate /dev/sdb
# vgcreate vgdata /dev/sdb
# lvcreate -L 20G -n lvapp vgdata
# mkfs.xfs /dev/vgdata/lvapp
```

### 2.9 Bash для автоматизации

```bash
#!/usr/bin/env bash
set -euo pipefail
# -e exit on error, -u undefined var, -o pipefail

LOG=/var/log/lab-check.log
ts() { date -Is; }
echo "$(ts) start" | tee -a "$LOG"

if ! ping -c1 -W2 1.1.1.1 >/dev/null; then
  echo "$(ts) network FAIL" | tee -a "$LOG"
  exit 1
fi
```

Полезные конструкции: `|`, `&&`, `||`, `$()`, `$(( ))`, массивы, `trap`, `getopts`.

### 2.10 auditd — аудит действий в Linux

**auditd** — демон пользовательского пространства для Linux Audit Framework. Ядро генерирует события по правилам; auditd пишет их в лог (`/var/log/audit/audit.log`).  
Для SRE/AppSec: кто изменил критичный файл, кто получил root, какие syscall вокруг инцидента, соответствие политикам (PCI/ISO-ориентиры).

#### Архитектура

```
Приложение/админ → syscall → Linux Kernel Audit
                              ↓
                         audit rules (auditctl / audit.rules)
                              ↓
                           auditd → /var/log/audit/audit.log
                              ↓
              ausearch / aureport / SIEM (опционально)
```

Связанные пакеты: `auditd`, `audispd-plugins` (рассылка в syslog), утилиты `ausearch`, `aureport`, `auditctl`.

#### Установка и базовый запуск (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd
sudo systemctl status auditd

# правила сейчас
sudo auditctl -l
# статус подсистемы
sudo auditctl -s
```

На RHEL/Astra-подобных часто: `dnf install audit audit-libs` (имена пакетов уточняйте под дистрибутив).

#### Где лежат конфиги

| Путь | Назначение |
|------|------------|
| `/etc/audit/auditd.conf` | размер логов, ротация, `max_log_file`, действие при заполнении |
| `/etc/audit/rules.d/*.rules` | постоянные правила (рекомендуемый способ) |
| `/etc/audit/audit.rules` | итоговый файл после `augenrules` |
| `/var/log/audit/audit.log` | события |

Ключевые параметры `auditd.conf`:
- `max_log_file` / `num_logs` — ротация
- `max_log_file_action = rotate` (или `keep_logs`)
- `space_left_action` / `admin_space_left_action` — реакция на нехватку места (`email`, `suspend`, `halt` — для lab не ставьте `halt`)
- `dispatch` / plugins — пересылка

После правок rules:

```bash
sudo augenrules --load
# или
sudo systemctl restart auditd
sudo auditctl -l
```

#### Типы правил

1. **Control** — поведение аудита (`-e 1` enable, `-e 2` lock rules)
2. **File watches (`-w`)** — мониторинг файлов/каталогов
3. **Syscall rules (`-a` / `-A`)** — фильтр по syscall, uid, успех/ошибка

Примеры для lab-хоста SRE:

```bash
# Сохраните как /etc/audit/rules.d/sre-lab.rules  (затем augenrules --load)

## Удаление старых правил при загрузке (осторожно на проде)
-D

## Буфер и failure mode
-b 8192
-f 1

## Идентификация машины
-w /etc/hostname -p wa -k identity
-w /etc/hosts -p wa -k identity

## Auth / привилегии
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k scope
-w /etc/sudoers.d/ -p wa -k scope
-w /var/log/lastlog -p wa -k logins
-w /var/run/utmp -p wa -k session
-w /var/log/wtmp -p wa -k session

## SSH и сеть management
-w /etc/ssh/sshd_config -p wa -k sshd
-w /etc/ssh/sshd_config.d/ -p wa -k sshd

## Cron / планировщики (persistence)
-w /etc/crontab -p wa -k cron
-w /etc/cron.d/ -p wa -k cron
-w /var/spool/cron/ -p wa -k cron

## Systemd units (кто менял сервисы)
-w /etc/systemd/system/ -p wa -k systemd
-w /usr/lib/systemd/system/ -p wa -k systemd

## Docker socket (чувствительный объект на lab)
-w /var/run/docker.sock -p rwxa -k docker_sock

## Syscall: использование raw sockets / привилегированные модули (пример)
-a always,exit -F arch=b64 -S adjtimex,settimeofday -k time_change
-a always,exit -F arch=b64 -S sethostname,setdomainname -k system_locale

## Неизменяемость правил до reboot (включайте ПОСЛЕ отладки правил!)
# -e 2
```

Флаги `-p`: `r` read, `w` write, `x` execute, `a` attribute change.  
`-k` — ключ для удобного поиска в `ausearch -k ...`.

#### Поиск и отчёты

```bash
# Все события за сегодня по ключу
sudo ausearch -k sshd -ts today
sudo ausearch -k identity -i          # -i интерпретировать uid/syscall

# Кто менял конкретный файл
sudo ausearch -f /etc/ssh/sshd_config -i

# Неудачный логин / auth
sudo ausearch -m USER_LOGIN,USER_AUTH -ts recent -i

# Отчёты
sudo aureport --summary
sudo aureport --file --summary
sudo aureport --login --failed
sudo aureport --auth --summary

# Следить «вживую» (для lab)
sudo tail -f /var/log/audit/audit.log
```

Типичные типы сообщений: `SYSCALL`, `PATH`, `CWD`, `PROCTITLE`, `USER_CMD`, `USER_LOGIN`, `CONFIG_CHANGE`.

#### Связка с journald/syslog

```bash
# Часто audisp пересылает в syslog — смотрите
grep -i audit /var/log/syslog | tail
journalctl -u auditd -f
```

#### Производительность и осторожность

- Слишком широкие syscall-правила (`-a always,exit -S all`) → высокая нагрузка и шум
- Не аудируйте `/var/log/audit` самим собой рекурсивно без нужды
- На проде правила согласуют с ИБ; в lab начинайте с file watches
- После `-e 2` (lock) изменить правила можно только после reboot (и то с оговорками по политике)

#### Мини-сценарий проверки

```bash
# 1) загрузили правила с -k sshd
sudo touch /tmp/audit-test && sudo mv /tmp/audit-test /etc/ssh/sshd_config.bak-test 2>/dev/null || true
echo "# audit lab $(date -Is)" | sudo tee -a /etc/ssh/sshd_config >/dev/null
sudo ausearch -k sshd -ts recent -i | tail -n 40
# 2) откатите тестовую правку конфига!
```

---

## 3. Кейсы troubleshooting систем (практика SRE)

Методика общая: **Symptom → Scope → Hypothesis → Evidence → Fix → Prevent**.  
Не прыгайте сразу в «перезапустить сервис», пока не зафиксировали метрики/логи.

### Кейс A. Высокий load average, CPU при этом «свободный»

**Симптомы:** `uptime` load 20+, `top` показывает много idle, пользователи жалуются на «тормоза».  
**Гипотезы:** D-state (диск), сеть с uninterruptible wait, cgroup throttling, runaway IO.

```bash
uptime
vmstat 1 10          # колонка b (blocked), wa (iowait)
ps -eo pid,state,cmd | awk '$2 ~ /D/ {print}'
iostat -xz 1 5
sudo dmesg -T | tail -n 50
```

**Типичные причины:** медленный NFS, failing disk, mdraid rebuild, thrashing swap.  
**Fix-направление:** найти устройство/`pid` в D, проверить `iotop`, SMART, сеть до NFS.

### Кейс B. OOM Killer «偶然» убивает Java/Postgres

**Симптомы:** процесс исчез, в `dmesg` есть `Out of memory: Killed process`.  
**Доказательства:**

```bash
sudo dmesg -T | grep -i -E 'killed process|out of memory'
grep -i oom /var/log/syslog
free -h
ps aux --sort=-%mem | head
cat /proc/<pid>/status | egrep 'VmRSS|VmSize|Threads'
```

**Разбор:** container без memory limit vs host OOM; memory leak; завышенный heap.  
**Prevent:** лимиты cgroup/Docker, alerting по available memory, правильный sizing heap (`-Xmx` < limit).

### Кейс C. Диск «полный», но `du` не объясняет

**Симптомы:** `df -h` 100%, приложение пишет `No space left on device`.  
**Гипотезы:** удалённые открытые файлы; закончились inode; залипший лог.

```bash
df -h
df -i
sudo du -xh / --max-depth=2 2>/dev/null | sort -h | tail
sudo lsof +L1 | head
sudo find /proc/*/fd -ls 2>/dev/null | grep deleted | head
```

**Fix:** restart процесса, держащего deleted file; ротация логов; чистка journal: `journalctl --vacuum-size=500M`.

### Кейс D. Сервис «активен», но не принимает трафик

**Симптомы:** `systemctl status` green, `curl` timeout/connection refused.

```bash
systemctl status app
ss -tulpn | grep 8000
journalctl -u app -n 100 --no-pager
curl -v http://127.0.0.1:8000/health
ip -br a
sudo ufw status || sudo nft list ruleset | head
```

**Частые причины:** слушает только `127.0.0.1`; другой порт; proxy/firewall; healthcheck бьёт не туда; приложение зависло после старта (zombie workers).

### Кейс E. После ребута сервис не поднялся

```bash
systemctl list-units --failed
systemctl is-enabled app
systemctl cat app
journalctl -b -u app --no-pager
# зависимости
systemctl list-dependencies app
```

**Причины:** нет `enable`, `After=network-online` без `Wants`, отсутствие файла EnvironmentFile, порядок монтирования volume.

### Кейс F. «Медленный SSH / медленный sudo»

**Симптомы:** логин висит 10–30 сек.  
**Гипотезы:** DNS reverse lookup, `UseDNS yes`, недоступный ldap/nss, полный диск на `/var`, pam.

```bash
# на сервере
grep -E 'UseDNS|GSSAPI|AllowAgent' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/* 2>/dev/null
# клиент с таймингами
ssh -vvv user@host
# NSS/DNS
getent hosts $(hostname -f)
```

Часто помогает `UseDNS no` (осознанно) и починка резолвера.

### Кейс G. Clock skew ломает TLS/Kerberos/CI

```bash
timedatectl status
chronyc tracking 2>/dev/null || ntpq -p 2>/dev/null
date -Is
```

Расхождение часов → «certificate not yet valid», странные JWT `nbf`/`exp`.

### Кейс H. Исчерпаны file descriptors

```bash
ulimit -n
cat /proc/sys/fs/file-nr
ls /proc/<pid>/fd | wc -l
sudo lsof -p <pid> | awk '{print $5}' | sort | uniq -c | sort -rn | head
```

**Причины:** утечка сокетов/файлов в приложении, слишком низкий `LimitNOFILE` в systemd.

### Кейс I. Network: «пинг есть, HTTP нет» (хостовая сторона)

```bash
ping -c2 host
nc -vz host 443
ss -tulpn | grep 443
curl -vI https://host
openssl s_client -connect host:443 -servername host </dev/null | head
```

Связка с модулем сетей: дальше копаете TLS/HTTP (см. `02_Networks`).

### Кейс J. Подозрительные изменения конфигов (auditd)

```bash
sudo ausearch -k sshd -ts today -i
sudo ausearch -k scope -ts today -i     # sudoers
sudo aureport --file --summary
```

Сценарий IR: кто, когда, с какого `exe`/`uid` менял unit или SSH.

### Чеклист «15 минут на неизвестный хост»

1. `uptime; free -h; df -h; df -i`
2. `vmstat 1 5; ps aux --sort=-%cpu | head`
3. `systemctl --failed; journalctl -p err -n 50`
4. `ss -s; ss -tulpn | head`
5. `dmesg -T | tail -n 30`
6. Если ИБ-инцидент — `ausearch`/`aureport` по ключам

---

## 4. Лабораторные работы

### Lab 1.1 — Базовая ВМ и hardening

1. Создайте ВМ Ubuntu 24.04 (см. модуль 3).
2. Обновите систему, создайте пользователя с sudo.
3. Отключите password SSH (ключи), смените порт опционально.
4. ssh-keygen -t ed25519 -C "sre-lab" "Windows-host"
5. Настройте `ufw`: разрешите SSH/HTTP/HTTPS.
6. Включите `unattended-upgrades` или политику обновлений.
7. Задокументируйте шаги в `lab-journal.md`.

### Lab 1.2 — Диагностика «тормозов»

Сценарий: искусственно создайте нагрузку и найдите причину.

```bash
# CPU stress (установите stress-ng)
stress-ng --cpu 4 --timeout 60s
# Memory pressure
stress-ng --vm 2 --vm-bytes 1G --timeout 60s
# Disk
dd if=/dev/zero of=/tmp/big bs=1M count=2048 oflag=direct
```

Снимите: `uptime`, `vmstat`, `iostat`, `ps`, `journalctl`. Напишите отчёт: что видели и почему.

### Lab 1.3 — Свой systemd-сервис

1. Простое Python/Go HTTP hello.
2. Unit-файл, автозапуск, `Restart=on-failure`.
3. Ломаете бинарь → убеждаетесь, что restart работает.
4. Логи только через journald.

### Lab 1.4 — «Диск полный», но `du` не сходится

1. Запустите `python -c 'open("/var/tmp/leak","w").write("x"*10**8); import time; time.sleep(600)'`
2. Удалите файл, пока процесс жив.
3. Объясните `df` vs `du`, найдите FD через `/proc`.

### Lab 1.5 — Настройка auditd

1. Установите `auditd`, включите сервис.
2. Добавьте rules.d с watches на `passwd`/`shadow`/`sshd_config`/`sudoers` и ключами `-k`.
3. Спровоцируйте событие (правка `sshd_config` с откатом).
4. Найдите событие через `ausearch -k ... -i` и сделайте `aureport --file --summary`.
5. Напишите в journal: какие поля `SYSCALL`/`PATH`/`PROCTITLE` вы увидели и зачем они нужны.

### Lab 1.6 — Troubleshooting drill (3 кейса)

Выполните на lab-ВМ минимум три кейса из раздела 3 (A–J): воспроизведение → доказательства → фикс → постмортем на полстраницы.

---

## 5. Самопроверка

1. Чем load average отличается от CPU utilization?
2. Когда процесс в состоянии `D` и что делать?
3. Почему page cache — не «утечка памяти»?
4. Как найти, кто слушает порт 8080?
5. Чем `Restart=always` опасен при ошибке конфига?
6. Что такое capabilities и зачем отказывать от полного root?
7. Чем file watch (`-w`) отличается от syscall rule (`-a`) в auditd?
8. Как найти, кто менял `/etc/sudoers`, если включён audit?
9. Почему `df` может показывать 100% при «пустом» каталоге логов?

---

## 6. Чеклист завершения модуля

- [ ] Уверенно читаю `ps`, `top`, `vmstat`, `ss`, `journalctl`
- [ ] Есть ВМ с ключами SSH и базовым firewall
- [ ] Есть свой unit и скрипт health-check
- [ ] auditd установлен, rules загружены, `ausearch` освоен
- [ ] Разобраны ≥3 troubleshooting-кейса с отчётом
- [ ] Lab journal с ≥3 инцидентами/экспериментами
- [ ] Могу объяснить FHS и cgroups на уровне SRE
