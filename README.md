1. Install Redis and Exporter

```bash
# install statefulset redis
kubectl apply -f redis 

# install redis exporter
helm install redis-exporter prometheus-community/prometheus-redis-exporter -f ./redis-exporter/redis-exporter-values.yaml -n database-monitoring
```

2. Set labels in exporter

```bash
serviceMonitor:
  enabled: true
  apiVersion: "monitoring.coreos.com/v1"
  labels:
    release: monitoring # Here we set the tags when we installed prometheus-stak
```

3. Here
```bash
# helm install monitoring, monitoring this tag
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=<password> \
  --set prometheusOperator.createCustomResourceCustomVerify=false
```

4. Add chart to Grafana
```bash
kubectl apply -f ./redis-prometheus-sample/grafana

# optional
 kubectl apply -f ./redis-prometheus-sample/grafana -n monitoring # monitoring - when install prometheus-stack
```

5. Uninstall
```bash
 helm uninstall redis-exporter -n database-monitoring
```