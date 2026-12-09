# Опис змінених і створених файлів (Lab 6)

## Нові файли

### 1. `gitops/apps/argo-rollouts.yaml`
- **Призначення:** Маніфест Argo CD `Application` для декларативного встановлення контролера Argo Rollouts через GitOps.
- **Деталі:** Використовує офіційний Helm-репозиторій `https://argoproj.github.io/argo-helm` (чарт `argo-rollouts`, `targetRevision: "2.*"`), встановлює CRD (`installCRDs: true`) у namespace `argo-rollouts` з `ServerSideApply=true`.
- **Зв'язок:** Автоматично виявляється та синхронізується через `gitops/apps/root-application.yaml`.

### 2. `helm/templates/rollout-backend.yaml`
- **Призначення:** Helm-шаблон ресурсу `argoproj.io/v1alpha1` `Rollout` для сервісу `backend`.
- **Деталі:** Створюється лише коли `.Values.backend.rollout.enabled` дорівнює `true`. Зберігає всі налаштування контейнера `backend` (образ, порти, `DATABASE_URL`, `NOTIFICATION_URL`, `APP_ENV`, `LOG_LEVEL`, ресурси, liveness/readiness probes, мітки та анотації) і налаштовує стратегію `blueGreen` з `activeService`, `previewService` та `autoPromotionEnabled: false`.
- **Зв'язок:** Керує Pod-ами `backend` замість `deployment-backend.yaml` і працює у парі з `service-backend.yaml` та `service-backend-preview.yaml`.

### 3. `helm/templates/service-backend-preview.yaml`
- **Призначення:** Додатковий Kubernetes `Service` (`devops-task-manager-backend-preview`) для перевірки нової (Green) версії `backend` до перемикання користувачів.
- **Деталі:** Створюється лише коли `.Values.backend.rollout.enabled` дорівнює `true`.
- **Зв'язок:** Вказаний у полі `spec.strategy.blueGreen.previewService` шаблону `rollout-backend.yaml`.

### 4. `docs/lab-6/*`
- `docs/lab-6/README.md` — загальний опис, архітектура та обґрунтування стратегії Blue-Green.
- `docs/lab-6/FILES.md` — цей перелік файлів.
- `docs/lab-6/THEORY.md` — теорія простими словами для захисту.
- `docs/lab-6/DEMO.md` — покроковий сценарій живої демонстрації викладачу.
- `docs/lab-6/COMMANDS.md` — довідник усіх команд.
- `docs/lab-6/QUESTIONS.md` — відповіді на 20+ можливих запитань викладача.
- `docs/lab-6/LIVE-TEST-REPORT.md` — звіт про фактичну LIVE-перевірку в Minikube.

---

## Змінені файли

### 1. `helm/values.yaml`
- **Що змінено:** У секцію `backend` додано блок `rollout` (`enabled: false`, `autoPromotionEnabled: false`, `scaleDownDelaySeconds: 30`).
- **Навіщо:** Забезпечує зворотну сумісність для Lab 4 (де використовується звичайний `Deployment`), дозволяючи вмикати `Rollout` у потрібному середовищі.

### 2. `helm/values-minikube.yaml`
- **Що змінено:** Для `backend` встановлено `replicaCount: 4` та `rollout.enabled: true` (`autoPromotionEnabled: false`, `scaleDownDelaySeconds: 30`).
- **Навіщо:** Цей файл використовується Argo CD (`gitops/apps/taskmanager-app.yaml`), тому в Minikube автоматично розгортається `Rollout` із 4 репліками.

### 3. `helm/templates/deployment-backend.yaml`
- **Що змінено:** Додано умову `{{- if not .Values.backend.rollout.enabled }} ... {{- end }}` навколо всього маніфесту `Deployment`.
- **Навіщо:** Гарантує, що коли `Rollout` увімкнений, звичайний `Deployment` не створюється і не конкурує з `Rollout` за ті самі Pod-и.

### 4. `backend/Dockerfile`
- **Що змінено:** Додано `ARG APP_VERSION=1.2.0` та `ENV APP_VERSION=${APP_VERSION}`.
- **Навіщо:** Дозволяє зашивати реальну версію застосунку (`v1`, `v2`, `v3`) безпосередньо в Docker-образ під час `docker build --build-arg APP_VERSION=...`.

### 5. `backend/app/config.py`
- **Що змінено:** `APP_VERSION = os.getenv("APP_VERSION", "1.2.0")` замість жорстко заданого рядка `"1.2.0"`.
- **Навіщо:** Щоб ендпоінт `GET /version` завжди повертав реальну версію, закладену в запущений Docker-образ.
