---
title: Dynamiske kodelister
linktitle: Dynamisk
description: Generert ved kjøring fra C#-kode
toc: false
weight: 100
tags: [Reviewed]
aliases:
  - /nb/altinn-studio/guides/development/options/dynamic-codelists
---

I en Altinn 3-app kan du lage dynamiske kodelister som systemet genererer fortløpende ved kjøring av appen. Dette gjør det mulig å lage dynamiske verdier, for eksempel ved å hente og filtrere verdier fra andre kilder. Dynamiske kodelister kan enten være åpne (tilgjengelig for alle, uten autentisering), eller sikret slik at brukeren må ha tilgang til instansen for å hente kodelisten.

For åpne kodelister implementerer du `IAppOptionsProvider`-interfacet, mens for sikrede kodelister implementerer du `IInstanceAppOptionsProvider`. Fremgangsmåten er den samme for begge, og modellen du returnerer er lik. Hold implementeringen adskilt for ikke å eksponere kodelister som skulle vært sikret.

{{% notice warning %}}
Alle kan hente åpne kodelister fra `IAppOptionsProvider`, også uten å logge inn. Ikke bruk en åpen kodeliste til oppslag med appens egne tilganger til andre systemer, eller til opplysninger om personer eller virksomheter. Bruk `IInstanceAppOptionsProvider` for slike kodelister.
{{% /notice %}}

## Åpne kodelister

Under ser du et eksempel på hvordan du setter opp en åpen kodeliste.

```C#
using Altinn.App.Core.Models;
using Altinn.App.Core.Features;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Altinn.App.Core
{
    public class CountryAppOptionsProvider : IAppOptionsProvider
    {
        public string Id { get; set; } = "countries";

        public Task<AppOptions> GetAppOptions(string? language, Dictionary<string, string> keyValuePairs)
        {
            var options = new AppOptions
            {
                Options = new List<AppOption>
                    {
                        new AppOption
                        {
                            Label = "Norway",
                            Value = "47"
                        },
                        new AppOption
                        {
                            Label = "Sweden",
                            Value = "46"
                        }
                    }
            };

            return Task.FromResult(options);
        }
    }
}
```

Registrer implementasjonen i `Program.cs` slik at applikasjonen plukker den opp:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```C#
services.AddTransient<IAppOptionsProvider, CountryAppOptionsProvider>();
```

Systemet gjør implementasjonen tilgjengelig på endepunktet `{org}/{app}/api/options/countries`. Du kan bruke identifikatoren i komponenter. For å bruke kodelisten i en `Dropdown`-komponent, setter du `optionsId` som i følgende eksempel:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[10]}
{
  "id": "dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Some title"
  },
  "dataModelBindings": {
    "simpleBinding": "some.field"
  },
  "optionsId": "countries"
}
```

## Sikrede kodelister

Ønsker du å lage kodelister som inneholder sensitive data som ikke skal være tilgjengelige i et åpent API, kan du implementere `IInstanceAppOptionsProvider`. Slike sikrede kodelister kontrollerer at brukeren har lesetilgang som definert i applikasjonens `policy.xml`-fil før brukeren kan hente innholdet i kodelisten.

Appen sjekker bare at brukeren kan lese instansen som står i adressen til endepunktet. Hvis koden din slår opp data ut fra en spørringsparameter, for eksempel et organisasjonsnummer eller fødselsnummer, må du selv sjekke at brukeren har tilgang til de dataene.

Under ser du et eksempel på hvordan du setter opp en sikret kodeliste.

```C#
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Models;
using Altinn.App.Core.Features;

namespace Altinn.App.Core
{
    public class ChildrenAppOptionsProvider : IInstanceAppOptionsProvider
    {
        public string Id { get; set; } = "children";

        public Task<AppOptions> GetInstanceAppOptions(InstanceIdentifier instanceIdentifier, string? language, Dictionary<string, string> keyValuePairs)
        {
            // ...
            // Some custom code to get the list of children from the instance owner
            // ...

            var options = new AppOptions
            {
                Options = new List<AppOption>
                    {
                        new AppOption
                        {
                            Label = "Ole",
                            Value = "1"
                        },
                        new AppOption
                        {
                            Label = "Dole",
                            Value = "2"
                        },
                        new AppOption
                        {
                            Label = "Doffen",
                            Value = "3"
                        }
                    }
            };

            return Task.FromResult(options);
        }
    }
}

```

Registrer implementasjonen i `Program.cs` slik at applikasjonen plukker den opp:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```C#
services.AddTransient<IInstanceAppOptionsProvider, ChildrenAppOptionsProvider>();
```

Systemet gjør implementasjonen tilgjengelig på endepunktet `{org}/{app}/instances/{instanceOwnerId}/{instanceGUID}/options/children`. Du kan bruke identifikatoren i komponenter. For å bruke kodelisten i en `Dropdown`-komponent, setter du `optionsId` som i følgende eksempel. Husk også å sette `secure`-egenskapen til `true` for å indikere at dette er en sikret kodeliste.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["10-11"]}
{
  "id": "dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Some title"
  },
  "dataModelBindings": {
    "simpleBinding": "some.field"
  },
  "optionsId": "children",
  "secure": true
}
```

## Spørringsparametre

Kodeliste-endepunktet du lager, støtter spørringsparametre. Systemet sender parameteren `language` med automatisk, og du kan sende andre parametre fra komponentkonfigurasjonen. Du kan lese disse ut fra `keyValuePairs`-parameteren i implementasjonen. Dette er nyttig for å filtrere kodelisten basert på data i datamodellen, eller variere kodelisten basert på kontekst.

Den som kaller endepunktet, kan sende andre parametre og verdier enn dem skjemaet bruker. Det gjelder både åpne og sikrede kodelister. Kontroller parameterne i koden før du bruker dem.

Tenk deg et skjema med to `Dropdown`-komponenter som er knyttet sammen. Den første lar brukeren velge et fylke, og den andre lar brukeren velge en kommune. Kommunene som vises i den andre komponenten skal være filtrert basert på fylket som er valgt i den første komponenten. Du løser dette ved å sende med fylket som en spørringsparameter til kodelisten for kommuner.

Du kan legge til både statiske og dynamiske parametre ved å sette opp `queryParameters` på den aktuelle komponenten:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["12-16"]}
{
  "id": "dropdown-komponent",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "NyGarantiLoyvetype"
  },
  "dataModelBindings": {
    "simpleBinding": "soknad.nyGaranti.loyvetype"
  },
  "required": true,
  "optionsId": "loyvetyper",
  "queryParameters": {
    "loyvetype": "garanti",
    "orgnummer": ["dataModel", "soknad.transportorOrgnummer"],
    "myndig": ["greaterThanEq", ["dataModel", "soknad.alder"], 18]
  }
}
```

I eksempelet over sender systemet alltid med parameteren `loyvetype=garanti`. Den er statisk og endrer seg ikke. Systemet sender også med `orgnummer={nr}`, der `{nr}` er verdien i feltet `soknad.transportorOrgnummer` i datamodellen, og `myndig={bool}`, der `{bool}` er `true` hvis verdien i feltet `soknad.alder` er 18 eller høyere, og ellers `false`.

Flere eksempler på uttrykk finner du i [dokumentasjonen for dynamikk]({{< relref "../../../dynamics" >}}), og den fullstendige oversikten over tilgjengelige funksjoner finner du i [referanseoversikten over uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions/reference" >}}).

Når en verdi i datamodellen som et uttrykk viser til, endrer seg, henter appen kodelisten på nytt. På denne måten kan du dynamisk styre hvilke valg systemet viser, ut fra den informasjonen sluttbrukeren gir.

Når komponenten ligger i en repeterende gruppe, trenger du ikke å oppgi indeksen til raden i uttrykket. Uttrykket finner selv riktig rad, også i nøstede repeterende grupper:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["12-14"]}
{
  "id": "dropdown-group",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Select city"
  },
  "dataModelBindings": {
    "simpleBinding": "Group.City"
  },
  "required": true,
  "optionsId": "cities",
  "queryParameters": {
    "country": ["dataModel", "Group.Country"]
  }
}
```

{{%notice info%}}
Egenskapen `mapping` er fjernet i v9. Når du oppgraderer en app til v9, skriver oppgraderingen om `mapping` til `queryParameters` for deg. Hvis oppgraderingen ikke klarer det, for eksempel fordi komponenten allerede har en parameter med samme navn, får du beskjed om å gjøre det selv.
{{% /notice%}}

Se [demo-appen vår](https://altinn.studio/repos/ttd/dynamic-options-rep) for et komplett eksempel.


## Lurt å tenke på

- Metoden `GetAppOptions` får inn en språkkode i parameteren `language`. Språkkoder bør følge ISO 639-1-standarden eller W3C IANA Language Subtag Registry. Sistnevnte bygger på ISO 639-1, men garanterer at alle kodene er unike, noe ISO 639-1 ikke gjør.
- En app kan ha mange implementasjoner av disse interfacene, en for hver kodeliste. Appen finner riktig implementasjon ved å sammenligne kodeliste-identifikatoren det spørres etter, med `Id`-egenskapen i implementasjonen. Det er den samme identifikatoren du bruker i `optionsId` i komponentkonfigurasjonen. Derfor må `Id` være unik i appen.
- Det kan være fristende å sette opp en dynamisk og sikret kodeliste hvor du henter ut data fra datamodellen og produserer kodelisten basert på dette. Vi anbefaler ikke dette, fordi appens frontend bare henter kodelisten én gang for hvert unike sett med spørringsparametre. Det betyr at systemet ikke oppdaterer visningen av kodelisten i tråd med endringene i datamodellen.
    - Et alternativ er å bruke funksjonaliteten for [dynamiske kodelister basert på datamodell](../from-data-model/), i noen tilfeller sammen med tilsvarende kode i [DataProcessor]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}).
    - Et annet alternativ kan være å bruke spørringsparametre, som beskrevet over.
- Når du bruker spørringsparametre, kan det være lurt å tenke gjennom hvor mange unike kombinasjoner av parametre systemet typisk bruker i appen. Hvis det er mange, kan du vurdere å bruke en annen tilnærming, som for eksempel å hente ut all data og filtrere gyldige alternativer i frontend ved hjelp av [`optionFilter`](../../functionality/filtering/). Mange ulike kombinasjoner av spørringsparametre kan føre til at appen må gjøre mye unødvendig arbeid for å hente kodelisten på nytt hver gang brukeren gjør en endring i skjemaet.
