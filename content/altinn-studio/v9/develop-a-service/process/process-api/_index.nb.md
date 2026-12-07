---
title: Flytte prosessen videre fra et system
linktitle: API-et
description: Slik svarer appen når et system flytter prosessen videre.
toc: true
---

Et system kan flytte prosessen videre med API-et til appen, på samme måte som når brukeren klikker **Send inn**. Det gjelder sluttbrukersystemer som sender inn for brukerne, og systemer hos tjenesteeieren som har behandlet en innsending.

I v9 kjører [prosessmotoren]({{< relref "/altinn-studio/v9/develop-a-service/process" >}}) overgangen, og appen svarer derfor på nye måter.

Stiene på denne siden er relative til adressen til appen, for eksempel `https://{org}.apps.tt02.altinn.no/` i testmiljøet.

## Flytte prosessen videre

```http
PUT {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process/next
```

Appen sjekker tilgangen, kontrollerer dataene og velger vei, som før. Deretter gir den overgangen til prosessmotoren og venter i opptil 100 sekunder på at den blir ferdig. Svaret forteller hvordan det gikk:

| Svar | Betydning |
| --- | --- |
| `200 OK` | Overgangen er ferdig. Svaret har den nye prosesstilstanden, eller hele instansen hvis systemet sendte med `returnInstance=true`. |
| `202 Accepted` | Overgangen er lagret, og prosessen står i en systemoppgave som venter på svar fra et annet system. Svaret har samme form som `200 OK`. Oppgaven fortsetter etter at appen har svart, så [følg med på prosessen](#følge-med-på-prosessen) til den er ferdig. |
| `409 Conflict` | Prosessen kan ikke gå videre nå. [Svaret forteller hvorfor](#når-appen-svarer-409). |
| `500 Internal Server Error` | Har svaret feltet `workflowFailure`, har et steg i overgangen feilet, og prosessmotoren har gitt opp. Har svaret også `processStateChanged: true`, hadde prosessen gått videre før steget feilet, og `processState` viser hvor den står. Systemet kan [starte overgangen på nytt](#starte-en-overgang-som-har-feilet-på-nytt). |
| `504 Gateway Timeout` | Overgangen tok mer enn 100 sekunder, men prosessmotoren [jobber videre](#når-prosessmotoren-bruker-lang-tid). |

### Når prosessmotoren bruker lang tid

Appen venter i opptil 100 sekunder på prosessmotoren. Er overgangen ikke ferdig da, svarer appen `504 Gateway Timeout`, men prosessmotoren fortsetter med overgangen. Svaret ser omtrent slik ut:

```json
{
  "title": "Something went wrong while moving to the next task.",
  "detail": "Timeout while waiting for workflows to complete.",
  "status": 504,
  "workflowFailure": {
    "kind": "timeout"
  }
}
```

Har prosessmotoren allerede lagret at prosessen har gått videre, har svaret også `processStateChanged: true` og `processState`. [Følg med på prosessen](#følge-med-på-prosessen) til `status` er `idle` eller `failed`.

Sender systemet det samme kallet to ganger samtidig, for eksempel ved et dobbeltklikk, blir det bare én overgang. Det andre kallet venter på den første overgangen. Vil systemet prøve på nytt etter et tidsavbrudd, må det hente prosessen først. Kjører overgangen fortsatt, svarer appen `409 Conflict` med `retrying`. Er overgangen ferdig, flytter et nytt kall prosessen ett steg til.

### `completeProcess` finnes ikke lenger

I v8 kunne et system kalle `PUT .../process/completeProcess` for å kjøre prosessen gjennom alle oppgavene som var igjen, helt til slutten. Det endepunktet [finnes ikke i v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade/changes" >}}#vi-har-fjernet-processcompleteprocess). Bruk `process/next` i stedet.

Etter en systemoppgave går prosessen videre av seg selv. Står det bare systemoppgaver igjen, holder det derfor med ett kall til `process/next` for å få prosessen helt til slutten. Står det flere oppgaver igjen som venter på en bruker eller et system, kaller systemet `process/next` én gang for hver av dem.

### Når appen svarer 409

Har svaret feltet `processNextState`, forteller det hvorfor prosessen ikke kan gå videre:

| Verdi | Betydning |
| --- | --- |
| `retrying` | Prosessmotoren holder fortsatt på med en overgang for instansen. Vent, og følg med på prosessen. |
| `resumeRequired` | En overgang har feilet. Noen må starte den på nytt før prosessen kan gå videre. |
| `concurrentTransition` | Et annet kall flyttet prosessen fra den samme tilstanden samtidig, med en annen handling. Hent instansen på nytt, og se om prosessen allerede har gått videre. |
| `instanceChanged` | Instansen endret seg før overgangen startet. Hent instansen på nytt, og prøv igjen. |

Har svaret feltet `processStatus` i stedet, står instansen som opptatt, selv om prosessmotoren ikke holder på med noe for den. Det kan bety at overgangen ble ferdig rett før kallet. Hent instansen på nytt, og prøv igjen. Får systemet det samme svaret igjen, står instansen fast, og systemet kan ikke flytte den videre selv.

Har svaret ingen av disse feltene, betyr `409 Conflict` det samme som før, for eksempel at valideringen feilet.

### Endre data mens prosessmotoren jobber

Mens prosessmotoren jobber med en overgang, er instansen låst. Prøver systemet å endre data i instansen da, svarer appen `409 Conflict`. Vent til overgangen er ferdig, og prøv igjen.

## Følge med på prosessen

```http
GET {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process
```

Svaret har feltet `workflow`, som viser hva prosessmotoren gjør med oppgaven instansen står i:

| Felt | Betydning |
| --- | --- |
| `status` | `idle` når ingenting kjører, `processing` mens en overgang kjører eller en systemoppgave venter, og `failed` når en overgang har feilet. |
| `targetTask` | Oppgaven overgangen er på vei til. |
| `retrying` | `true` mens prosessmotoren venter på å prøve et steg på nytt. |
| `waitingReason` | Hva systemoppgaven venter på, med oppgavens egne ord. |
| `failure` | Hva slags feil det var, og `workflowId`, som er referansen til arbeidsflyten som feilet. |

Hent prosessen med jevne mellomrom til `status` er `idle` eller `failed`. Venter en systemoppgave på svar fra et annet system, kan det ta lang tid. Spør da sjeldnere jo lenger det tar.

Når prosessen er avsluttet, spør ikke appen prosessmotoren, og `status` er alltid `idle`. Systemet ser altså ikke stegene som kjører etter slutten, for eksempel koden appen kjører når prosessen er ferdig, og heller ikke om et av dem feiler. Hendelsen `app.instance.process.completed` kommer først når også disse stegene er ferdige.

Trenger systemet bare den lagrede prosesstilstanden, for eksempel når det henter mange instanser, kan det sende med `includeWorkflowStatus=false`. Da spør ikke appen prosessmotoren, og svaret har ikke feltet `workflow`.

## Starte en overgang som har feilet, på nytt

```http
POST {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process/resume
```

Har en overgang feilet, starter `process/resume` arbeidsflyten på nytt fra steget som feilet. Appen venter og svarer på samme måte som for `process/next`. Systemet trenger de samme rettighetene som for å flytte prosessen videre.

Rett årsaken til feilen først. Ellers feiler arbeidsflyten igjen hvis feilen var varig.

`process/resume` virker ikke når prosessen er avsluttet. Har noe feilet etter at prosessen ble avsluttet, må tjenesteeieren [starte arbeidsflyten på nytt i Altinn Studio]({{< relref "/altinn-studio/v9/manage-a-service/failed-workflows" >}}).

## Følge med gjennom hendelser

Sender appen [hendelser til Altinn Events]({{< relref "/altinn-studio/v9/develop-a-service/integration/events" >}}), går de som egne jobber i bakgrunnen. Et system som følger med på prosessen gjennom hendelser, må tåle at den samme hendelsen kommer mer enn én gang, og at hendelsene kommer i en annen rekkefølge enn stegene i prosessen. Hendelsen `app.instance.process.completed` kommer først når prosessen er ferdig. Feiler en slik jobb, kommer ikke hendelsen før tjenesteeieren har startet jobben på nytt i Altinn Studio.
