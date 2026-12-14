---
title: Lage ny kopi
linktitle: Lag kopi
description: Slik lar du brukerne starte en ny instans som er en kopi av en tidligere innsendt instans
weight: 200
tags: [Reviewed]
---

## Beskrivelse

Du kan la brukeren starte en ny instans ved å kopiere en instans som er sendt inn tidligere. Brukeren finner instansen i innboksen og klikker **Lag en kopi**, som er standardteksten på knappen. Appen lager en ny instans og åpner den, med feltene fylt ut med dataene fra den gamle instansen.

Brukeren kan bare kopiere instanser som er sendt inn (arkivert), og må ha lov til både å lese den gamle instansen og å starte en ny.

## Konfigurasjon

Du setter opp funksjonen med `copyInstanceSettings` i `App/config/applicationmetadata.json`. Appen leser innstillingene når brukeren lager kopien, så de gjelder også instanser som ble sendt inn før du endret dem.

Du kan slå funksjonen av og på, velge om appen skal kopiere vedlegg, og utelate datatyper og felt fra kopien.

| Navn | Beskrivelse |
| --- | --- |
| `enabled` | `true` slår på funksjonen. Standard er `false`. |
| `excludedDataTypes` | Liste med datatyper som appen ikke skal kopiere. Gjelder både skjemadata og vedlegg. |
| `excludedDataFields` | Liste med felt i skjemadataene som appen skal tømme i kopien. |
| `includeAttachments` | `true` gjør at appen også kopierer vedlegg. Standard er `false`. |
| `includeDueBefore` | `true` gjør at appen kopierer svarfristen (`dueBefore`). Standard er `false`. |
| `includedDataValues` | Liste med nøkler i `dataValues` som appen skal kopiere fra den gamle instansen. |
| `includedPresentationTexts` | Liste med nøkler i `presentationTexts` som appen skal kopiere fra den gamle instansen. |

### Hvilke data appen kopierer

Appen kopierer bare datatyper som hører til det første steget i prosessen i den nye instansen, altså datatyper som har det steget i `taskIds`. Datatyper i `excludedDataTypes` kopierer appen ikke.

Vedlegg kopierer appen bare når `includeAttachments` er `true`. Vedlegg med en datatype i `excludedDataTypes` kopierer appen ikke.

### Utelate felt

I `excludedDataFields` lister du felt som appen skal tømme i kopien. Det er nyttig for felt du vet at brukeren må fylle ut på nytt hver gang, for eksempel hvilket kvartal skjemaet gjelder for. Du skriver feltene med punktum mellom nivåene, på samme måte som i `dataModelBindings` på en komponent. Felt inne i en repeterende gruppe kan du ikke utelate på denne måten.

### Kopiere svarfrist, dataverdier og presentasjonstekster

Som standard får den nye instansen ingen svarfrist. Den får bare dataverdiene og presentasjonstekstene som appen regner ut fra `dataFields` og [`presentationFields`]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/messagebox/presentationfields" >}}), fordi appen regner dem ut på nytt fra de kopierte skjemadataene.

Sett `includeDueBefore` til `true` for å kopiere svarfristen fra den gamle instansen. Lager et system kopien gjennom API-et og sender med en svarfrist, bruker appen den i stedet.

Med `includedDataValues` og `includedPresentationTexts` velger du hvilke nøkler appen skal kopiere fra den gamle instansen. Nøkler som ikke finnes på den gamle instansen, hopper appen over. Regner appen også ut en nøkkel fra `dataFields` eller `presentationFields`, bruker den verdien den regner ut fra de kopierte skjemadataene. Det er nyttig for dataverdier som koden din setter, for eksempel en verdi som `ICopyInstanceValidator` sjekker. Uten innstillingen mangler verdien når brukeren lager en kopi av en kopi.

### Referanse til den gamle instansen

Den nye instansen får dataverdien `copy.sourceInstanceId` med ID-en til instansen den ble kopiert fra, på formatet `{instanceOwnerPartyId}/{instanceGuid}`. I koden bruker du konstanten `DataValueKeys.CopySourceInstanceId` fra `Altinn.App.Core.Constants` i stedet for å skrive nøkkelen selv.

Lager brukeren en kopi av en kopi, peker verdien som standard på instansen brukeren kopierte. Legger du `copy.sourceInstanceId` til i `includedDataValues`, kopierer appen verdien fra den gamle instansen i stedet. Da peker alle kopiene i en kjede på den første instansen. Har den gamle instansen ingen slik verdi, bruker appen ID-en til den gamle instansen.

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"copyInstanceSettings": {
    "enabled": true,
    "includedDataValues": [
        "copy.sourceInstanceId"
    ]
}
```

## Eksempler

Slå på funksjonen uten å utelate noe:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"copyInstanceSettings": {
    "enabled": true
}
```

Slå på funksjonen, og kopier også vedleggene:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"copyInstanceSettings": {
    "enabled": true,
    "includeAttachments": true
}
```

Slå på funksjonen, og tøm to felt i kopien:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"copyInstanceSettings": {
    "enabled": true,
    "excludedDataFields": [
        "group1.felt2",
        "group23.felt21"
    ]
}
```

Slå på funksjonen, og kopier svarfristen og utvalgte dataverdier og presentasjonstekster:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"copyInstanceSettings": {
    "enabled": true,
    "includeDueBefore": true,
    "includedDataValues": [
        "appVersion",
        "customerId"
    ],
    "includedPresentationTexts": [
        "name"
    ]
}
```

## Endre dataene i kopien med kode

Når appen kopierer skjemadataene, kjører den også [forhåndsutfyllingen]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill" >}}) for datatypen og `DataCreation` i `IInstantiationProcessor`. Der kan du endre dataene i kopien med kode. Se [Forhåndsutfylle data med egen kode]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom" >}}).

## Begrense når brukeren kan lage en kopi

Vil du begrense når brukerne kan kopiere instanser, for eksempel etter en frist eller når appen er endret, kan du skrive en egen sjekk i C#. Du lager en klasse som implementerer `ICopyInstanceValidator`. Appen kjører den bare når brukeren lager en kopi, etter de vanlige [reglene for å starte appen]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/instantiation-validation" >}}). Metoden `Validate` får en `IInstanceDataAccessor` for den gamle instansen og returnerer et `InstantiationValidationResult`, eller `null` hvis alt er i orden.

Returnerer sjekken `Valid = false`, ser brukeren en feilmelding, og appen lager ikke kopien. Vil du ha feilmeldingen på flere språk, bruker du `CustomTextKey` med en tekstnøkkel i stedet for `Message`.

Registrer sjekken i `App/Program.cs`, ellers kjører ikke appen den:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
using Altinn.App.models;

// ...

void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddTransient<ICopyInstanceValidator, CopyInstanceValidator>();
}
```

### Eksempler

Brukeren kan ikke lage en kopi når det har gått mer enn ti dager siden svarfristen.

```C# {hl_lines=[12]}
using System;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models.Validation;

namespace Altinn.App.models;

public class CopyInstanceValidator : ICopyInstanceValidator
{
    private const int NumberOfDaysAfterDueDate = 10;
    
    public async Task<InstantiationValidationResult> Validate(IInstanceDataAccessor sourceInstanceDataAccessor)
    {
        if (sourceInstanceDataAccessor.Instance.DueBefore.HasValue)
        {
            var deadline = sourceInstanceDataAccessor.Instance.DueBefore.Value.AddDays(NumberOfDaysAfterDueDate);
            if (DateTimeOffset.UtcNow > deadline)
            {
                return new InstantiationValidationResult
                {
                    Valid = false,
                    Message = "ERROR: Too long since due date"
                };
            }
        }

        return null;
    }
}
```

Brukeren kan ikke lage en kopi etter en bestemt dato.

```C# {hl_lines=[12]}
using System;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models.Validation;

namespace Altinn.App.models;

public class CopyInstanceValidator : ICopyInstanceValidator
{
    private static readonly DateTime CopiesNotAllowedAfter = new(2026, 6, 30);

    public async Task<InstantiationValidationResult> Validate(IInstanceDataAccessor sourceInstanceDataAccessor)
    {
        if (DateTime.UtcNow > CopiesNotAllowedAfter)
        {
            return new InstantiationValidationResult
            {
                Valid = false,
                Message = "ERROR: Not allowed to copy instances after 2026-06-30"
            };
        }

        return null;
    }
}
```

Brukeren kan ikke lage en kopi hvis appen har fått en ny versjon siden den gamle instansen ble opprettet. Eksempelet forutsetter at appen selv lagrer versjonen i dataverdien `appVersion` når instansen opprettes. Det gjør ikke appen automatisk. Mangler verdien, lar sjekken kopien gå gjennom. Skal sjekken også gjelde kopier av kopier, legger du `appVersion` til i `includedDataValues`.

```C# {hl_lines=[12]}
using System.Linq;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Internal.App;
using Altinn.App.Core.Models.Validation;

namespace Altinn.App.models;

public class CopyInstanceValidator(IAppMetadata appMetadata) : ICopyInstanceValidator
{
    public async Task<InstantiationValidationResult> Validate(IInstanceDataAccessor sourceInstanceDataAccessor)
    {
            var appVersionDataValue = sourceInstanceDataAccessor
                .Instance
                .DataValues
                .SingleOrDefault(x => x.Key == "appVersion");
            var application = await appMetadata.GetApplicationMetadata();
            if (appVersionDataValue != null && appVersionDataValue.Value.Equals(application.VersionId) == false)
            {
                return new InstantiationValidationResult
                {
                    Valid = false,
                    Message = "ERROR: Application version differs from the version that the source instance was created with"
                };
            }

            return null;
    }
}
```
