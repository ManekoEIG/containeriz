# Personal Assistant — Лабораторная работа №5 (Kubernetes)

Многосервисное FastAPI-приложение с базой данных PostgreSQL и кэшированием в Redis, развёрнутое в локальном кластере Kubernetes (`minikube`) с использованием декларативных манифестов.

## Структура проекта

```
assist-py/
├── app/
│   └── main.py                     # FastAPI-приложение (PostgreSQL + Redis + hostname пода)
├── k8s/
│   ├── app-configmap.yaml          # ConfigMap с открытыми настройками (APP_OWNER, REDIS_URL, CACHE_TTL)
│   ├── app-secret.example.yaml     # Шаблон Secret с паролями и ключами
│   ├── app-deployment.yaml         # Deployment приложения с readinessProbe и livenessProbe
│   ├── app-service.yaml            # Service (NodePort) для внешнего доступа к API
│   ├── app-ingress.yaml            # Ingress для маршрутизации по домену grekov.local
│   ├── postgres-pvc.yaml           # PersistentVolumeClaim (1Gi) для сохранности данных БД
│   ├── postgres-deployment.yaml    # Deployment PostgreSQL 15
│   ├── postgres-service.yaml       # Service (ClusterIP) для внутреннего доступа к БД
│   ├── redis-deployment.yaml       # Deployment Redis 7-alpine
│   └── redis-service.yaml          # Service (ClusterIP) для внутреннего доступа к кэшу
├── Dockerfile                      # Сборка контейнера приложения
├── requirements.txt                # Python-зависимости
├── .gitignore                      # Исключение реального k8s/app-secret.yaml из Git
└── README.md
```

## Развёртывание в Kubernetes (Minikube)

### 1. Запуск локального кластера и подготовка образов

Запустите кластер `minikube`, соберите Docker-образ приложения и загрузите его во внутренний реестр кластера:

```bash
minikube start --driver=docker --cpus=2 --memory=4096
docker build -t grekov-assistant:v5 .
minikube image load grekov-assistant:v5
```

*(Опционально, при медленном соединении с Docker Hub внутри кластера предварительно загрузите базовые образы БД и кэша):*

```bash
docker pull postgres:15 && minikube image load postgres:15
docker pull redis:7-alpine && minikube image load redis:7-alpine
```

### 2. Создание файла секретов

Скопируйте шаблон секретов и задайте реальные значения (файл `k8s/app-secret.yaml` добавлен в `.gitignore` и не попадает в репозиторий):

```bash
cp k8s/app-secret.example.yaml k8s/app-secret.yaml
```

Отредактируйте `k8s/app-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: grekov-app-secret
type: Opaque
stringData:
  APP_SECRET: "secret86grekov"
  POSTGRES_PASSWORD: "pgpass_86"
```

### 3. Включение Ingress и применение манифестов

```bash
minikube addons enable ingress
kubectl apply -f k8s/
```

Дождитесь перехода всех подов в статус `Running` (`1/1` в колонке `READY`):

```bash
kubectl get pods
```

### 4. Получение адреса приложения

Узнайте внешний IP и порт узла кластера для сервиса `NodePort`:

```bash
minikube service grekov-app --url
# Пример вывода: http://192.168.49.2:31289
```

## Эндпоинты

| Метод | URL | Описание | 
| ----- | ----- | ----- | 
| `GET` | `/` | Главная страница — приветствие, имя владельца и `hostname` пода Kubernetes | 
| `GET` | `/health` | Healthcheck — проверка соединения с PostgreSQL и Redis (используется в пробах K8s) | 
| `GET` | `/docs` | Swagger UI — интерактивная документация FastAPI | 
| `GET` | `/me` | Информация о владельце и префиксе секретного ключа | 
| `GET` | `/secret/{key}` | Проверка секретного ключа из `Secret` | 
| `GET` | `/weather/{city}` | Погода в городе (Open-Meteo API с кэшированием в Redis по схеме Cache-Aside) | 
| `GET` | `/cache/stats` | Статистика закэшированных городов в Redis и текущий `TTL` | 
| `POST` | `/notes` | Создать заметку в PostgreSQL (тело: `{"text": "..."}`) | 
| `GET` | `/notes` | Получить список всех заметок из PostgreSQL | 

### Примеры запросов

Подставьте актуальный адрес, который вернула команда `minikube service grekov-app --url` (например, `http://192.168.49.2:31289`):

```bash
URL=$(minikube service grekov-app --url)

# Главная (имя пода в hostname и APP_OWNER из ConfigMap)
curl -s $URL/ | python3 -m json.tool

# Проверка здоровья приложения, PostgreSQL и Redis
curl -s $URL/health | python3 -m json.tool

# Погода в Москве: 1-й запрос -> "source": "api", 2-й запрос -> "source": "cache"
curl -s $URL/weather/Moscow | python3 -m json.tool
curl -s $URL/weather/Moscow | python3 -m json.tool

# Создать заметку в PostgreSQL
curl -s -X POST $URL/notes \
  -H "Content-Type: application/json" \
  -d '{"text": "k8s test note"}' | python3 -m json.tool

# Получить все заметки из PostgreSQL
curl -s $URL/notes | python3 -m json.tool
```

## Конфигурация и секреты (ConfigMap и Secret)

| Переменная | Источник в K8s | Описание | Значение | 
| ----- | ----- | ----- | ----- | 
| `APP_OWNER` | `ConfigMap` (`grekov-app-config`) | Имя владельца приложения | `Иван Греков` | 
| `REDIS_URL` | `ConfigMap` (`grekov-app-config`) | Адрес внутреннего сервиса Redis | `redis://grekov-redis:6379/0` | 
| `CACHE_TTL` | `ConfigMap` (`grekov-app-config`) | Время жизни кэша погоды (в секундах) | `120` | 
| `APP_SECRET` | `Secret` (`grekov-app-secret`) | Секретный ключ приложения | `secret86grekov` | 
| `POSTGRES_PASSWORD` | `Secret` (`grekov-app-secret`) | Пароль пользователя БД `user_86` | `pgpass_86` | 
| `DATABASE_URL` | `Deployment` (env + Secret) | Строка подключения к PostgreSQL | `postgresql://user_86:$(POSTGRES_PASSWORD)@grekov-postgres:5432/assistant_86` | 

## API погоды — важно для пользователей из РФ

Эндпоинт `/weather/{city}` обращается к открытому API Open-Meteo (бесплатный, без ключа):

1. **Геокодинг** — `geocoding-api.open-meteo.com` — получает координаты города;
2. **Прогноз** — `api.open-meteo.com` — получает текущую погоду по координатам.

### Блокировки РКН

Домены `open-meteo.com` могут быть недоступны из российских сетей из-за блокировок РКН.

Если эндпоинт `/weather/{city}` возвращает ошибку таймаута — включите VPN на хост-машине, где запущен кластер `minikube`.

## Как проверить, что всё работает

1. **`kubectl get pods`** — все три пода (`grekov-app`, `grekov-postgres`, `grekov-redis`) находятся в статусе `Running` (`1/1`).
2. **`kubectl describe pod -l app=grekov-app`** — настроены пробы `Liveness` и `Readiness`, условие `Ready` имеет статус `True`.
3. **`curl -s $URL/`** — возвращает приветствие, `"owner": "Иван Греков"` и имя пода Kubernetes в поле `"hostname"`.
4. **`curl -s $URL/health`** — возвращает `"status": "healthy"`, `"database": "connected"` и `"redis": "connected"`.
5. **Двойной вызов `curl -s $URL/weather/Moscow`** — первый запрос возвращает `"source": "api"`, второй — `"source": "cache"`.
6. **`POST /notes` и `GET /notes`** — сохраняет и возвращает заметки с полем `"storage": "postgres"`, данные сохраняются при перезапуске пода БД благодаря `grekov-postgres-pvc`.
