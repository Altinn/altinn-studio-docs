---
title: Stateless app (innsynstjeneste)
linktitle: Stateless
description: Når du trenger en visning utenom appens prosess
tags: [Reviewed]
toc: true

---

## Introduksjon til stateless apper

En stateless app, eller tilstandsløs app, lagrer ingen data, verken skjemadata eller metadata om instanser.
Appen havner heller ikke i innboksen til brukeren. En stateless app tilsvarer en innsynstjeneste i Altinn 2.

Stateless apper passer godt som innsynstjenester, der en bruker eller et system slår opp i en ressurs,
eller der appen viser data fra en tredjepart ut fra hvem brukeren er. Du kan også la brukere som ikke er logget inn, bruke appen.

## Hvordan fungerer det?

En vanlig app har en prosess og oppretter en instans når brukeren starter den.
En stateless app viser i stedet sidene i en bestemt mappe under `App/ui` når den starter. Appen oppretter ingen instans og lagrer ingen data.
Innstillingene finner du på referansesiden for [stateless apper]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/stateless" >}}).

Appen kan likevel fylle ut skjemaet for brukeren, validere og regne ut verdier ut fra det brukeren fyller inn.
Resultatet blir ikke lagret, men du kan for eksempel bruke det til å styre hva som vises på siden.

### Fylle ut og endre data

Første gang skjemaet laster, gjør appen dette:

1. Fyller ut skjemaet med verdier fra [spørringsparametere]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/query-params" >}}) i adressen, også når brukeren ikke er logget inn.
2. Fyller ut skjemaet fra registrene med [forhåndsutfylling]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill" >}}), hvis brukeren er logget inn.
3. Kjører `ProcessDataRead` i [dataprosesseringen]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}).

På påfølgende oppdateringer av samme skjemadata (POST) kjører appen forhåndsutfyllingen på nytt og deretter dataprosesseringen (`ProcessDataRead`).
Forhåndsutfyllingen fyller bare ut tomme felter, med mindre du har satt `allowOverwrite` til `true` i `prefill.json`.
Tillater appen anonyme brukere, kjører appen bare dataprosesseringen.
Slik kan du endre dataene ut fra det brukeren skriver inn, selv om appen ikke lagrer noe.

Trenger du mer tilgangskontroll enn Altinn-rollene gir, kan du sjekke brukeren mot et annet system i `ProcessDataRead`.
Finn ut hvem brukeren er med [`IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}),
[slå opp i API-et]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/consume" >}}),
og vis eller skjul felter med [uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}) ut fra resultatet.

### Tilgang uten innlogging

Du kan sette opp en stateless app slik at brukere som ikke er logget inn, kan bruke den.
Se [Hvordan konfigurere tilgang uten innlogging]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/anonymous" >}}).

### Starte instans fra et stateless skjema

Appen kan først fungere som en innsynstjeneste, der brukeren ser aktuelle data.
Vil brukeren gjøre noe med dataene, kan hen starte en instans, og da fungerer appen som en vanlig innsendingstjeneste.
Se [Hvordan starte en instans fra en stateless-app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/instantiate" >}}).
