# ClickHouse в Kubernetes

Простое автоматическое развертывание single-инсталляции ClickHouse в Kubernetes.

## Описание

Данное решение разворачивает один экземпляр ClickHouse в Kubernetes кластере с возможностью легкой настройки версии и пользователей.

## Структура проекта
```
clickhouse-k8s/
├── README.md              # Этот файл с документацией
└── manifests/             # Kubernetes манифесты
    ├── configmap.yaml     # Конфигурация ClickHouse
    ├── secret.yaml        # Пароли пользователей (в base64)
    ├── pvc.yaml          # Постоянное хранилище для данных
    ├── deployment.yaml    # Развертывание ClickHouse
    └── service.yaml       # Сервис для доступа к ClickHouse
```

## Предварительные требования

- Kubernetes кластер (minikube, kind, или облачный)
- kubectl установлен и настроен
- Доступ к кластеру с правами на создание ресурсов

## Быстрый старт

### 1. Развертывание

Применить все манифесты одной командой:
```bash
kubectl apply -f manifests/
```

### 2. Проверка статуса

Проверить, что под запустился:
```bash
kubectl get pods -l app=clickhouse
```

Дождаться статуса `Running` и `READY 1/1`.

### 3. Подключение к ClickHouse

Пробросить порт для локального доступа:
```bash
kubectl port-forward service/clickhouse 8123:8123
```

Теперь ClickHouse доступен по адресу: `http://localhost:8123`

### 4. Проверка работы

Открыть в браузере:
```
http://localhost:8123/play
```

Или из командной строки:
```bash
curl http://localhost:8123/
```

## Настройка параметров

### Изменение версии ClickHouse

1. Открыть файл `manifests/deployment.yaml`
2. Найти строку с `image: clickhouse/clickhouse-server:23.8`
3. Изменить версию на нужную (например, `24.1`, `23.12` и т.д.)
4. Применить изменения:
```bash
kubectl apply -f manifests/deployment.yaml
kubectl rollout restart deployment/clickhouse
```

#### Изменение паролей существующих пользователей

1. Сгенерировать SHA256 хеш нового пароля:
```bash
echo -n 'новый_пароль' | sha256sum | awk '{print $1}'
```

2. Открыть `manifests/configmap.yaml`
3. Найти соответствующего пользователя и заменить значение `password_sha256_hex`
4. Применить изменения:
```bash
kubectl apply -f manifests/configmap.yaml
kubectl rollout restart deployment/clickhouse
```

#### Добавление новых пользователей

1. Сгенерировать SHA256 хеш пароля:
```bash
echo -n 'пароль_нового_пользователя' | sha256sum | awk '{print $1}'
```

2. Открыть `manifests/configmap.yaml`
3. В секции `<users>` добавить нового пользователя по примеру:
```xml

 <новый_пользователь>
    <password_sha256_hex>ВАШ_ХЕШ_ЗДЕСЬ</password_sha256_hex>
    <networks>
        <ip>::/0</ip>
    </networks>
    <profile>default</profile>
    <quota>default</quota>
</новый_пользователь>

```

4. Применить изменения:
```bash
kubectl apply -f manifests/configmap.yaml
kubectl rollout restart deployment/clickhouse
```

#### Удаление пользователей

1. Открыть `manifests/configmap.yaml`
2. Удалить блок соответствующего пользователя
3. Применить изменения:
```bash
kubectl apply -f manifests/configmap.yaml
kubectl rollout restart deployment/clickhouse
```

## Подключение к базе данных

### Через clickhouse-client

Войти в под:
```bash
kubectl exec -it $(kubectl get pod -l app=clickhouse -o jsonpath='{.items[0].metadata.name}') -- clickhouse-client -u admin --password admin123
```

### Через HTTP API
```bash
curl -u admin:admin123 'http://localhost:8123/?query=SELECT version()'
```

### Через драйверы

- **Host:** `localhost` (при port-forward) или `clickhouse.default.svc.cluster.local` (внутри кластера)
- **HTTP Port:** `8123`
- **Native Port:** `9000`
- **Пользователь:** `admin` или `readonly_user`
- **Пароль:** соответствующий пароль из Secret

## Управление

### Просмотр логов
```bash
kubectl logs -f -l app=clickhouse
```

### Удаление развертывания
```bash
kubectl delete -f manifests/
```

**Внимание:** Это удалит все данные! Для сохранения данных сделайте backup перед удалением.

## Возможные проблемы

### Pod в статусе Pending

Проверить PVC:
```bash
kubectl get pvc
```

Если PVC в статусе `Pending`, возможно нужно указать `storageClassName` в `manifests/pvc.yaml`.

Посмотреть доступные классы хранилища:
```bash
kubectl get storageclass
```

### Pod постоянно перезапускается

Проверить логи:
```bash
kubectl logs -l app=clickhouse --tail=100
```

Проверить ресурсы кластера:
```bash
kubectl describe pod -l app=clickhouse
```

## Дополнительная информация (Документация)

- [Документация ClickHouse](https://clickhouse.com/docs)
- [Docker образы ClickHouse](https://hub.docker.com/r/clickhouse/clickhouse-server)
- [Kubernetes документация](https://kubernetes.io/docs/)