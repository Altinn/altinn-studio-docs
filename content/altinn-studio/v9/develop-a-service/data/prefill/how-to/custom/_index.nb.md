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

`IInstantiationProcessor` har to varianter av `DataCreation`:

- Den første tar inn instansen (`Instance`). Den må du alltid skrive.
- Den andre tar inn `IInstanceDataMutator` i stedet for instansen. Bruk den hvis koden din skal legge til dataelementer eller endre instansen. Da lagrer appen endringene sammen med resten av dataene. Skriver du ikke denne varianten, kaller appen den første.

Appen kjører `DataCreation` hver gang den lager et nytt dataelement med skjemadata, ikke bare når den oppretter instansen. Det skjer

- når en oppgave starter og appen lager skjemadata automatisk for oppgaven, også for den første oppgaven i en ny instans
- når brukeren legger til en ny oppføring i et underskjema, eller noen lager et nytt dataelement med skjemadata via API-et
- når et system oppretter en instans og sender med skjemadata i samme forespørsel (multipart)
- når noen kopierer en instans (bare den første varianten)

Appen kjører metoden for alle datatyper med skjemadata, så sjekk alltid typen til `data` før du fyller ut felter. Parameteren `prefill` har bare verdier når den første oppgaven starter, og bare hvis den som opprettet instansen, sendte med verdier. Ellers er den `null`.

Se under for eksempler.

## 3. Registrer klassen din

Åpne `Program.cs` og legg til denne linjen:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstantiationProcessor, MinUtfylling>();
```

## Eksempler

Eksemplene under fyller ut felter med faste verdier. Vil du hente data fra Enhetsregisteret eller Folkeregisteret, kan du bruke [forhåndsutfylling med konfigurasjonsfil]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/config" >}}) i stedet.

### Eksempel: Fyll ut organisasjonsnummer og navn med faste verdier

Dette fyller ut feltene `Organisasjon.OrgNr` og `Organisasjon.Navn` med faste verdier:

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[17,18]}
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic.Instantiation;

public class MinUtfylling : IInstantiationProcessor
{
    public async Task DataCreation(Instance instance, object data, Dictionary<string, string>? prefill)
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

### Eksempel: Fyll ut personnummer og navn med faste verdier

Dette fyller ut feltene `Person.Personnr` og `Person.Navn` med faste verdier:

*Merk at feltnavnene her kun er tenkte eksempler, tilpass til dine behov/data.*

```csharp {hl_lines=[17,18]}
using System.Collections.Generic;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Models;
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic.Instantiation;

public class MinUtfylling : IInstantiationProcessor
{
    public async Task DataCreation(Instance instance, object data, Dictionary<string, string>? prefill)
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
