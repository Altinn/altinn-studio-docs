---
title: "ALTINNAPP1016: appen må eie datatypen"
description: "En datatype for signaturer, signeringsstatus eller betalingsinformasjon har ikke allowedContributors satt til app:owned"
weight: 116
---

Denne diagnostikken melder fra når en oppgave i `config/process/process.bpmn` lagrer data i en
datatype der `allowedContributors` ikke er nøyaktig `["app:owned"]`. Det gjelder datatypene i

- `signatureDataType` i `<altinn:signatureConfig>`, både i signeringsoppgaver og i andre
  oppgaver som har `<altinn:signatureConfig>`
- `signeeStatesDataTypeId` i `<altinn:signatureConfig>` i signeringsoppgaver
- `paymentDataType` i `<altinn:paymentConfig>` i betalingsoppgaver

Meldingen navngir oppgaven og datatypen.

I signeringsoppgaver og betalingsoppgaver sjekker appen dette også når den starter i
Development-miljøet, og starter ikke der. I andre miljøer
starter appen, men da kan andre enn appen kanskje endre dataene gjennom API-et til appen: alle
hvis listen er tom, ellers tjenesteeierne den navngir.

Kategori `Process`, alvorlighetsgrad **feil**. Regelen stopper altså bygget.

Sett `allowedContributors` til `["app:owned"]`. Har datatypen også det gamle feltet
`allowedContributers` med verdier, fjerner du det eller setter det til `["app:owned"]` også.

Se [referansen for signeringsoppgaven]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}})
og [veiledningen for betaling i appen]({{< relref "/altinn-studio/v9/develop-a-service/process/payment" >}}).
