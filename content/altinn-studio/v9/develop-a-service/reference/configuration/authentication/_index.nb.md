---
title: Konfigurere autentisering
linktitle: Autentisering
description: Slik velger du sikkerhetsnivå og innloggingsløsning for appen.
tags: [Reviewed]
---

## Sikkerhetsnivå

Du velger hvilket sikkerhetsnivå brukerne må logge inn med, under **Innstillinger** → **Tilganger** → **Sikkerhetsnivå**. Du kan velge mellom

- **Lavt: Selvidentifisert bruker i Altinn** (nivå 0)
- **Betydelig: MinID, Altinn Systembruker** (nivå 3), som er standard
- **Høyt: BankID, Buypass, Commfides** (nivå 4)

Studio lagrer valget i `App/config/authorization/policy.xml`. Siden om [autorisasjon]({{< relref "../authorization#obligation" >}}) viser hvordan det ser ut i filen.

## Annen innloggingsløsning

Som standard logger brukerne inn med ID-porten eller Altinn-pålogging. Du kan i stedet la appen bruke en annen innloggingsløsning.

Altinn har godkjent [FEIDE](https://www.feide.no/) og [UIDP](https://www.udir.no/verktoy/uidp/), som begge brukes i skolesektoren.

Du velger innloggingsløsning med innstillingen `AppOidcProvider` i `App/appsettings.json`:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
"AppOidcProvider": "uidp"
```

Arkitekturdokumentasjonen har mer om [OIDC-leverandører i Altinn](/nb/technology/architecture/capabilities/runtime/security/authentication/oidcproviders/).
