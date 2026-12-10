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

I en Altinn 3-app kan du lage dynamiske kodelister som appen lager mens den kjører. Dette gjør det mulig å lage dynamiske verdier, for eksempel ved å hente og filtrere verdier fra andre kilder.

Lag en sikret kodeliste med mindre alle kan få se dataene. Bare brukere med tilgang til instansen kan hente en sikret kodeliste, mens [hvem som helst kan hente en åpen kodeliste](#åpne-kodelister) uten å logge inn. Hold de to implementasjonene adskilt, så du ikke gjør en kodeliste åpen ved et uhell.

## Sikrede kodelister

En sikret kodeliste lager du med grensesnittet `IInstanceAppOptionsProvider` og `"secure": true` på komponenten. Før koden din kjører, sjekker appen at brukeren har lesetilgang til instansen etter reglene i `policy.xml`. En sikret kodeliste trenger derfor en instans.

Appen sjekker bare at brukeren kan lese instansen som står i adressen til endepunktet. Verdiene i `keyValuePairs` kommer fra den som kaller endepunktet, og brukeren kan endre dem. Det gjelder også verdier du sender med `queryParameters`. Finn derfor ut fra instansen hvem kodelisten gjelder. Slår koden din likevel opp data ut fra en spørringsparameter, for eksempel et organisasjonsnummer eller fødselsnummer, må du selv sjekke at brukeren har tilgang til de dataene.

Appen gir kodelisten til alle som kan lese instansen. Sjekk derfor at reglene i `policy.xml` bare gir lesetilgang til dem som skal få se dataene du slår opp, eller sjekk tilgangen i koden før du returnerer dataene.

Eksempelet under henter avgiveren fra instansen og bruker organisasjonsnummeret til avgiveren i oppslaget:

{{< code-title >}}
App/logic/Options/DepartmentsAppOptionsProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Internal.Registers;
using Altinn.App.Core.Models;
using Altinn.Platform.Register.Models;

namespace Altinn.App.logic.Options;

public class DepartmentsAppOptionsProvider(IAltinnPartyClient partyClient) : IInstanceAppOptionsProvider
{
    public string Id { get; } = "departments";

    public async Task<AppOptions> GetInstanceAppOptions(
        InstanceIdentifier instanceIdentifier,
        string? language,
        Dictionary<string, string> keyValuePairs)
    {
        Party? party = await partyClient.GetParty(instanceIdentifier.InstanceOwnerPartyId);

        // Din egen kode som henter avdelingene i organisasjonen fra fagsystemet
        List<AppOption> departments = await GetDepartmentsAsync(party?.OrgNumber);

        return new AppOptions { Options = departments };
    }
}
```

Registrer klassen i `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstanceAppOptionsProvider, DepartmentsAppOptionsProvider>();
```

Appen gjør kodelisten tilgjengelig på `{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/options/departments`. Sett `optionsId` til identifikatoren og `secure` til `true` på komponenten:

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
  "optionsId": "departments",
  "secure": true
}
```

## Åpne kodelister

{{% notice warning %}}
En åpen kodeliste er et åpent API. Hvem som helst kan hente den på `{org}/{app}/api/options/{optionsId}` uten å logge inn og uten å starte tjenesten. Den som kaller API-et, bestemmer selv alle verdiene i `keyValuePairs`.
{{% /notice %}}

Bruk en åpen kodeliste bare til data som alle kan se, for eksempel en liste over land. Bruk en sikret kodeliste hvis koden henter opplysninger om personer eller virksomheter, eller kaller andre systemer med appens egne tilganger. En app uten instans (stateless) kan bare bruke åpne kodelister.

En åpen kodeliste lager du med grensesnittet `IAppOptionsProvider`. Metoden heter `GetAppOptions` og får ikke vite hvilken instans kodelisten gjelder:

{{< code-title >}}
App/logic/Options/CountryAppOptionsProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Models;

namespace Altinn.App.logic.Options;

public class CountryAppOptionsProvider : IAppOptionsProvider
{
    public string Id { get; } = "countries";

    public Task<AppOptions> GetAppOptions(string? language, Dictionary<string, string> keyValuePairs)
    {
        var options = new AppOptions
        {
            Options =
            [
                new AppOption { Label = "Norge", Value = "47" },
                new AppOption { Label = "Sverige", Value = "46" },
            ],
        };

        return Task.FromResult(options);
    }
}
```

Registrer klassen som `IAppOptionsProvider`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IAppOptionsProvider, CountryAppOptionsProvider>();
```

Appen gjør kodelisten tilgjengelig på `{org}/{app}/api/options/countries`. Sett `optionsId` til identifikatoren på komponenten, og utelat `secure`:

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
