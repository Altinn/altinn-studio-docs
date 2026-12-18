---
title: Forhåndsutfylle data med egendefinert kode
linktitle: Egendefinert kode
description: Slik fyller du ut skjemadata med din egen kode.
tags: [Reviewed]
toc: false

---

Du kan skrive egen kode som fyller ut data når appen oppretter skjemaet. Koden kjører etter forhåndsutfyllingen fra `prefill.json`, så du kan bygge videre på verdiene derfra.

## 1. Lag en ny klasse

Opprett en ny fil i app-prosjektet ditt. Du kan velge navn og plassering selv, men bruk et navnerom som beskriver innholdet, for eksempel `Altinn.App.Logic.Instantiation`.

Klassen må implementere `IInstantiationProcessor`-grensesnittet fra `Altinn.App.Core.Features`.

## 2. Skriv koden for automatisk utfylling

Implementer `DataCreation`-metoden i den nye klassen. Her bestemmer du hvilke felt appen skal fylle ut, og hvilken verdi de skal få.
Her kan du for eksempel gjøre kall for å hente data fra en ekstern kilde, gjøre beregninger eller annen relevant logikk.

Se under for eksempler.

## 3. Registrer klassen din

Åpne `Program.cs`, og legg til denne linjen i metoden `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstantiationProcessor, InstantiationProcessor>();
```

## Eksempler

De to siste eksemplene bruker faste verdier for å vise hvordan du fyller ut feltene. I din egen kode bytter du dem ut med verdier du henter eller beregner. Skal du bare hente data fra Enhetsregisteret eller Folkeregisteret om organisasjonen eller personen brukeren starter appen på vegne av, trenger du ikke kode. Da kan du bruke [konfigurasjonsbasert oppsett]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/config" >}}). Du må bruke kode for å hente data om andre, for eksempel ut fra et organisasjonsnummer brukeren skriver inn, og for å fylle ut felt i lister, for eksempel i en repeterende gruppe.

### Eksempel: Fyll ut e-postadresse og mobilnummer {#instanseierens-profil}

Appen henter kontaktopplysningene til brukeren som startet handlingen, også når brukeren opptrer på vegne av andre.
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

### Eksempel: Fyll ut organisasjonsnummer og navn

Dette fyller ut feltene `Organisasjon.OrgNr` og `Organisasjon.Navn`.

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[17,18,19]}
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic.Instantiation;

public class InstantiationProcessor : IInstantiationProcessor
{
    public async Task DataCreation(Instance instance, object data, Dictionary<string, string>? prefill)
    {
        if (data is Datamodell skjema)
        {
            skjema.Organisasjon ??= new Organisasjon();
            skjema.Organisasjon.OrgNr = "987654321";
            skjema.Organisasjon.Navn = "TestOrganisasjon";
        }

        await Task.CompletedTask;
    }
}
```

### Eksempel: Fyll ut personnummer og navn

Dette fyller ut feltene `Person.Personnr` og `Person.Navn`.

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[17,18,19]}
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic.Instantiation;

public class InstantiationProcessor : IInstantiationProcessor
{
    public async Task DataCreation(Instance instance, object data, Dictionary<string, string>? prefill)
    {
        if (data is Datamodell skjema)
        {
            skjema.Person ??= new Person();
            skjema.Person.Personnr = "11223345678";
            skjema.Person.Navn = "Test Testesen";
        }

        await Task.CompletedTask;
    }
}
```

## Tips
- Bytt ut navnene i eksemplene med klassene og feltene i datamodellen din.
- Bruk en kodeeditor som foreslår feltnavn mens du skriver.
- Opprett objektet først når du skal fylle ut felt som ligger under et annet felt, slik eksemplene gjør med `Organisasjon` og `Person`. Har `prefill.json` allerede fylt ut objektet, må du endre det i stedet for å opprette et nytt. Ellers mister du verdiene.
