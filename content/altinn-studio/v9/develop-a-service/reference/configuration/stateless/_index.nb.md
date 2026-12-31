---
title: Stateless app (innsynstjeneste)
linktitle: Stateless
description: Innstillingene som gjør en app stateless
tags: [Reviewed]
toc: true
---

En stateless app lagrer ingen data og oppretter ingen instans. Her finner du innstillingene som styrer en stateless app.
Hva en stateless app kan brukes til, leser du på siden [Stateless app (innsynstjeneste)]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless" >}}).
Skal du sette opp en stateless app, følger du guiden [Hvordan sette opp en stateless app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/configure-stateless" >}}).

## Innstillinger

| Innstilling | Fil | Beskrivelse |
|---|---|---|
| `onEntry.show` | `App/config/applicationmetadata.json` | Navnet på mappen under `App/ui` som appen viser når den starter, for eksempel `stateless`. Sidene ligger i `layouts` i den mappen. Appen oppretter da ingen instans. |
| `defaultDataType` | `App/ui/{mappe}/Settings.json` | ID-en til datatypen som stateless-visningen bruker. |
| `appLogic.allowAnonymousOnStateless` | `App/config/applicationmetadata.json`, på datatypen | Sett den til `true` hvis brukere som ikke er logget inn, skal kunne bruke appen. |

## Komponenter som ikke virker i en stateless app

Stateless-visningen har ingen instans og ingen prosess. Derfor virker ikke disse komponentene der:

- Vedlegg (`FileUpload`)
- Knapp for innsending (`Button`)
- Egendefinert knapp (`CustomButton`)
- Handlingsknapp (`ActionButton`)

Er brukeren ikke logget inn, virker heller ikke Start eksemplar (`InstantiationButton`).

## Starte instans fra et stateless skjema

Med Start eksemplar (`InstantiationButton`) kan brukeren starte en vanlig instans fra stateless-visningen, og du kan sende med verdier fra skjemaet.
Se [Hvordan starte en instans fra en stateless-app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/instantiate" >}}).

## Guider

- [Hvordan sette opp en stateless app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/configure-stateless" >}})
- [Hvordan konfigurere tilgang uten innlogging]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/anonymous" >}})
- [Hvordan forhåndsutfylle og/eller prosessere data]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/dataprocessing" >}})
- [Hvordan starte en instans fra en stateless-app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/instantiate" >}})
