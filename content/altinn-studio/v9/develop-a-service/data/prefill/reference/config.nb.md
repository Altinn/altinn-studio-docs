---
title: Felter i prefill.json-filen
linktitle: prefill.json-filen
description: Oversikt over feltene i konfigurasjonsfilen for forhåndsutfylling
tags: [Reviewed]
---

## `$schema`
`$schema` peker på [JSON-skjemaet for filen](https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json). Nåværende versjon er v1. Skjemaet gjør at Visual Studio Code kan kontrollere filen og foreslå feltnavn når du redigerer den på egen maskin.

## `allowOverwrite`
`allowOverwrite` avgjør om `ER`, `DSF` og `UserProfile` kan overskrive et felt i datamodellen som allerede har en verdi. Standardverdien er `false`. Da fyller appen bare ut felt som er tomme.

Har appen flere `prefill.json`-filer, bør du sette `allowOverwrite` i alle. Når appen oppretter flere skjemaer i samme steg, kan en fil uten innstillingen ellers få verdien fra en annen fil.

## Koble felt fra kilden til datamodellen
I `ER`, `DSF`, `UserProfile` og `QueryParameters` skriver du navnet i kilden til venstre og feltet i datamodellen til høyre:

{{< code-title >}}
App/models/{datatype-ID}.prefill.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json",
  "allowOverwrite": false,
  "ER": {
    "OrgNumber": "Organisasjon.OrgNr"
  }
}
```

- Feltet må finnes i datamodellen. Finnes det ikke, feiler forhåndsutfyllingen fra `ER`, `DSF` og `UserProfile`.
- Du kan ikke fylle ut felt i en liste, for eksempel i en repeterende gruppe. Da må du bruke [egendefinert kode]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom" >}}).

Se [hvilke felt du kan hente fra kildene]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/reference/sources" >}}).

## `ER`
Her legger du inn felt som appen skal fylle ut med data fra Enhetsregisteret. Feltene får bare en verdi når brukeren starter appen på vegne av en organisasjon. Starter brukeren appen på vegne av en person, hopper appen over feltene og skriver en feilmelding i loggen.

## `DSF`
Her legger du inn felt som appen skal fylle ut med data fra Folkeregisteret. Feltene får bare en verdi når brukeren starter appen på vegne av en person. Starter brukeren appen på vegne av en organisasjon, hopper appen over feltene og skriver en feilmelding i loggen.

## `UserProfile`
Her legger du inn felt som appen skal fylle ut med data fra Altinn-profilen til brukeren som startet handlingen. Hvis tjenesteeieren eller en systembruker oppretter skjemaet eller starter en ny oppgave, hopper appen over feltene og skriver en feilmelding i loggen.

## `QueryParameters`
Her legger du inn felt som appen skal fylle ut med verdier fra lenken brukeren åpner appen med. Navnet på parameteren bestemmer du selv. Dette virker bare i stateless apper. Se [veiledningen om spørringsparametere]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/query-params" >}}).
