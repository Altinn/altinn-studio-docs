---
title: Prosess
description: API-endepunktene som fører en instans gjennom prosessen appen definerer.
toc: true
tags: [api]
weight: 180
---

## Oversikt

Alle apper har en prosessdefinisjon som angir starthendelser, slutthendelser, oppgaver og de tillatte flytene (overgangene) mellom dem.
Appen starter prosessen. Den velger en starthendelse, følger sekvensflyten til den første oppgaven og
oppretter et objekt for den gjeldende oppgaven, som holder på tilstanden til prosessen.

![Flytdiagram for prosessen](./mvp-process.png "Prosess")

En prosess er beskrevet av en prosessmodell i BPMN/XML-notasjon. Hver oppgave har en unik ID, som du bruker til å vise til oppgaven i API-et.

### Prosessmodellen

Hent prosessmodellen til appen.

```http
GET {basePath}/api/v1/meta/process
```

Svaret er BPMN-filen som definerer prosessen.

```xml {linenos=false,hl_lines=[5]}
<bpmn2:process id="Process_1" isExecutable="false">
    <bpmn2:startEvent id="StartEvent_1">
        <bpmn2:outgoing>Flow_1</bpmn2:outgoing>
    </bpmn2:startEvent>
   <bpmn2:task id="Task_1" name="Utfylling">
        <bpmn2:incoming>Flow_1</bpmn2:incoming>
        <bpmn2:outgoing>Flow_2</bpmn2:outgoing>
        <bpmn2:extensionElements>
            <altinn:taskExtension>
                <altinn:taskType>data</altinn:taskType>
            </altinn:taskExtension>
        </bpmn2:extensionElements>
    </bpmn2:task>
    <bpmn2:endEvent id="EndEvent_1">
        <bpmn2:incoming>Flow_2</bpmn2:incoming>
    </bpmn2:endEvent>
    <bpmn2:sequenceFlow id="Flow_1" sourceRef="StartEvent_1" targetRef="data_1" />    
    <bpmn2:sequenceFlow id="Flow_2" sourceRef="Task_1" targetRef="EndEvent_1" />
</bpmn2:process>
```

## Altinn-spesifikke oppgavetyper

I BPMN-definisjonen kan app-utviklere angi Altinn-spesifikke oppgavetyper med `altinn:taskType`.
Typen bestemmer hvordan oppgaven oppfører seg. Foreløpig har vi definert disse:

- *data* - brukeren fyller ut ett eller flere dataelementer, for eksempel ved å laste opp data eller fylle ut skjemaer
- *confirmation* - brukeren bekrefter at opplysningene fra de tidligere oppgavene er riktige
- *feedback* - brukeren venter mens en ekstern tilbakemelding blir lastet opp til instansen

## Hente prosesstilstanden til en instans

```http
GET {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process
```

For en prosess som pågår, kan prosesstilstanden se ut som JSON-en under. Den viser at prosessen startet på et gitt tidspunkt, og at den gjeldende oppgaven er *Task_1*.
Flytnummeret (`flow`) viser rekkefølgen på hendelsene og oppgavene i prosessen.
Den samme oppgaven kan forekomme flere ganger i en prosess hvis en sekvensflyt tillater det.

```json
{
  "started": "2019-09-25T09:32:44.20Z",
  "currentTask": {
    "flow": 2,
    "started": "2019-10-10T32:22.00Z",
    "elementId": "Task_1",
    "name": "Fyll ut",
    "altinnTaskType": "data",
    "validated": {
      "timestamp": "2019-10-04T12:00.00Z",
      "canCompleteTask": true
    }
  }
}
```

For en avsluttet prosess ser svaret slik ut:

```json
{
    "started": "2019-09-25T09:32:44.20Z",
    "startEvent": "StartEvent_1",
    "ended": "2019-10-10T14:01:22.034Z",
    "endEvent": "EndEvent_1"
}
```

## Prosesshendelser

Systemet lager flere prosesshendelser, som du finner i hendelseshistorikken til instansen:

- Start
- StartTask
- EndTask
- End

### Start-hendelsen

```json 
{
    "instanceId": "347829/41e57962-dfb7-4502-a4dd-8da28b0885fc",
    "eventType": "process:Start",
    "processInfo": {
        "started": "2019-09-25T09:32:44.20Z",
        "startEvent": "StartEvent_1"
    },
    "createdDateTime": "2019-10-10T14:01:22.034Z",
}
```

### StartTask-hendelsen

```json {linenos=false,hl_lines=[3]}
{
    "instanceId": "347829/41e57962-dfb7-4502-a4dd-8da28b0885fc",
    "eventType": "process:StartTask",
    "processInfo": {
        "started": "2019-09-25T09:32:44.20Z",
        "startEvent": "StartEvent_1",
        "currentTask": {
            "flow": 2,
            "started": "2019-10-01T13:22.01Z",
            "elementId": "Task_1",
            "name": "Fyll ut MVA rapport",
            "altinnTaskId": "data"
        }
    },
    "createdDateTime": "2019-10-01T13:22.01Z",
}
```

### EndTask-hendelsen

```json {linenos=false,hl_lines=[3]}
{
    "instanceId": "347829/41e57962-dfb7-4502-a4dd-8da28b0885fc",
    "eventType": "process:EndTask",
    "processInfo": {
        "started": "2017-10-01T13:22.00Z",
        "startEvent": "StartEvent_1",
        "currentTask": {
            "flow": 2,
            "started": "2019-10-05T01:11.33Z",
            "elementId": "Task_1",
            "altinnTaskId": "data",
            "ended": "2019-10-05T01:11.33Z"
        }
    },
    "createdDateTime": "2019-10-05T01:11.33Z",
}
```

### End-hendelsen

```json {linenos=false,hl_lines=[3]}
{
    "instanceId": "347829/41e57962-dfb7-4502-a4dd-8da28b0885fc",
    "eventType": "process:EndEvent",
    "processInfo": {
        "started": "2017-10-01T13:22.00Z",
        "startEvent": "StartEvent_1",
        "ended": "2019-10-05T08:15:23.544Z",
        "endEvent": "EndEvent_1"
    },
    "createdDateTime": "2019-10-05T08:15:23.544Z",
}
```

### Hente prosesshistorikken til en instans

Prosesshistorikken til instansen bygger på prosesshendelsene. Eksempelet viser en avsluttet prosess:

```http
GET {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process/history
```

```json
{
    "processHistory": [
        {
            "eventType": "process_StartEvent",
            "elementId": "StartEvent_1",
            "occured": "2020-01-21T13:49:09.3109169Z"
        },
        {
            "eventType": "process_StartTask",
            "elementId": "Task_1",
            "started": "2020-01-21T13:49:09.4264322Z",
            "ended": "2020-01-21T13:49:39.66609Z"
        },
        {
            "eventType": "process_EndEvent",
            "elementId": "EndEvent_1",
            "occured": "2020-01-21T13:49:39.7681248Z"
        }
    ]
}
```

## Starte prosessen

Du starter en prosess ved å sende en POST-forespørsel til start-endepunktet for prosessen.

```http
POST {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process/start[?startEvent=StartEvent_1]
```

Kallet starter prosessen og flytter prosesstilstanden til den første oppgaven etter starthendelsen. Har prosessen mer enn én starthendelse, må klienten velge hvilken den skal starte med, i spørreparameteren `startEvent`.

## Fullføre oppgaven og gå til den neste {#complete-and-move-to-next-task}

Prosesslogikken prøver å fullføre den gjeldende oppgaven og flytter deretter prosessen videre til den neste oppgaven i flyten. Den kan ikke alltid velge den neste oppgaven selv, særlig ikke når det finnes flere å velge mellom. Da må klienten angi ID-en til prosesselementet den vil gå til.

![Flytdiagram for å fullføre en oppgave](./process-completeTask.png "Gå til den neste oppgaven")

```http
PUT {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process/next[?id=Task_2]
```

## Fullføre prosessen

{{% notice info %}}
Apper på versjon 9 har ikke dette endepunktet. Kall `process/next` i stedet, for eksempel for å avslutte en tilbakemeldingsoppgave når systemet ditt har behandlet innsendingen.
{{% /notice %}}

Metoden prøver å fullføre prosessen for en instans. Appen flytter prosessen fra oppgave til oppgave til den når en gyldig sluttilstand.

Er ikke vilkåret for å forlate en oppgave oppfylt, stopper prosessen i den siste gyldige oppgaven. Brukeren må da rette feilen selv og fullføre prosessen.

![Flytdiagram for å fullføre en prosess](./process-completeProcess.png "Fullføre prosessen")

```http
PUT {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process/completeProcess
```


## Hente de neste oppgavene i prosessen

Svaret er en liste over de neste oppgavene og hendelsene prosessen kan gå til fra den gjeldende oppgaven.

```http
GET {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process/next
```

## Starte en oppgave

Står prosessen i en bestemt oppgave, og du vil starte den neste, kan du sende en PUT-forespørsel til next-endepunktet for prosessen. Prosesskontrolleren prøver da å avslutte den gjeldende oppgaven og starte den du ber om, og oppdaterer prosesstilstanden. Du får en feil hvis vilkåret for å forlate den gjeldende oppgaven ikke er oppfylt, eller hvis flyten ikke fører direkte til oppgaven du ber om.

```http
PUT {basePath}/api/v1/instances/347829/41e57962-dfb7-4502-a4dd-8da28b0885fc/process/next?id=Task_2
```
