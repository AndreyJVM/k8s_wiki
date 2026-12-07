# Kubernetes Wiki (k8s_wiki)

Личная практическая база знаний по работе с Kubernetes: понятные объяснения, визуальные схемы (Mermaid), готовые YAML-манифесты и команды `kubectl` для проверки в любом кластере (`kind`, `minikube`, `k3d`, Docker Desktop или удалённый кластер).

---

## Архитектура Kubernetes на одной схеме

```mermaid
flowchart LR
    User["kubectl / CI-CD"] -->|HTTPS REST API| API["kube-apiserver"]

    subgraph ControlPlane["Control Plane (управляющий слой)"]
        API --> ETCD[("etcd (состояние кластера)")]
        SCH["kube-scheduler (выбор узла)"] --> API
        CM["kube-controller-manager (контроллеры)"] --> API
    end

    subgraph Node1["Worker Node 1"]
        K1["kubelet"] --> RT1["Container Runtime"]
        KP1["kube-proxy"]
        RT1 --> P1["Pod A"]
        RT1 --> P2["Pod B"]
    end

    subgraph Node2["Worker Node 2"]
        K2["kubelet"] --> RT2["Container Runtime"]
        KP2["kube-proxy"]
        RT2 --> P3["Pod C"]
    end

    API <--> K1
    API <--> K2
    API <--> KP1
    API <--> KP2
```

- **Control Plane** принимает манифесты, хранит желаемое состояние кластера в `etcd`, назначает поды на узлы (`kube-scheduler`) и следит, чтобы фактическое состояние совпадало с желаемым (`kube-controller-manager`).
- **Worker Nodes** запускают контейнеры через `kubelet` и container runtime (`containerd`), а `kube-proxy` обеспечивает сетевую маршрутизацию для `Service`.

---

## Навигация по разделам

| № | Раздел | Что внутри |
| :-: | :--- | :--- |
| 01 | [Старт и контейнеризация](docs/01-getting-started/README.md) | Установка `kubectl`, `kubeconfig`, упаковка приложений в Docker и переход к K8s |
| 02 | [Рабочие нагрузки (Workloads)](docs/02-workloads/README.md) | Подробный разбор с примерами: `Pod`, `ReplicaSet`, `Deployment`, `StatefulSet`, `DaemonSet`, `Job` и `CronJob` |
| 03 | [Пробы и стратегии обновлений](docs/03-probes-and-updates/README.md) | `startupProbe`, `readinessProbe`, `livenessProbe`, а также `RollingUpdate`, `Recreate` и `Blue-Green` |
| 04 | [Шпаргалка по kubectl](docs/04-kubectl-cheatsheet/README.md) | Частые команды на каждый день: просмотр, отладка, `logs`, `exec`, `port-forward`, `rollout` |

---

## Базовые понятия

- **Контейнеризация** — упаковка приложения вместе со всеми зависимостями (библиотеками, конфигами, бинарниками) в единый образ, который одинаково запускается локально и на сервере.
- **Манифест (YAML)** — декларативное описание *желаемого состояния* объектов Kubernetes (подов, сервисов, деплойментов). Вы описываете «что должно работать», а кластер сам решает «как к этому прийти и как это поддерживать».
- **Контроллер** (`Deployment`, `StatefulSet`, `DaemonSet`, `Job`) — цикл управления, который следит за жизненным циклом подов: создаёт, масштабирует, обновляет, откатывает и перезапускает их при сбоях.
- **Service** — стабильная сетевая точка входа (IP и DNS-имя) поверх группы подов, найденных по меткам (`selector`). Поды эфемерны и меняют IP при пересоздании, а `Service` остаётся постоянным.

---

## Как запускать примеры из репозитория

Все манифесты универсальны и работают в любом кластере:

```shell
# 1. Проверить подключение к кластеру
kubectl cluster-info
kubectl get nodes

# 2. Применить манифест (в отдельном тестовом namespace или default)
kubectl apply -f docs/02-workloads/manifests/deployment-nginx.yaml

# 3. Посмотреть созданные ресурсы
kubectl get all

# 4. Удалить ресурсы после экспериментов
kubectl delete -f docs/02-workloads/manifests/deployment-nginx.yaml
```

> Если у вас отдельный файл конфигурации кластера, передавайте `--kubeconfig <путь/к/kubeconfig.yaml>` или задайте переменную окружения:
> ```shell
> export KUBECONFIG=~/path/to/kubeconfig.yaml
> ```