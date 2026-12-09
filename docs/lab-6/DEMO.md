# Покроковий сценарій демонстрації на захисті (Lab 6)

Цей документ — готова шпаргалка для живого захисту перед викладачем. Ідіть по кроках зверху вниз.

---

## Підготовка до захисту (зробити заздалегідь)

### Крок 0.1. Запуск кластера та перевірка Argo CD
1. **Що зробити:** Запустіть Docker Desktop і Minikube, переконайтеся, що Argo CD працює.
2. **Команда:**
   ```powershell
   minikube start
   kubectl get pods -n argocd
   kubectl get applications -n argocd
   ```
3. **Очікуваний результат:** Усі Pod-и в `argocd` мають статус `Running`, а `root-application` та `devops-task-manager` мають `Synced / Healthy`.

### Крок 0.2. Встановлення плагіна `kubectl-argo-rollouts` (Windows)
1. **Що зробити:** Завантажте офіційний плагін для Windows у папку `C:\Users\<ім'я>\bin`, яка є в `PATH`.
2. **Команда:**
   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\bin" | Out-Null
   curl.exe -L -o "$env:USERPROFILE\bin\kubectl-argo-rollouts.exe" "https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-windows-amd64"
   kubectl argo rollouts version
   ```
3. **Очікуваний результат:** Виведе версію плагіна `kubectl-argo-rollouts: v1.x.x`.

### Крок 0.3. Підготовка образів `v1`, `v2`, `v3` для демонстрації
Щоб ендпоінт `/version` реально відповідав запущеному Docker-образу (а не просто тексту), зберіть 3 локальні образи в Minikube (або запуште їх у GHCR):
```powershell
docker build --build-arg APP_VERSION=v1 -t ghcr.io/dimahorinyuk/taskmanager-backend:v1 ./backend
docker build --build-arg APP_VERSION=v2 -t ghcr.io/dimahorinyuk/taskmanager-backend:v2 ./backend
docker build --build-arg APP_VERSION=v3 -t ghcr.io/dimahorinyuk/taskmanager-backend:v3 ./backend
minikube image load ghcr.io/dimahorinyuk/taskmanager-backend:v1
minikube image load ghcr.io/dimahorinyuk/taskmanager-backend:v2
minikube image load ghcr.io/dimahorinyuk/taskmanager-backend:v3
```
> Примітка: у `helm/values-minikube.yaml` вказано `pullPolicy: IfNotPresent`, тому Kubernetes одразу використає ці образи без повторного скачування. Перед початком демонстрації встановіть у `helm/values-minikube.yaml` тег `"v1"`, зробіть commit і push, щоб стартова версія була `v1`.

### Крок 0.4. Відкриття інтерфейсів (у окремих вікнах терміналу)
- **Вікно 1 (Argo CD UI):**
  ```powershell
  powershell -ExecutionPolicy Bypass -File gitops/scripts/port-forward-ui.ps1
  ```
  Відкрийте `http://localhost:8080` (логін `admin`).
- **Вікно 2 (Argo Rollouts Dashboard):**
  ```powershell
  kubectl argo rollouts dashboard -n devops-task-manager
  ```
  Відкрийте `http://localhost:3100/rollouts/devops-task-manager`.

---

## Частина 1. Перевірка Argo Rollouts та початкової версії (`v1`)

### Крок 1. Перевірити контролер Argo Rollouts та CRD
1. **Що зробити:** Показати викладачу, що Argo Rollouts встановлено через Argo CD, а не вручну.
2. **Команди:**
   ```powershell
   kubectl get application argo-rollouts -n argocd
   kubectl get pods -n argo-rollouts
   kubectl get crd rollouts.argoproj.io
   ```
3. **Що має з'явитися:** `argo-rollouts` у статусі `Synced / Healthy`, контролер `Running`, CRD `rollouts.argoproj.io` існує.
4. **Що показати в UI:** В Argo CD UI відкрийте застосунок `argo-rollouts` — видно ресурси контролера.
5. **Що сказати викладачу:**
   > «Контролер Argo Rollouts встановлений декларативно через GitOps: у папці `gitops/apps/` лежить `argo-rollouts.yaml`, який підхоплюється кореневим `root-application` і розгортає офіційний Helm-чарт Argo Rollouts разом із CRD».

### Крок 2. Перевірити поточний Rollout та версію `v1`
1. **Що зробити:** Показати 4 стабільні репліки `v1` і відповідь `/version`.
2. **Команди:**
   ```powershell
   kubectl argo rollouts get rollout devops-task-manager-backend -n devops-task-manager
   kubectl port-forward svc/devops-task-manager-backend -n devops-task-manager 8000:8000
   ```
   У іншому терміналі:
   ```powershell
   curl.exe -s http://localhost:8000/version
   ```
3. **Що має з'явитися:** `Status: Healthy`, 4 Pod-и `Running`, відповідь `{"version":"v1","service":"backend"}`.
4. **Що показати в UI:** У Rollouts Dashboard видно 1 стабільний ReplicaSet (4/4 Pod-ів).
5. **Що сказати викладачу:**
   > «Зараз у продакшені працює версія `v1` на 4 репліках. Для сервісу `backend` замість звичайного `Deployment` використовується `Rollout` зі стратегією Blue-Green».

---

## Частина 2. Реліз нової версії `v2` через Git та Promote

### Крок 3. Змінити тег образу на `v2` у Git і запушити
1. **Що зробити:** У файлі `helm/values-minikube.yaml` змініть `backend.image.tag` з `"v1"` на `"v2"`.
2. **Команди:**
   ```powershell
   git add helm/values-minikube.yaml
   git commit -m "chore(release): update backend image tag to v2"
   git push origin main
   ```
3. **Що сказати викладачу:**
   > «За принципом GitOps ми не міняємо образ вручну через `kubectl`. Ми змінюємо тег у `helm/values-minikube.yaml` і робимо push у Git».

### Крок 4. Синхронізація Argo CD та запуск Rollout
1. **Що зробити:** Дочекатися автосинхронізації Argo CD (або натиснути **Refresh / Sync** в Argo CD UI).
2. **Команди:**
   ```powershell
   kubectl argo rollouts get rollout devops-task-manager-backend -n devops-task-manager --watch
   ```
3. **Що має з'явитися:** Rollout перейде у статус `Paused` (`BlueGreenPause`). У таблиці з'являться два ReplicaSet:
   - старий (`v1`): 4/4 `active`, `stable`;
   - новий (`v2`): 4/4 `preview`.
4. **Що показати в UI:**
   - В Argo CD UI: `devops-task-manager` має статус `Synced / Progressing` (або `Suspended`).
   - У Rollouts Dashboard: видно два ReplicaSet (синій `active` і зелений `preview`), реліз стоїть на паузі перед перемиканням трафіку.
5. **Що сказати викладачу:**
   > «Argo CD застосував новий маніфест із Git. Argo Rollouts підняв нову версію `v2` на 4 Pod-ах поруч зі старою, але поставив реліз на паузу (`autoPromotionEnabled: false`). Користувачі досі отримують `v1`».

### Крок 5. Перевірити обидві версії (`activeService` vs `previewService`)
1. **Що зробити:** Перевірити, що основний сервіс віддає `v1`, а preview-сервіс — `v2`.
2. **Команди:**
   - `activeService` (вже запущений на порту `8000`):
     ```powershell
     curl.exe -s http://localhost:8000/version
     ```
   - `previewService` (у новому вікні терміналу):
     ```powershell
     kubectl port-forward svc/devops-task-manager-backend-preview -n devops-task-manager 8002:8000
     ```
     І запит до нього:
     ```powershell
     curl.exe -s http://localhost:8002/version
     ```
3. **Що має з'явитися:**
   - `http://localhost:8000/version` -> `{"version":"v1","service":"backend"}`
   - `http://localhost:8002/version` -> `{"version":"v2","service":"backend"}`
4. **Що сказати викладачу:**
   > «Через `activeService` користувачі стабільно бачать `v1`, а ми через `previewService` можемо протестувати `v2` до перемикання трафіку».

### Крок 6. Виконати Promote та перевірити завершення релізу
1. **Що зробити:** Підтвердити реліз (`promote`).
2. **Команди:**
   ```powershell
   kubectl argo rollouts promote devops-task-manager-backend -n devops-task-manager
   kubectl argo rollouts status devops-task-manager-backend -n devops-task-manager
   curl.exe -s http://localhost:8000/version
   ```
3. **Що має з'явитися:**
   - Статус Rollout стає `Healthy`.
   - `http://localhost:8000/version` тепер повертає `{"version":"v2","service":"backend"}`.
   - Через 30 секунд (`scaleDownDelaySeconds: 30`) старий ReplicaSet (`v1`) масштабується до 0.
4. **Що показати в UI:** В Argo CD UI `devops-task-manager` стає `Synced / Healthy`, у Rollouts Dashboard усі 4 активні репліки — на `v2`.
5. **Що сказати викладачу:**
   > «Після команди `promote` Argo Rollouts перемкнув селектор `activeService` на новий ReplicaSet, і весь трафік перейшов на `v2` без простою».

---

## Частина 3. Другий реліз (`v3`), Abort і відкат через Git

### Крок 7. Запустити реліз `v3` через Git
1. **Що зробити:** Змінити `backend.image.tag` у `helm/values-minikube.yaml` на `"v3"`.
2. **Команди:**
   ```powershell
   git add helm/values-minikube.yaml
   git commit -m "chore(release): update backend image tag to v3"
   git push origin main
   ```
3. **Очікуваний результат:** Після синхронізації Argo CD Rollout знову стане на паузу (`Paused`): `active` = `v2`, `preview` = `v3`. Перевірте:
   ```powershell
   curl.exe -s http://localhost:8000/version   # має бути v2
   curl.exe -s http://localhost:8002/version   # має бути v3
   ```

### Крок 8. Виконати Abort
1. **Що зробити:** Уявимо, що під час тестування `v3` на `previewService` ми виявили помилку і скасовуємо реліз.
2. **Команди:**
   ```powershell
   kubectl argo rollouts abort devops-task-manager-backend -n devops-task-manager
   kubectl argo rollouts get rollout devops-task-manager-backend -n devops-task-manager
   curl.exe -s http://localhost:8000/version
   kubectl get application devops-task-manager -n argocd
   ```
3. **Що має з'явитися:**
   - Статус Rollout: `Degraded` (`RolloutAborted`).
   - ReplicaSet `v3` масштабується до 0, а `v2` продовжує працювати (4/4 Pod-ів).
   - `http://localhost:8000/version` повертає `{"version":"v2","service":"backend"}`.
   - Argo CD показує **Synced / Degraded**!
4. **Що сказати викладачу:**
   > «Команда `abort` миттєво зупинила реліз `v3`, і користувачі залишилися на стабільній `v2`. Але Argo CD показує `Synced / Degraded`, тому що в Git досі записано `v3`, а в кластері Rollout скасований. `Abort` не змінює Git, тому для повного GitOps-відкату потрібно повернути `v2` у репозиторії».

### Крок 9. Повний відкат через Git (`v3` -> `v2`)
1. **Що зробити:** Повернути `backend.image.tag` у `helm/values-minikube.yaml` назад на `"v2"` (або виконати `git revert HEAD --no-edit`).
2. **Команди:**
   ```powershell
   git revert HEAD --no-edit
   git push origin main
   ```
3. **Очікуваний результат:** Argo CD синхронізує коміт із `v2`, Rollout виходить зі стану `Degraded` і повертається у `Healthy`!
4. **Фінальна перевірка:**
   ```powershell
   kubectl get applications -n argocd
   kubectl argo rollouts status devops-task-manager-backend -n devops-task-manager
   curl.exe -s http://localhost:8000/version
   ```
   - Argo CD: `devops-task-manager` -> **Synced / Healthy**.
   - Rollout: **Healthy** (4/4 репліки на `v2`).
   - `GET /version` -> `{"version":"v2","service":"backend"}`.
5. **Що сказати викладачу:**
   > «Після відкату тегу в Git Argo CD узгодив бажаний стан із фактичним, і кластер повністю повернувся у статус `Synced / Healthy` на версії `v2`».
