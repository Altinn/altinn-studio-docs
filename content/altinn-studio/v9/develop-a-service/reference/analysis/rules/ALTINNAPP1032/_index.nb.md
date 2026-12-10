---
title: "ALTINNAPP1032: signeringsdatatypen må kreve en handling for å lese og skrive"
description: "En datatype for signaturer eller signeringsstatus mangler actionRequiredToRead eller actionRequiredToWrite"
weight: 132
---

Denne diagnostikken melder fra når en oppgave i `config/process/process.bpmn` har en datatype
for signaturer eller signeringsstatus som mangler `actionRequiredToRead`,
`actionRequiredToWrite` eller begge. Det gjelder datatypene i

- `signatureDataType` i `<altinn:signatureConfig>`, både i signeringsoppgaver og i andre
  oppgaver som har `<altinn:signatureConfig>`
- `signeeStatesDataTypeId` i `<altinn:signatureConfig>` i signeringsoppgaver

Meldingen navngir oppgaven, datatypen og hva datatypen mangler.

Når datatypen krever en handling for å lese og skrive, og bare tjenesteeieren har den
handlingen, holder appen signaturene og signeringsstatusene for seg selv. Appen leser og skriver
dem da som tjenesteeier, med Maskinporten-klienten som alle v9-apper har.

Kategori `Process`, alvorlighetsgrad **feil**. Regelen stopper altså bygget.

Slik retter du feilen:

1. Sett `actionRequiredToRead` og `actionRequiredToWrite` på datatypen til en handling, for
   eksempel `signature-access`.
2. Gi handlingen til tjenesteeieren, og bare til tjenesteeieren, i
   `App/config/authorization/policy.xml`.

Brukerne ser likevel hvem som har signert. Komponentene [SigneeList]({{< relref "/altinn-studio/v9/develop-a-service/components/SigneeList" >}}), [SigningActions]({{< relref "/altinn-studio/v9/develop-a-service/components/SigningActions" >}})
og [SigningDocumentList]({{< relref "/altinn-studio/v9/develop-a-service/components/SigningDocumentList" >}})
får dataene fra appen, som leser dem som tjenesteeier.

De lagrede dataene inneholder fødselsnumre. Skal brukere lese selve dataene, for eksempel laste
dem ned fra en [AttachmentList]({{< relref "/altinn-studio/v9/develop-a-service/components/AttachmentList" >}})
eller gjennom egen kode, setter du `actionRequiredToRead` til en annen handling. Gi den
handlingen til disse brukerne og til tjenesteeieren. `actionRequiredToWrite` skal fortsatt være
en handling bare tjenesteeieren har.

Bruker appen versjon [[FIX BEFORE MERGE: første versjon av Altinn.App etter 9.0.0-preview.17, med rettelsen fra altinn-studio#22200]] eller nyere, setter Altinn Studio Designer
handlingen på datatypene når du legger til en signeringsoppgave, så sant `policy.xml` gir
tjenesteeieren handlingen for oppgaven. Gir ingen regel det fra før, legger Designer til en regel
som gjør det. Designer sjekker ikke om andre enn tjenesteeieren har handlingen i regler som finnes
fra før, så det må du sjekke selv. Har appen en eldre versjon, eller setter ikke Designer
handlingen, følger du stegene over.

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
