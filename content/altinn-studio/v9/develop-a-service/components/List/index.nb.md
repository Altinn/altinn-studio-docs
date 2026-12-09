---
title: List
description: '`List` brukes til å presentere innholdsrike data til bruker i tabellformat. Hver rad i tabellen er velgbar. Komponenten støtter søk, sortering og paginering.'
componentName: "Liste"
---

{{< component-screenshot src="List.png" alt="Skjermbilde av List: en tabell der brukeren velger én rad, med sidevelger under" >}}

## Hente radene fra appen

Radene i tabellen kommer fra en dataliste som du lager i koden til appen. Komponenten finner datalisten med `dataListId`.
Søk, sortering og sidevalg sender komponenten til koden din i `keyValuePairs`, og koden din må selv bruke dem.

Datalisten kan være åpen eller sikret:

- En åpen dataliste lager du med `IDataListProvider`. Bruk den bare til data som alle kan se, for eksempel en liste over yrker eller kommuner.
- En sikret dataliste lager du med `IInstanceDataListProvider` og `"secure": true` på komponenten. Bruk den når listen bygger på data om brukeren eller avgiveren, eller på oppslag i et register eller et fagsystem.

{{%notice warning%}}
En åpen dataliste er et åpent API. Hvem som helst kan hente den på `{org}/{app}/api/datalists/{dataListId}` uten å logge
inn og uten å starte tjenesten. Den som kaller API-et, bestemmer selv alle verdiene i `keyValuePairs`.
{{%/notice%}}

### Lage en sikret dataliste

Før koden din kjører, sjekker appen at brukeren har lesetilgang til instansen etter reglene i `policy.xml`. En sikret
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

En åpen dataliste lager du på samme måte, men med `IDataListProvider`, metoden `GetDataList` og uten `secure`.

## Egenskaper

{{< component-props "List" >}}
