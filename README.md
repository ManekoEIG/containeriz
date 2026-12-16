

# 🎓 Personal Assistant — FastAPI + PostgreSQL + Redis в Kubernetes (k3s)

Многосервисное учебное приложение на FastAPI с хранением заметок в PostgreSQL, кэшированием погоды в Redis, автоматической сборкой Docker-образов через GitHub Actions (GHCR) и развёртыванием в двух-узловом кластере Kubernetes (`k3s`).

## 📁 Структура проекта

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                       # CI-пайплайн: проверка синтаксиса + сборка и публикация в GHCR
└── solutions/
    └── assist-py/
        ├── app/
        │   └── main.py                  # FastAPI-приложение
        ├── k8s/
        │   ├── app-configmap.yaml       # ConfigMap (APP_OWNER и параметры подключения)
        │   ├── app-secret.yaml.example  # Шаблон секретов (реальный app-secret.yaml не коммитится)
        │   ├── app-deployment.yaml      # Deployment приложения (4 реплики + topologySpreadConstraints)
        │   ├── app-service.yaml         # Service типа NodePort (порт 30086)
        │   ├── postgres-deployment.yaml # PostgreSQL + PVC (привязан к узлу role=db)
        │   ├── postgres-service.yaml    # ClusterIP-сервис PostgreSQL
        │   ├── redis-deployment.yaml    # Deployment Redis
        │   └── redis-service.yaml       # ClusterIP-сервис Redis
        ├── Dockerfile                   # Сборка образа приложения
        ├── requirements.txt             # Python-зависимости
        └── README.md
```

## 📡 Эндпоинты

| Метод | URL | Описание |
| --- | --- | --- |
| `GET` | `/` | Главная страница — приветствие, владелец (`APP_OWNER`) и имя пода (`hostname`) |
| `GET` | `/health` | Healthcheck — статус приложения |
| `GET` | `/docs` | Swagger UI — интерактивная документация FastAPI |
| `GET` | `/me` | Информация о владельце (из переменных окружения) |
| `GET` | `/secret/{key}` | Проверка секретного ключа `APP_SECRET` |
| `GET` | `/weather/{city}` | Текущая погода через Open-Meteo API с кэшированием в Redis (`api` -> `cache`) |
| `POST` | `/notes` | Сохранить заметку в PostgreSQL (тело: `{"text": "..."}`) |
| `GET` | `/notes` | Получить список всех заметок из PostgreSQL |

## 🔑 Переменные окружения

| Переменная | Описание | Источник в Kubernetes |
| --- | --- | --- |
| `APP_OWNER` | Имя владельца приложения (`grekov`) | `ConfigMap` (`app-configmap.yaml`) |
| `APP_SECRET` | Секретный ключ для `/secret/{key}` | `Secret` (`app-secret.yaml`, не хранится в Git) |
| `DATABASE_URL` / `POSTGRES_*` | Параметры подключения к БД `grekov86` | `ConfigMap` / `Secret` |
| `REDIS_URL` / `REDIS_HOST` | Адрес сервиса Redis | `ConfigMap` |

## 💻 Локальный запуск (без Docker и Kubernetes)

```bash
cd solutions/assist-py
pip install -r requirements.txt

export APP_OWNER=grekov
export APP_SECRET=<ваш_секретный_ключ>

uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

После запуска:
- Приложение: **http://localhost:8000**
- Swagger UI: **http://localhost:8000/docs**

---

## 🚀 CI/CD и кластер

### Схема узлов и их роли

Кластер `k3s` развёрнут на двух виртуальных машинах Ubuntu 24.04.5 LTS в общей локальной сети (режим **Bridged**):

```text
                       [ Внешние запросы :30086 ]
                         /                    \
                        v                      v
        +-------------------------------+    +-------------------------------+
        | grekov-master (10.97.0.42)    |    | grekov-worker (10.97.0.102)   |
        | Метка: role=db                |    | Метка: role=app               |
        | Роль: control-plane + worker  |    | Роль: k3s-agent (worker)      |
        |                               |    |                               |
        | - grekov-app (2 реплики)      |<-->| - grekov-app (2 реплики)      |
        | - grekov-postgres (PVC local) |    | - grekov-redis (кэш)          |
        +-------------------------------+    +-------------------------------+
                 Flannel VXLAN (UDP 8472) | API (TCP 6443) | kubelet (10250)
```

| Узел | INTERNAL-IP | Метка | Роль и размещаемые поды |
| --- | --- | --- | --- |
| `grekov-master` | `10.97.0.42` | `role=db` | `control-plane`, `grekov-postgres` (`nodeSelector: role=db`), 2 реплики `grekov-app` |
| `grekov-worker` | `10.97.0.102` | `role=app` | `k3s-agent`, `grekov-redis`, 2 реплики `grekov-app` |

- **Равномерное распределение подов:** 4 реплики `grekov-app` распределяются по 2 на каждый узел с помощью `topologySpreadConstraints` (`maxSkew: 1`, `topologyKey: kubernetes.io/hostname`, `whenUnsatisfiable: DoNotSchedule`).
- **База данных:** `grekov-postgres` закреплён за `grekov-master` через `nodeSelector: {role: db}`, так как storage-класс `local-path` хранит данные локально на диске узла.
- **Внешний доступ:** сервис `grekov-app` опубликован через `NodePort 30086` на обоих узлах.

### CI-пайплайн (GitHub Actions)

Workflow `.github/workflows/ci.yml` запускается при `push` в ветки `main` и `lab-6`, а также вручную (`workflow_dispatch`):

1. **`test`** — устанавливает зависимости Python 3.11 и выполняет проверку синтаксиса (`python -m compileall app`).
2. **`build-and-push`** (`needs: test`) — собирает мультиархитектурный образ (`linux/amd64,linux/arm64`) и публикует его в GHCR (`ghcr.io/manekoeig/containeriz`) с тегами `sha-<short_sha>` и `latest`.

### Первичное развёртывание в кластере

1. Создать локальный файл секретов на основе шаблона (в Git не добавляется):
   ```bash
   cd solutions/assist-py
   cp k8s/app-secret.yaml.example k8s/app-secret.yaml
   # заполнить учебные значения секретов в k8s/app-secret.yaml
   ```
2. Применить манифесты и проверить состояние подов:
   ```bash
   kubectl apply -f k8s/
   kubectl get pods -o wide
   ```

### Как выкатить новую версию (Rolling Update)

1. Внести изменения в код приложения, сделать коммит и отправить в ветку `lab-6`:
   ```bash
   git add solutions/assist-py/app/main.py
   git commit -m "lab6: update app greeting"
   git push origin lab-6
   ```
2. Дождаться успешного завершения workflow в GitHub Actions и скопировать новый короткий SHA-тег (`sha-<новый_sha>`).
3. Обновить образ в кластере без простоя и проследить за выкаткой:
   ```bash
   kubectl set image deployment/grekov-app app=ghcr.io/manekoeig/containeriz:sha-<новый_sha>
   kubectl rollout status deployment/grekov-app
   curl -s http://10.97.0.42:30086/
   ```
   *(Для синхронизации Git и кластера обновите тег образа в `k8s/app-deployment.yaml` и выполните `kubectl apply -f k8s/`.)*

### Как откатить версию (Rollback)

Просмотреть историю ревизий и вернуть предыдущую рабочую версию:

```bash
kubectl rollout history deployment/grekov-app
kubectl rollout undo deployment/grekov-app
kubectl rollout status deployment/grekov-app
curl -s http://10.97.0.42:30086/
```

Для отката на конкретную ревизию:

```bash
kubectl rollout undo deployment/grekov-app --to-revision=<номер_ревизии>
```

---

## ✅ Проверка работы кластера

```bash
# Доступ через оба узла и проверка APP_OWNER
curl -s http://10.97.0.42:30086/
curl -s http://10.97.0.102:30086/
curl -s http://10.97.0.42:30086/health

# Балансировка между 4 подами (разные hostname)
for i in $(seq 1 10); do
  curl -s http://10.97.0.102:30086/ | python3 -c "import sys,json; print(json.load(sys.stdin).get('hostname'))"
done

# Проверка кэша Redis (1-й запрос: "source":"api", 2-й запрос через другой узел: "source":"cache")
curl -s http://10.97.0.42:30086/weather/Moscow
curl -s http://10.97.0.102:30086/weather/Moscow

# Проверка PostgreSQL через разные узлы
curl -s -X POST http://10.97.0.42:30086/notes \
  -H "Content-Type: application/json" \
  -d '{"text": "ЛР6: кластер из двух узлов"}'
curl -s http://10.97.0.102:30086/notes
```

## 🌤 Примечание про API погоды (Open-Meteo)

Эндпоинт `/weather/{city}` обращается к открытому API **[Open-Meteo](https://open-meteo.com/)** (`geocoding-api.open-meteo.com` и `api.open-meteo.com`). Если запросы завершаются по таймауту из-за сетевых ограничений в РФ, используйте VPN на хосте с кластером.
