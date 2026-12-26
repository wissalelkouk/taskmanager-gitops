# Requêtes PromQL pour les dashboards Grafana

| Panneau | Requête |
|---|---|
| Requêtes/s par service | `sum(rate(http_requests_total[1m])) by (service)` |
| Taux d'erreurs 5xx (%) | `100 * sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))` |
| Latence p95 | `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))` |
| Pods disponibles | `kube_deployment_status_replicas_available{namespace="app"}` |
| CPU par pod | `sum(rate(container_cpu_usage_seconds_total{namespace="app"}[5m])) by (pod)` |
| Mémoire par pod | `sum(container_memory_working_set_bytes{namespace="app"}) by (pod)` |
| Service up (1/0) | `up{namespace="app"}` |

Création : Grafana → Dashboards → New → Add visualization → source Prometheus → coller la requête.
Export : Dashboard → Share → Export → JSON, puis commiter dans `monitoring/dashboards/`.
