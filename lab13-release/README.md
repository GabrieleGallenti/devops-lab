# Lab 12-13: monitoring e release

Metriche, log e alert sul cluster kind, e un flusso di rilascio completo dal commit alla produzione.

## Architettura

- Prometheus, Alertmanager e Grafana (kube-prometheus-stack, installato con Flux) raccolgono le metriche. Loki e Promtail raccolgono i log dei pod.
- Un `ServiceMonitor` e una `PrometheusRule` in `gitops-config` fanno leggere le metriche dell'API e scattare l'alert `ApiHighErrorRate` (oltre il 5% di 5xx per 2 minuti).
- Il tag dell'immagine è separato per ambiente: la CI aggiorna solo dev, il workflow manuale `promote-prod` apre una PR sul tag di prod.
- Flux applica le release. Un `helm test` (smoke test su `/health`) fallito fa tornare Flux alla release precedente.
- In prod Flagger sposta il traffico a gradini (10% ogni 30 secondi, fino al 50%) sul nuovo Deployment, misura `request-success-rate` su Prometheus e annulla se scende sotto il 99%.

## Comandi principali

```bash
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
helm test api -n dev
gh workflow run promote-prod --repo GabrieleGallenti/gitops-config -f tag=<sha>
kubectl -n prod get canary api -w
```

## Errori incontrati

Il racconto completo del canary annullato per metrica assente è in [postmortem-001.md](postmortem-001.md). Altri errori e soluzioni:

- `ruff` bloccava la CI con `F401` (import `HTTPException` non usato) e `I001` (import non ordinati) dopo aver aggiunto o tolto l'endpoint di prova.
- Il secret `GITOPS_TOKEN` era scaduto e il job `promote` falliva con `Bad credentials`.
- La patch con il tag dell'immagine aveva sostituito `replicaCount` invece di essere aggiunta, e il pod nuovo andava in `ImagePullBackOff`.
- `helm test` non esisteva nella release finché Flux non ha ricevuto `reconcileStrategy: Revision`, e poi falliva per una NetworkPolicy senza la regola `podSelector: {}`.
- Prod non partiva perché mancava il Namespace `prod` e il secret `db`.
