# Post-mortem 001: il canary in prod falliva senza che la release fosse difettosa

Data: 2026-12-01. Orari in UTC, ricavati dai log di Flagger (`kubectl -n ingress-nginx logs deploy/flagger`) e da `kubectl -n prod describe canary api`.

## Sintesi

Durante il giorno 4 del lab (rilascio progressivo con Flagger) il canary di `api` in prod è stato annullato quattro volte di fila con l'errore `no values found for nginx metric request-success-rate`. Non era la release a essere difettosa: Flagger non riusciva a leggere da Prometheus la metrica di successo delle richieste, e per sicurezza ha ripristinato la versione stabile. Le cause erano tre, indipendenti, nella catena di misura (ingress, Prometheus, generatore di traffico). Dopo averle corrette il canary è arrivato a `Succeeded` (14:20 UTC).

## Impatto

Nessuno per gli utenti. La versione stabile (`api-primary`) è rimasta in servizio per tutto il tempo e nessuna release difettosa ha ricevuto traffico. Le uniche richieste sul canary erano quelle sintetiche del load tester e i `curl` manuali di verifica. Il ritardo è stato di circa 2,5 ore sul completamento del lab.

Limite di questo documento: lo scenario previsto dal passo 6 (release con `/work` che risponde 500, bloccata dal canary per tasso di successo sotto il 99%) non è stato verificato. Nei log di Flagger non compare nessun rollback dovuto a `request-success-rate` sotto soglia, solo rollback dovuti a metrica assente. Non ho quindi dati di Grafana su richieste con errore 5xx da riportare qui. Va rifatto il passo 6 ora che la misura funziona, e questo documento va integrato con i numeri reali.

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
| 14:10 circa | Corretto il comando del load tester (`hey -host` al posto di `-H 'Host: ...'`). |
| 14:13 - 14:20 | Nuova revisione, pesi 10, 20, 30, 40, 50, `Promotion completed`, `Succeeded`. |

Gli orari indicati con "circa" sono ricostruiti dalla sequenza dei comandi e non dai log, e vanno confermati.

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
| Aggiungere `honorLabels: true` ai values di ingress-nginx in git, così non dipende da un `helm upgrade` fatto a mano | Gabriele | da definire |
| Prima di abilitare un canary: query di prova su Prometheus (`nginx_ingress_controller_requests{namespace="prod"}` deve restituire una serie) e `hey -n 10` dal load tester con risposta `200` | Gabriele | da definire |
| Alert su `kube_pod_status_phase{phase="Pending"}` per più di 10 minuti | Gabriele | da definire |
| Documentare nel README del lab che gli upgrade di ingress-nginx con `hostPort` richiedono `scale 0 -> 1` oppure strategia `Recreate` | Gabriele | da definire |
| Rifare il passo 6 (release con `/work` che risponde 500) e integrare questo post-mortem con i dati di Grafana: richieste con 5xx, tasso di successo osservato, istante del rollback | Gabriele | da definire |
