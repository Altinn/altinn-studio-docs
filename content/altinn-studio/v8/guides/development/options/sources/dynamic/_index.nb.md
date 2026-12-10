---
title: Dynamiske kodelister
linktitle: Dynamisk
description: Generert ved kjøring fra C#-kode
toc: false
weight: 100
aliases:
  - /nb/altinn-studio/guides/development/options/dynamic-codelists
---

I en Altinn 3-app kan du lage dynamiske kodelister som appen lager mens den kjører. Dette gjør det mulig å lage dynamiske verdier, for eksempel ved å hente og filtrere verdier fra andre kilder.

Lag en sikret kodeliste med mindre alle kan få se dataene. Bare brukere med tilgang til instansen kan hente en sikret kodeliste, mens [hvem som helst kan hente en åpen kodeliste](#åpne-kodelister) uten å logge inn. Hold de to implementasjonene adskilt, så du ikke gjør en kodeliste åpen ved et uhell.

## Sikrede kodelister

En sikret kodeliste lager du med grensesnittet `IInstanceAppOptionsProvider` og `"secure": true` på komponenten. Før koden din kjører, sjekker appen at brukeren har lesetilgang til instansen etter reglene i `policy.xml`. En sikret kodeliste trenger derfor en instans.

Appen sjekker bare at brukeren kan lese instansen som står i adressen til endepunktet. Verdiene i `keyValuePairs` kommer fra den som kaller endepunktet, og brukeren kan endre dem. Det gjelder også verdier du sender med `queryParameters` eller `mapping`. Finn derfor ut fra instansen hvem kodelisten gjelder. Slår koden din likevel opp data ut fra en spørringsparameter, for eksempel et organisasjonsnummer eller fødselsnummer, må du selv sjekke at brukeren har tilgang til de dataene.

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

    public async Task<AppOptions> GetInstanceAppOptionsAsync(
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
App/ui/layouts/{page}.json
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

En åpen kodeliste lager du med grensesnittet `IAppOptionsProvider`. Metoden heter `GetAppOptionsAsync` og får ikke vite hvilken instans kodelisten gjelder:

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

    public Task<AppOptions> GetAppOptionsAsync(string? language, Dictionary<string, string> keyValuePairs)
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
App/ui/layouts/{page}.json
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

Kodeliste-endepunktet du lager støtter spørringsparametre. Parameteren `language` sendes med automatisk, og andre parametre kan sendes med fra komponentkonfigurasjonen. Disse kan du lese ut fra `keyValuePairs`-parameteren i implementasjonen. Dette kan være nyttig for å filtrere kodelisten basert på data i datamodellen, eller på andre måter variere kodelisten basert på kontekst.

Den som kaller endepunktet, kan sende andre parametre og verdier enn dem skjemaet bruker. Det gjelder både åpne og sikrede kodelister. Kontroller parameterne i koden før du bruker dem.

Som et eksempel kan vi se for oss et skjema med to `Dropdown`-komponenter som er knyttet sammen. Den første lar brukeren velge et fylke, og den andre lar brukeren velge en kommune. Kommunene som vises i den andre komponenten skal være filtrert basert på fylket som er valgt i den første komponenten. Dette kan løses ved å sende med fylket som et spørringsparameter til kodelisten for kommuner.

### Basert på uttrykk

{{%notice info%}}
Dynamiske parametre basert på uttrykk er tilgjengelig fra app-frontend versjon 4.9.0 eller høyere. Hvis appen din bruker den rullerende utgivelsen av hovedversjon 4, er dette allerede tilgjengelig.
{{% /notice%}}

Man kan legge til både statiske og dynamiske parametre ved å sette opp `queryParameters` på den aktuelle komponenten:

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

I eksempelet over vil parameteret `loyvetype=garanti` alltid bli sendt med (dette er helt statisk og vil ikke endre seg). Parameteret `orgnummer={nr}` vil bli sendt med, hvor `{nr}` er verdien på feltet `soknad.transportorOrgnummer` i datamodellen. Parameteret `myndig={bool}` vil bli sendt med, hvor `{bool}` blir enten `true` eller `false` basert på om verdien på feltet `soknad.alder` er større enn eller lik 18.

Flere eksempler på uttrykk finner du i [dokumentasjonen for dynamikk](/nb/altinn-studio/v8/guides/development/dynamics/), og den fullstendige oversikten over tilgjengelige funksjoner finner du i [referanseoversikten over uttrykk](/nb/altinn-studio/v8/reference/logic/expressions/).

### Basert på datamodellen

{{%notice warning%}}
Denne tilnærmingen frarådes. Fra og med app-frontend versjon 4.9.0 er det mulig å bruke `queryParameters`-egenskapen i stedet. Som beskrevet ovenfor, tillater denne egenskapen deg å legge til både statiske og dynamiske spørringsparametre ved hjelp av uttrykk - noe som gjør dem mer fleksible enn `mapping`.

På et tidspunkt vil `mapping`-egenskapen bli fjernet, men når det skjer vil verktøy bli gitt for å migrere eksisterende konfigurasjoner til å bruke `queryParameters` i stedet.
{{% /notice%}}

Man kan legge til dynamiske parametre ved å sette opp `mapping` på den aktuelle komponenten:

```json {hl_lines=["12-14"]}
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
  "mapping": {
    "soknad.transportorOrgnummer": "orgnummer"
  }
}
```

I eksempelet over vil parameteren `orgnummer={nr}` bli sendt med. `{nr}` er verdien på feltet `soknad.transportorOrgnummer`.
Om man setter opp en kobling til et datafelt og dette feltet endrer seg, så vil appen hente kodelisten på nytt. På denne måten kan man dynamisk styre hvilke valg som vises basert på informasjon gitt av sluttbruker.

Å sende med parametre fra repeterende grupper gjøres ved å legge ved en indeks-indikator for de relevante gruppene. Eksempel:

```json {hl_lines=[13]}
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
  "mapping": {
    "Group[{0}].Country": "country"
  }
}
```

For nøstede repeterende grupper vil man følge det samme mønsteret, men med en ekstra indikator for den nøstede gruppa:

```json {hl_lines=[13]}
{
  "id": "dropdown-nested-group",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Select city"
  },
  "dataModelBindings": {
    "simpleBinding": "Group.SubGroup.City"
  },
  "required": true,
  "optionsId": "cities",
  "mapping": {
    "Group[{0}].SubGroup[{1}].Country": "country"
  }
}
```

For et komplett eksempel kan du se vår [demo app.](https://altinn.studio/repos/ttd/dynamic-options-rep)


## Lurt å tenke på

- Metoden `GetAppOptionsAsync` får inn en språkkode i parameteren `language`. Språkkoder bør baseres på ISO 639-1 standarden eller W3C IANA Language Subtag Registry standarden. Sistnevnte bygger på ISO 639-1 standarden men garanterer at alle kodene er unike, noe ISO 639-1 ikke gjør.
- En app kan ha mange implementasjoner av disse interfacene, en for hver kodeliste. Den rette implementasjonen finnes gjennom å se på hvilken kodeliste-identifikator det spørres etter, og sammenlignes med `Id`-egenskapen i implementasjonen. Dette er også identifikatoren som brukes i `optionsId`-egenskapen i komponentkonfigurasjonen. Dermed må også `Id`-egenskapen i implementasjonen være unik per app.
- Det kan være fristende å sette opp en dynamisk og sikret kodeliste hvor man henter ut data fra datamodellen og produserer kodelisten basert på dette. Dette er ikke anbefalt, da appens frontend bare henter kodelisten én gang for hvert unike sett med spørringsparametre. Det betyr at visningen av kodelisten ikke vil oppdatere seg i tråd med endringene i datamodellen.
    - Et alternativ er å bruke funksjonaliteten for [dynamiske kodelister basert på datamodell](/nb/altinn-studio/v8/guides/development/options/sources/from-data-model/), i noen tilfeller sammen med tilsvarende kode i [DataProcessor](/nb/altinn-studio/v8/reference/logic/dataprocessing/).
    - Et annet alternativ kan være å bruke spørringsparametre, som beskrevet over.
- Dersom man bruker spørringsparametre kan det være lurt å tenke gjennom hvor mange unike kombinasjoner av parametre som typisk vil bli brukt i appen. Hvis det er mange, kan det være lurt å vurdere å bruke en annen tilnærming, som for eksempel å hente ut all data og filtrere gyldige alternativer i frontend ved hjelp av [`optionFilter`](/nb/altinn-studio/v8/guides/development/options/functionality/filtering/). Mange ulike kombinasjoner av spørringsparametre kan føre til at appen må gjøre mye unødvendig arbeid for å hente kodelisten på nytt hver gang brukeren gjør en endring i skjemaet.