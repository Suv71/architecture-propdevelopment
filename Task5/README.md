# Управление сетевыми политиками Kubernetes

```bash

# Создание тестовых сервисов

kubectl run front-end-app --image=nginx --labels role=front-end --expose --port 80
kubectl run back-end-api-app --image=nginx --labels role=back-end-api --expose --port 80
kubectl run admin-back-end-api-app --image=nginx --labels role=admin-back-end-api --expose --port 80
kubectl run admin-front-end-app --image=nginx --labels role=admin-front-end--expose --port 80

# Порименение политик из файла
kubectl apply -f non-admin-api-allow.yaml

# Просмотреть все сетевые политики
kubectl get networkpolicies --all-namespaces

# Детальная информация о политиках
kubectl describe networkpolicy api-allow -n default
kubectl describe networkpolicy admin-api-allow -n default
```
