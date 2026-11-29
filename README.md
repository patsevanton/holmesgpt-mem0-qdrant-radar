# holmesgpt-mem0-qdrant-radar

Демонстрация HolmesGPT на Yandex Managed Kubernetes. Схема — в
[docs/superpowers/specs/2026-10-03-holmesgpt-bench-design.md](docs/superpowers/specs/2026-10-03-holmesgpt-bench-design.md).
Правила проекта — в [AGENTS.md](AGENTS.md).

## Требования

- [yc CLI](https://yandex.cloud/ru/docs/cli/), аутентифицированный (`yc init`)
- Terraform >= 1.3, kubectl, Helm >= 3

## Секреты (terraform.tfvars, в git не попадает)

Кластер создаётся Terraform. Base URL, ключ и bot token берутся из
`terraform.tfvars` и в репозиторий не копируются:

```hcl
folder_id              = "b1gxxxxxxxxxxxxxxxx"
llm_base_url           = "..."   # OpenAI-совместимый base URL модели и судьи
llm_api_key            = "..."   # ключ LLM, общий для модели и судьи
mattermost_bot_token   = "..."
```

Секреты `holmes-llm-credentials` и `mattermost-bot-token` генерируются Terraform из
`llm_api_key`, `llm_base_url` и `mattermost_bot_token` в файлы
`k8s/holmes-llm-credentials.yaml` и `k8s/mattermost-bot-token.yaml` (в `.gitignore`,
в git не попадают) и применяются в кластер через `kubectl apply -f`.
`holmes-llm-credentials` применяется перед установкой HolmesGPT (шаг 4),
`mattermost-bot-token` — перед установкой Mattermost (шаг 5).

Пароль PostgreSQL для Mattermost в репозитории не хранится: `k8s/mattermost-apply.sh`
читает его из кластерного секрета CloudNativePG (`mm-pg-app`) в момент запуска.

## Инфраструктура

```bash
terraform init
terraform apply -auto-approve
eval "$(terraform output -raw k8s_cluster_credentials_command)"
kubectl get nodes
```

Ноды preemptible, диск HDD, без публичного IP; egress — NAT Gateway и route table.
Публичный вход — балансировщик Traefik на зарезервированном IP
(`terraform output -raw ingress_public_ip`). DNS не нужен: используется sslip.io
(`<сервис>.<IP>.sslip.io`). Версию Kubernetes без явного указания не менять.

Кластер зональный: master в `ru-central1-a`, ноды в `ru-central1-a` и
`ru-central1-d`. Региональный master требует три зоны, а `ru-central1-b`
недоступна — в ней нулевые квоты на диски и ядра, и любой ресурс отвечает
`Resource allocation is restricted`.

## Порядок установки стенда

Строгий порядок: vmks создаёт CRD оператора и vmagent.

### 1. VictoriaMetrics

`victoria-metrics-k8s-stack 0.99.1` в namespace `vmks`. В values отключены scrape-job
и recording-правила control-plane Yandex Managed K8s (`kubeControllerManager`,
`kubeScheduler`, `kubeEtcd`, группы `etcd`, `kubernetes-system-scheduler`,
`kubernetes-system-controller-manager`, `kube-scheduler.rules`): master управляемый и
вне кластера.

```bash
helm upgrade --install vmks oci://ghcr.io/victoriametrics/helm-charts/victoria-metrics-k8s-stack \
  --namespace vmks --create-namespace --version 0.99.1 --wait -f values/vmks-values.yaml
```

### 2. VictoriaLogs + коллектор vlagent

`victoria-logs-single 0.13.14` в namespace `vmks`. Коллектор — `victoria-logs-collector`
(образ `vlagent`), логи всех подов уходят в VictoriaLogs.

```bash
helm upgrade --install vlogs oci://ghcr.io/victoriametrics/helm-charts/victoria-logs-single \
  --namespace vmks --create-namespace --version 0.13.14 --wait

helm upgrade --install vlogs-collector oci://ghcr.io/victoriametrics/helm-charts/victoria-logs-collector \
  --namespace vmks --version 0.3.10 --wait \
  --set 'remoteWrite[0].url=http://vlogs-victoria-logs-single-server.vmks.svc:9428' \
  --set 'collector.excludeFilter=kubernetes.pod_namespace:holmes'
```

`excludeFilter` исключает логи namespace `holmes` из VictoriaLogs: ответы модели
печатаются в stdout пода Holmes, и без фильтра исследователь читал бы их через
VictoriaLogs MCP. Логи приложения (`apps`) поступают как раньше.

VictoriaLogs MCP (`victoria-logs-mcp 0.2.0`, app `v1.9.0`) — отдельный источник
логов:

```bash
helm repo add vm https://victoriametrics.github.io/helm-charts/
helm repo update

helm upgrade --install vlogs-mcp vm/victoria-logs-mcp \
  --namespace vmks --version 0.2.0 --wait \
  --set 'vl.entrypoint=http://vlogs-victoria-logs-single-server.vmks.svc:9428'
```

MCP-сервер поднимается на `vlogs-mcp-victoria-logs-mcp.vmks.svc:8080`, endpoint
`/mcp`.

### 3. Radar

`skyhook/radar 1.22.1`, MCP включён. VictoriaMetrics подключается через
`traffic.prometheusUrl`. Radar не читает VictoriaLogs — логи приложения он берёт
из Kubernetes.

У Radar есть read-only MCP endpoint `/mcp-readonly`: write-инструментов в нём нет
(`apply_resource`, `patch_resource`, `manage_*`, `delete_resource`). Модель ходит
только в него, чтобы не менять кластер.

`rbac.podLogs=false` закрывает Radar доступ к логам подов: иначе его
ServiceAccount получает cluster-wide `pods/log get` и читает stdout пода Holmes,
куда печатаются ответы модели. Логи приложения исследователь смотрит через
VictoriaLogs MCP.

```bash
helm upgrade --install radar oci://ghcr.io/skyhook-io/charts/radar \
  --namespace radar --create-namespace --version 1.22.1 --wait \
  --set 'mcp.enabled=true' \
  --set 'rbac.podLogs=false' \
  --set 'traffic.prometheusUrl=http://vmsingle-vmks-victoria-metrics-k8s-stack.vmks.svc:8428'
```

`traffic.prometheusUrl` задаётся в вариантах с VictoriaMetrics; в вариантах без неё
он пуст.

### 4. HolmesGPT

`robusta/holmes 0.48.0`. MCP текущего варианта, модель из `terraform.tfvars`. Ключ и
base URL монтируются в под через Secret.

```bash
helm repo add robusta https://robusta-charts.storage.googleapis.com
helm repo update

kubectl create namespace holmes
kubectl apply -f k8s/holmes-llm-credentials.yaml

helm upgrade --install holmes robusta/holmes \
  --namespace holmes --version 0.48.0 --wait \
  -f values/holmes-values.yaml \
  --set 'extraEnvVarsSecrets[0]=holmes-llm-credentials' \
  --set 'modelList.weak.model=openai/deepseek/deepseek-v4.1-flash' \
  --set 'modelList.weak.api_key=envRef:OPENAI_API_KEY' \
  --set 'modelList.weak.api_base=envRef:OPENAI_API_BASE'
```

Варианты расследования переключаются значениями HolmesGPT:

| # | Radar MCP | Встроенные tools HolmesGPT (`kubernetes/*`, `prometheus/metrics`, `bash`, `helm/core`) |
|---|-----------|-------------------------------------------------------------------------------------------------------|
| 1 | —         | —                                                                                                      |
| 2 | да        | —                                                                                                      |
| 3 | —         | да                                                                                                     |
| 4 | да        | да                                                                                                     |

В `values/holmes-values.yaml` по умолчанию встроенные toolsets выключены, Radar MCP
включён (вариант 2). Для варианта 3 встроенные toolsets включаются обратно, для
варианта 1 отключается `mcp_servers.radar`, для варианта 4 — включено и то, и другое.

В HolmesGPT 0.48 по умолчанию включены ещё `robusta`, `internet`, `skills` и
`connectivity_check`. Values выключают и их: иначе у модели появляется поиск в
интернете и скиллы, которых нет в спеке. `kubectl-run` в 0.48 удалён из продукта,
`kube-lineage-extras` и `krew-extras` тоже больше не существуют — их ключи из
values убраны, иначе Holmes пишет предупреждение про несуществующий toolset.

### 5. Mattermost

Mattermost Team Edition ставится через **Mattermost Operator**, БД — внешний
PostgreSQL (CloudNativePG). Сначала PostgreSQL, затем Mattermost. Версии:
`mattermost-operator 1.0.5` (operator `1.25.4`), образ
`mattermost/mattermost-team-edition:11.11.5`.

Namespace и bot token (token применяется до установки Mattermost):

```bash
kubectl create namespace mattermost
kubectl apply -f k8s/mattermost-bot-token.yaml
```

Внешний доступ — Traefik:

```bash
LB_IP="$(terraform output -raw ingress_public_ip)"

helm upgrade --install traefik oci://ghcr.io/traefik/helm/traefik \
  --namespace traefik --create-namespace --version 43.0.0 --wait \
  --set "service.spec.loadBalancerIP=${LB_IP}"
```

PostgreSQL — CloudNativePG в namespace `mattermost` (ставится первым):

```bash
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update

helm upgrade --install cnpg cnpg/cloudnative-pg \
  --namespace cnpg --create-namespace --version 0.29.2 --wait

kubectl apply -f k8s/mattermost-postgres.yaml
kubectl wait --for=condition=Ready cluster/mm-pg -n mattermost --timeout=600s
```

Mattermost Team Edition — оператор:

```bash
helm repo add mattermost https://helm.mattermost.com
helm repo update

helm upgrade --install mattermost-operator mattermost/mattermost-operator \
  --namespace mattermost --version 1.0.5 --wait
```

Custom Resource `Mattermost` (host и пароль БД подставляются из кластера):

```bash
bash k8s/mattermost-apply.sh
kubectl wait --for=jsonpath='{.status.state}'=stable mattermost/mattermost -n mattermost --timeout=600s
```

`k8s/mattermost-apply.sh` создаёт Secret `mattermost-db` из секрета CloudNativePG
`mm-pg-app` и применяет CR `k8s/mattermost.yaml.tpl`. В CR:
`fileStore.local` с `accessModes: ReadWriteOnce` (диски `yc-network-hdd` только
RWO), `podTemplate.securityContext.fsGroup: 2000` (образ работает под uid/gid
`2000`, иначе `permission denied` на PVC), `ingress.ingressClass: traefik`.
`mattermostEnv` разрешает создание ботов и access-токенов
(`MM_SERVICESETTINGS_ENABLEBOTACCOUNTCREATION`, `MM_SERVICESETTINGS_ENABLEUSERACCESSTOKENS`).

Mattermost доступен по адресу `terraform output -raw mattermost_url`
(`http://mattermost.<IP>.sslip.io`); проверка — `/api/v4/system/ping` возвращает
`{"status":"OK"}`.

### 5.1. Демо-сущности (админ, канал, бот)

Через `mattermostEnv`/CR задаются только настройки сервера. Пользователь, команда,
канал и бот — это записи в БД, в `config.json` их нет; создаются через API или
`mmctl`. `mmctl` есть в образе и работает в local mode (`--local`, unix-сокет, без
пароля). Команда `bot create` в local mode запрещена, поэтому бот создаётся как
`user create` → `user convert --bot` → `token generate`.

```bash
ADMIN_PASSWORD='...' BOT_PASSWORD='...' bash k8s/mattermost-demo-setup.sh
```

`k8s/mattermost-demo-setup.sh` идемпотентно создаёт системного админа
(`admin@example.com`), команду `demo`, канал `#holmes-demo`, бота `holmes-bot`,
добавляет бота в команду и канал и кладёт выпущенный токен в Secret
`mattermost-bot-token`. Пароли передаются через переменные окружения, в репозитории
не хранятся.

Первый пользователь в свежем Mattermost тоже становится админом, но скрипт создаёт
его заранее через `mmctl --local` — вручную регистрироваться в UI не нужно.

Секрет `mattermost-bot-token` создаётся Terraform в `k8s/mattermost-bot-token.yaml`
(в `.gitignore`, в git не попадает) и применяется на шаге 5. Скрипт перезаписывает
его актуальным токеном из этого Mattermost: токен из `terraform.tfvars` — для
внешнего бота, в свежем инстансе его нет.

### 6. Приложение

```bash
helm upgrade --install bench-apps ./chart --namespace apps --create-namespace
```

Одно приложение `go-1` — Go-сервис, слушает адрес из `LISTEN_ADDR`.

## Проверка после каждого шага

```bash
kubectl get pods -A
kubectl describe pod -n <ns> <pod>
kubectl logs -n <ns> <pod>
```

## Тестирование

Тестирует человек интерактивно: заходит в Mattermost, тегает бота и ведёт
расследование по приложению `go-1`. Переключение вариантов (Radar вкл/выкл,
встроенные tools HolmesGPT вкл/выкл) — через значения HolmesGPT (см. шаг 4).

Ответы модели и токены в репозиторий не пишутся. Чтобы ответ модели не утёк обратно
к исследователю, закрыты два канала: логи namespace `holmes` в VictoriaLogs (шаг 2)
и cluster-wide `pods/log` у Radar (шаг 3).

## Демо Mattermost

Зайти в канал `#holmes-demo` под своим пользователем, тегнуть бота как обычного
пользователя. Бот забирает сообщение, отдаёт его в HTTP API HolmesGPT и пишет ответ
в тред. Скриншот добавляет человек перед публикацией.

<!-- скриншот демо -->
