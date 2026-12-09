# Лабораторна робота №6: Progressive Delivery (Blue-Green) з Argo Rollouts

## Мета роботи
Налаштувати кероване та безпечне оновлення мікросервісу `backend` у Kubernetes за методологією **Progressive Delivery** із використанням **Argo Rollouts** та **Argo CD (GitOps)**, забезпечивши:
- розгортання контролера Argo Rollouts через Argo CD;
- можливість перевірки нової версії до перемикання користувацького трафіку;
- ручне підтвердження релізу (**Promote**);
- миттєве скасування проблемного релізу (**Abort**) та повний відкат через **Git**.

---

## Обрана стратегія: Blue-Green

Для цього проєкту обрано стратегію **Blue-Green**, оскільки:
1. У поточній конфігурації Minikube (`helm/values-minikube.yaml`) Ingress вимкнено (`ingress.enabled: false`), а `backend` працює через звичайний Kubernetes `ClusterIP` Service (`devops-task-manager-backend:8000`) без Service Mesh (Istio/Linkerd) або NGINX traffic-splitting.
2. Стратегія **Blue-Green** не потребує зовнішнього балансувальника або Service Mesh для точного розподілу трафіку:
   - **activeService** (`devops-task-manager-backend`) завжди направляє 100% трафіку користувачів на стабільну версію;
   - **previewService** (`devops-task-manager-backend-preview`) направляє трафік виключно на нову версію до моменту підтвердження (**Promote**).
3. Демонстрація на захисті є максимально наочною, детермінованою та надійною: стара і нова версії перевіряються окремо на різних сервісах, без випадковості round-robin.

---

## Що реалізовано

1. **GitOps-встановлення Argo Rollouts (`gitops/apps/argo-rollouts.yaml`)**:
   - Окремий `Application` в Argo CD, який встановлює офіційний Helm-чарт `argo-rollouts` з `https://argoproj.github.io/argo-helm` у namespace `argo-rollouts` разом із CRD.
   - Автоматично підхоплюється кореневим `root-application` (патерн App-of-Apps).
2. **Підтримка Rollout у Helm-чарті (`helm/`)**:
   - Додано шаблон `helm/templates/rollout-backend.yaml` (Blue-Green, 4 репліки, `autoPromotionEnabled: false`).
   - Додано `helm/templates/service-backend-preview.yaml` для перевірки нової версії перед Promote.
   - Додано перемикач `backend.rollout.enabled` у `helm/values.yaml` (вимкнено за замовчуванням для сумісності з Lab 4) та `helm/values-minikube.yaml` (увімкнено, `replicaCount: 4`).
   - Оновлено `helm/templates/deployment-backend.yaml`: коли `backend.rollout.enabled: true`, звичайний `Deployment` не створюється — конфлікт керування Pod-ами виключено.
3. **Реальна версія в Docker-образі (`backend/`)**:
   - `backend/Dockerfile` приймає `ARG APP_VERSION=1.2.0` і записує його в `ENV APP_VERSION`.
   - `backend/app/config.py` зчитує `APP_VERSION` з `os.getenv("APP_VERSION", "1.2.0")`.
   - Ендпоінт `GET /version` повертає `{"version": "<версія образу>", "service": "backend"}`.

---

## Архітектура рішення

```text
Git (github.com/dhorinyuk/devops-task-manager)
 ├── gitops/apps/root-application.yaml
 │    ├── gitops/apps/argo-rollouts.yaml  ──► Argo CD ──► Namespace: argo-rollouts (Controller + CRDs)
 │    └── gitops/apps/taskmanager-app.yaml ─► Argo CD ──► Namespace: devops-task-manager
 │                                                          ├── Rollout: devops-task-manager-backend (4 replicas)
 │                                                          ├── Service (active): devops-task-manager-backend:8000
 │                                                          └── Service (preview): devops-task-manager-backend-preview:8000
```

---

## Швидкий старт

1. Переконайтеся, що Minikube запущено та Argo CD встановлено (як у Lab 5).
2. Застосуйте (або запуште в Git) оновлений репозиторій — `root-application` автоматично синхронізує `argo-rollouts` та `devops-task-manager`.
3. Встановіть плагін `kubectl-argo-rollouts` (див. [DEMO.md](DEMO.md) або [COMMANDS.md](COMMANDS.md)).
4. Перевірте статус:
   ```powershell
   kubectl get applications -n argocd
   kubectl argo rollouts status devops-task-manager-backend -n devops-task-manager
   ```
5. Пройдіть повний сценарій демонстрації з файлу [DEMO.md](DEMO.md).
6. Фактичні результати LIVE-перевірки в Minikube зафіксовано у [LIVE-TEST-REPORT.md](LIVE-TEST-REPORT.md).
