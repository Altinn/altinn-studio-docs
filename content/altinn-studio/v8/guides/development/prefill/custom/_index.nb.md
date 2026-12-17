---
title: Forhåndsutfyll data automatisk - egendefinert kode
linktitle: Egendefinert kode
description: Slik setter du opp automatisk utfylling av skjemadata med din egen kode.
toc: false
weight: 300
---

## Hva gjør denne funksjonen?

Du kan lage din egen kode for å fylle ut deler av skjemaet automatisk før brukeren begynner. Dette gir deg mer fleksibilitet enn den vanlige konfigurasjonsfilen. Du kan for eksempel:
- Hente data fra et API
- Gjøre beregninger
- Bruke annen logikk du selv bestemmer

## Når bør jeg bruke dette?
Hvis du har behov for kilder utover de som er tilgjengelige via [konfigurasjonsbasert oppsett](/nb/altinn-studio/v8/guides/development/prefill/config/), eller har behov
for annen logikk som del av forhåndsutfyllingen.

## Slik setter du det opp

{{<content-version-selector classes="border-box">}}

{{<content-version-container version-label="v7, v8">}}

I versjon 7 og 8 bruker vi [dependency injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) for egendefinert forhåndsutfylling.

### 1. Lag en ny klasse

Opprett en ny fil i app-prosjektet ditt. Du kan velge navn og plassering selv, men bruk fornuftige navnerom. 
F.eks. `Altinn.App.Logic.Instantiation` eller lignende.

Klassen må implementere `IInstantiationProcessor`-grensesnittet fra `Altinn.App.Core.Features`.

### 2. Skriv koden for automatisk utfylling

Implementer `DataCreation`-metoden i den nye klassen. I denne metoden setter du opp hvilke felt som skal fylles ut automatisk, og hvilken verdi de skal få.
Her kan du f.eks. gjøre kall for å hente data fra en ekstern kilde, gjøre beregninger, eller annen relevant logikk.

Se under for eksempler.

### 3. Registrer klassen din

Legg til `using Altinn.App.Core.Features;` øverst i `Program.cs`.
Hvis du har lagt klassen i et eget navnerom, må du også importere det.

Registrer klassen i `RegisterCustomAppServices`.

```csharp
services.AddTransient<IInstantiationProcessor, InstantiationProcessor>();
```

{{</content-version-container>}}

{{<content-version-container version-label="v4, v5, v6">}}

For versjon 4, 5 og 6 implementeres egendefinert forhåndsutfylling i `InstantiationHandler.cs`.

### 1. Finn riktig fil

Gå til mappen `App/logic` i app-prosjektet ditt og åpne filen `InstantiationHandler.cs`.

### 2. Implementer DataCreation-metoden

Skriv koden din i `DataCreation`-metoden. Her setter du opp hvilke felt som skal fylles ut automatisk, og hvilken verdi de skal få.
Her kan du f.eks. gjøre kall for å hente data fra en ekstern kilde, gjøre beregninger, eller annen relevant logikk.

Se under for eksempler.

{{</content-version-container>}}

{{</content-version-selector>}}

## Eksempler

### Fyll ut e-postadresse og mobilnummer {#instanseierens-profil}

Appen henter kontaktopplysningene til den innloggede brukeren, også når brukeren oppretter skjemaet på vegne av andre.
Når tjenesteeieren oppretter skjemaet, bruker appen fødselsnummeret fra instansen til å hente instanseierens profil.

Har du allerede satt opp `UserProfile` for begge feltene i `*.prefill.json`, trenger du bare koden for tjenesteeieren.
Appen kjører den JSON-baserte forhåndsutfyllingen før `DataCreation`.

Eksempelet fyller bare ut felt som er `null`. Bytt ut `Datamodell`, `Epost` og `Mobilnummer` med navnene i datamodellen din.

Eksempelet bruker `IAuthenticationContext`, som krever `Altinn.App.Core` 8.6.0 eller nyere.
I eldre versjoner kan tjenesteeieren [sende med kontaktopplysningene i forespørselen som oppretter instansen]({{< relref "/altinn-studio/v8/guides/development/prefill/instantiation" >}}).

`IProfileClient` bruker tjenesteeiertokenet fra forespørselen som oppretter instansen.

{{< code-title >}}
Utdrag fra App/logic/InstantiationProcessor.cs
{{< /code-title >}}

```csharp
#nullable enable

using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Features.Auth;
using Altinn.App.Core.Internal.Profile;
using Altinn.App.Models;
using Altinn.Platform.Profile.Models;
using Altinn.Platform.Storage.Interface.Models;

public class InstantiationProcessor(
    IAuthenticationContext auth,
    IProfileClient profiles
) : IInstantiationProcessor
{
    public async Task DataCreation(
        Instance instance,
        object data,
        Dictionary<string, string>? prefill)
    {
        if (data is not Datamodell form)
            return;

        if (form.Epost is not null && form.Mobilnummer is not null)
            return;

        UserProfile? profile;
        switch (auth.Current)
        {
            // Du trenger ikke denne grenen dersom UserProfile i *.prefill.json fyller ut begge feltene.
            case Authenticated.User user:
                profile = await user.LookupProfile();
                break;

            case Authenticated.ServiceOwner owner when owner.Name == instance.Org:
                var ssn = instance.InstanceOwner?.PersonNumber;
                if (string.IsNullOrWhiteSpace(ssn))
                    return;

                profile = await profiles.GetUserProfile(ssn);
                break;

            default:
                return;
        }

        form.Epost ??= profile?.Email;
        form.Mobilnummer ??= profile?.PhoneNumber;
    }
}
```

{{<content-version-selector classes="border-box">}}

{{<content-version-container version-label="v7, v8">}}

### Eksempel: Sett organisasjonsnummer og navn

Dette fyller ut feltet `Organisasjon.Orgnr` med et egendefinert organisasjonsnummer:

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[17,18]}
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic.Instantiation;

public class InstantiationProcessor : IInstantiationProcessor
{
    public async Task DataCreation(Instance instance, object data, Dictionary<string, string> prefill)
    {
        if (data is Datamodell skjema)
        {
            skjema.Organisasjon = new Organisasjon
            {
                OrgNr = "987654321",
                Navn = "TestOrganisasjon"
            };
        }

        await Task.CompletedTask;
    }
}
```

### Eksempel: Sett personnummer og navn

Dette fyller ut feltet `Person.Personnr` med personnummer og feltet `Person.Navn` med navn.

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[17,18]}
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic.Instantiation;

public class InstantiationProcessor : IInstantiationProcessor
{
    public async Task DataCreation(Instance instance, object data, Dictionary<string, string> prefill)
    {
        if (data is Datamodell skjema)
        {
            skjema.Person = new Person
            {
                Personnr = "11223345678",
                Navn = "Test Testesen"
            };
        }

        await Task.CompletedTask;
    }
}
```


{{</content-version-container>}}

{{<content-version-container version-label="v4, v5, v6">}}

### Eksempel: Hent organisasjonsnummer og navn fra Enhetsregisteret

Dette fyller ut feltet `Organisasjon.Orgnr` med egendefinert organisasjonsnummer:

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[7,8]}
public async Task DataCreation(Instance instance, object data)
{
    if (data is Datamodell skjema)
    {
        skjema.Organisasjon = new Organisasjon
        {
            OrgNr = "987654321",
            Navn = "TestOrganisasjon"
        };
    }
}
```

### Eksempel: Eksempel: Sett personnummer og navn

Dette fyller ut feltet `Person.Personnr` med personnummer og feltet `Person.Navn` med navn.

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine felter/data.*

```csharp {hl_lines=[7,8]}
    public async Task DataCreation(Instance instance, object data)
{
    if (data is Datamodell skjema)
    {
        skjema.Person = new Person
        {
            Personnr = "11223345678",
            Navn = "Test Testesen"
        };
    }
}
```

{{</content-version-container>}}

{{</content-version-selector>}}

## Tips
- Du kan gjøre oppslag mot eksterne kilder for å hente inn data som så kan brukes til forhåndsutfylling.
- Husk at alle navn/felter i eksemplene må byttes ut med navn på klassen/feltene for din datamodell.
- Bruk en god kodeeditor for å få hjelp med å finne riktige feltnavn (intellisense).
- Husk å opprette objekter for komplekse typer før du fyller ut underelementer.