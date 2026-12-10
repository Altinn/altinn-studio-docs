---
title: "ALTINNAPP1031: signeringsoppgaven krever ingen signatur"
description: "En signeringsoppgave krever ingen signatur, fordi ingen minCount over 0 på signaturdatatypen gjelder i oppgaven, eller fordi oppgaven deler signaturdatatype med en tidligere oppgave"
weight: 131
---

Denne diagnostikken melder fra når en signeringsoppgave i `config/process/process.bpmn` ikke
krever noen signatur. Meldingen navngir oppgaven, sier hva som mangler, og hvordan du retter det.
Regelen sjekker bare signeringsoppgaver en instans kan nå.

En signeringsoppgave krever signatur når `minCount` på signaturdatatypen er minst 1, og denne
`minCount` gjelder i oppgaven. Den gjelder i oppgaven når

- `<altinn:runDefaultValidator>` er `true` i `<altinn:signatureConfig>`, eller
- `taskIds` på signaturdatatypen inneholder oppgaven

Regelen melder også fra når en signeringsoppgave bruker samme signaturdatatype som en tidligere
oppgave. En tidligere oppgave er

- en signeringsoppgave som en instans kan gå videre fra til denne uten å avslå den, eller
- en oppgave av en annen type med `<altinn:signatureConfig>` som en instans kan gå videre fra til
  denne

En tidligere oppgave teller ikke når `taskIds` på signaturdatatypen inneholder andre oppgaver,
men ikke den. En sekvensflyt som en gateway rett etter en signeringsoppgave bare tar ved `reject`
(`["equals", ["gatewayAction"], "reject"]`), teller ikke. To alternative signeringsoppgaver
som begge sender instansen tilbake til skjemaet ved `reject`, kan derfor dele signaturdatatype.

Regelen er litt annerledes i v8. Der sjekker den alle signeringsoppgavene i
`config/process/process.bpmn`, og `minCount` gjelder i oppgaven når `<altinn:runDefaultValidator>`
er `true`, eller når `taskId` på signaturdatatypen er oppgaven. Regelen melder også fra når `<altinn:signatureDataType>` er tom eller oppgir en id
som ikke er id-en til en datatype i `config/applicationmetadata.json`, og `<altinn:runDefaultValidator>` ikke er
`true`. Da setter du `<altinn:signatureDataType>` til id-en til datatypen oppgaven lagrer signaturene i.

Kategori `Process`, alvorlighetsgrad **advarsel**. Det er en advarsel fordi appen kan ha en egen
validator som krever signaturene.

Du retter det slik:

- Sett `<altinn:runDefaultValidator>` til `true` i `<altinn:signatureConfig>`.
- Sett `minCount` på signaturdatatypen til det minste antallet signaturer oppgaven trenger, minst 1. `maxCount` må være 0, som betyr ingen øvre grense, eller minst like høy som `minCount`.
- Gi oppgaven en egen signaturdatatype hvis den deler signaturdatatype med en tidligere oppgave.

Når du legger til en signeringsoppgave i Altinn Studio Designer, setter Designer
`runDefaultValidator` og `minCount` for deg, og gir oppgaven en egen signaturdatatype.

Krever en egen validator i appen signaturene i alle signeringsoppgavene, kan du undertrykke
advarselen. Legg da til `ALTINNAPP1031` i `NoWarn` i prosjektfilen. `NoWarn` slår av regelen for
hele appen, så gjør det bare når alle signeringsoppgavene er dekket. Sjekk det på nytt hver gang du
endrer prosessen:

{{< code-title >}}
App/App.csproj
{{< /code-title >}}

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ALTINNAPP1031</NoWarn>
</PropertyGroup>
```

Riktig:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<altinn:signatureConfig>
  <altinn:dataTypesToSign>
    <altinn:dataType>model</altinn:dataType>
  </altinn:dataTypesToSign>
  <altinn:signatureDataType>signatures</altinn:signatureDataType>
  <altinn:runDefaultValidator>true</altinn:runDefaultValidator>
</altinn:signatureConfig>
```

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "signatures",
  "allowedContentTypes": ["application/json"],
  "allowedContributors": ["app:owned"],
  "actionRequiredToRead": "signature-access",
  "actionRequiredToWrite": "signature-access",
  "minCount": 1
}
```

Se [referansen for signeringsoppgaven]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}}).
