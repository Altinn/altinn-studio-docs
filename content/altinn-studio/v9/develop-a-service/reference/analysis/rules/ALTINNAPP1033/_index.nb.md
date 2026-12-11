---
title: "ALTINNAPP1033: oppgaven signerer egne skjemadata som har hjelpefelter"
description: "En oppgave signerer en datamodell som hører til oppgaven selv, og datamodellen har hjelpefelter i appLogic.shadowFields"
weight: 133
---

Denne diagnostikken melder fra når en oppgave i `config/process/process.bpmn` signerer en
datamodell som hører til oppgaven selv, og datamodellen har hjelpefelter. Det gjelder en
datamodell som står i `<altinn:dataTypesToSign>` på oppgaven, har oppgaven i `taskIds` og har
`appLogic.shadowFields` med `prefix`. Det skjer når brukeren fyller ut og signerer skjemaet i
samme oppgave, som i [Signer og send inn]({{< relref "/altinn-studio/v9/develop-a-service/process/signing/how-to/sign-and-submit" >}}).
Meldingen navngir oppgaven og datatypen. Regelen sjekker bare oppgaver en instans kan nå.

Appen fjerner hjelpefeltene når oppgaven er ferdig. Signerte data må være slik de var da
brukeren signerte, ellers stemmer de ikke med signaturen. Appen kan derfor ikke fjerne
hjelpefelter fra data oppgaven har signert.

Kategori `Process`, alvorlighetsgrad **feil**. Regelen stopper altså bygget.

Du retter feilen på en av to måter:

- Fjern hjelpefeltene og `appLogic.shadowFields` fra datamodellen. Data skjemaet bare trenger
  underveis, legger du i en egen datamodell som oppgaven ikke signerer. Den datamodellen kan ha
  hjelpefelter.
- La brukeren signere i en egen signeringsoppgave etter at de har fylt ut skjemaet. Da fjerner
  appen hjelpefeltene når oppgaven med skjemaet er ferdig, før brukeren signerer.

I eksemplene signerer `Task_1` datamodellen `model`.

Feil:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "model",
  "taskIds": ["Task_1"],
  "appLogic": {
    "autoCreate": true,
    "classRef": "Altinn.App.Models.Model",
    "shadowFields": {
      "prefix": "HF_"
    }
  }
}
```

Riktig, med hjelpefeltene i datamodellen `helpers`:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "model",
  "taskIds": ["Task_1"],
  "appLogic": {
    "autoCreate": true,
    "classRef": "Altinn.App.Models.Model"
  }
},
{
  "id": "helpers",
  "taskIds": ["Task_1"],
  "appLogic": {
    "autoCreate": true,
    "classRef": "Altinn.App.Models.Helpers",
    "shadowFields": {
      "prefix": "HF_"
    }
  }
}
```

Se [veiledningen for hjelpefelter]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/shadowfields" >}}).
