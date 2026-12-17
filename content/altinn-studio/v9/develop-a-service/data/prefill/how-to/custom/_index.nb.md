---
title: Forhåndsutfylle data automatisk - egendefinert kode
linktitle: Egendefinert kode
description: Slik setter du opp automatisk utfylling av skjemadata med din egen kode.
tags: [needsReview]
toc: false

---

Vi bruker [dependency injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) for egendefinert forhåndsutfylling.

## 1. Lag en ny klasse

Opprett en ny fil i app-prosjektet ditt. Du kan velge navn og plassering selv, men bruk fornuftige navnerom. 
F.eks. `Altinn.App.Logic.Instantiation` eller lignende.

Klassen må implementere `IInstantiationProcessor`-grensesnittet fra `Altinn.App.Core.Features`.

## 2. Skriv koden for automatisk utfylling

Implementer `DataCreation`-metoden i den nye klassen. I denne metoden setter du opp hvilke felt som skal fylles ut automatisk, og hvilken verdi de skal få.
Her kan du for eksempel gjøre kall for å hente data fra en ekstern kilde, gjøre beregninger eller annen relevant logikk.

Se under for eksempler.

## 3. Registrer klassen din

Åpne `Program.cs` og legg til denne linjen:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstantiationProcessor, InstantiationProcessor>();
```

## Eksempler

### Fyll ut e-postadresse og mobilnummer {#instanseierens-profil}

Appen henter kontaktopplysningene til den innloggede brukeren, også når brukeren oppretter skjemaet på vegne av andre.
Når tjenesteeieren oppretter skjemaet, bruker appen fødselsnummeret fra instansen til å hente instanseierens profil.

Har du allerede satt opp `UserProfile` for begge feltene i `*.prefill.json`, trenger du bare koden for tjenesteeieren.
Appen kjører den JSON-baserte forhåndsutfyllingen før `DataCreation`.

Eksempelet fyller bare ut felt som er `null`. Bytt ut `Datamodell`, `Epost` og `Mobilnummer` med navnene i datamodellen din.

Når arbeidsflytmotoren kaller appen, viser `OnBehalfOf` hvem som startet handlingen. Bruk `StorageAuthenticationMethod.ServiceOwner()` for å hente profilen med et tjenesteeiertoken.

{{< code-title >}}
Utdrag fra App/logic/InstantiationProcessor.cs
{{< /code-title >}}

```csharp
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
            // Du trenger ikke disse to grenene dersom UserProfile i *.prefill.json fyller ut begge feltene.
            case Authenticated.User user:
                profile = await user.LookupProfile();
                break;
            case Authenticated.App { OnBehalfOf: InitiatingClient.User initiator }:
                profile = await initiator.LookupProfile();
                break;

            case Authenticated.ServiceOwner owner when owner.Name == instance.Org:
            case Authenticated.App { OnBehalfOf: InitiatingClient.ServiceOwner caller }
                when caller.Name == instance.Org:
                var ssn = instance.InstanceOwner?.PersonNumber;
                if (string.IsNullOrWhiteSpace(ssn))
                    return;

                profile = await profiles.GetUserProfile(ssn, StorageAuthenticationMethod.ServiceOwner());
                break;

            default:
                return;
        }

        form.Epost ??= profile?.Email;
        form.Mobilnummer ??= profile?.PhoneNumber;
    }
}
```

### Eksempel: Hent organisasjonsnummer og navn fra Enhetsregisteret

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

### Eksempel: Hent personnummer og navn fra Folkeregisteret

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

## Tips
- Du kan gjøre oppslag mot eksterne kilder for å hente inn data som så kan brukes til forhåndsutfylling.
- Husk at alle navn/felter i eksemplene må byttes ut med navn på klassen/feltene for din datamodell.
- Bruk en god kodeeditor for å få hjelp med å finne riktige feltnavn (intellisense).
- Husk å opprette objekter for komplekse typer før du fyller ut underelementer.
