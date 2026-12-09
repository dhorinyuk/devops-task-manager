# Підготовка до запитань викладача (Lab 6)

1. **Що таке Progressive Delivery?**
   Це підхід до розгортання нових версій, коли оновлення відбувається контрольовано (через Canary або Blue-Green) із можливістю тестування, паузи та швидкого скасування до того, як проблема торкнеться всіх користувачів.

2. **Чим Argo Rollouts відрізняється від звичайного Kubernetes Deployment?**
   Стандартний `Deployment` уміє лише `RollingUpdate` або `Recreate`, без пауз, `previewService`, `promote`/`abort` та автоматичного аналізу. `Rollout` замінює `Deployment` і додає стратегії Canary та Blue-Green.

3. **Яку стратегію ви обрали у цій роботі і чому саме її?**
   Обрано **Blue-Green**, тому що в проєкті для Minikube не використовується Ingress або Service Mesh для покрокового розподілу HTTP-трафіку за відсотками. Blue-Green працює поверх стандартних `ClusterIP` Service і дає наочне, 100% передбачуване розділення на `activeService` і `previewService`.

4. **Як у вашому Helm-чарті гарантовано, що Deployment і Rollout не конфліктують за одні й ті самі Pod-и?**
   У `helm/templates/deployment-backend.yaml` додано умову `{{- if not .Values.backend.rollout.enabled }}`, а в `rollout-backend.yaml` — `{{- if .Values.backend.rollout.enabled }}`. Тому в будь-який момент існує або `Deployment`, або `Rollout`, але ніколи обидва одночасно.

5. **Як ви можете увімкнути або вимкнути Rollout у чарті?**
   Через параметр `backend.rollout.enabled`. У `helm/values.yaml` він `false` (для сумісності з Lab 4), а в `helm/values-minikube.yaml` (який читає Argo CD) — `true`.

6. **Як саме Argo Rollouts встановлено у ваш кластер?**
   Через GitOps — окремим Argo CD `Application` у файлі `gitops/apps/argo-rollouts.yaml`, який підхоплюється кореневим `root-application` і встановлює офіційний Helm-чарт `argo-rollouts` разом із CRD у namespace `argo-rollouts`.

7. **Навіщо потрібні `activeService` і `previewService`?**
   `activeService` (`devops-task-manager-backend`) обслуговує реальних користувачів на стабільній версії. `previewService` (`devops-task-manager-backend-preview`) дає доступ виключно до нової версії для перевірки до моменту `Promote`.

8. **Як Kubernetes розуміє, на які саме Pod-и направляти трафік `activeService`, а на які `previewService`, якщо обидва мають схожі label-и?**
   Контролер Argo Rollouts автоматично додає до селекторів обох сервісів унікальний хеш `rollouts-pod-template-hash`, який відповідає конкретному ReplicaSet (старому або новому).

9. **Що робить параметр `autoPromotionEnabled: false`?**
   Забороняє автоматичне перемикання `activeService` на нову версію після запуску Pod-ів. Rollout стає на паузу (`Paused`) і чекає ручної команди `promote`.

10. **Що робить параметр `scaleDownDelaySeconds: 30`?**
    Після успішного `Promote` старий ReplicaSet не видаляється миттєво, а залишається активним ще 30 секунд (на випадок активних з'єднань або швидкого повернення), після чого масштабується до 0.

11. **Скільки реплік запущено у вашому Rollout і де це налаштовано?**
    4 репліки. Це задано в `helm/values-minikube.yaml` через `backend.replicaCount: 4` і передається в `spec.replicas` шаблону `rollout-backend.yaml`.

12. **Як ви доводите, що `/version` повертає реальну версію образу, а не статичний рядок з ConfigMap?**
    У `backend/Dockerfile` передається `ARG APP_VERSION` і записується в `ENV APP_VERSION` всередину образу. `backend/app/config.py` читає цю змінну, а Helm-шаблон не передає `APP_VERSION` через ConfigMap.

13. **Що відбувається у кластері після `git push` нового тегу образу?**
    Argo CD бачить зміну в `helm/values-minikube.yaml`, оновлює `Rollout`, Argo Rollouts створює новий ReplicaSet з 4 Pod-ами нової версії, підключає до нього `previewService` і ставить реліз на паузу.

14. **Який вигляд має статус Rollout під час паузи?**
    `Paused` (причина `BlueGreenPause`). В Argo CD це відображається як `Synced / Suspended` або `Progressing`.

15. **Що відбувається після команди `kubectl argo rollouts promote`?**
    Контролер змінює `rollouts-pod-template-hash` у `activeService` на хеш нового ReplicaSet, перемикаючи весь трафік на нову версію, а старий ReplicaSet масштабує до 0 через `scaleDownDelaySeconds`.

16. **Що відбувається після команди `kubectl argo rollouts abort`?**
    Реліз негайно зупиняється, новий (`preview`) ReplicaSet масштабується до 0, а `activeService` безперервно продовжує направляти трафік на стабільну версію.

17. **Чому після `Abort` статус в Argo CD стає `Synced / Degraded`?**
    `Synced` означає, що маніфести в кластері відповідають останньому коміту в Git (де досі вказана проблемна версія `v3`). `Degraded` означає, що сам об'єкт `Rollout` перебуває у стані `Aborted`.

18. **У чому різниця між `Synced` та `Healthy` в Argo CD?**
    `Synced` перевіряє відповідність YAML-конфігурації між Git і кластером, а `Healthy` перевіряє реальну працездатність ресурсів у Kubernetes (чи працюють Pod-и, чи не скасований Rollout).

19. **Чому після `Abort` обов'язково потрібно робити відкат у Git?**
    Бо у GitOps джерелом правди є Git. Якщо не повернути стабільний тег у `helm/values-minikube.yaml`, то `Rollout` залишиться `Degraded`, а при наступній синхронізації Argo CD знову спробує розгорнути проблемну версію.

20. **Навіщо потрібен плагін `kubectl argo rollouts` і що він дає?**
    Він додає зручні команди для роботи з Rollout (`get rollout --watch`, `promote`, `abort`, `status`) та дозволяє запустити локальний веб-інтерфейс `kubectl argo rollouts dashboard` без встановлення зайвих компонентів у кластер.

21. **Чи можна повернутися до звичайного Deployment (Lab 4/5) без видалення шаблону Rollout?**
    Так, достатньо змінити `backend.rollout.enabled: false` у `helm/values-minikube.yaml` (або використовувати `helm/values.yaml`).
