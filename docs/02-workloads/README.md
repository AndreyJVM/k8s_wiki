# 02. Рабочие нагрузки (Workloads)

Рабочие нагрузки в Kubernetes определяют, **как именно запускаются и поддерживаются ваши контейнеры**: от одиночного пода до распределённых баз данных, системных агентов и фоновых задач по расписанию.

---

## Как связаны контроллеры и поды

```mermaid
flowchart TD
    D["Deployment (stateless-сервисы)"] --> RS["ReplicaSet (количество реплик)"]
    RS --> P1["Pod (случайный суффикс)"]
    RS --> P2["Pod (случайный суффикс)"]

    STS["StatefulSet (stateful-сервисы и БД)"] --> SP0["Pod app-0 + PVC-0"]
    STS --> SP1["Pod app-1 + PVC-1"]

    DS["DaemonSet (агент на каждый узел)"] --> DP1["Pod на Node 1"]
    DS --> DP2["Pod на Node 2"]

    CJ["CronJob (по расписанию)"] --> J["Job (разовая задача)"]
    J --> JP["Pod (до завершения)"]
```

---

## Сравнительная таблица

| Ресурс | Главная задача | Имена подов | Хранилище | Типичный сценарий |
| :--- | :--- | :--- | :--- | :--- |
| [**Pod**](01-pod.md) | Минимальная единица запуска (1+ контейнер) | Задаётся вручную | Временное или общий `Volume` | Отладка, ручной запуск (в проде не создают напрямую) |
| [**ReplicaSet**](02-replicaset-and-deployment.md) | Поддерживает N одинаковых подов | `<name>-xxxxx` | Общее / stateless | Работает «под капотом» у `Deployment` |
| [**Deployment**](02-replicaset-and-deployment.md) | Управление версиями, обновления и откат | `<name>-yyyyy-xxxxx` | Stateless | Веб-приложения, REST/gRPC API, микросервисы |
| [**StatefulSet**](03-statefulset.md) | Стабильные имена, порядок и персональные диски | `<name>-0`, `<name>-1` | Свой `PVC` на каждый под | PostgreSQL, Redis, Kafka, ZooKeeper |
| [**DaemonSet**](04-daemonset.md) | Ровно 1 под на каждом узле кластера | `<name>-xxxxx` | Локальный `hostPath` или агент | Fluent Bit, Prometheus Node Exporter, CNI |
| [**Job / CronJob**](05-job-and-cronjob.md) | Запуск задачи до успешного завершения / по крону | `<job>-xxxxx` | Обычно не требуется | Миграции БД, бэкапы, отчёты, очистка |

---

## Содержание раздела

1. [Pod: жизненный цикл, init- и sidecar-контейнеры](01-pod.md)
2. [ReplicaSet, Deployment и Service](02-replicaset-and-deployment.md)
3. [StatefulSet и Headless Service](03-statefulset.md)
4. [DaemonSet: системные агенты на узлах](04-daemonset.md)
5. [Job и CronJob: разовые и периодические задачи](05-job-and-cronjob.md)
