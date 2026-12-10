# Шпаргалка Linux-команд для SRE

Краткий справочник. Подробные пояснения — в модуле `01_Linux`.

## Система и ресурсы

```bash
uptime                       # load average
free -h                      # RAM/swap
vmstat 1                     # обзор CPU/mem/io
iostat -xz 1                 # диск
pidstat -u 1                 # CPU по процессам
df -hT                       # файловые системы
du -sh * | sort -h           # размеры
lsblk -f                     # блочные устройства
nproc && lscpu               # CPU
```

## Процессы

```bash
ps auxf
ps -eo pid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head
top / htop
kill -15 PID ; kill -9 PID
pkill -f pattern
lsof -i :8080
lsof +L1                     # удалённые, но открытые файлы
```

## systemd / логи

```bash
systemctl status name
systemctl restart name
systemctl enable --now name
systemctl list-units --failed
journalctl -u name -f
journalctl --since "1 hour ago" -p err
```

## Сеть

```bash
ip -br a
ip r
ss -tulpn
ss -s
ping -c 4 host
mtr -rwzc 50 host
dig host +short
curl -w "%{time_total}\n" -o /dev/null -s URL
tcpdump -i any -nn port 443
```

## Текст и поиск

```bash
tail -f file
grep -RIn pattern dir
awk '{print $1}' file | sort | uniq -c | sort -rn | head
jq . file.json
```

## Права и пользователи

```bash
id
chmod 640 file
chown user:group file
sudo -l
ssh-keygen -t ed25519
```

## Архивы и копирование

```bash
tar -czf a.tgz dir
rsync -aHAX --info=progress2 src/ dst/
scp -P 2222 file user@host:/path/
```

## auditd

```bash
sudo systemctl status auditd
sudo auditctl -s
sudo auditctl -l
sudo augenrules --load
sudo ausearch -k sshd -ts today -i
sudo ausearch -f /etc/passwd -i
sudo aureport --summary
sudo aureport --login --failed
sudo tail -f /var/log/audit/audit.log
```

## Docker (часто рядом)

```bash
docker ps -a
docker logs -f name
docker exec -it name sh
docker stats
docker compose up -d --build
docker compose logs -f
docker compose ps
docker system df
```

## Диагностический мини-скрипт

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "=== $(date -Is) ==="
uptime
free -h
df -h /
ss -tulpn | head
systemctl --failed || true
```
