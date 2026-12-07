# DaemonSet: агент на каждом узле

**DaemonSet** гарантирует, что на **каждом** (или на выбранных по меткам `nodeSelector`) узле кластера работает ровно **один экземпляр** пода.

- Добавили новый сервер в кластер — Kubernetes автоматически запустит на нём под из `DaemonSet`.
- Удалили узел — под исчезает вместе с ним.

```mermaid
flowchart TB
    DS["DaemonSet: node-log-agent"] --> N1
    DS --> N2
    DS --> N3

    subgraph N1["Worker Node 1"]
        P1["Pod: node-log-agent-abc11"]
    end
    subgraph N2["Worker Node 2"]
        P2["Pod: node-log-agent-def22"]
    end
    subgraph N3["Control Plane Node (с toleration)"]
        P3["Pod: node-log-agent-ghi33"]
    end
```

---

## Типичные сценарии использования

- **Сборщики логов:** Fluent Bit, Fluentd, Promtail (читают `/var/log/containers` с хоста).
- **Мониторинг узлов:** Prometheus Node Exporter, Datadog Agent.
- **Сетевые плагины (CNI) и драйверы хранения (CSI):** Cilium, Calico, Longhorn.

---

## Практический пример

Манифест [`manifests/daemonset-node-agent.yaml`](manifests/daemonset-node-agent.yaml) запускает демо-агент на каждом узле и через Downward API (`spec.nodeName`) выводит имя узла в логи.

```shell
# 1. Применить DaemonSet
kubectl apply -f docs/02-workloads/manifests/daemonset-node-agent.yaml

# 2. Сравнить количество узлов и количество подов DaemonSet
kubectl get nodes
kubectl get ds,pods -l app=node-log-agent -o wide

# 3. Посмотреть логи со всех подов DaemonSet сразу
kubectl logs -l app=node-log-agent

# 4. Очистка
kubectl delete -f docs/02-workloads/manifests/daemonset-node-agent.yaml
```
