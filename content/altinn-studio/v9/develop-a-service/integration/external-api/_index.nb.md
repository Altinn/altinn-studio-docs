---
draft: false
title: Hente data fra et eksternt API
linktitle: Eksternt API
description: Slik henter appen data fra et annet system og viser dem i skjemaet
weight: 60
toc: true
tags: [Reviewed]
---

Appen kan hente data fra et annet system og vise dem til brukeren, for eksempel en liste med dokumenter som hører til saken. Utvikleren skriver en klasse som henter dataene. I skjemaet viser du enkeltverdier med uttrykket `externalApi` og lister i en tabell med komponenten `List`.

{{% notice warning %}}
**Bruk `externalApi` bare til å vise tekst.** Backend i appen kjenner ikke funksjonen ennå og gir en feil når den møter den. Bruk den derfor ikke i `hidden`, `required`, validering, beregninger eller i prosessen. Vi har meldt feilen i [Altinn/altinn-studio#21350](https://github.com/Altinn/altinn-studio/issues/21350).
{{% /notice %}}

## Slik virker det

Slik virker uttrykket `externalApi`. En tabell henter dataene på en annen måte, se [I en tabell](#i-en-tabell).

1. Utvikleren lager en klasse som henter dataene, og registrerer den i appen.
2. Appen gjør dataene tilgjengelige for hver instans gjennom et eget endepunkt.
3. Første gang et uttrykk med `externalApi` trenger dataene, henter nettleseren dem fra endepunktet. Den henter da dataene fra alle de eksterne API-ene appen har, ikke bare det ene uttrykket bruker.
4. Nettleseren husker dataene en stund og bruker dem om igjen. Når nettleseren har glemt dem, eller brukeren laster inn siden på nytt, henter den dataene igjen.

Nettleseren henter ikke dataene på nytt når brukeren endrer noe i skjemaet. Dataene kan derfor ikke avhenge av det brukeren fyller ut.

Fordi uttrykket henter fra alle de eksterne API-ene, kaller appen alle API-ene hver gang nettleseren henter dataene til uttrykket, også de dataene skjemaet ikke viser. Det tar tid, og det kan koste penger for den som leverer API-et.

## Lage en klient

Klienten er en klasse som implementerer grensesnittet `IExternalApiClient`. Den har to deler:

- `Id` er navnet du bruker for å vise til klienten i skjemaet. Skriv navnet nøyaktig likt i skjemaet. Uttrykket `externalApi` skiller mellom store og små bokstaver, og et feil navn gir tom tekst uten feilmelding.
- `GetExternalApiData` henter dataene og returnerer dem som et objekt.

Eksempelet returnerer faste data, slik at du ser formen. I en ekte klient henter du dataene fra API-et, se [Kalle et API med Maskinporten](#kalle-et-api-med-maskinporten).

Appen lager alle klientene for å lese `Id`, også når ingen henter data. Hold derfor konstruktøren enkel, og la `Id` være en fast verdi.

{{< code-title >}}
App/logic/DokumentApiClient.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features.ExternalApi;
using Altinn.App.Core.Models;

public class DokumentApiClient : IExternalApiClient
{
    public string Id => "dokumenter";

    public Task<object?> GetExternalApiData(
        InstanceIdentifier instanceIdentifier,
        Dictionary<string, string> queryParams
    )
    {
        var data = new DokumentListe
        {
            Tittel = "Dokumenter i saken",
            Dokumenter =
            [
                new Dokument { Navn = "Panteattest", Dato = "2026-10-01" },
                new Dokument { Navn = "Registerutskrift", Dato = "2026-10-15" },
            ],
        };

        return Task.FromResult<object?>(data);
    }
}

public class DokumentListe
{
    public required string Tittel { get; set; }
    public required List<Dokument> Dokumenter { get; set; }
}

public class Dokument
{
    public required string Navn { get; set; }
    public required string Dato { get; set; }
}
```

Appen sender dataene som JSON med små forbokstaver i navnene. Egenskapen `Dokumenter` heter derfor `dokumenter` i skjemaet. Det gjelder egenskaper i C#-klasser. Returnerer klienten JSON den har fått fra API-et, for eksempel som `JsonElement`, beholder navnene formen de har i API-et.

## Registrere klienten

Registrer klienten i `Program.cs`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

{{< highlight csharp "linenos=false,hl_lines=1 9" >}}
using Altinn.App.Core.Features.ExternalApi;

void RegisterCustomAppServices(
  IServiceCollection services,
  IConfiguration config,
  IWebHostEnvironment env
)
{
  services.AddTransient<IExternalApiClient, DokumentApiClient>();
}
{{< / highlight >}}

Har appen flere klienter, registrerer du hver av dem på samme måte. Gi dem ulike navn. Har to klienter samme navn, bruker appen den som er registrert først, uten å si fra.

## Vise dataene i skjemaet

### Med uttrykket externalApi

`externalApi` tar navnet på klienten og stien til verdien du vil vise. Stien bruker punktum mellom nivåene og hakeparenteser for plassen i en liste. Den første plassen er `0`.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["7-11"]}
{
  "id": "forsteDokument",
  "type": "Text",
  "textResourceBindings": {
    "title": "forsteDokument.title"
  },
  "value": [
    "externalApi",
    "dokumenter",
    "dokumenter[0].navn"
  ]
}
```

Med dataene fra eksempelet viser komponenten «Panteattest».

Funksjonen returnerer alltid tekst eller `null`:

- Tall og `true` blir tekst, for eksempel `"42"`.
- Lister og objekter gir `null`. Du kan altså ikke telle elementene i en liste eller sjekke om listen er tom.
- `0`, `false`, en tom tekst og en sti som ikke finnes, gir også `null`.

### I en tabell

Komponenten `List` viser en liste fra et eksternt API som en tabell. Den bruker ikke `IExternalApiClient`. Radene kommer fra en dataliste, en egen klasse som henter dataene fra API-et.

Lag en sikret dataliste med grensesnittet `IInstanceDataListProvider`. Da kan bare brukere med lesetilgang til instansen hente dataene. Eksempelet returnerer faste data og bruker klassen `Dokument` fra eksempelet over:

{{< code-title >}}
App/logic/DataLists/DokumentDataListProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Models;

public class DokumentDataListProvider : IInstanceDataListProvider
{
    public string Id => "dokumentliste";

    public Task<DataList> GetInstanceDataList(
        InstanceIdentifier instanceIdentifier,
        string? language,
        Dictionary<string, string> keyValuePairs
    )
    {
        List<object> dokumenter =
        [
            new Dokument { Navn = "Panteattest", Dato = "2026-10-01" },
            new Dokument { Navn = "Registerutskrift", Dato = "2026-10-15" },
        ];

        return Task.FromResult(
            new DataList
            {
                ListItems = dokumenter,
                _metaData = new DataListMetadata { TotaltItemsCount = dokumenter.Count },
            }
        );
    }
}
```

Registrer klassen i `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstanceDataListProvider, DokumentDataListProvider>();
```

Sett `dataListId` til navnet på datalisten og `secure` til `true` på komponenten. Nøklene i `tableHeaders` er feltene i hver rad:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["4-5"]}
{
  "id": "dokumenttabell",
  "type": "List",
  "dataListId": "dokumentliste",
  "secure": true,
  "tableHeaders": {
    "navn": "dokumenttabell.navn",
    "dato": "dokumenttabell.dato"
  }
}
```

Uten `dataModelBindings` viser komponenten bare radene. Med `dataModelBindings` kan brukeren velge én eller flere rader, og appen lagrer verdiene i datamodellen. Se [komponentsiden for List]({{< relref "/altinn-studio/v9/develop-a-service/components/List" >}}) for søk, sortering, sidevalg og alle egenskapene.

## Kalle et API med Maskinporten

Krever API-et Maskinporten, gir du klienten en HTTP-klient som legger på et token. Appen bruker Maskinporten-klienten Altinn Studio har satt opp for den. Se [Bruke Maskinporten i appkoden]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten#appkode" >}}) for hvordan HTTP-klienten får token, og [Legge til Maskinporten-scopes]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten/add-scopes" >}}) for hvordan du gir appen scopene API-et krever.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

{{< highlight csharp "linenos=false,hl_lines=1 9-11 13" >}}
using Altinn.App.Core.Features.ExternalApi;

void RegisterCustomAppServices(
  IServiceCollection services,
  IConfiguration config,
  IWebHostEnvironment env
)
{
  services
    .AddHttpClient<DokumentApiClient>(client => client.BaseAddress = new Uri("https://api.example.no/"))
    .UseMaskinportenAuthorization("example:dokumenter.read");

  services.AddTransient<IExternalApiClient>(sp => sp.GetRequiredService<DokumentApiClient>());
}
{{< / highlight >}}

Den siste linjen gjør at appen bruker den samme klienten, med HTTP-klienten og Maskinporten-tokenet, når den henter data fra det eksterne API-et.

{{< code-title >}}
App/logic/DokumentApiClient.cs
{{< /code-title >}}

```csharp
using System.Net.Http.Json;
using Altinn.App.Core.Features.ExternalApi;
using Altinn.App.Core.Models;

public class DokumentApiClient(HttpClient httpClient) : IExternalApiClient
{
    public string Id => "dokumenter";

    public async Task<object?> GetExternalApiData(
        InstanceIdentifier instanceIdentifier,
        Dictionary<string, string> queryParams
    )
    {
        return await httpClient.GetFromJsonAsync<DokumentListe>("dokumenter");
    }
}
```

Henter du radene til en `List`, gjør du det samme i datalisten. Registrer den som over, med `DokumentDataListProvider` og `IInstanceDataListProvider` i stedet for `DokumentApiClient` og `IExternalApiClient`:

{{< code-title >}}
App/logic/DataLists/DokumentDataListProvider.cs
{{< /code-title >}}

```csharp
using System.Net.Http.Json;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models;

public class DokumentDataListProvider(HttpClient httpClient) : IInstanceDataListProvider
{
    public string Id => "dokumentliste";

    public async Task<DataList> GetInstanceDataList(
        InstanceIdentifier instanceIdentifier,
        string? language,
        Dictionary<string, string> keyValuePairs
    )
    {
        var svar = await httpClient.GetFromJsonAsync<DokumentListe>("dokumenter");
        List<object> dokumenter = [.. svar?.Dokumenter ?? []];

        return new DataList
        {
            ListItems = dokumenter,
            _metaData = new DataListMetadata { TotaltItemsCount = dokumenter.Count },
        };
    }
}
```

## Når noe går galt

Brukeren ser ingen feilmelding når et eksternt API feiler:

- Uttrykket `externalApi` gir tom tekst.
- En `List` viser ingen rader.
- Du ser feilen som en mislykket forespørsel i nettverksfanen i utviklerverktøyene til nettleseren.

For uttrykket `externalApi` kommer statuskoden an på feilen i klienten. Gir klienten en `HttpRequestException` med statuskode, svarer endepunktet med den samme statuskoden. Avviser API-et tokenet, får nettleseren derfor statuskode 401 eller 403. Andre feil gir statuskode 500.

Endepunktet sender feilmeldingen fra unntaket videre til nettleseren. Ikke ta med personopplysninger eller andre sensitive opplysninger i feilmeldingene fra klienten.

## Hente dataene fra endepunktet

Du kan også hente dataene direkte, for eksempel fra et annet system:

```text
GET {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/api/external/{externalApiId}
```

- `{externalApiId}` er navnet på klienten, altså verdien i `Id`.
- Den som kaller endepunktet, må ha lesetilgang til instansen.
- Finnes det ingen klient med navnet, svarer endepunktet med statuskode 400.
- Spørreparametere i adressen sender appen videre til `GetExternalApiData` i `queryParams`. Skjemaet sender aldri spørreparametere, så der er `queryParams` alltid tom.

{{% notice warning %}}
Ikke send fødselsnummer eller andre personopplysninger som spørreparametere. Adressen kan havne i logger og i nettleserhistorikken. Hent heller opplysningene fra instansen i klienten.
{{% /notice %}}

## Kommer du fra v8?

- Metoden heter nå `GetExternalApiData`, uten `Async`. `studioctl app upgrade v9` gir metoden det nye navnet.
- `ConfigureMaskinportenClient` finnes ikke lenger. Se [Kommer du fra v8?]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten#fra-v8" >}}) på siden om Maskinporten.
- I `Text` står uttrykket i `value` på komponenten.
- Uttrykket `["equals", ["externalApi", id, "length"], 0]` i `hidden` fra v8-dokumentasjonen virker ikke. Funksjonen gir `null` for lister og for `0`, og backend gir en feil fordi uttrykket står i `hidden`.

## Spørsmål du kan stille utviklerne

- Hvilke systemer henter appen data fra, og hva skjer i skjemaet hvis et av dem er nede?
- Bruker vi `externalApi` noe annet sted enn i tekst, for eksempel i `hidden` eller `required`?
- Kan dataene endre seg mens brukeren fyller ut skjemaet, og er det et problem at nettleseren ikke henter dem på nytt?
- Hvor mange eksterne API-er kaller appen, og koster hvert kall noe?
- Inneholder dataene personopplysninger, og hvem har tilgang til dem?
