# Довідник команд (Lab 6)

Усі команди прив'язані до реальних ресурсів проєкту (`namespace: devops-task-manager`, `rollout: devops-task-manager-backend`).

---

## Перевірка Kubernetes та Pod-ів
- `kubectl get nodes` — перевірити стан вузлів кластера Minikube.
- `kubectl get pods -n devops-task-manager` — переглянути всі Pod-и застосунку (`backend`, `frontend`, `notification`, `db`).
- `kubectl get pods -n argo-rollouts` — перевірити, чи працює контролер Argo Rollouts.
- `kubectl get svc -n devops-task-manager` — переглянути сервіси (`devops-task-manager-backend` та `devops-task-manager-backend-preview`).

## Перевірка Rollout та ReplicaSet
- `kubectl argo rollouts get rollout devops-task-manager-backend -n devops-task-manager` — детальний статус Rollout, активного та preview ReplicaSet.
- `kubectl argo rollouts get rollout devops-task-manager-backend -n devops-task-manager --watch` — спостерігати за релізом у реальному часі.
- `kubectl argo rollouts status devops-task-manager-backend -n devops-task-manager` — перевірити, чи завершився Rollout.
- `kubectl get rs -n devops-task-manager` — переглянути всі ReplicaSet (старий і новий під час Blue-Green).
- `kubectl get crd rollouts.argoproj.io` — переконатися, що CRD Rollout встановлено.

## Перевірка Argo CD
- `kubectl get applications -n argocd` — статус усіх Application (`root-application`, `argo-rollouts`, `devops-task-manager`).
- `kubectl describe application devops-task-manager -n argocd` — детальна діагностика синхронізації та здоров'я.
- `powershell -ExecutionPolicy Bypass -File gitops/scripts/port-forward-ui.ps1` — відкрити Argo CD UI на `http://localhost:8080`.

## Перегляд логів
- `kubectl logs -n argo-rollouts -l app.kubernetes.io/name=argo-rollouts` — логи контролера Argo Rollouts.
- `kubectl logs -n devops-task-manager -l app=backend --tail=50` — логи Pod-ів `backend`.

## Перевірка версій застосунку
- `kubectl port-forward svc/devops-task-manager-backend -n devops-task-manager 8000:8000` — прокинути порт до `activeService`.
- `kubectl port-forward svc/devops-task-manager-backend-preview -n devops-task-manager 8002:8000` — прокинути порт до `previewService`.
- `curl.exe -s http://localhost:8000/version` — перевірити версію, яку бачать користувачі (`activeService`).
- `curl.exe -s http://localhost:8002/version` — перевірити нову версію до перемикання (`previewService`).

## Керування релізом (Promote / Abort / Dashboard)
- `kubectl argo rollouts promote devops-task-manager-backend -n devops-task-manager` — підтвердити реліз і перемкнути `activeService` на нову версію.
- `kubectl argo rollouts abort devops-task-manager-backend -n devops-task-manager` — скасувати поточний реліз (залишити трафік на стабільній версії).
- `kubectl argo rollouts dashboard -n devops-task-manager` — запустити веб-інтерфейс Argo Rollouts Dashboard на `http://localhost:3100`.

## Helm-перевірки (локальні)
- `helm lint helm -f helm/values-minikube.yaml` — перевірити синтаксис Helm-чарту.
- `helm template devops-task-manager helm -f helm/values.yaml -f helm/values-minikube.yaml` — перевірити фінальні YAML-маніфести, які рендерить Argo CD.

## Git (commit / push / rollback)
- `git add helm/values-minikube.yaml && git commit -m "chore(release): update backend image tag to v2" && git push origin main` — запустити реліз нової версії через GitOps.
- `git revert HEAD --no-edit && git push origin main` — виконати безпечний відкат останнього коміту в Git після `abort`.
