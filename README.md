### Resources
* https://tech-insider.org/kubernetes-helm-chart-tutorial-deploy-applications-2026/

### Start cluster
```shell
minikube start
```

### Verify Helm chart is correct
```shell
helm lint .
```

### Generate full YAML file (Optional)
```shell
helm template test-app . --debug > rendered.yaml
```

### Install
```shell
helm install test-app . --namespace demo --create-namespace
```

### Upgrade cluster
```shell
helm upgrade test-app . --namespace demo --set configMap.POSTGRES_PASSWORD=postgres
```

### Uninstall cluster
```shell
helm uninstall test-app --namespace demo
```

### Stop cluster
```shell
minikube delete
```