---
title: Innstillinger i appsettings.json
linktitle: Innstillinger
description: Slik legger du inn innstillinger for appen og ser hvilke standardverdier som er endret i v9.
toc: true
tags: [Reviewed]
---

Appen leser innstillinger på samme måte som andre ASP.NET Core-applikasjoner. Les mer om [konfigurasjon i ASP.NET Core hos Microsoft](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/).

## appsettings.json og filer for hvert miljø

`App/appsettings.json` gjelder i alle miljøer. I tillegg har appen én fil per miljø, som overstyrer verdiene i `appsettings.json`:

- `App/appsettings.Development.json` når du kjører appen lokalt
- `App/appsettings.Staging.json` i testmiljøet TT02
- `App/appsettings.Production.json` i produksjon

Legg innstillingene dine i en egen seksjon. Altinn bruker selv flere seksjoner, blant annet `AppSettings`, `GeneralSettings`, `PlatformSettings`, `PEPSettings` og `CacheSettings`.

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
{
  "ExampleSection": {
    "ExampleValue": "Verdi som gjelder i alle miljøer"
  }
}
```

{{< code-title >}}
App/appsettings.Staging.json
{{< /code-title >}}

```json
{
  "ExampleSection": {
    "ExampleValue": "Verdi som bare gjelder i TT02"
  }
}
```

## appsettings.Local.json

`App/appsettings.Local.json` er for innstillinger som bare skal gjelde på din egen maskin, for eksempel hemmeligheter du trenger når du tester lokalt. Appen leser filen bare når den kjører lokalt, og da sist, så verdiene overstyrer alle de andre filene. Filen står i `.gitignore`, så den havner ikke i repoet.

## Innstillinger med nye standardverdier i v9

Disse innstillingene under `AppSettings` er nå slått på som standard:

| Innstilling | Hva den gjør |
|---|---|
| `RequiredValidation` | Kontrollerer på serveren at felt som må fylles ut, er fylt ut. |
| `ExpressionValidation` | Kjører valideringer med uttrykk på serveren. |
| `RemoveHiddenData` | Fjerner data fra skjulte komponenter før oppgaven er ferdig. |

Er appen ikke klar for en av dem, setter du den til `false`:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
{
  "AppSettings": {
    "RequiredValidation": false
  }
}
```

Innstillingen `EnforceDataTypeTaskId` finnes ikke lenger i v9, og `studioctl app upgrade v9` fjerner den fra `appsettings`-filene. Appen gjør nå alltid det innstillingen gjorde: Har en datatype oppgaver i `taskIds`, kan du bare endre dataene i de oppgavene. I andre oppgaver svarer appen `409 Conflict`. Har datatypen ingen oppgaver i `taskIds`, kan du endre dataene i alle oppgaver.

## Funksjonsflagg

Funksjonsflagg står i seksjonen `FeatureManagement`. Hvert flagg må være `true` eller `false`. Appen starter ikke hvis et flagg har en annen verdi, for eksempel et filter med `EnabledFor`.

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
{
  "FeatureManagement": {
    "AddInstanceIdentifierToLayoutRequests": true
  }
}
```

Appen legger flaggene inn i applikasjonsmetadataen som frontend henter. Der leser appen flaggene når den starter. Bare i Development oppdaterer appen dem når konfigurasjonen endrer seg. I andre miljøer må du starte appen på nytt før frontend ser et endret flagg.

## Hemmeligheter og verdier for hvert miljø

- Passord, nøkler og andre hemmeligheter skal ikke stå i `appsettings`-filene. Siden om [hemmeligheter]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/secrets" >}}) forklarer hvordan appen får tilgang til dem.
- Innstillinger som Altinn setter når du publiserer appen, finner du på siden om [innstillinger for publisering]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/deployment" >}}).
