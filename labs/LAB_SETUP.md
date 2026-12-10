# Лабораторная инфраструктура: полное поднятие

Этот документ — единая инструкция, как собрать стенд курса с нуля.

---

## 0. Целевая топология

```
Host machine
└── Hypervisor (VirtualBox | Proxmox | Hyper-V)
    ├── vm-linux-lab (Ubuntu 24.04, 4 vCPU, 8 GB RAM, 60 GB)
    │   └── Docker Engine + Compose
    │       ├── edge: HAProxy (основной) / Nginx|Traefik (сравнение)
    │       ├── demo-api × N
    │       ├── postgres (app)
    │       ├── redis
    │       ├── prometheus, grafana, loki, alertmanager
    │       ├── n8n + postgres(n8n)
    │       └── (optional) ollama
    ├── vm-lb-b (опционально) — второй HAProxy + Keepalived VIP lab
    └── vm-gitlab (опционально, 8 GB RAM) — self-hosted GitLab CE
```

Готовый учебный LB: `labs/haproxy/compose.haproxy.yml` (модуль `02b_LoadBalancing_HAProxy`).

IP-план пример (host-only `192.168.56.0/24`):

| Хост | IP |
|------|-----|
| vm-linux-lab | 192.168.56.10 |
| vm-lb-b (Keepalived lab) | 192.168.56.11 |
| VIP (floating) | 192.168.56.100 |
| vm-gitlab | 192.168.56.20 |
| gateway/host | 192.168.56.1 |

Port-forward (если NAT-only VirtualBox):

| Host port | Guest |
|-----------|-------|
| 2222 | 22 |
| 8080 | 80 |
| 3000 | 3000 (Grafana) |
| 5678 | 5678 (n8n) |
| 9090 | 9090 (Prometheus) |

---

## 1. Создание ВМ

Следуйте модулю `03_Virtualization`. Минимум после bootstrap:

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install ca-certificates curl git jq htop mtr-tiny tcpdump unzip make
```

---

## 2. Docker

Установите Docker CE + Compose plugin по официальной документации для Ubuntu, затем:

```bash
sudo usermod -aG docker $USER
# re-login
docker run --rm hello-world
docker compose version
```

---

## 3. Каркас репозитория стенда

Рекомендуемая структура на ВМ:

```text
~/sre-lab/
├── README.md
├── Makefile
├── apps/
│   └── demo-api/
├── deploy/
│   ├── compose.yml
│   ├── compose.observability.yml
│   ├── compose.n8n.yml
│   └── .env.example
├── observability/
│   ├── prometheus/
│   ├── alertmanager/
│   └── grafana/dashboards/
├── runbooks/
├── docs/
│   ├── architecture.md
│   ├── slo.md
│   └── threat-model.md
└── scripts/
    ├── bootstrap.sh
    └── smoke.sh
```

---

## 4. Порядок первого запуска

```bash
cd ~/sre-lab
cp deploy/.env.example deploy/.env
# отредактируйте секреты!

docker compose -f deploy/compose.yml -f deploy/compose.observability.yml up -d --build
./scripts/smoke.sh
```

`smoke.sh` минимум:

```bash
#!/usr/bin/env bash
set -euo pipefail
curl -fsS http://127.0.0.1/api/health >/dev/null
curl -fsS http://127.0.0.1:9090/-/ready >/dev/null
curl -fsS http://127.0.0.1:3000/api/health >/dev/null || true
echo "SMOKE OK"
```

Затем отдельно:

```bash
docker compose -f deploy/compose.n8n.yml up -d
```

---

## 5. GitLab CI доступ к стенду

Варианты:
1. **SSH deploy**: runner с ключом на `vm-linux-lab`, job делает `docker compose pull && up -d`
2. **Agent/webhook**: n8n принимает webhook из GitLab и обновляет стенд (только lab!)

Никогда не кладите prod-секреты в unprotected variables.

---

## 6. Бэкапы lab

Что бэкапить:
- named volumes: postgres app, n8n, grafana
- `~/sre-lab` git repo
- `.env` в password manager (не в git)

Пример backup volume:

```bash
docker run --rm -v deploy_pgdata:/data -v $(pwd)/backups:/bak alpine \
  tar czf /bak/pgdata-$(date +%F).tgz -C /data .
```

---

## 7. Типовые поломки и быстрые проверки

| Симптом | Проверка |
|---------|----------|
| Порт занят | `ss -tulpn \| grep :80` |
| DNS имени сервиса | `docker compose exec api getent hosts db` |
| Permission denied docker.sock | группа `docker`, re-login |
| Disk full | `df -h`, `docker system df` |
| Алерт молчит | routing Alertmanager, silence, labels |

---

## 8. Чеклист готовности lab

- [ ] SSH по ключу
- [ ] Docker работает без sudo
- [ ] compose стек up
- [ ] smoke green
- [ ] Grafana login + datasource Prometheus
- [ ] n8n UI доступен
- [ ] Git remote настроен
- [ ] Snapshot ВМ `lab-week0-baseline`
