# kubernetes

To start:
- Open Docker desktop
- type minikube start
- minikube tunnel -c
- kubectl port-forward svc/api-service 8080:80
Open http://synchat.internal/ in a browser.

changed files must be applied and use:

kubectl proxy too!
