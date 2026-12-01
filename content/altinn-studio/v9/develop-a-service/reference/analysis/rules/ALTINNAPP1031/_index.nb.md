---
title: "ALTINNAPP1031: signeringsoppgaven krever ingen signatur"
description: "En signeringsoppgave krever ingen signatur, fordi verken runDefaultValidator eller minCount på signaturdatatypen gjelder i oppgaven"
weight: 131
---

Denne diagnostikken melder fra når en signeringsoppgave i `config/process/process.bpmn` ikke
krever noen signatur. Meldingen navngir oppgaven, sier hva som mangler, og hvordan du retter det.
Regelen sjekker bare signeringsoppgaver en instans kan nå.

En signeringsoppgave krever signatur når standardvalidatoren kjører og har noe å kreve.
Standardvalidatoren kontrollerer at alle som skal signere, har signert, og at antallet signaturer
er minst `minCount` på signaturdatatypen.

Kategori `Process`, alvorlighetsgrad **advarsel**. Det er en advarsel fordi appen kan ha en egen
validator som krever signaturene.

Du retter det slik:

- Sett `<altinn:runDefaultValidator>` til `true` i `<altinn:signatureConfig>`.
- Sett `minCount` på signaturdatatypen til antallet signaturer oppgaven trenger, minst 1, og `maxCount` til minst like mange.

Krever en egen validator i appen signaturene, kan du undertrykke advarselen.

Når du legger til en signeringsoppgave i Altinn Studio Designer, setter Designer opp begge
deler for deg.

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
