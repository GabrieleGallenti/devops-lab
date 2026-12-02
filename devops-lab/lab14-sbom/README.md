# Lab 14: SBOM e scansione delle vulnerabilità

Genera la distinta dei componenti (SBOM) dell'immagine `lab01` e la scansiona per cercare CVE note.

## Comandi

```bash
# SBOM in due formati
syft lab01:2.0.0 -o cyclonedx-json=sbom.cdx.json -o spdx-json=sbom.spdx.json

# scansione dell'SBOM, senza rileggere l'immagine
grype sbom:./sbom.cdx.json -o table > grype-after.txt
```

Non usare `grype ... | head`: `head` chiude la pipe e grype stampa `ERROR ... The pipe has been ended`. Il report è corretto, l'errore è solo della pipe.

## File

| File | Contenuto |
|---|---|
| `sbom-before.*.json`, `grype-before.txt` | immagine `lab01:1.0.0`, vecchia di 5 settimane |
| `sbom.*.json`, `grype-after.txt` | immagine `lab01:2.0.0`, ricostruita |

## Risultato

Conteggi dei match dal JSON di grype:

| | prima | dopo |
|---|---|---|
| Match totali | 486 | 423 |
| Critical | 5 | 2 |
| High | 138 | 120 |
| Con fix disponibile | 133 | 70 |
| Senza fix (Debian "won't fix") | 353 | 353 |

La base era già `python:3.12-slim`, quindi cambiarla non serviva. La riduzione viene da due modifiche al `Dockerfile` di `lab01-app`:

- `docker build --pull`: scarica la base aggiornata (python 3.12.15 → 3.12.16, openssl 3.5.7 → 3.5.9).
- `apt-get upgrade -y` nello stesso `RUN` dell'`update`, prima di `USER 10001`. Dopo `USER` il comando girerebbe senza root e fallirebbe.

## Cosa resta

- **353 match "won't fix"**: pacchetti Debian (systemd, shadow, libzstd) per cui Debian non rilascia correzioni. Non si risolvono con un rebuild. Servirebbe una base senza questi pacchetti (distroless o Alpine), a costo di compatibilità da verificare.
- **70 con fix**: la correzione esiste a monte ma non è ancora nel pacchetto Debian o nella base. Si rivalutano a ogni rebuild.
- Il rischio reale è più basso del conteggio. Molti pacchetti, come systemd, non sono raggiungibili dall'app. Per dare la priorità conviene ordinare per EPSS, non per severità.
- Gli avvisi "EOL distro" di grype indicano metadati di distro incompleti nell'SBOM: i dati possono essere parziali.
