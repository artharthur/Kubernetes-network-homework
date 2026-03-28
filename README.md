# Домашнее задание: Сетевое взаимодействие в Kubernetes

## Задание 1. Настройка Service (ClusterIP и NodePort)

### 1. Deployment с nginx и multitool (3 реплики)

Манифест: [deployment-multi-container.yaml](deployment-multi-container.yaml)

Multitool переключен на порт 8080 через переменную `HTTP_PORT`, чтобы не конфликтовать с nginx на порту 80.

```bash
kubectl apply -f deployment-multi-container.yaml
```

![deploy 3 replicas](screenshots/deploy-3-replicas.png)

### 2. Service ClusterIP

Манифест: [service-clusterip.yaml](service-clusterip.yaml)

Nginx доступен на порту 9001, multitool на порту 9002.

```bash
kubectl apply -f service-clusterip.yaml
```

Проверка доступности изнутри кластера из отдельного пода:

```bash
kubectl exec multitool-test -- curl -s http://multi-container-svc:9001
kubectl exec multitool-test -- curl -s http://multi-container-svc:9002
```

![clusterip check](screenshots/clusterip-check.png)

### 3. Service NodePort

Манифест: [service-nodeport.yaml](service-nodeport.yaml)

Nginx доступен снаружи кластера на порту 30080.

```bash
kubectl apply -f service-nodeport.yaml
curl -s http://192.168.1.109:30080
```

![nodeport check](screenshots/nodeport-check.png)

---

## Задание 2. Настройка Ingress

### 1. Frontend и Backend

Манифесты:
- [deployment-frontend.yaml](deployment-frontend.yaml)
- [deployment-backend.yaml](deployment-backend.yaml)
- [service-frontend.yaml](service-frontend.yaml)
- [service-backend.yaml](service-backend.yaml)

Frontend — nginx, backend — multitool.

```bash
kubectl apply -f deployment-frontend.yaml -f deployment-backend.yaml -f service-frontend.yaml -f service-backend.yaml
```

### 2. Ingress

Манифест: [ingress.yaml](ingress.yaml)

Включил ingress-контроллер (`microk8s enable ingress`) и создал Ingress с маршрутизацией: `/` → frontend, `/api` → backend.

```bash
kubectl apply -f ingress.yaml
```

Проверка доступа:

```bash
curl -s http://192.168.1.109/
curl -s http://192.168.1.109/api
```

![ingress check](screenshots/ingress-check.png)
