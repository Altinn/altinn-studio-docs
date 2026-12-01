---
title: "ALTINNAPP1032: signeringsdatatypen må kreve en handling for å lese og skrive"
description: "En datatype for signaturer eller signeringsstatus mangler actionRequiredToRead eller actionRequiredToWrite"
weight: 132
---

Denne diagnostikken melder fra når en signeringsoppgave i `config/process/process.bpmn` lagrer
signaturer eller signeringsstatus i en datatype som mangler `actionRequiredToRead`,
`actionRequiredToWrite` eller begge. Det gjelder datatypene i `signatureDataType` og
`signeeStatesDataTypeId` i `<altinn:signatureConfig>`. Meldingen navngir oppgaven, datatypen
og hva datatypen mangler.

Når datatypen krever en handling for å lese og skrive, og bare tjenesteeieren har den
handlingen, holder appen signaturene og signeringsstatusene for seg selv. Appen leser og skriver
dem da som tjenesteeier.

Kategori `Process`, alvorlighetsgrad **feil**. Regelen stopper altså bygget.

Slik retter du feilen:

1. Sett `actionRequiredToRead` og `actionRequiredToWrite` på datatypen til en handling, for
   eksempel `signature-access`.
2. Gi handlingen til tjenesteeieren, og bare til tjenesteeieren, i
   `App/config/authorization/policy.xml`.
3. Sett opp [Maskinporten i appen]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten" >}}),
   slik at appen kan lese og skrive dataene som tjenesteeier.

Når du legger til en signeringsoppgave i Altinn Studio Designer, setter Designer opp de to første
punktene for deg.

Datatypen for signaturene:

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

Regelen som gir tjenesteeieren handlingen:

{{% insert "content/altinn-studio/v9/develop-a-service/process/signing/how-to/runtime-delegated-signing/backend-manual/add-process-task-code-04.en.md" %}}

Se [referansen for signeringsoppgaven]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}})
og [veiledningen for beskyttede data]({{< relref "/altinn-studio/v9/develop-a-service/data/restricted-data" >}}).
