# 03. Пробы здоровья и стратегии обновлений

## Часть 1. Пробы здоровья (Probes)

Kubernetes по умолчанию знает только одно: запущен ли главный процесс (PID 1) внутри контейнера. Но приложение может «зависнуть» (deadlock) или ещё прогревать кэш после старта. Для этого используются три типа проб:

```mermaid
flowchart LR
    Start["Старт контейнера"] --> SP{"startupProbe (прошёл?)"}
    SP -->|нет, ждём| SP
    SP -->|да| Active["Запускаются параллельно"]
    Active --> RP{"readinessProbe (готов к трафику?)"}
    Active --> LP{"livenessProbe (процесс жив?)"}
    RP -->|да| Traffic["Pod получает трафик от Service"]
    RP -->|нет| NoTraffic["Pod исключён из Endpoints (без рестарта)"]
    LP -->|нет, N раз подряд| Restart["kubelet перезапускает контейнер"]
```

### Какую пробу для чего использовать

| Проба | Что делает при провале | Когда применять |
| :--- | :--- | :--- |
| **`startupProbe`** | Перезапускает контейнер (пока не пройдёт, другие пробы отключены) | Долгий старт (Java/Spring, миграции, прогрев моделей) |
| **`readinessProbe`** | Убирает Pod из балансировки `Service` (без перезапуска) | Приложение временно перегружено или не готово принимать запросы |
| **`livenessProbe`** | Принудительно перезапускает контейнер | Зависание приложения (deadlock), когда процесс жив, но не отвечает |

### Способы проверки
1. `httpGet` — HTTP GET-запрос (успех: код `200..399`).
2. `tcpSocket` — проверка, что порт открыт (удобно для БД и Redis).
3. `exec` — выполнение команды внутри контейнера (успех: код возврата `0`).

### Практика с пробами

Манифесты: [`manifests/probes-readiness.yaml`](manifests/probes-readiness.yaml) и [`manifests/probes-liveness-readiness.yaml`](manifests/probes-liveness-readiness.yaml).

```shell
# Применить пример с тремя пробами
kubectl apply -f docs/03-probes-and-updates/manifests/probes-liveness-readiness.yaml

# Посмотреть статус готовности (колонка READY 1/1) и события проб
kubectl get pods -l app=timeserver-probes
kubectl describe pod -l app=timeserver-probes

# Очистка
kubectl delete -f docs/03-probes-and-updates/manifests/probes-liveness-readiness.yaml
```

---

## Часть 2. Стратегии обновлений (Update Strategies)

### 1. RollingUpdate (по умолчанию)

Плавно заменяет старые поды на новые без простоя. Управляется двумя параметрами:
- `maxSurge` — сколько лишних подов можно создать временно сверх `replicas`.
- `maxUnavailable` — сколько подов допустимо иметь недоступными во время выкатки.

```mermaid
flowchart LR
    V1["3 пода v1"] -->|"+2 новых v2 (maxSurge: 2)"| Mix["2 пода v1 + 2 пода v2"]
    Mix -->|"Старые удаляются, новые проходят readinessProbe"| V2["3 пода v2"]
```

Манифест: [`manifests/update-rolling.yaml`](manifests/update-rolling.yaml)

```shell
kubectl apply -f docs/03-probes-and-updates/manifests/update-rolling.yaml
kubectl set image deployment/timeserver-rolling timeserver-container=docker.io/wdenniss/timeserver:1
kubectl rollout status deployment/timeserver-rolling
kubectl delete -f docs/03-probes-and-updates/manifests/update-rolling.yaml
```

### 2. Recreate

Сначала полностью удаляет **все** старые поды, дожидается их завершения и только затем запускает новые. Вызывает простой, но гарантирует, что две версии приложения никогда не работают одновременно (полезно при несовместимых миграциях БД или монопольной блокировке файлов).

```mermaid
flowchart LR
    V1["3 пода v1"] -->|"Удалить все v1"| Zero["0 подов (простой)"] -->|"Создать v2"| V2["3 пода v2"]
```

Манифест: [`manifests/update-recreate.yaml`](manifests/update-recreate.yaml)

```shell
kubectl apply -f docs/03-probes-and-updates/manifests/update-recreate.yaml
kubectl set image deployment/timeserver-recreate timeserver-container=docker.io/wdenniss/timeserver:1
kubectl get pods -l app=timeserver-recreate -w
kubectl delete -f docs/03-probes-and-updates/manifests/update-recreate.yaml
```

### 3. Blue-Green (через Service)

Держит две независимые среды (`blue` и `green`). Вы выкатываете `green`, тестируете его внутренне, а затем мгновенно переключаете `Service` изменением селектора `slot: blue` на `slot: green`.

```mermaid
flowchart LR
    SVC["Service: timeserver-bg-svc"] -->|"slot: blue (текущий трафик)"| Blue["Deployment: timeserver-blue (v1)"]
    SVC -.->|"переключение selector -> slot: green"| Green["Deployment: timeserver-green (v3)"]
```

Манифест: [`manifests/update-blue-green.yaml`](manifests/update-blue-green.yaml)

```shell
# 1. Развернуть оба слота и Service (трафик идёт на blue)
kubectl apply -f docs/03-probes-and-updates/manifests/update-blue-green.yaml
kubectl get endpoints timeserver-bg-svc

# 2. Мгновенно переключить трафик на green
kubectl patch service timeserver-bg-svc -p '{"spec":{"selector":{"slot":"green"}}}'

# 3. Если что-то пошло не так — мгновенный откат обратно на blue
kubectl patch service timeserver-bg-svc -p '{"spec":{"selector":{"slot":"blue"}}}'

# 4. Очистка
kubectl delete -f docs/03-probes-and-updates/manifests/update-blue-green.yaml
```
