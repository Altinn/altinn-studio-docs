---
title: List
description: '`List` brukes til å presentere innholdsrike data til bruker i tabellformat. Hver rad i tabellen er velgbar. Komponenten støtter søk, sortering og paginering.'
componentName: "Liste"
---

{{< component-screenshot src="List.png" alt="Skjermbilde av List: en tabell der brukeren velger én rad, med sidevelger under" >}}

## Hente radene fra appen

Radene i tabellen kommer fra en dataliste som du lager i koden til appen. Komponenten finner datalisten med `dataListId`.
Søk, sortering og sidevalg sender komponenten til koden din i `keyValuePairs`, og koden din må selv bruke dem.

Lag en sikret dataliste med mindre alle kan få se dataene. Bare brukere med tilgang til instansen kan hente en sikret
dataliste, mens [hvem som helst kan hente en åpen dataliste](#lage-en-åpen-dataliste) uten å logge inn.

### Lage en sikret dataliste

En sikret dataliste lager du med grensesnittet `IInstanceDataListProvider` og `"secure": true` på komponenten. Før
koden din kjører, sjekker appen at brukeren har lesetilgang til instansen etter reglene i `policy.xml`. En sikret
dataliste trenger derfor en instans.

Appen sjekker bare at brukeren kan lese instansen. Verdiene i `keyValuePairs` kommer fortsatt fra den som kaller API-et,
og brukeren kan endre dem. Det gjelder også verdier du sender med `queryParameters`. Finn derfor ut fra
instansen hvem listen gjelder. Et organisasjonsnummer i `keyValuePairs` betyr ikke at brukeren har tilgang til den
organisasjonen.

Eksempelet under henter avgiveren fra instansen og bruker organisasjonsnummeret til avgiveren i oppslaget:

{{< code-title >}}
App/logic/DataLists/EmployeesDataListProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Internal.Registers;
using Altinn.App.Core.Models;
using Altinn.Platform.Register.Models;

namespace Altinn.App.logic.DataLists;

public class EmployeesDataListProvider(IAltinnPartyClient partyClient) : IInstanceDataListProvider
{
    public string Id { get; } = "employees";

    public async Task<DataList> GetInstanceDataList(
        InstanceIdentifier instanceIdentifier,
        string? language,
        Dictionary<string, string> keyValuePairs)
    {
        Party? party = await partyClient.GetParty(instanceIdentifier.InstanceOwnerPartyId);

        // Din egen kode som henter de ansatte i organisasjonen fra fagsystemet
        List<object> employees = await GetEmployeesAsync(party?.OrgNumber);

        return new DataList
        {
            ListItems = employees,
            _metaData = new DataListMetadata { TotaltItemsCount = employees.Count },
        };
    }
}
```

Registrer klassen i `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstanceDataListProvider, EmployeesDataListProvider>();
```

Sett `secure` til `true` på komponenten. Da henter komponenten listen fra
`{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/datalists/{dataListId}`:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["10-11"]}
{
  "id": "employee-list",
  "type": "List",
  "dataModelBindings": {
    "name": "Ansatt.Navn"
  },
  "tableHeaders": {
    "name": "Navn"
  },
  "dataListId": "employees",
  "secure": true
}
```

### Lage en åpen dataliste

{{%notice warning%}}
En åpen dataliste er et åpent API. Hvem som helst kan hente den på `{org}/{app}/api/datalists/{dataListId}` uten å logge
inn og uten å starte tjenesten. Den som kaller API-et, bestemmer selv alle verdiene i `keyValuePairs`.
{{%/notice%}}

Bruk en åpen dataliste bare til data som alle kan se, for eksempel en liste over yrker eller kommuner. Bruk en sikret
dataliste hvis koden henter opplysninger om personer eller virksomheter, eller kaller andre systemer med appens egne
tilganger. En app uten
instans (stateless) kan bare bruke åpne datalister.

En åpen dataliste lager du med grensesnittet `IDataListProvider`. Metoden heter `GetDataList` og får ikke vite hvilken
instans listen gjelder:

{{< code-title >}}
App/logic/DataLists/ProfessionsDataListProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Models;

namespace Altinn.App.logic.DataLists;

public class ProfessionsDataListProvider : IDataListProvider
{
    public string Id { get; } = "professions";

    public Task<DataList> GetDataList(string? language, Dictionary<string, string> keyValuePairs)
    {
        List<object> professions =
        [
            new { Profession = "Utvikler" },
            new { Profession = "Sykepleier" },
            new { Profession = "Snekker" },
        ];

        return Task.FromResult(new DataList
        {
            ListItems = professions,
            _metaData = new DataListMetadata { TotaltItemsCount = professions.Count },
        });
    }
}
```

Registrer klassen som `IDataListProvider`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IDataListProvider, ProfessionsDataListProvider>();
```

Utelat `secure` på komponenten, eller sett den til `false`.

## Egenskaper

{{< component-props "List" >}}
