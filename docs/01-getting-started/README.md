# 01. Старт и контейнеризация

Этот раздел покрывает подготовку рабочего окружения (`kubectl`, `kubeconfig`) и базовые примеры упаковки приложений в Docker перед запуском в Kubernetes.

---

## От исходного кода к поду в Kubernetes

```mermaid
flowchart LR
    Code["Исходный код"] -->|Dockerfile| Build["docker build"]
    Build --> Image["OCI / Docker Image"]
    Image -->|docker push| Reg["Container Registry"]
    Reg -->|imagePullPolicy| Pod["Pod в Kubernetes"]
```

---

## 1. Установка `kubectl`

**`kubectl`** — основная CLI-утилита для взаимодействия с API-сервером Kubernetes (`kube-apiserver`).  
Официальная инструкция: [Install Tools — Kubernetes](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/).

### Linux (amd64)

```shell
# Скачать актуальный стабильный релиз
curl -LO "https://dl.k8s.io/release/$(curl -LS https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Сделать файл исполняемым и перенести в PATH
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl

# Проверить версию клиента
kubectl version --client
```

### Быстрая проверка доступа к кластеру

```shell
# Показать текущий kubeconfig-контекст
kubectl config current-context

# Посмотреть все доступные контексты и переключиться на нужный
kubectl config get-contexts
kubectl config use-context <context-name>

# Если используете внешний файл kubeconfig.yaml
kubectl --kubeconfig /path/to/kubeconfig.yaml get nodes
```

> **Совет:** чтобы не писать `--kubeconfig` в каждой команде, задайте переменную окружения на текущую сессию терминала:
> ```shell
> export KUBECONFIG=/path/to/kubeconfig.yaml
> ```

---

## 2. Локальный тестовый кластер (на выбор)

Все YAML-примеры из этого репозитория универсальны. Для локальной практики подойдёт любой из вариантов:

| Инструмент | Особенность | Команда создания кластера |
| :--- | :--- | :--- |
| **kind** | Кластер внутри Docker-контейнеров, очень быстрый | `kind create cluster --name k8s-wiki` |
| **minikube** | Удобный старт, встроенные аддоны (`ingress`, `metrics-server`) | `minikube start` |
| **k3d** | Лёгкий кластер на базе k3s в Docker | `k3d cluster create k8s-wiki` |
| **Docker Desktop** | Включается одной галочкой в настройках Kubernetes | Включить в UI |

---

## 3. Примеры контейнеризации из репозитория

В папке [`examples/`](examples/) собраны два учебных примера сборки образов:

1. [`examples/simple-python-app/`](examples/simple-python-app/) — минимальный HTTP-сервер на Python (`ThreadingHTTPServer`), упакованный в контейнер с `Dockerfile`, `.dockerignore` и `docker-compose.yml` для локальной проверки:
   ```shell
   cd docs/01-getting-started/examples/simple-python-app
   docker compose up --build
   # Проверка: curl http://localhost:8080
   ```

2. [`examples/bomberman-docker/`](examples/bomberman-docker/) — сборка статического веб-приложения (DOS-игра в браузере через `js-dos` и `npx serve` на порту `8000`).  
   Готовый образ этого приложения используется в практическом примере деплоймента: [`docs/02-workloads/manifests/deployment-bomberman.yaml`](../02-workloads/manifests/deployment-bomberman.yaml).
