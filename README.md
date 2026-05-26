# kubernetes

To start:
- Open Docker desktop
- type minikube start
- minikube tunnel -c

kubectl port-forward svc/envoy-default-app-gateway-7e01cf4f -n envoy-gateway-system 8080:80
changed files must be applied

kubectl port-forward svc/api-service 8080:80
