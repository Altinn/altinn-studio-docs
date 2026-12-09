---
draft: true
title: List
---

{{< component-screenshot src="List.png" alt="Screenshot of List: a table where the user selects one row, with pagination below" >}}

## Get the rows from the app

The rows in the table come from a data list that you create in the app's code. The component finds the data list with
`dataListId`. The component sends search, sorting and page selection to your code in `keyValuePairs`, and your code has
to apply them.

The data list can be open or secured:

- You create an open data list with `IDataListProvider`. Use it only for data anyone may see, such as a list of professions or municipalities.
- You create a secured data list with `IInstanceDataListProvider` and `"secure": true` on the component. Use it when the list is based on data about the user or the instance owner, or on a lookup in a register or a case management system.

{{%notice warning%}}
An open data list is an open API. Anyone can fetch it from `{org}/{app}/api/datalists/{dataListId}` without logging in
and without starting the service. The caller decides every value in `keyValuePairs`.
{{%/notice%}}

### Create a secured data list

Before your code runs, the app checks that the user has read access to the instance according to the rules in
`policy.xml`. A secured data list therefore needs an instance.

The app only checks that the user can read the instance. The values in `keyValuePairs` still come from the caller, and
the user can change them. This also applies to values you send with `queryParameters`. So work out who the
list is about from the instance. An organisation number in `keyValuePairs` does not mean that the user has access to
that organisation.

The example below gets the instance owner from the instance and uses the instance owner's organisation number in the
lookup:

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

        // Your own code that gets the organisation's employees from your case management system
        List<object> employees = await GetEmployeesAsync(party?.OrgNumber);

        return new DataList
        {
            ListItems = employees,
            _metaData = new DataListMetadata { TotaltItemsCount = employees.Count },
        };
    }
}
```

Register the class in `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstanceDataListProvider, EmployeesDataListProvider>();
```

Set `secure` to `true` on the component. The component then fetches the list from
`{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/datalists/{dataListId}`:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["10-11"]}
{
  "id": "employee-list",
  "type": "List",
  "dataModelBindings": {
    "name": "Employee.Name"
  },
  "tableHeaders": {
    "name": "Name"
  },
  "dataListId": "employees",
  "secure": true
}
```

You create an open data list the same way, but with `IDataListProvider`, the `GetDataList` method and without `secure`.

## Properties

{{< component-props "List" >}}
