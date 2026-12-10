# Модуль 4. Docker и Docker Compose

**Недели:** 6–8  
**Цель:** понимать internals контейнеров и поднимать многосервисные стенды через Compose.

---

## 1. Теория

### 1.1 Контейнер ≠ лёгкая ВМ

Контейнер — изолированный процесс (набор namespaces + cgroups + union FS), разделяющий ядро хоста.

| Механизм | Что изолирует |
|----------|---------------|
| pid ns | дерево процессов |
| net ns | сетевой стек, интерфейсы |
| mnt ns | точки монтирования |
| uts ns | hostname |
| ipc ns | System V IPC / POSIX queues |
| user ns | отображение UID (root в контейнере ≠ root на хосте) |
| cgroups | лимиты CPU/RAM/IO/pids |

### 1.2 Образы и слои

- Image = immutable слои (Union FS: overlay2)
- Container = image + тонкий writable layer
- Content-addressable слои → кэш сборки
- **Multi-stage build** — отделение build-зависимостей от runtime

### 1.3 Dockerfile best practices (SRE/AppSec)

- Минимальный base (`distroless`, `alpine`, `slim`) — осознанно
- Non-root USER
- Pin versions (`python:3.12.7-slim`, не `:latest` в prod)
- `.dockerignore`
- HEALTHCHECK или healthcheck в Compose
- Не класть секреты в слои (`ENV PASS=...` попадёт в history)

### 1.4 Сеть Docker

- `bridge` (default): NAT + docker0
- `host`: сеть хоста (макс. скорость, мин. изоляция)
- `none`
- User-defined bridge: DNS по имени сервиса
- `overlay` — Swarm/k8s territory

Publish ports: `-p 8080:80` = DNAT на docker-proxy/iptables.

### 1.5 Volumes и данные

| Тип | Назначение |
|-----|------------|
| named volume | персистентность БД |
| bind mount | код/конфиги с хоста (dev) |
| tmpfs | секреты/временное в RAM |

Backup volume ≠ backup контейнера. Данные живут отдельно.

### 1.6 Docker Compose

Декларативный multi-container runtime:
- services, networks, volumes, configs/secrets
- depends_on + healthcheck (ожидание готовности)
- profiles, override files (`compose.override.yml`)
- restart policies

Compose — основной способ lab-стендов в этом курсе.

---

## 2. Установка Docker в lab-ВМ

```bash
# Ubuntu пример (официальный удобный скрипт или docs.docker.com)
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
# далее по актуальной инструкции Docker CE для вашего дистрибутива

sudo usermod -aG docker $USER
# перелогиньтесь
docker version
docker compose version
```

---

## 3. Команды Docker с пояснениями

```bash
# Образы
docker pull nginx:1.27
docker images
docker image history nginx:1.27
docker rmi nginx:1.27

# Контейнеры
docker run -d --name web -p 8080:80 nginx:1.27
docker ps -a
docker logs -f web
docker exec -it web sh
docker stop web && docker rm web
docker inspect web | jq '.[0].NetworkSettings'

# Ресурсы
docker stats
docker update --memory=512m --cpus=1.0 web

# Очистка (осторожно)
docker system df
docker system prune -af --volumes   # удалит неиспользуемое!
```

Сборка:

```bash
docker build -t demo-api:0.1.0 .
docker build --build-arg VERSION=0.1.0 -t demo-api:0.1.0 .
```

---

## 4. Пример Dockerfile (API)

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
RUN useradd -r -u 10001 appuser

FROM base AS deps
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM base AS runtime
COPY --from=deps /usr/local/lib/python3.12 /usr/local/lib/python3.12
COPY --from=deps /usr/local/bin /usr/local/bin
COPY app ./app
USER appuser
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 5. Docker Compose: полный учебный стек

Файл `labs/compose/docker-compose.yml` (создайте у себя):

```yaml
services:
  proxy:
    image: traefik:v3.1
    command:
      - --providers.docker=true
      - --entrypoints.web.address=:80
    ports:
      - "80:80"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: [edge]

  api:
    build: ./demo-api
    environment:
      DATABASE_URL: postgres://app:app@db:5432/app
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    labels:
      - traefik.http.routers.api.rule=PathPrefix(`/api`)
    networks: [edge, backend]
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"]
      interval: 10s
      timeout: 3s
      retries: 5

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    networks: [backend]

networks:
  edge:
  backend:
    internal: true

volumes:
  pgdata:
```

Команды Compose:

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f api
docker compose exec api sh
docker compose down           # остановить и удалить контейнеры
docker compose down -v        # + удалить volumes (данные!)
```

---

## 6. Лабораторные работы

### Lab 4.1 — From scratch container mental model

```bash
docker run --rm -it --pid=host alpine ps aux   # сравните с без --pid=host
docker run --rm -it alpine sh -c "hostname; ip a; ps aux"
```

Объясните разницу namespaces.

### Lab 4.2 — Multi-stage image

Соберите API image двумя стадиями, сравните размер с одностадийным.

### Lab 4.3 — Compose стек

Поднимите proxy+api+db+redis. Проверьте:
- healthchecks зелёные
- backend network internal (из proxy нельзя лезть напрямую в db с хоста без publish)
- данные переживают `down`/`up`, но не `down -v`

### Lab 4.4 — Отказ и restart

1. `kill -9` процесс postgres внутри контейнера
2. Проверьте restart policy
3. Сломайте `DATABASE_URL` → посмотрите поведение api и алерты (позже в observability)

### Lab 4.5 — Лимиты cgroup

Задайте `mem_limit`/`cpus` и проверьте `docker stats` под нагрузкой.

---

## 7. Самопроверка

1. Почему контейнер разделяет ядро с хостом — риск для безопасности?
2. Чем named volume лучше bind mount для Postgres?
3. Что даёт user-defined bridge DNS?
4. Зачем `internal: true` у backend network?
5. Почему `:latest` опасен в production pipelines?

---

## 8. Чеклист

- [ ] Docker + Compose установлены в lab-ВМ
- [ ] Понимаю namespaces/cgroups на практике
- [ ] Есть свой Dockerfile + compose-стек
- [ ] Умею читать `docker inspect` / logs / events
- [ ] Документирован порядок backup volumes
