# Post-mortem 001: il canary in prod falliva senza che la release fosse difettosa

Data: 2026-12-01. Orari in UTC, ricavati dai log di Flagger (`kubectl -n ingress-nginx logs deploy/flagger`) e da `kubectl -n prod describe canary api`.

## Sintesi

Durante il giorno 4 del lab (rilascio progressivo con Flagger) il canary di `api` in prod è stato annullato quattro volte di fila con l'errore `no values found for nginx metric request-success-rate`. Non era la release a essere difettosa: Flagger non riusciva a leggere da Prometheus la metrica di successo delle richieste, e per sicurezza ha ripristinato la versione stabile. Le cause erano tre, indipendenti, nella catena di misura (ingress, Prometheus, generatore di traffico). Dopo averle corrette il canary è arrivato a `Succeeded` (14:20 UTC).

## Impatto

Nessun utente reale: è un lab e il traffico sul canary era solo quello sintetico del load tester e i `curl` manuali. La versione stabile (`api-primary`) è rimasta in servizio per tutto il tempo. Il ritardo è stato di circa 2,5 ore sul completamento del lab.

Un'esposizione limitata alla release difettosa però c'è stata, e non va nascosta. La versione con `/work` che risponde 500 (`d85b11d`, scenario del passo 6) è stata promossa in prod alle 13:44 UTC (PR #25 su `gitops-config`). Flagger l'ha rilevata solo alle 14:13 e ha riavviato l'analisi tre volte (14:14, 14:15, 14:16) perché nel frattempo arrivava la correzione `d3b7f82` (PR #27, 14:15). In quei tre minuti il canary era al peso 10%, quindi circa un decimo del traffico passava dalla versione difettosa. La versione corretta ha concluso l'analisi (`Succeeded`, 14:20).

Limiti di questo documento: l'analisi della versione difettosa non è mai arrivata a un esito, perché è stata sostituita prima. Nei log di Flagger non compare nessun rollback per `request-success-rate` sotto soglia, solo rollback per metrica assente. Non ho quindi numeri di Grafana su richieste con 5xx, né posso dire se il canary avrebbe annullato la release. Lo scenario del passo 6 è stato poi verificato il 2026-12-02 su un cluster ricostruito: vedi [Verifica del passo 6](#verifica-del-passo-6-2026-12-02).

## Cronologia (UTC, 2026-12-01)

| Ora | Evento |
|---|---|
| 11:20 | Il canary `api` in prod passa a `Initialized`. |
| 11:37 | Nuova revisione rilevata, peso 10%. Tre controlli consecutivi senza valori. |
| 11:39 | `Rolling back ... failed checks threshold reached 3`, `Canary failed!`. Prod resta sulla versione stabile. |
| 11:50, 11:58, 12:00 | Tre nuovi tentativi (rilancio manuale con un'annotazione sul Deployment), stesso esito. |
| 11:45 circa | Scoperto che il pod nuovo di ingress-nginx era `Pending` da circa 30 minuti: il controller vecchio, senza metriche, serviva ancora il traffico. Risolto riportando il deployment a 0 e poi a 1 repliche. |
| 11:55 circa | Scoperto che le metriche avevano `namespace="ingress-nginx"` invece di `namespace="prod"`. Risolto con `honorLabels: true` sulla ServiceMonitor. |
| 12:04 | Nuovo tentativo: due controlli senza valori, poi il canary avanza fino al 50%. |
| 13:28 | Un altro rollback per metrica assente. |
| 12:03 | Unita la correzione del load tester (`hey -host` al posto di `-H 'Host: ...'`, PR #23). |
| 13:44 | Promossa in prod la release difettosa `d85b11d`, con `/work` a 500 (PR #25). |
| 14:13 - 14:16 | Flagger rileva la nuova revisione, peso 10%, e riavvia l'analisi tre volte perché arriva la correzione `d3b7f82` (PR #27, 14:15). |
| 14:17 - 14:20 | Pesi 20, 30, 40, 50 sulla versione corretta, `Promotion completed`, `Succeeded`. |

Gli orari indicati con "circa" sono ricostruiti dalla sequenza dei comandi e non dai log, e vanno confermati.

## Verifica del passo 6 (2026-12-02)

Cluster `lab` ricostruito, con `honorLabels: true` in git e i controlli prima del canary eseguiti. Stessa immagine difettosa `d85b11d` (`/work` risponde 500, `/health` 200, verificato con `docker run`), promossa con `promote-prod`. Orari in UTC dagli eventi del Canary. Le metriche vengono da Prometheus, la stessa fonte dei pannelli di Grafana, interrogato con `kubectl get --raw .../proxy/api/v1/query`.

| Ora | Evento |
|---|---|
| 11:44:30 | Unita la PR #39 su `gitops-config`: tag di prod da `0524745` a `d85b11d`. |
| 11:45:02 | `New revision detected! Scaling up api.prod`. |
| 11:45:32 | `Starting canary analysis`, peso 10%. |
| 11:46:32 | `no values found for nginx metric request-success-rate`: la finestra di 1 minuto della metrica non ha ancora dati. |
| 11:47:02 | `success rate 0.00% < 99%`: tutte le richieste al canary rispondono 500. |
| 11:47:32 | `Rolling back api.prod failed checks threshold reached 3`, `Canary failed!`. Peso a 0. |
| 11:49 | PR #40: tag di prod riportato a `0524745`, così git e cluster coincidono. |

Metriche dell'ingress di prod (`nginx_ingress_controller_requests{namespace="prod"}`):

- Quota di 5xx sul totale (rate su 1 minuto): 0% alle 11:46:30, 11,2% alle 11:47:00, 9,8% alle 11:47:30, 0% alle 11:48:30. Corrisponde al 10% di traffico sul canary, che risponde sempre 500.
- Richieste nei 4 minuti fino alle 11:48: 1904 con `200` e circa 234 con `500`.
- Dal rilevamento della revisione al rollback: 2 minuti e 30 secondi. Esposizione: circa 2 minuti al 10% del traffico.

Esito: il canary non è andato oltre il 10% e ha annullato la release, come atteso. `api-primary` è rimasto su `0524745` per tutto il tempo e `/work` di prod ha continuato a rispondere 200. Dopo la PR #40 Flagger non avvia una nuova analisi, perché il Deployment coincide con il primary (`lastAppliedSpec` uguale a `lastPromotedSpec`). La fase del Canary resta `Failed` fino al prossimo rilascio, senza effetti sul traffico.

## Causa radice

Tre problemi in cascata, nessuno nel codice dell'app:

1. **Aggiornamento di ingress-nginx incompleto.** Il controller usa `hostPort` 80/443, che su un nodo può avere un solo pod. Con la strategia `RollingUpdate` il pod nuovo (con le metriche abilitate) non poteva partire finché c'era il vecchio, e il vecchio non si fermava finché il nuovo non era pronto. Il service `ingress-nginx-controller-metrics` non aveva endpoint e Prometheus non raccoglieva nulla.
2. **Etichetta `namespace` sovrascritta.** La ServiceMonitor, con `honorLabels: false`, sostituiva il `namespace` della richiesta con quello del controller. La query di Flagger filtra per `namespace="prod"` e non trovava serie.
3. **Il load tester non raggiungeva l'app.** `hey -H 'Host: prod.localtest.me'` non imposta l'header Host (il client Go lo ignora), quindi le richieste arrivavano all'ingress senza host e ricevevano `404`. Il flag corretto è `-host`. Senza traffico reale sul canary non c'è tasso di successo da misurare.

## Cosa ha funzionato

- Il meccanismo di sicurezza ha fatto la cosa giusta: senza dati, Flagger non promuove, e prod è rimasta sempre sulla versione stabile. Il comportamento "fail closed" ha evitato che una release non misurata arrivasse al 100%.
- Il rollback automatico ha funzionato ogni volta, senza intervento umano.
- La diagnosi è stata rapida appena si è guardato a ogni anello della catena: Flagger, poi Prometheus, poi le serie con le loro etichette, poi il traffico.

## Cosa non ha funzionato

- Nessun controllo verificava che la misura funzionasse prima di mettere il canary in prod. Il primo segnale è stato il fallimento del canary stesso.
- Un `helm upgrade` che non converge (pod `Pending` per 30 minuti) non ha generato nessun avviso.
- Il comando del load tester era copiato da una guida e non è mai stato provato a mano. Un solo `hey -n 10` dal pod del load tester avrebbe mostrato `404` subito.
- Nei primi tentativi sono state cambiate più cose alla volta, e questo ha allungato la diagnosi.

## Azioni correttive

| Azione | Responsabile | Scadenza |
|---|---|---|
| Aggiungere `honorLabels: true` ai values di ingress-nginx in git, così non dipende da un `helm upgrade` fatto a mano | Gabriele | fatto il 2026-12-02 (`lab05-k8s/ingress-values.yaml`, commit `23f9c4c`) |
| Prima di abilitare un canary: query di prova su Prometheus (`nginx_ingress_controller_requests{namespace="prod"}` deve restituire una serie) e `hey -n 10 -c 2` dal load tester con risposta `200` (senza `-c`, `hey` rifiuta `-n 10` perché la concorrenza di default è 50) | Gabriele | eseguito il 2026-12-02 prima della promozione di `0524745`: canary `Succeeded`. Da ripetere a ogni nuovo cluster |
| Alert su `kube_pod_status_phase{phase="Pending"}` per più di 10 minuti | Gabriele | fatto il 2026-12-02: `PodPendingTooLong` in `gitops-config/infrastructure/dev/monitoring/pending-pods-rule.yaml` (PR #38) |
| Documentare nel README del lab che gli upgrade di ingress-nginx con `hostPort` richiedono `scale 0 -> 1` oppure strategia `Recreate` | Gabriele | fatto il 2026-12-02: sezione nel [README del lab](README.md#aggiornare-ingress-nginx-con-hostport) |
| Rifare il passo 6 (release con `/work` che risponde 500) e integrare questo post-mortem con i dati di Grafana: richieste con 5xx, tasso di successo osservato, istante del rollback | Gabriele | fatto il 2026-12-02: vedi [Verifica del passo 6](#verifica-del-passo-6-2026-12-02) |
