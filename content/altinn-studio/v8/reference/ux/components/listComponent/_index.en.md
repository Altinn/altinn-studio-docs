---
title: List
description: The List component is used to present data to the user in a table. Every row in the table is selectable. The component
 supports search, sorting and pagination.
toc: false
weight: 10
---

![ListComponent](listComponent.png "Eksempel på hvordan listekomponenten ser ut")

## How to define the component in code 
The component is of type `List`. One example on definition of list component in layout.json:
```json
{
    "id": "list-component",
    "type": "List",
    "textResourceBindings": {
        "title": "Hvem gjelder saken?"
    },
    "dataModelBindings": {
        "name": "SelectedItem",
        "profession": "SelectedItemProfession"
    },
    "bindingToShowInSummary": "SelectedItem",
    "dataListId": "people",
    "secure": true,
    "tableHeaders": {
        "name": "Navn",
        "age": "Alder",
        "profession": "Yrke"
    },
    "sortableColumns": [ "age" ],
    "pagination": {
        "alternatives": [ 5, 10 ],
        "default": 5
    },
    "required": true,
    "tableHeadersMobile": [ "name", "age" ]
},
```

## Populating the table
The rows in the table come from a data list that you create in the app's code, in a class that implements the interface
`IInstanceDataListProvider`. This works much like code lists. With `dataListId` on the component you set which data list
the component uses, and with `"secure": true` the component fetches it as a secured data list.
Read [what the app checks before it returns a secured data list](#secured-data-lists), and
[when you can use an open data list instead](#open-data-lists).

Register the class in the `RegisterCustomAppServices` method in `Program.cs`. Here is an example of a class that
implements `IInstanceDataListProvider`:

```csharp
public class ListCases : IInstanceDataListProvider
{
    public string Id { get; set; } = "people";

    public Task<DataList> GetInstanceDataListAsync(InstanceIdentifier instanceIdentifier, string? language, Dictionary<string, string> keyValuePairs)
    {
        int start = 0;
        int count = 10;
        string search = "";

        if (keyValuePairs.ContainsKey("search") )
        {
            search = keyValuePairs["search"];
        }

        if (keyValuePairs.ContainsKey("size") && keyValuePairs.ContainsKey("page"))
        {
            string size = keyValuePairs["size"];
            string page = keyValuePairs["page"];

            start = int.Parse(size) * int.Parse(page);
            count = int.Parse(size);
        }

        List<ListItem> items = new List<ListItem>();

        items.Add(new ListItem { Name = "Caroline", Age = 28, Profession = "Utvikler" });
        items.Add(new ListItem { Name = "Kåre", Age = 37, Profession = "Sykepleier" });
        items.Add(new ListItem { Name = "Johanne", Age = 27, Profession = "Utvikler" });
        items.Add(new ListItem { Name = "Kari", Age = 56, Profession = "Snekker" });
        items.Add(new ListItem { Name = "Petter", Age = 19, Profession = "Personlig trener" });
        items.Add(new ListItem { Name = "Hans", Age = 80, Profession = "Pensjonist" });
        items.Add(new ListItem { Name = "Siri", Age = 28, Profession = "UX designer" });
        items.Add(new ListItem { Name = "Tiril", Age = 40, Profession = "Arkitekt" });
        items.Add(new ListItem { Name = "Karl", Age = 49, Profession = "Skuespiller" });
        items.Add(new ListItem { Name = "Mette", Age = 33, Profession = "Artist" });

        
        if (!String.IsNullOrEmpty(search))
        {
            items = items.Where(o => (o.Name == search)).ToList();
        }

        if (keyValuePairs.ContainsKey("sortDirection"))
        {
            string sortDirection = keyValuePairs["sortDirection"];
            if (sortDirection == "asc")
            {
                items = items.OrderBy(o => o.Age).ToList();
            }
            else if (sortDirection == "desc") 
            {
                items = items.OrderBy(o => o.Age).ToList();
                items.Reverse();
            }
        }
        
        DataListMetadata appListsMetaData = new DataListMetadata() { TotaltItemsCount = items.Count };
       
        List<object> objectList = new List<object>();
        items.ForEach(o => objectList.Add(o));

        int boundedCount = start + count > items.Count ? items.Count - start : count;
        return Task.FromResult(new DataList { ListItems = objectList.GetRange(start, boundedCount), _metaData = appListsMetaData });
    }
}
```
To register this example as a service you would add `services.AddTransient<IInstanceDataListProvider, ListCases>();` in the `RegisterCustomAppServices` method located in `Program.cs`
In this example the list is created in code, but it is also possible to call an API which returns that data to be presented in the table. 
If this API supports sorting, pagination and search, you can pass this variables to the API to avoid fetching unnecessary data. 

## Secured data lists

With `IInstanceDataListProvider` and `"secure": true` the component fetches the list from
`{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/datalists/{dataListId}`. Before your code runs, the app
checks that the user has read access to the instance according to the rules in `policy.xml`. A secured data list
therefore needs an instance.

The app only checks that the user can read the instance. The values in `keyValuePairs` come from the caller, and the
user can change them. This also applies to values you send from the data model with `mapping`. So work out who the list
is about from the instance. An organisation number in `keyValuePairs` does not mean that the user has access to that
organisation.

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

    public async Task<DataList> GetInstanceDataListAsync(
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

## Open data lists

{{%notice warning%}}
An open data list is an open API. Anyone can fetch it from `{org}/{app}/api/datalists/{dataListId}` without logging in
and without starting the service. The caller decides every value in `keyValuePairs`.
{{%/notice%}}

Use an open data list only for data anyone may see, such as a list of professions or municipalities. Use a secured data
list if the code fetches information about people or organisations, or calls other systems with the app's own access.
An app without
instances (stateless) can only use open data lists.

You create an open data list with the interface `IDataListProvider`. The method is called `GetDataListAsync` and does
not know which instance the list is for:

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

    public Task<DataList> GetDataListAsync(string? language, Dictionary<string, string> keyValuePairs)
    {
        List<object> professions =
        [
            new { Profession = "Developer" },
            new { Profession = "Nurse" },
            new { Profession = "Carpenter" },
        ];

        return Task.FromResult(new DataList
        {
            ListItems = professions,
            _metaData = new DataListMetadata { TotaltItemsCount = professions.Count },
        });
    }
}
```

Register the class as an `IDataListProvider`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IDataListProvider, ProfessionsDataListProvider>();
```

Leave out `secure` on the component, or set it to `false`.

## Columns
The table columns is defined in the component with the field `tableHeaders`. It is an object, where the keys correspond to fields in your
data model representing a row. In the example above the model is ListItem with name, age and profession as fields. To support multiple 
languages this array can be populated with keys from the language files. For the content of the cells to match the header, you 
need to make sure that the table data is structured in the same order as the table headers. 

## Sorting
In `layout.json` you define which columns should be sortable with the field `sortableColumns`.
This is an array of strings, and the strings you use here also has to be defined as a header in the field `tableHeaders`.
When a column is sortable the column header will have an arrow to show the direction of the sorting.
The sorting logic you will have to implement your self. The method `GetInstanceDataListAsync` takes the parameter `keyValuePairs` 
which contains `sortDirection` and `sortColumn` for this purpose. This logic can be implemented directly in the `GetInstanceDataListAsync`
method, like in the previous example, or you can forward the sorting parameters to an external API you use.

## Pagination
To define pagination you use the field `pagination`, which takes an object as value. In this object you define `alternatives` with
an array of numbers which represents the choices the user will have for number of rows in the table. In addition you define `default`
which is the default of how many rows to be shown in the list. In the same way as with sorting, the pagination logic need to be implemented
for the correct data to show. The parameter `keyValuePairs` consists of the values size and page for this.  

## Search
For a user to be able to search the list, you need to add a text field of type search. This text field is connected to a field in the data model, 
and then this value in the data model can be used for search. I the list component you need to add the field `mapping`.
An example of this: 
```json
"mapping": {
    "soknad.navn": "search"
}
```
The value of the data model field `soknad.navn` will then be sent as a key value pair with the key `search`. 
OBS! The `mapping` field can also be used to send any other query parameters. 

## How to store data in the data model
The selected row is stored in the data model. You choose which column/cell values to store. Each column is stored in a separate field in the data model. 
This is defined with the field `dataModelBindings`: 
```json
"dataModelBindings": {
    "name": "SelectedItem",
    "profession": "SelectedItemProfession"
},
```

SelectedItem and SelectedItemProfession are fields in the data model, and name and profession are properties in the model used to describe a row in this case.
In the example shown here it is created a model to present a row like this: 
```csharp
public class ListItem
{
    public string Name { get; set; }
    public int Age { get; set; }
    public string Profession { get; set; }
}
```

## List component in the summary
If you want to show the selected row from the list component in the form summary, it will be shown simply with only one value. 
Which value is defined with the property `bindingToShowInSummary`, and will look like this: 

![ListComponentSummary](listComponentSummary.png "List component in summary")


## Mobile view
The table is quite compressed in mobile view, and you can therefore choose which fields to show on mobile. That is done 
with the field `tableHeadersMobile`, an array of strings representing the header and header values to show on mobile. 

## Using checkboxes in List

To use List with checkboxes you have to add the dataModelBinding `group`. This should point to a repeating group structure
in the data model, in other words a list of objects.

The other data model bindings in the `List` component should then have unique keys that points to properties within that
repeating group structure.

{{<content-version-selector classes="border-box">}}
{{<content-version-container version-label="Datamodelbinding">}}

 ```json
"dataModelBindings": {
    "group": "person",
    "pofession": "person.profession",
    "name": "person.name",
    "age": "person.age"
}
```

{{</content-version-container>}}

{{<content-version-container version-label="Design">}}

![ListWithCheckboxes](listWithCheckboxes.png "Image of List component with checkboxes")

{{</content-version-container>}}
{{</content-version-selector>}}