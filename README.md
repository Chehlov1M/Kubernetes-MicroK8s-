# Домашнее задание: Хранение в K8s

**Цель работы:** освоить работу с хранилищами в Kubernetes: обмен данными между контейнерами в поде (emptyDir), PersistentVolume/PersistentVolumeClaim, StorageClass с ручным провижинингом.

**Стек:** Kubernetes (MicroK8s), `kubectl`, образы `busybox`, `wbitt/network-multitool`.

## Подготовка окружения

Перед запуском манифестов убедитесь, что:

- MicroK8s установлен и кластер готов: `microk8s status --wait-ready`
- `kubectl` настроен: `sudo snap alias microk8s.kubectl kubectl`
- Пользователь добавлен в группу `microk8s`: `sudo usermod -a -G microk8s $USER`
- Созданы директории на ноде для hostPath (это важно для PV):

```bash
sudo mkdir -p /data/pv-local /data/pv-sc
sudo chmod 777 /data/pv-local /data/pv-sc
```

---

## Задание 1. Volume: обмен данными между контейнерами

### Что сделано

Развёрнут Deployment с двумя контейнерами (`busybox` и `multitool`) в одном поде, которые используют общий том типа `emptyDir` для обмена данными. Контейнер `busybox` пишет строку в файл каждые 5 секунд, контейнер `multitool` читает этот файл в реальном времени.

### Манифесты

Файл: `containers-data-exchange.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-exchange
spec:
  replicas: 1
  selector:
    matchLabels:
      app: data-exchange
  template:
    metadata:
      labels:
        app: data-exchange
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - >
            while true; do
              echo "$(date) hello from busybox" >> /data/shared-file.txt;
              sleep 5;
            done
        volumeMounts:
        - name: shared-data
          mountPath: /data
      - name: multitool
        image: wbitt/network-multitool
        volumeMounts:
        - name: shared-data
          mountPath: /data
      volumes:
      - name: shared-data
        emptyDir: {}
```

### Демонстрация и скриншоты

1. **Применение манифеста и проверка подов:**

```bash
kubectl apply -f containers-data-exchange.yaml
kubectl get pods -l app=data-exchange
```

*Скриншот:* список подов, статус `Running`.

2. **Описание пода (проверка маунтов):**

```bash
kubectl describe pod -l app=data-exchange
```

*На скриншоте:* в секции `Volumes` виден `shared-data` типа `emptyDir`, в `Containers` у обоих контейнеров — `volumeMounts` на `/data`.

3. **Чтение файла в реальном времени:**

```bash
POD=$(kubectl get pod -l app=data-exchange -o name)
kubectl exec $POD -c multitool -- tail -f /data/shared-file.txt
```

*Скриншот:* вывод `tail -f`, где строки появляются каждые 5 секунд.

---

## Задание 2. PV и PVC

### Что сделано

Созданы PersistentVolume и PersistentVolumeClaim. Deployment использует PVC для доступа к данным. Продемонстрировано поведение PV при удалении Deployment и PVC, а также после удаления самого PV. Политика `Retain` позволяет увидеть, что данные остаются на диске.

### Манифесты

Файл: `pv-pvc.yaml`

```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-local
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /data/pv-local
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-local
spec:
  volumeName: pv-local
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-exchange-pvc
spec:
  replicas: 1
  selector:
    matchLabels:
      app: data-exchange-pvc
  template:
    metadata:
      labels:
        app: data-exchange-pvc
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - >
            while true; do
              echo "$(date) hello from pv" >> /data/pv-file.txt;
              sleep 5;
            done
        volumeMounts:
        - name: pv-storage
          mountPath: /data
      - name: multitool
        image: wbitt/network-multitool
        volumeMounts:
        - name: pv-storage
          mountPath: /data
      volumes:
      - name: pv-storage
        persistentVolumeClaim:
          claimName: pvc-local
```

### Демонстрация и скриншоты (по шагам)

1. **Создание ресурсов и проверка статуса:**

```bash
kubectl apply -f pv-pvc.yaml
kubectl get pv,pvc
kubectl get pods
```

*Скриншот:* PV в статусе `Available`, PVC — `Bound`.

2. **Проверка маунтов в поде:**

```bash
kubectl describe pod -l app=data-exchange-pvc
```

*Скриншот:* `volumeMounts` и привязка к PVC.

3. **Чтение данных в реальном времени:**

```bash
POD=$(kubectl get pod -l app=data-exchange-pvc -o name)
kubectl exec $POD -c multitool -- tail -f /data/pv-file.txt
```

*Скриншот:* строки появляются каждые 5 секунд.

4. **Удаление Deployment и PVC:**

```bash
kubectl delete deployment data-exchange-pvc
kubectl delete pvc pvc-local
kubectl describe pv pv-local
```

*Скриншот:* статус PV — `Released`, в описании есть `claimRef` (он мешает повторному бинду).

5. **Проверка данных на ноде:**

```bash
ls -la /data/pv-local
cat /data/pv-local/pv-file.txt
```

*Скриншот:* файл существует, данные сохранились.

6. **Удаление PV и повторная проверка:**

```bash
kubectl delete pv pv-local
ls -la /data/pv-local
cat /data/pv-local/pv-file.txt
```

*Скриншот:* директория и файл остались на диске.

### Пояснения (для зачёта)

- **Почему PV стал `Released`?** Политика `Retain` запрещает автоматическое удаление данных. После отвязки PVC Kubernetes помечает PV как `Released`, но не очищает диск. Повторно использовать PV можно только после сброса `claimRef` (например, `kubectl patch pv pv-local -p '{"spec":{"claimRef": null}}'`).
- **Почему файл остался после удаления PV?** PV — это объект Kubernetes (запись в etcd), а не само хранилище. При `hostPath` данные лежат на диске ноды, и удаление PV не трогает файлы. Данные удаляются только при политике `Delete` с динамическим провижинингом — и то, если провижинер поддерживает очистку.

---

## Задание 3. StorageClass

### Что сделано

Создан StorageClass с `provisioner: kubernetes.io/no-provisioner` и режимом `WaitForFirstConsumer`. Для него вручную создан PV, который привязывается к PVC только после появления пода на конкретной ноде.

### Манифесты

Файл: `sc.yaml`

```yaml
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: sc-local
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-sc
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: sc-local
  hostPath:
    path: /data/pv-sc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-sc
spec:
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: sc-local
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-exchange-sc
spec:
  replicas: 1
  selector:
    matchLabels:
      app: data-exchange-sc
  template:
    metadata:
      labels:
        app: data-exchange-sc
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - >
            while true; do
              echo "$(date) hello from sc" >> /data/sc-file.txt;
              sleep 5;
            done
        volumeMounts:
        - name: sc-storage
          mountPath: /data
      - name: multitool
        image: wbitt/network-multitool
        volumeMounts:
        - name: sc-storage
          mountPath: /data
      volumes:
      - name: sc-storage
        persistentVolumeClaim:
          claimName: pvc-sc
```

### Демонстрация и скриншоты

1. **Создание SC, PV, PVC:**

```bash
kubectl apply -f sc.yaml
kubectl get sc,pv,pvc
```

*Скриншот до запуска пода:* PVC в статусе `Pending` (ожидает потребителя).

2. **Запуск пода и бинд PVC:**

```bash
kubectl get pods
kubectl get pvc
```

*Скриншот после запуска:* PVC переходит в `Bound` благодаря `WaitForFirstConsumer`.

3. **Чтение данных:**

```bash
POD=$(kubectl get pod -l app=data-exchange-sc -o name)
kubectl exec $POD -c multitool -- tail -f /data/sc-file.txt
```

*Скриншот:* новые строки каждые 5 секунд.

### Пояснение

`WaitForFirstConsumer` означает, что PVC не будет привязан к PV, пока не появится под, который его запрашивает. Это полезно, когда нужно привязать том к конкретной ноде (например, local storage). Без пода PVC остаётся в `Pending`.

---

## Чек-лист для проверки

- [ ] Все манифесты в репозитории: `containers-data-exchange.yaml`, `pv-pvc.yaml`, `sc.yaml`.
- [ ] Скриншоты для каждого шага (особенно `describe`, статусы PV/PVC, вывод `tail -f`).
- [ ] Пояснения по поведению PV при `Retain` и после удаления.
- [ ] Демонстрация работы `WaitForFirstConsumer` (PVC до и после запуска пода).

---

## Очистка ресурсов

После сдачи работы удалите ресурсы, чтобы не занимать место:

```bash
kubectl delete deployments,pvc,pv,storageclasses --all
```

> **Важно:** файлы на диске (`/data/pv-local`, `/data/pv-sc`) останутся — их нужно удалить вручную, если они больше не нужны:

```bash
sudo rm -rf /data/pv-local/* /data/pv-sc/*
```
