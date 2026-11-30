# Практическая работа №10: Дополнительные инструменты Kubernetes (Helm, Kompose, Kustomize)

## Выполнил: [Абубакиров Артур]

### Цель работы
1. Освоить автоматическую конвертацию проектов Docker Compose в ресурсы и чарты Kubernetes с помощью **Kompose**.
2. Научиться упаковывать, устанавливать, параметризировать (`values.yaml`) и обновлять приложения в Kubernetes с помощью пакетного менеджера **Helm**.
3. Реализовать одновременное развертывание приложения в изолированные окружения (`dev` и `prod`) с помощью **Kustomize**, патчей и переменных окружения.

---

### Структура проекта
- `prometheus_grafana/` — проект стека мониторинга, сконвертированный в Helm-чарт `promgra/`.
- `flask_kustomize/` — проект приложения `Flask + Redis` с базовыми манифестами (`base/`) и оверлеями (`dev/`, `prod/`).
- `screenshots/` — скриншоты выполнения всех этапов работы.

---

### Шаг 1. Установка инструментов и конвертация Compose в Helm-чарт
- Кластер Minikube очищен от предыдущих деплойментов (`kubectl delete all --all`).
- Установлены пакетный менеджер `Helm 3` и конвертер `Kompose` (`v1.34.0`).
- Конфигурация мониторинга из 8-й работы сконвертирована в Helm-чарт командой `kompose convert --chart`.
- Чарт переименован в `promgra`, обновлено имя в `Chart.yaml`, а сервис `grafana-service.yaml` настроен на тип `LoadBalancer` с внешним адресом `10.0.2.15`.

![Установка Helm и Kompose](screenshots/tools_install.png)
![Конвертация Compose в Helm-чарт](screenshots/kompose%20convert%20--chart.png)
![Структура чарта promgra](screenshots/tree%20promgra.png)
![Настройка LoadBalancer в grafana-service.yaml](screenshots/grafana_service_yaml.png)

---

### Шаг 2. Деплой, параметризация и обновление Helm-релиза
- Образы `prom/prometheus`, `grafana/grafana` и `prom/blackbox-exporter` предварительно загружены внутрь кластера Minikube.
- Чарт упакован (`helm package promgra`) и развернут в кластер (`helm install promgra`).
- Через `minikube tunnel` проверена работа развернутой в Kubernetes Grafana (`http://127.0.0.1:3000`).
- Добавлен файл `values.yaml` с переменными `EXTERNAL_IP` и `EXTERNAL_PORT`, шаблонизирован манифест `grafana-service.yaml` и выполнена проверка `helm lint` / `helm template`.
- Проведено обновление релиза командой `helm upgrade promgra ./promgra --set EXTERNAL_PORT=3456`, подтверждена смена порта сервиса и доступность Grafana на порту `3456`.
- Релиз удален перед переходом к следующему этапу (`helm uninstall promgra`).

![Упаковка и установка Helm-релиза](screenshots/helm_install_release.png)
![Работа Grafana внутри кластера через туннель](screenshots/grafana_helm_browser.png)
![Параметризация и обновление релиза helm upgrade](screenshots/helm_upgrade_values.png)

---

### Шаг 3. Kustomize: создание `base`, `dev` и `prod` окружений
- В каталоге `flask_kustomize/base/` собраны базовые манифесты `Flask + Redis` и создан `base/kustomization.yaml` с общими метками.
- Созданы оверлеи:
  - `dev/` (`namePrefix: dev-`, метка `environment: dev`, патч порта `service-patch.yaml` на порт `54321` и патч `deployment-patch.yaml` на `2` реплики).
  - `prod/` (`namePrefix: prod-`, метка `environment: prod`, порт `12345`, `5` реплик).
- Проведена предварительная проверка генерации манифестов (`kubectl kustomize dev/`) и одновременный деплой обоих окружений (`kubectl apply -k dev/` и `kubectl apply -k prod/`).

![Предпросмотр кастомизации kubectl kustomize dev](screenshots/kustomize_preview.png)
![Параллельная работа dev и prod окружений в кластере](screenshots/kustomize_dev_prod_pods.png)

---

### Шаг 4. Проброс переменных окружения в поды (`REDIS_HOST` и `ENV`)
- В код `base/flask_redis/app.py` добавлено чтение переменных окружения `REDIS_HOST` и `ENV` через `os.getenv()` вместо захардкоженного имени базы данных.
- Пересобран и загружен в Minikube обновленный образ `flask:v2`.
- В патчи `dev/deployment-patch.yaml` и `prod/deployment-patch.yaml` добавлены соответствующие переменные окружения (`dev-redis` / `DEVELOPMENT` и `prod-redis` / `PRODUCTION`).
- После повторного применения `kubectl apply -k` проверена независимая работа обоих стендов через `curl 10.0.2.15:54321` (`DEVELOPMENT`) и `curl 10.0.2.15:12345` (`PRODUCTION`).

![Проверка работы dev и prod стендов с переменными окружения](screenshots/kustomize_env_test.png)
