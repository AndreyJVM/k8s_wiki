# ReplicaSet, Deployment и Service

## Зачем нужны ReplicaSet и Deployment

- **ReplicaSet** гарантирует, что в кластере всегда работает заданное количество копий пода (`replicas`). Если один под упадёт или его удалить вручную, ReplicaSet сразу создаст новый.
- **Deployment** — это контроллер уровнем выше. Он управляет ReplicaSet'ами, позволяя **безопасно обновлять приложение** без простоя, хранить историю версий и откатываться назад одной командой.
- **Service** — постоянный внутренний IP и DNS-имя, которые распределяют трафик по подам, выбранным через `selector`.

```mermaid
flowchart LR
    Client["Клиент"] --> SVC["Service: web-nginx-svc (:8080)"]
    SVC -->|selector: app=web-nginx| P1["Pod 1 (:80)"]
    SVC -->|selector: app=web-nginx| P2["Pod 2 (:80)"]
    SVC -->|selector: app=web-nginx| P3["Pod 3 (:80)"]

    DEP["Deployment: web-nginx"] -->|управляет| RS["ReplicaSet: web-nginx-xxxx"]
    RS -->|поддерживает 3 реплики| P1
    RS -->|поддерживает 3 реплики| P2
    RS -->|поддерживает 3 реплики| P3
```

---

## 1. Практика с ReplicaSet

Манифест: [`manifests/replicaset.yaml`](manifests/replicaset.yaml)

```shell
# Создать ReplicaSet на 3 пода
kubectl apply -f docs/02-workloads/manifests/replicaset.yaml
kubectl get rs,pods -l app=frontend

# Проверка самовосстановления: удалите любой под и сразу посмотрите список
kubectl delete pod <имя-любого-пода>
kubectl get pods -l app=frontend
# ReplicaSet мгновенно создаст новый под взамен удалённого!

# Очистка
kubectl delete -f docs/02-workloads/manifests/replicaset.yaml
```

> **Почему в проде не используют голый ReplicaSet?** Если поменять образ в `spec.template`, `ReplicaSet` не обновит уже работающие поды — обновятся только новые. А `Deployment` автоматически создаст новый `ReplicaSet` и плавно перенесёт нагрузку.

---

## 2. Практика с Deployment (масштабирование и откат)

Манифест: [`manifests/deployment-nginx.yaml`](manifests/deployment-nginx.yaml)

```shell
# 1. Развернуть Deployment + Service
kubectl apply -f docs/02-workloads/manifests/deployment-nginx.yaml
kubectl get deploy,rs,pods,svc

# 2. Временно масштабировать до 5 реплик
kubectl scale deployment/web-nginx --replicas=5
kubectl get pods -l app=web-nginx

# 3. Обновить версию образа (будет создан новый ReplicaSet)
kubectl set image deployment/web-nginx nginx=nginx:1.27.3-alpine
kubectl rollout status deployment/web-nginx

# 4. Посмотреть историю ревизий и откатиться на предыдущую версию
kubectl rollout history deployment/web-nginx
kubectl rollout undo deployment/web-nginx

# 5. Очистка
kubectl delete -f docs/02-workloads/manifests/deployment-nginx.yaml
```

---

## 3. Практика: веб-приложение `bomberman` (Service + Deployment)

Манифест [`manifests/deployment-bomberman.yaml`](manifests/deployment-bomberman.yaml) демонстрирует классическую связку `Service (ClusterIP)` + `Deployment` с заданными `requests` и `limits` по CPU/RAM:

- `requests` — минимум ресурсов, который планировщик гарантирует при поиске узла для пода.
- `limits` — верхний порог (при превышении RAM контейнер упадёт с `OOMKilled`, при превышении CPU — будет искусственно замедлен, *throttling*).

```shell
# Применить манифест
kubectl apply -f docs/02-workloads/manifests/deployment-bomberman.yaml

# Проверить статус подов и сервиса
kubectl get pods,svc -l app=bomberman

# Пробросить порт сервиса bomberman (8000 -> localhost:8000)
kubectl port-forward service/bomberman 8000:8000
```

После запуска `port-forward` откройте в браузере `http://localhost:8000`.

```shell
# Посмотреть логи
kubectl logs -l app=bomberman

# Удалить после проверки
kubectl delete -f docs/02-workloads/manifests/deployment-bomberman.yaml
```
