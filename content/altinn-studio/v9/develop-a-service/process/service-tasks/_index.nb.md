---
title: Systemoppgaver
# Den myke bindestreken (U+00AD) lar tittelen dele seg som «System-oppgaver» på smale kort. Den er usynlig ellers.
linktitle: "System\u00ADoppgaver"
description: Slik bruker du systemoppgaver til arbeid appen gjør selv
tags: [altinn-apps, process, bpmn, task, service task, systemoppgave, Reviewed]
---

En systemoppgave er et steg i prosessen som appen kjører selv, uten at brukeren gjør noe. Plattformen har noen innebygde systemoppgaver du bare konfigurerer, og utviklerne dine kan skrive egne.

## Innebygde systemoppgaver

Disse systemoppgavene følger med plattformen:

- [PDF-generering]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}) lager en PDF av det brukeren har fylt ut.
- [PDF-generering for underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform/subform-pdf" >}}) lager en egen PDF for hver oppføring i et underskjema.
- [eFormidling]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}}) sender data videre til arkivet eller en annen mottaker.
- [Fiks Arkiv]({{< relref "/altinn-studio/v9/receive-data/fiks-arkiv" >}}) sender data til arkiv gjennom KS Fiks. Den ligger i en egen pakke som utviklerne legger til i appen.

Du finner hele oversikten i [Oppgavetyper]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types" >}}).

## Egne systemoppgaver

Skal tjenesten din gjøre noe plattformen ikke har en innebygd oppgave for, kan utviklerne skrive en egen systemoppgave. Typiske eksempler er å melde saken inn i fagsystemet ditt, hente en bekreftelse fra et register eller bestille noe hos en annen virksomhet før prosessen går videre.

Se [Lage en egendefinert systemoppgave]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}).

## Slik kjører appen en systemoppgave

Plattformen kjører oppgaven på serveren når prosessen kommer til steget, og prosessen går som hovedregel videre av seg selv når oppgaven er ferdig. Tre ting bør du vite:

- **Plattformen prøver på nytt.** Feiler oppgaven fordi noe utenfor appen er nede, kjører plattformen den på nytt med økende pause mellom forsøkene. Oppgaven må derfor tåle å kjøre flere ganger uten å gjøre samme arbeid to ganger.
- **Oppgaven kan vente.** Venter oppgaven på svar fra et annet system, holder plattformen prosessen i steget til svaret kommer, enten ved å sjekke på nytt eller ved å ta imot en melding. Brukeren ser at appen venter. Oppgaven har en ventefrist, og plattformen stopper oppgaven når fristen er ute.
- **Noen feil stopper prosessen.** Gir oppgaven opp, står instansen i steget til noen retter årsaken og starter oppgaven på nytt. Da trenger du en rutine for å følge opp slike instanser. Se [Starte en arbeidsflyt som har feilet, på nytt]({{< relref "/altinn-studio/v9/manage-a-service/failed-workflows" >}}).

Appen har innebygde visninger for alle disse situasjonene: en lastevisning mens oppgaven jobber eller venter, og en feilside når den har gitt opp. Du kan bytte ut tekstene i beskjedene og på feilsiden, og du kan lage en egen side som brukeren ser mens oppgaven kjører. Se [Hva brukeren ser mens en systemoppgave kjører]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/visning" >}}).

Nyttige spørsmål til utviklerne:

- Hva skjer hvis oppgaven kjører to ganger — kan brukeren få dobbelt vedtak, dobbel faktura eller dobbel arkivering?
- Hvor lenge venter oppgaven på svar fra andre, og hva skjer når ventetiden er ute?
- Hvem hos oss oppdager og følger opp en instans der oppgaven har gitt opp?

{{<children />}}
