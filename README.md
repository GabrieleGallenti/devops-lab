# devops-lab

Piattaforma DevOps costruita in locale (Docker, kind) e su GitHub: dall'app al rilascio in produzione con CI, immagini firmate, GitOps, monitoring e canary. Il percorso di studio completo è in [PIANO.md](PIANO.md).

```mermaid
flowchart LR
  A[PR] --> B[CI: test e scansione]
  B --> C[Immagine firmata]
  C --> D[PR su gitops-config]
  D --> E[Flux su dev]
  E --> F[Promozione approvata]
  F --> G[Canary in prod]
```

## Repository del progetto

- [lab01-app](https://github.com/GabrieleGallenti/lab01-app): app FastAPI e pipeline CI/CD
- [gitops-config](https://github.com/GabrieleGallenti/gitops-config): chart Helm e configurazione di Flux

## Lab

- [Lab 01-02: CI/CD e supply chain](https://github.com/GabrieleGallenti/lab01-app)
- [Lab 03-04: Terraform e rete](lab03-terraform/)
- [Lab 05: Kubernetes (kind) e Helm](lab05-k8s/)
- [Lab 06-08: GitOps, secrets, OpenShift](devops-lab/lab07-openshift/README.md)
- Lab 09-11: IIS, troubleshooting, script (repo `lab09-iis` privato)
- [Lab 12-13: monitoring e release](lab13-release/README.md)

## Cosa ho imparato, cosa mi ha bloccato, cosa rifarei

### Lab 01-02: CI/CD e supply chain
- Imparato: _da completare_
- Bloccato: _da completare_
- Rifarei diversamente: _da completare_

### Lab 03-04: Terraform e rete
- Imparato: _da completare_
- Bloccato: _da completare_
- Rifarei diversamente: _da completare_

### Lab 05: Kubernetes (kind) e Helm
- Imparato: _da completare_
- Bloccato: _da completare_
- Rifarei diversamente: _da completare_

### Lab 06-08: GitOps, secrets, OpenShift
- Imparato: _da completare_
- Bloccato: _da completare_
- Rifarei diversamente: _da completare_

### Lab 09-11: IIS, troubleshooting, script
- Imparato: _da completare_
- Bloccato: _da completare_
- Rifarei diversamente: _da completare_

### Lab 12-13: monitoring e release
- Imparato: una release progressiva è affidabile quanto la sua misura. Prima di affidarsi a un canary bisogna verificare ogni anello della catena (ingress, Prometheus, etichette, traffico). Un `helm test` con rollback automatico in Flux annulla da solo un cambio errato.
- Bloccato: il canary falliva con `no values found` per tre cause indipendenti (upgrade di ingress-nginx incompleto per via di `hostPort`, etichetta `namespace` sovrascritta dalla ServiceMonitor, `hey -H 'Host:'` che dà 404). Dettagli in [postmortem-001](lab13-release/postmortem-001.md).
- Rifarei diversamente: provare a mano ogni anello (query su Prometheus, `hey -n 10` dal load tester) prima di abilitare il canary, e tenere in git tutti i values degli `helm upgrade`.

## Cosa rifarei diversamente

_da completare_
