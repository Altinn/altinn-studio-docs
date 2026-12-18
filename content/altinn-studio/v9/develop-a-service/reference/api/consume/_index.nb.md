---
title: Konsumere API-er i en app
linktitle: Konsumere
description: Slik henter appen data fra API-er på internett
toc: true
tags: [Reviewed]
---

Appen kan hente data fra andre API-er, både organisasjonens egne og eksterne. Det er nyttig når skjemaet trenger opplysninger som brukeren ikke skal måtte fylle ut selv.

På denne siden går du gjennom et eksempel der appen henter opplysninger om en virksomhet fra Enhetsregisteret og fyller dem inn i skjemaet.
Brukeren skriver inn et organisasjonsnummer, og appen fyller ut organisasjonsformen og næringskoden.
Den samme fremgangsmåten fungerer for andre API-er.

{{% notice info %}}
Skal brukeren bare slå opp en virksomhet og få navnet, trenger du ikke skrive kode.
Bruk i stedet komponenten [Finn virksomhet (OrganizationLookup)]({{< relref "/altinn-studio/v9/develop-a-service/components/OrganizationLookup" >}}),
eller [forhåndsutfylling]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill" >}}) hvis du vil hente opplysninger om virksomheten som fyller ut skjemaet.
Du kan også kombinere dem: Komponenten lagrer organisasjonsnummeret, og koden på denne siden henter resten.
{{% /notice %}}

## API-et i eksempelet

Eksempelet bruker det åpne API-et til [Enhetsregisteret](https://data.brreg.no/enhetsregisteret/api/dokumentasjon/no/index.html) hos Brønnøysundregistrene.
API-et krever ingen nøkkel, og endepunktet `https://data.brreg.no/enhetsregisteret/api/enheter/{organisasjonsnummer}` returnerer opplysninger om én virksomhet.

Du kan se hva API-et svarer, ved å åpne adressen i nettleseren:
[https://data.brreg.no/enhetsregisteret/api/enheter/974760673](https://data.brreg.no/enhetsregisteret/api/enheter/974760673).

API-et svarer med statuskode

- `200` og opplysninger om virksomheten når den finnes
- `404` når ingen virksomhet har organisasjonsnummeret
- `400` når organisasjonsnummeret ikke har nøyaktig ni siffer

Krever API-et ditt en nøkkel eller et token, skal du ikke lagre det i koden.
Les hvordan du gir appen tilgang til [hemmeligheter]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/secrets" >}}),
eller hvordan du [integrerer appen med Maskinporten]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten" >}}) hvis API-et krever det.

## Lage API-modeller

Er API-et dokumentert med OpenAPI (Swagger), kan du generere C#-klasser med et verktøy.

Svaret fra API-et inneholder mye mer enn du trenger. Her er et utdrag av svaret for Brønnøysundregistrene:

```json {linenos=false,hl_lines=[6,10]}
{
	"organisasjonsnummer": "974760673",
	"navn": "REGISTERENHETEN I BRØNNØYSUND",
	"organisasjonsform": {
		"kode": "ORGL",
		"beskrivelse": "Organisasjonsledd",
		"_links": {}
	},
	"naeringskode1": {
		"kode": "84.110",
		"beskrivelse": "Generell offentlig administrasjon"
	},
	"antallAnsatte": 488,
	"forretningsadresse": {},
	"postadresse": {},
	"hjemmeside": "www.brreg.no",
	"konkurs": false,
	"underAvvikling": false,
	"_links": {}
}
```

Appen trenger bare dataene på de markerte linjene, altså beskrivelsen av organisasjonsformen og næringskoden.
Du lager derfor en enkel modell med bare disse feltene.

I mappen `App/models` lager du filen `Enhet.cs`:

{{< code-title >}}
App/models/Enhet.cs
{{< /code-title >}}

```csharp
namespace Altinn.App.Models;

public class Enhet
{
    public KodeOgBeskrivelse? Organisasjonsform { get; set; }
    public KodeOgBeskrivelse? Naeringskode1 { get; set; }
}

public class KodeOgBeskrivelse
{
    public string? Kode { get; set; }
    public string? Beskrivelse { get; set; }
}
```

- `Naeringskode1` er merket med `?`, fordi API-et ikke lover at næringskode alltid er med i svaret. Svaret for slettede enheter kan for eksempel mangle næringskode.
- `Organisasjonsform` er alltid med, men `?` gjør at koden tåler at feltet mangler.

## Lage et grensesnitt for klienten

Klienten er klassen som kaller API-et. Et grensesnitt er en fast oppskrift på hvilke metoder klassen skal ha.
Når klienten har et grensesnitt, kan du registrere den i appen og ta den inn der du trenger den (dependency injection).
Da tar .NET seg også av HTTP-klientene for deg.

Lag mappen `App/clients`, og legg filen `IEnhetsregisterKlient.cs` i den:

{{< code-title >}}
App/clients/IEnhetsregisterKlient.cs
{{< /code-title >}}

```csharp
using Altinn.App.Models;

namespace Altinn.App.Clients;

public interface IEnhetsregisterKlient
{
    /// <summary>
    /// Henter opplysninger om en virksomhet fra Enhetsregisteret.
    /// </summary>
    /// <param name="organisasjonsnummer">Organisasjonsnummeret til virksomheten</param>
    /// <returns>Virksomheten, eller null hvis den ikke finnes</returns>
    Task<Enhet?> HentEnhet(string organisasjonsnummer);
}
```

Grensesnittet har én metode, `HentEnhet`, som tar inn et organisasjonsnummer og returnerer et `Enhet`-objekt.

- `Task<...>` betyr at kallet er asynkront.
- Spørsmålstegnet i `Enhet?` betyr at metoden kan returnere `null`, for eksempel hvis ingen virksomhet har organisasjonsnummeret.

## Lage klienten

Klienten kaller API-et og gjør om svaret til en `Enhet`-modell. Her er hele klienten:

{{< code-title >}}
App/clients/EnhetsregisterKlient.cs
{{< /code-title >}}

```csharp
using System.Net;
using System.Text.Json;
using Altinn.App.Models;
using Microsoft.Extensions.Logging;

namespace Altinn.App.Clients;

public class EnhetsregisterKlient : IEnhetsregisterKlient
{
    private readonly HttpClient _client;
    private readonly ILogger<EnhetsregisterKlient> _logger;
    private readonly JsonSerializerOptions _serializerOptions;

    public EnhetsregisterKlient(HttpClient client, ILogger<EnhetsregisterKlient> logger)
    {
        _logger = logger;

        _client = client;
        _client.BaseAddress = new Uri("https://data.brreg.no/enhetsregisteret/api/");

        _serializerOptions = new()
        {
            PropertyNameCaseInsensitive = true
        };
    }

    public async Task<Enhet?> HentEnhet(string organisasjonsnummer)
    {
        // API-et godtar bare organisasjonsnumre med nøyaktig ni siffer
        if (organisasjonsnummer.Length != 9 || !organisasjonsnummer.All(char.IsAsciiDigit))
        {
            return null;
        }

        HttpResponseMessage res = await _client.GetAsync($"enheter/{organisasjonsnummer}");

        if (res.StatusCode == HttpStatusCode.NotFound)
        {
            return null;
        }

        if (!res.IsSuccessStatusCode)
        {
            _logger.LogError(
                "Henting av enhet {Organisasjonsnummer} feilet med statuskode {StatusCode}",
                organisasjonsnummer,
                res.StatusCode);
            return null;
        }

        string resString = await res.Content.ReadAsStringAsync();
        Enhet? enhet = JsonSerializer.Deserialize<Enhet>(resString, _serializerOptions);

        return enhet;
    }
}
```

Slik fungerer klienten:

- Konstruktøren får en `HttpClient` og en logger fra appen. Den setter grunnadressen til API-et og sier at feltnavnene i JSON-svaret ikke skiller mellom store og små bokstaver.
- Grunnadressen må slutte med `/`. Uten skråstreken bytter `enheter/...` ut den siste delen av adressen, og appen kaller `https://data.brreg.no/enhetsregisteret/enheter/...` i stedet for `https://data.brreg.no/enhetsregisteret/api/enheter/...`.
- `HentEnhet` kaller ikke API-et hvis organisasjonsnummeret ikke har ni siffer. Brukeren kan ha skrevet bare en del av nummeret.
- Finner ikke API-et virksomheten, returnerer klienten `null`.
- Svarer API-et med en annen feil, logger klienten feilen og returnerer `null`.

Trenger klienten andre tjenester som er registrert i appen, tar du dem inn i konstruktøren på samme måte som loggeren.

## Bruke klienten når brukeren lagrer

Appen skal fylle ut organisasjonsform og næringskode når brukeren har skrevet inn et organisasjonsnummer.
Det gjør du med en klasse som tar i bruk grensesnittet `IDataWriteProcessor`. Appen kaller klassen hver gang den lagrer skjemadata.
Les mer om når appen kaller klassen, på siden
[Endre skjemadata automatisk]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}).

I eksempelet heter datamodellen `Skjema` og har feltene `Organisasjonsnummer`, `Organisasjonsform` og `Naeringskode`.
Bytt ut navnene med klassen og feltene i din egen datamodell.

{{< code-title >}}
App/logic/EnhetProsessor.cs
{{< /code-title >}}

```csharp
using Altinn.App.Clients;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models;
using Altinn.App.Models;
using Altinn.App.Models.Skjema; // Navnerommet til datamodellen din

namespace Altinn.App.Logic;

public class EnhetProsessor(IEnhetsregisterKlient enhetsregisterKlient) : IDataWriteProcessor
{
    public async Task ProcessDataWrite(
        IInstanceDataMutator instanceDataMutator,
        string taskId,
        DataElementChanges changes,
        string? language)
    {
        foreach (FormDataChange change in changes.FormDataChanges)
        {
            if (change.Type == ChangeType.Deleted
                || change.CurrentFormData is not Skjema skjema)
            {
                continue;
            }

            // Slå bare opp når brukeren har endret organisasjonsnummeret
            if (change.PreviousFormData is Skjema forrige
                && skjema.Organisasjonsnummer == forrige.Organisasjonsnummer)
            {
                continue;
            }

            Enhet? enhet = string.IsNullOrWhiteSpace(skjema.Organisasjonsnummer)
                ? null
                : await enhetsregisterKlient.HentEnhet(skjema.Organisasjonsnummer.Trim());

            skjema.Organisasjonsform = enhet?.Organisasjonsform?.Beskrivelse;
            skjema.Naeringskode = enhet?.Naeringskode1?.Kode;
        }
    }
}
```

Appen kaller prosessoren hver gang brukeren endrer et felt i skjemaet.
Derfor sammenligner prosessoren `CurrentFormData` med `PreviousFormData` og kaller bare API-et når brukeren faktisk har endret organisasjonsnummeret.
Finner ikke appen virksomheten, tømmer prosessoren feltene, slik at brukeren ikke ser opplysninger om en annen virksomhet.

Du endrer modellobjektet direkte. Metoden returnerer ingenting, og appen finner selv ut hva du har endret.

## Registrere klienten og prosessoren

Registrer klienten og prosessoren i `RegisterCustomAppServices` i `App/Program.cs`.
Legg også til `using Altinn.App.Clients;` og `using Altinn.App.Logic;` øverst i filen.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddHttpClient<IEnhetsregisterKlient, EnhetsregisterKlient>();
    services.AddTransient<IDataWriteProcessor, EnhetProsessor>();
}
```

`AddHttpClient` registrerer klienten og gir den en `HttpClient` som .NET styrer.
Fordi både klienten og prosessoren er registrert i appen, får `EnhetProsessor` en `IEnhetsregisterKlient` i konstruktøren uten at du lager den selv.

## Hente data i en stateless app

En stateless app lagrer ikke data, så appen kaller ikke `IDataWriteProcessor`.
Bruk i stedet `ProcessDataRead` i grensesnittet `IDataProcessor`. Appen kjører metoden hver gang den henter skjemadata, også når brukeren endrer noe i skjemaet.

{{< code-title >}}
App/logic/EnhetDataProsessor.cs
{{< /code-title >}}

```csharp
using Altinn.App.Clients;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.App.Models.Skjema; // Navnerommet til datamodellen din
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic;

public class EnhetDataProsessor(IEnhetsregisterKlient enhetsregisterKlient) : IDataProcessor
{
    public async Task ProcessDataRead(Instance instance, Guid? dataId, object data, string? language)
    {
        if (data is not Skjema skjema)
        {
            return;
        }

        Enhet? enhet = string.IsNullOrWhiteSpace(skjema.Organisasjonsnummer)
            ? null
            : await enhetsregisterKlient.HentEnhet(skjema.Organisasjonsnummer.Trim());

        skjema.Organisasjonsform = enhet?.Organisasjonsform?.Beskrivelse;
        skjema.Naeringskode = enhet?.Naeringskode1?.Kode;
    }

    public Task ProcessDataWrite(Instance instance, Guid? dataId, object data, object? previousData, string? language)
    {
        return Task.CompletedTask;
    }
}
```

Registrer prosessoren i `App/Program.cs` sammen med klienten:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddHttpClient<IEnhetsregisterKlient, EnhetsregisterKlient>();
    services.AddTransient<IDataProcessor, EnhetDataProsessor>();
}
```

## Mellomlagre svarene

Organisasjonsform og næringskode endrer seg sjelden, så appen kan ta vare på svaret en stund i stedet for å kalle API-et hver gang.

Appen har allerede en minnebuffer (`IMemoryCache`), så du trenger ikke registrere noe nytt. Du endrer bare `EnhetsregisterKlient.cs`:

{{< code-title >}}
App/clients/EnhetsregisterKlient.cs
{{< /code-title >}}

```csharp
using System.Net;
using System.Text.Json;
using Altinn.App.Models;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Logging;

namespace Altinn.App.Clients;

public class EnhetsregisterKlient : IEnhetsregisterKlient
{
    private readonly HttpClient _client;
    private readonly ILogger<EnhetsregisterKlient> _logger;
    private readonly JsonSerializerOptions _serializerOptions;
    private readonly IMemoryCache _memoryCache;
    private readonly MemoryCacheEntryOptions _cacheOptions;

    public EnhetsregisterKlient(HttpClient client, ILogger<EnhetsregisterKlient> logger, IMemoryCache memoryCache)
    {
        _logger = logger;

        _client = client;
        _client.BaseAddress = new Uri("https://data.brreg.no/enhetsregisteret/api/");

        _serializerOptions = new()
        {
            PropertyNameCaseInsensitive = true
        };

        _memoryCache = memoryCache;
        _cacheOptions = new()
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(24)
        };
    }

    public async Task<Enhet?> HentEnhet(string organisasjonsnummer)
    {
        // API-et godtar bare organisasjonsnumre med nøyaktig ni siffer
        if (organisasjonsnummer.Length != 9 || !organisasjonsnummer.All(char.IsAsciiDigit))
        {
            return null;
        }

        string cacheKey = "Enhet_" + organisasjonsnummer;

        // Returner virksomheten fra minnebufferen hvis den finnes der
        if (_memoryCache.TryGetValue(cacheKey, out Enhet? lagretEnhet))
        {
            return lagretEnhet;
        }

        HttpResponseMessage res = await _client.GetAsync($"enheter/{organisasjonsnummer}");

        if (res.StatusCode == HttpStatusCode.NotFound)
        {
            return null;
        }

        if (!res.IsSuccessStatusCode)
        {
            _logger.LogError(
                "Henting av enhet {Organisasjonsnummer} feilet med statuskode {StatusCode}",
                organisasjonsnummer,
                res.StatusCode);
            return null;
        }

        string resString = await res.Content.ReadAsStringAsync();
        Enhet? enhet = JsonSerializer.Deserialize<Enhet>(resString, _serializerOptions);

        if (enhet is not null)
        {
            // Ta vare på virksomheten i minnebufferen i 24 timer
            _memoryCache.Set(cacheKey, enhet, _cacheOptions);
        }

        return enhet;
    }
}
```

Klienten ser først etter virksomheten i minnebufferen. Finner den den ikke, kaller den API-et og tar vare på svaret i 24 timer.
Velg en tid som passer for dataene du henter. Jo lenger appen tar vare på svaret, jo større er sjansen for at brukeren ser utdaterte opplysninger.

Minnebufferen ligger i minnet til appen. Starter appen på nytt, tømmer den bufferen. Kjører appen i flere kopier, har hver kopi sin egen buffer.
