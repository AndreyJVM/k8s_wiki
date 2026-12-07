# Job и CronJob: разовые и периодические задачи

Обычные контроллеры (`Deployment`, `DaemonSet`) ожидают, что контейнер работает **бесконечно**, и при выходе перезапускают его (`restartPolicy: Always`).  
Для задач, которые должны **выполниться и завершиться** (миграции БД, расчёты, бэкапы), используют `Job` и `CronJob`.

```mermaid
flowchart LR
    CJ["CronJob (расписание: */1 * * * *)"] -->|по времени создаёт| J["Job (completions: 1, backoffLimit: 3)"]
    J -->|запускает| P["Pod (restartPolicy: Never / OnFailure)"]
    P -->|код возврата 0| OK["Status: Completed"]
    P -->|код возврата != 0| Retry["Повтор до backoffLimit"]
```

---

## 1. Job (разовая задача)

Ключевые поля `spec`:
- `completions` — сколько раз задача должна успешно завершиться.
- `parallelism` — сколько подов могут работать одновременно.
- `backoffLimit` — максимум неудачных попыток до пометки `Job` как `Failed`.
- `ttlSecondsAfterFinished` — через сколько секунд после завершения автоматически удалить `Job` и его поды.
- `template.spec.restartPolicy` — для `Job` допустимы только `Never` или `OnFailure`.

Манифест [`manifests/job-pi.yaml`](manifests/job-pi.yaml) вычисляет число $\pi$ с точностью до 500 знаков:

```shell
# Запустить Job
kubectl apply -f docs/02-workloads/manifests/job-pi.yaml

# Дождаться завершения и посмотреть статус
kubectl get jobs,pods -w

# Прочесть результат расчёта из логов
kubectl logs job/calculate-pi

# Удалить вручную (если не хотите ждать ttlSecondsAfterFinished)
kubectl delete -f docs/02-workloads/manifests/job-pi.yaml
```

---

## 2. CronJob (задача по расписанию)

Ключевые поля `spec`:
- `schedule` — стандартное cron-выражение из 5 полей (`минута час день месяц день_недели`).
- `concurrencyPolicy`:
  - `Allow` — разрешить параллельный запуск, если старый `Job` ещё не завершился.
  - `Forbid` — пропустить новый запуск, если старый ещё работает.
  - `Replace` — остановить старый `Job` и запустить новый.
- `successfulJobsHistoryLimit` / `failedJobsHistoryLimit` — сколько прошлых `Job` оставлять для просмотра логов.

Манифест: [`manifests/cronjob-cleanup.yaml`](manifests/cronjob-cleanup.yaml)

```shell
# Создать CronJob (запуск каждую минуту)
kubectl apply -f docs/02-workloads/manifests/cronjob-cleanup.yaml

# Посмотреть расписание и историю созданных Job
kubectl get cronjob,jobs

# ЛАЙФХАК: запустить задачу вне расписания прямо сейчас (ручной триггер)
kubectl create job --from=cronjob/periodic-hello manual-run-1
kubectl logs job/manual-run-1

# Приостановить расписание без удаления
kubectl patch cronjob periodic-hello -p '{"spec":{"suspend":true}}'

# Очистка
kubectl delete -f docs/02-workloads/manifests/cronjob-cleanup.yaml
kubectl delete job manual-run-1 --ignore-not-found
```
