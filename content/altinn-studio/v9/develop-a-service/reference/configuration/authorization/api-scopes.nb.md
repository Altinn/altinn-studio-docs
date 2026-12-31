---
title: API Scopes-konfigurasjon
linktitle: API Scopes
description: Slik lager du egne API-scopes for appen.
weight: 200
toc: true
tags: [Reviewed]
---

Med egne API-scopes bestemmer du hvilke klienter som får bruke API-ene til appen for instanser.

{{% notice warning %}}
Storage kontrollerer ikke scopene ennå. Det kommer i en senere versjon.
{{% /notice %}}

## Oversikt

XACML-policyen styrer i detalj hvem som får tilgang til instansene. API-scopes er en enklere kontroll av hvilke klienter som kan bruke API-ene til appen. Appen kontrollerer scopene _før_ den sjekker XACML-policyen.

Det finnes innebygde scopes for brukere og tjenesteeiere:

- `altinn:instances.read` og `altinn:instances.write` for brukere og systembrukere.
- `altinn:serviceowner/instances.read` og `altinn:serviceowner/instances.write` for tjenesteeiere.

Disse scopene er globale: De gir en klient tilgang til API-ene i _alle Altinn-apper_. Med egne scopes kan en klient i stedet hente tokens som bare gjelder én eller flere bestemte apper.

Når du setter egne scopes, godtar appen ikke lenger de globale scopene for API-ene. For brukere godtar appen da scopet ditt, og i tillegg brukere som er logget inn i Altinn-portalen. For tjenesteeiere godtar appen bare scopet ditt.

## Konfigurasjon

Du setter egne scopes i [`App/config/applicationmetadata.json`](https://github.com/Altinn/altinn-studio/blob/main/src/App/template/v9/src/App/config/applicationmetadata.json) i app-repoet.

### Eksempel

Eksempelet bruker samme oppbygning som de globale scopene, men med et eget prefiks fra ID-porten. Appen bytter ut `[app]` med navnet på appen når den kjører.

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "apiScopes": {
    "users": {
      "read": "<ID-porten prefix>:[app].instances.read",
      "write": "<ID-porten prefix>:[app].instances.write",
      "errorMessageTextResourceKey": "authorization.scopes.insufficient"
    },
    "serviceOwners": {
      "read": "<ID-porten prefix>:[app]/serviceowner/instances.read",
      "write": "<ID-porten prefix>:[app]/serviceowner/instances.write",
      "errorMessageTextResourceKey": "authorization.scopes.insufficient"
    },
    "errorMessageTextResourceKey": "authorization.scopes.insufficient"
  }
}
```

Verdiene for `errorMessageTextResourceKey` i eksempelet er standardverdiene, så du trenger ikke sette dem. En nøkkel under `users` eller `serviceOwners` går foran nøkkelen på øverste nivå. Appen henter teksten fra tekstressursene og setter den i `detail` i 403-svaret.

### Konfigurasjonsegenskaper

| Egenskap | Beskrivelse |
|----------|-------------|
| `users` | Definerer API-scopes for vanlige brukere |
| `serviceOwners` | Definerer API-scopes for klienter for tjenesteeiere |
| `read` | Scopet klienten må ha for å lese |
| `write` | Scopet klienten må ha for å skrive |
| `errorMessageTextResourceKey` | Tilpasset feilmeldingsnøkkel (valgfritt) |

## API-respons

Når klienten mangler riktig scope, svarer appen med 403 i `ProblemDetails`-format:

```json
{
    "title": "Forbidden",
    "status": 403,
    "detail": "Insufficient scope",
    "instance": "<request-path>"
}
```

### Feilsøking

Appen finner ut hvilke scopes hvert API-endepunkt krever, når den starter. Vil du se resultatet, slår du på `Debug`-logging i `appsettings.json` og starter appen på nytt. Da logger appen en liste over endepunktene og hvilke scopes brukere og tjenesteeiere trenger. Loggene kommer fra `ScopeAuthorizationService`.

## Relatert dokumentasjon

- [Definere autorisasjonspolicy]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/authorization" >}}) - Lær om XACML-basert autorisasjon
- [Konfigurere autentisering]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/authentication" >}}) - Forstå autentiseringsmekanismer
- [Tekstressurser]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}) - Konfigurer tilpassede tekstmeldinger
