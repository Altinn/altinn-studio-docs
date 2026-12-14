---
title: Skjule instanser
linktitle: Skjule instanser
description: Slik skjuler du instanser fra innboksen
weight: 200
tags: [Reviewed]
---

For apper med en sammensatt prosess kan det være nyttig å skjule instansene fra innboksen i deler av prosessen eller i hele prosessen.

Innboksen viser ikke skjulte instanser, men dialogen finnes fortsatt i API-et til Dialogporten.

## Konfigurasjon

Du setter opp skjulingen med `messageBoxConfig` og `hideSettings` i `App/config/applicationmetadata.json`. `hideSettings` har to egenskaper. Bruk bare én av dem om gangen.

| Navn | Beskrivelse |
| --- | --- |
| `hideOnTask` | En liste med oppgaver. Instansen er skjult mens den står i en av dem. |
| `hideAlways` | Er verdien `true`, er instansen alltid skjult. |

Endrer du innstillingene, gjelder de også instanser som finnes fra før. Det skjer neste gang Altinn synkroniserer instansen med Dialogporten, det vil si neste gang noe på instansen endrer seg. Har du slått av synkroniseringen med `disableSync` i [`syncAdapterSettings`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/messagebox/advanced-sync" >}}), endrer ikke innboksen seg.

Er instansen alltid skjult, viser ikke appen lenken tilbake til innboksen, verken øverst i skjemaet eller på kvitteringen.

## Eksempler

Instansene er skjult i `Task_1` og `Task_3`, men innboksen viser dem i alle de andre stegene i prosessen:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"messageBoxConfig": {
  "hideSettings": {
    "hideOnTask": ["Task_1", "Task_3"]
  }
}
```

Innboksen viser aldri instansene:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"messageBoxConfig": {
  "hideSettings": {
    "hideAlways": true
  }
}
```
