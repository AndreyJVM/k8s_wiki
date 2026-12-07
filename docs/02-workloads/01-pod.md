# Pod: минимальная единица Kubernetes

**Pod** — это обёртка над одним или несколькими тесно связанными контейнерами. Контейнеры внутри одного пода:
- всегда запускаются на **одном и том же узле**;
- делят общий **сетевой стек** (общий IP-адрес и общение друг с другом по `localhost`);
- могут монтировать общие **тома (`volumes`)** для обмена файлами.

> **Важно:** В реальных проектах поды почти никогда не создают напрямую — при падении узла одиночный `Pod` исчезнет навсегда. Для продакшена используют контроллеры ([`Deployment`](02-replicaset-and-deployment.md), [`StatefulSet`](03-statefulset.md), [`DaemonSet`](04-daemonset.md)).

---

## Жизненный цикл Pod

```mermaid
stateDiagram-v2
    [*] --> Pending: Манифест принят API-сервером
    Pending --> Running: Образ скачан, контейнеры запущены
    Running --> Succeeded: Все контейнеры завершились с кодом 0 (Job)
    Running --> Failed: Ошибка запуска или код возврата != 0
    Pending --> Unknown: Потеряна связь с kubelet на узле
```

Ключевые фазы (`kubectl get pods`):
- **`Pending`** — планировщик ищет узел или скачивает образ.
- **`Running`** — хотя бы один контейнер работает.
- **`Succeeded`** — штатное завершение (типично для `Job`).
- **`Failed`** — аварийное завершение.
- **`CrashLoopBackOff`** *(статус контейнера)* — контейнер падает сразу после старта, и `kubelet` перезапускает его с экспоненциальной задержкой.

---

## Пример 1: Простой Pod

Манифест: [`manifests/pod-simple.yaml`](manifests/pod-simple.yaml)

```shell
# Создать Pod
kubectl apply -f docs/02-workloads/manifests/pod-simple.yaml

# Проверить статус и IP-адрес
kubectl get pod nginx-pod -o wide

# Посмотреть подробную информацию и события (если Pod завис в Pending)
kubectl describe pod nginx-pod

# Пробросить порт на локальную машину и проверить в браузере/curl
kubectl port-forward pod/nginx-pod 8080:80
# В другом терминале: curl http://localhost:8080

# Удалить Pod
kubectl delete -f docs/02-workloads/manifests/pod-simple.yaml
```

---

## Пример 2: Multi-container Pod (Init + Sidecar)

Иногда основному приложению нужно:
1. Выполнить подготовку **до старта** (скачать конфиг, дождаться БД) — это делает `initContainers`.
2. Иметь **вспомогательный контейнер рядом** (сборщик логов, прокси, обновитель данных) — это паттерн **Sidecar**.

```mermaid
flowchart LR
    subgraph Pod["Pod: multi-container-pod"]
        Init["initContainer: init-content (выполняется 1 раз до старта)"]
        Vol[("emptyDir: shared-html")]
        Web["Container: web-server (nginx :80)"]
        Side["Container: sidecar-updater (обновляет status.html)"]

        Init -->|пишет index.html| Vol
        Side -->|дописывает status.html| Vol
        Vol -->|читает /usr/share/nginx/html| Web
    end
```

Манифест: [`manifests/pod-init-and-sidecar.yaml`](manifests/pod-init-and-sidecar.yaml)

```shell
# Запустить Pod
kubectl apply -f docs/02-workloads/manifests/pod-init-and-sidecar.yaml

# Посмотреть логи конкретного контейнера (-c)
kubectl logs multi-container-pod -c init-content
kubectl logs multi-container-pod -c web-server

# Зайти в интерактивную оболочку контейнера web-server
kubectl exec -it multi-container-pod -c web-server -- ls -la /usr/share/nginx/html

# Пробросить порт и проверить страницы, созданные init и sidecar контейнерами
kubectl port-forward pod/multi-container-pod 8080:80
# curl http://localhost:8080/
# curl http://localhost:8080/status.html

# Очистка
kubectl delete -f docs/02-workloads/manifests/pod-init-and-sidecar.yaml
```
