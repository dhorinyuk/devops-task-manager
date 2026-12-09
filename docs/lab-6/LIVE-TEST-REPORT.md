# Звіт про LIVE-перевірку лабораторної роботи №6 (Argo Rollouts Blue-Green)

**Дата перевірки:** 2026-12-09  
**Середовище:** Windows 11, Docker Desktop 29.4.3, Minikube v1.39.0 (Kubernetes v1.37.0, containerd 2.3.4), Helm v3.16.4, `kubectl-argo-rollouts` v1.11.0+4087e5c.  
**Сценарій:** `v1 → v2 → Promote → v2 → v3 → Abort → Git rollback → v2`

---

## 1. Що було запущено
- Запущено Minikube (`minikube start`), перевірено готовність вузла `minikube` (`Ready`, `v1.37.0`) та системних Pod-ів.
- Підтверджено роботу Argo CD у namespace `argocd` (всі 7 компонентів `1/1 Running`).

## 2. Які образи зібрано
У Docker зібрано 3 образи з параметром `--build-arg APP_VERSION=...` і завантажено в Minikube через `minikube image load`:
- `ghcr.io/dimahorinyuk/taskmanager-backend:v1`
- `ghcr.io/dimahorinyuk/taskmanager-backend:v2`
- `ghcr.io/dimahorinyuk/taskmanager-backend:v3`

`imagePullPolicy: IfNotPresent` у `helm/values-minikube.yaml` дозволив Kubernetes використовувати локально завантажені образи без звернення до GHCR.

## 3. Стан Argo CD та Rollouts Controller
Після коміту `6aee0eb` (`gitops/apps/argo-rollouts.yaml`) кореневий `root-application` автоматично створив Application `argo-rollouts`:
- `kubectl get applications -n argocd`:
  - `argo-rollouts`: `Synced / Healthy`
  - `devops-task-manager`: `Synced / Healthy`
  - `root-application`: `Synced / Healthy`
- `kubectl get pods -n argo-rollouts`: `argo-rollouts-57889d9c67-9sd9f` (`1/1 Running`)
- `kubectl get crd rollouts.argoproj.io`: `rollouts.argoproj.io (v1alpha1)`
- `kubectl get deployment -n devops-task-manager`: звичайний `Deployment` для `backend` відсутній, керування виконує виключно `Rollout devops-task-manager-backend` (`4/4` репліки).

## 4. Початковий запуск `v1` та результат релізу `v1 → v2`
- **Початковий стан `v1`:**
  - `Rollout devops-task-manager-backend`: `Healthy`, `BlueGreen`, 4/4 `Running` (`revision:1`).
  - `GET /version` через `svc/devops-task-manager-backend`: `{"version":"v1","service":"backend"}`.
- **Реліз `v1 → v2` (коміт `9e75dd1`):**
  - Після синхронізації Argo CD статус Application: `Synced / Suspended`.
  - Статус Rollout: `Paused` (`BlueGreenPause`), одночасно працювали 8 Pod-ів (4 `active` на `v1` + 4 `preview` на `v2`).
  - До `Promote`:
    - `activeService` (`devops-task-manager-backend`): `{"version":"v1","service":"backend"}`
    - `previewService` (`devops-task-manager-backend-preview`): `{"version":"v2","service":"backend"}`

## 5. Результат `Promote`
- Виконано `kubectl argo rollouts promote devops-task-manager-backend -n devops-task-manager`.
- Rollout перейшов у `Healthy`, Argo CD — `Synced / Healthy`.
- Після `Promote`:
  - `activeService` (`devops-task-manager-backend`): `{"version":"v2","service":"backend"}`.
  - Старий ReplicaSet (`v1`) автоматично масштабувався до 0.

## 6. Результат релізу `v2 → v3`
- Змінено тег на `v3` у `helm/values-minikube.yaml` (коміт `f5018ff`).
- Після синхронізації Argo CD (`Synced / Suspended`) Rollout перейшов у `Paused` (`BlueGreenPause`):
  - `activeService`: `{"version":"v2","service":"backend"}`
  - `previewService`: `{"version":"v3","service":"backend"}`

## 7. Результат `Abort`
- Виконано `kubectl argo rollouts abort devops-task-manager-backend -n devops-task-manager`.
- Фактичний стан після `Abort`:
  - Rollout: `Degraded` (`RolloutAborted: Rollout aborted update to revision 3`).
  - Argo CD Application `devops-task-manager`: **`Synced / Degraded`** (оскільки в Git досі записана `v3`, а в кластері реліз скасовано).
  - `activeService` (`devops-task-manager-backend`): залишився на **`{"version":"v2","service":"backend"}`**, трафік користувачів не перемикався на `v3`.
  - Preview ReplicaSet (`v3`) масштабувався до 0 після `scaleDownDelaySeconds: 30`.

## 8. Результат Git rollback (`v3 → v2`)
- Виконано відкат тегу на `v2` у `helm/values-minikube.yaml` новим комітом `05b28ed` (`chore(rollback): revert backend image tag from v3 to v2 after abort`) та `git push origin main`.
- Після синхронізації Argo CD:
  - `argo-rollouts`: `Synced / Healthy`
  - `devops-task-manager`: **`Synced / Healthy`**
  - `root-application`: `Synced / Healthy`
  - `Rollout devops-task-manager-backend`: **`Healthy`** (4/4 репліки `Running`, образ `v2`, `revision:3` на `v3` — `ScaledDown`).
  - `activeService` (`devops-task-manager-backend`): `{"version":"v2","service":"backend"}`.

## 9. Фактичні команди та ключові виводи

```text
> kubectl get applications -n argocd
NAME                  SYNC STATUS   HEALTH STATUS
argo-rollouts         Synced        Healthy
devops-task-manager   Synced        Healthy
root-application      Synced        Healthy

> kubectl argo rollouts status devops-task-manager-backend -n devops-task-manager
Healthy

> kubectl get rollouts -n devops-task-manager
NAME                          DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
devops-task-manager-backend   4         4         4            4           16m

> curl.exe -s http://localhost:18000/version   # port-forward svc/devops-task-manager-backend
{"version":"v2","service":"backend"}
```

## 10. Проблеми під час перевірки та їх вирішення
1. **`minikube docker-env` не працює на Windows із `containerd`:** команда повернула `SSH_AGENT_START: starting an SSH agent on Windows is not yet supported`.
   - **Вирішення:** збірка образів виконувалася через локальний `docker build`, а передача в Minikube — через `minikube image load ghcr.io/dimahorinyuk/taskmanager-backend:v1|v2|v3`. Інструкцію в `docs/lab-6/DEMO.md` оновлено.
2. **Різниця в назві релізу при завантаженні плагіна `kubectl-argo-rollouts`:** у GitHub Releases архів/бінарник для Windows називається `kubectl-argo-rollouts-windows-amd64` (без `.exe` у URL).
   - **Вирішення:** завантажено через `curl.exe -L -o "$env:USERPROFILE\bin\kubectl-argo-rollouts.exe"` і перевірено `kubectl argo rollouts version` (`v1.11.0+4087e5c`).

## 11. Що залишилося неперевіреним
- Весь життєвий цикл у кластері (включно з `Promote`, `Abort`, Git rollback, перевіркою обох Service та станами Argo CD) перевірено наживо. Не відкривався лише графічний браузерний інтерфейс Dashboard (`kubectl argo rollouts dashboard` запускається вручну на локальному порту `3100` під час живого захисту).
