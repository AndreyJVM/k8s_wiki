# 04. Шпаргалка по `kubectl`

Подборка самых частых команд для ежедневной работы и диагностики кластера.

> Если используете отдельный kubeconfig-файл, добавляйте `--kubeconfig <путь/к/kubeconfig.yaml>` или задайте `export KUBECONFIG=<путь/к/kubeconfig.yaml>`.

---

## 1. Контексты и пространства имён (Namespaces)

```shell
# Список контекстов и переключение
kubectl config get-contexts
kubectl config use-context <context-name>

# Посмотреть все namespaces
kubectl get ns

# Временно переключаться в нужный namespace в текущей команде (-n)
kubectl get pods -n kube-system

# Показать ресурсы во всех namespaces сразу (-A)
kubectl get pods -A
```

---

## 2. Просмотр и инспекция ресурсов

```shell
# Основные ресурсы в namespace
kubectl get all

# Подробно: с IP подов и узлом, на котором они работают
kubectl get pods -o wide

# Наблюдать за изменениями в реальном времени (-w)
kubectl get pods -w

# Фильтрация по меткам (-l)
kubectl get pods -l app=bomberman

# Полная спецификация и события (главный инструмент при зависших подах!)
kubectl describe pod <pod-name>

# События в кластере, отсортированные по времени
kubectl get events --sort-by='.lastTimestamp'

# Потребление CPU и памяти (требует metrics-server)
kubectl top nodes
kubectl top pods
```

---

## 3. Применение, генерация и удаление манифестов

```shell
# Применить файл или всю папку с YAML
kubectl apply -f app.yaml
kubectl apply -f docs/02-workloads/manifests/

# Проверить, что именно изменится перед применением
kubectl diff -f app.yaml

# Сгенерировать шаблон YAML без отправки в кластер (удобно как заготовка!)
kubectl create deployment demo --image=nginx:1.27-alpine --replicas=2 --dry-run=client -o yaml > deploy.yaml

# Удалить ресурсы, описанные в файле
kubectl delete -f app.yaml
```

---

## 4. Отладка: логи, exec, port-forward

```shell
# Логи пода (и в реальном времени с -f)
kubectl logs <pod-name>
kubectl logs -f <pod-name>

# Логи конкретного контейнера в multi-container поде
kubectl logs <pod-name> -c <container-name>

# Логи предыдущего упавшего контейнера (незаменимо при CrashLoopBackOff!)
kubectl logs <pod-name> --previous

# Логи всех подов по метке
kubectl logs -l app=bomberman --tail=100

# Открыть shell внутри запущенного контейнера
kubectl exec -it <pod-name> -- sh
# (или bash, если он есть в образе)

# Проброс локального порта к Service или Pod
kubectl port-forward service/bomberman 8000:8000
kubectl port-forward pod/nginx-pod 8080:80

# Запустить временный отладочный под для проверки сети/DNS (удалится после выхода)
kubectl run net-debug --rm -it --image=busybox:1.36 --restart=Never -- sh
```

---

## 5. Управление выкатками и масштабированием

```shell
# Масштабировать Deployment
kubectl scale deployment/web-nginx --replicas=4

# Статус текущего обновления
kubectl rollout status deployment/web-nginx

# История ревизий и откат на предыдущую версию
kubectl rollout history deployment/web-nginx
kubectl rollout undo deployment/web-nginx

# Перезапустить все поды Deployment без изменения манифеста (например, после обновления ConfigMap)
kubectl rollout restart deployment/web-nginx
```

---

## 6. Быстрая диагностика частых статусов Pod

| Статус / Ошибка | Что обычно случилось | Что проверить первым |
| :--- | :--- | :--- |
| **`Pending`** | Не хватает CPU/RAM на узлах или не привязался `PVC` | `kubectl describe pod <name>` (блок `Events`) |
| **`ImagePullBackOff`** | Ошибка в имени образа, теге или нет прав к registry | `kubectl describe pod <name>`, проверить `image:` и `imagePullSecrets` |
| **`CrashLoopBackOff`** | Контейнер падает сразу после запуска | `kubectl logs <name> --previous` |
| **`OOMKilled`** | Контейнер превысил `resources.limits.memory` | `kubectl describe pod <name>` (`Exit Code: 137`), увеличить `limits.memory` |
| **`CreateContainerConfigError`** | Отсутствует указанный `ConfigMap` или `Secret` | `kubectl describe pod <name>` |
