# StatefulSet и Headless Service

**StatefulSet** предназначен для **stateful-приложений** (базы данных, брокеры сообщений, распределённые кэши), которым важны:
1. **Предсказуемые и неизменные сетевые имена** (`redis-0`, `redis-1`, `redis-2`).
2. **Строгий порядок запуска и удаления** (`0 -> 1 -> 2` при создании, `2 -> 1 -> 0` при удалении).
3. **Персональное постоянное хранилище (`PVC`)**, привязанное к конкретному индексу пода: если `redis-1` переедет на другой узел, к нему снова подключится именно его том `redis-data-redis-1`.

---

## Deployment vs StatefulSet

| Характеристика | Deployment | StatefulSet |
| :--- | :--- | :--- |
| Имена подов | Случайный хеш (`web-7d9f-abc12`) | Порядковый индекс (`redis-0`, `redis-1`) |
| Порядок запуска | Параллельно в любом порядке | Строго последовательно (по умолчанию) |
| Сетевая адресация | Общий `Service` (балансировка на любой под) | `Headless Service` (`clusterIP: None`) + DNS на каждый под |
| Диски (PVC) | Один общий или отсутствуют | Индивидуальный `PVC` через `volumeClaimTemplates` |

---

## Как работает DNS в StatefulSet

```mermaid
flowchart LR
    Client["Клиент внутри кластера"] -->|DNS запрос| HS["Headless Service: redis-headless (clusterIP: None)"]
    HS -->|redis-0.redis-headless| P0["Pod: redis-0"]
    HS -->|redis-1.redis-headless| P1["Pod: redis-1"]
    HS -->|redis-2.redis-headless| P2["Pod: redis-2"]

    P0 --- PVC0[("PVC: redis-data-redis-0")]
    P1 --- PVC1[("PVC: redis-data-redis-1")]
    P2 --- PVC2[("PVC: redis-data-redis-2")]
```

---

## Практический пример: кластер Redis из 3 реплик

Манифест: [`manifests/statefulset-redis.yaml`](manifests/statefulset-redis.yaml)

> **Примечание:** для создания `PVC` в кластере должен быть настроен `StorageClass` по умолчанию (`kubectl get storageclass`). В `kind`, `minikube` и `k3d` он есть из коробки.

```shell
# 1. Запустить Headless Service и StatefulSet
kubectl apply -f docs/02-workloads/manifests/statefulset-redis.yaml

# 2. Понаблюдать за последовательным созданием: сначала redis-0, затем redis-1, затем redis-2
kubectl get pods -l app=redis -w

# 3. Убедиться, что для каждого пода создался свой PVC
kubectl get pvc

# 4. Проверить DNS-имя конкретного пода из временного контейнера
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- \
  nslookup redis-0.redis-headless.default.svc.cluster.local

# 5. Проверка сохранения данных при пересоздании пода:
kubectl exec redis-0 -- redis-cli SET mykey "hello-statefulset"
kubectl delete pod redis-0
# Подождите, пока StatefulSet пересоздаст redis-0, и прочтите ключ:
kubectl exec redis-0 -- redis-cli GET mykey

# 6. Очистка (ВАЖНО: при удалении StatefulSet диски PVC сохраняются по соображениям безопасности!)
kubectl delete -f docs/02-workloads/manifests/statefulset-redis.yaml
kubectl delete pvc -l app=redis
```
