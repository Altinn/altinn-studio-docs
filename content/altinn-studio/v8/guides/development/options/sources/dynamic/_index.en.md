---
title: Dynamic code lists
linktitle: Dynamic
description: Generated runtime by custom C# code
toc: false
weight: 100
aliases:
  - /altinn-studio/guides/development/options/dynamic-codelists
---

In an Altinn 3 app you can also have dynamic code lists that the app generates at runtime. This makes it possible to have dynamic lists that are filtered or looked up in external sources.

Create a secured code list unless anyone may see the data. Only users with access to the instance can fetch a secured code list, whereas [anyone can fetch an open code list](#open-code-lists) without logging in. Keep the two implementations separate, so you don't make a code list open by mistake.

## Secured code lists

You create a secured code list with the interface `IInstanceAppOptionsProvider` and `"secure": true` on the component. Before your code runs, the app checks that the user has read access to the instance according to the rules in `policy.xml`. A secured code list therefore needs an instance.

The app only checks that the user can read the instance in the address of the endpoint. The values in `keyValuePairs` come from the caller, and the user can change them. This also applies to values you send with `queryParameters` or `mapping`. So work out who the code list is about from the instance. If your code still looks up data based on a query parameter, such as an organisation number or a national identity number, you have to check yourself that the user has access to that data.

The app returns the code list to everyone who can read the instance. So check that the rules in `policy.xml` give read access only to those who may see the data you look up, or check access in your code before you return the data.

The example below gets the instance owner from the instance and uses the instance owner's organisation number in the lookup:

{{< code-title >}}
App/logic/Options/DepartmentsAppOptionsProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Internal.Registers;
using Altinn.App.Core.Models;
using Altinn.Platform.Register.Models;

namespace Altinn.App.logic.Options;

public class DepartmentsAppOptionsProvider(IAltinnPartyClient partyClient) : IInstanceAppOptionsProvider
{
    public string Id { get; } = "departments";

    public async Task<AppOptions> GetInstanceAppOptionsAsync(
        InstanceIdentifier instanceIdentifier,
        string? language,
        Dictionary<string, string> keyValuePairs)
    {
        Party? party = await partyClient.GetParty(instanceIdentifier.InstanceOwnerPartyId);

        // Your own code that gets the organisation's departments from your case management system
        List<AppOption> departments = await GetDepartmentsAsync(party?.OrgNumber);

        return new AppOptions { Options = departments };
    }
}
```

Register the class in `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstanceAppOptionsProvider, DepartmentsAppOptionsProvider>();
```

The app makes the code list available at `{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/options/departments`. Set `optionsId` to the identifier and `secure` to `true` on the component:

{{< code-title >}}
App/ui/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["10-11"]}
{
  "id": "dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Some title"
  },
  "dataModelBindings": {
    "simpleBinding": "some.field"
  },
  "optionsId": "departments",
  "secure": true
}
```

## Open code lists

{{% notice warning %}}
An open code list is an open API. Anyone can fetch it from `{org}/{app}/api/options/{optionsId}` without logging in and without starting the service. The caller decides every value in `keyValuePairs`.
{{% /notice %}}

Use an open code list only for data anyone may see, such as a list of countries. Use a secured code list if the code fetches information about people or organisations, or calls other systems with the app's own access. An app without instances (stateless) can only use open code lists.

You create an open code list with the interface `IAppOptionsProvider`. The method is called `GetAppOptionsAsync` and does not know which instance the code list is for:

{{< code-title >}}
App/logic/Options/CountryAppOptionsProvider.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Core.Models;

namespace Altinn.App.logic.Options;

public class CountryAppOptionsProvider : IAppOptionsProvider
{
    public string Id { get; } = "countries";

    public Task<AppOptions> GetAppOptionsAsync(string? language, Dictionary<string, string> keyValuePairs)
    {
        var options = new AppOptions
        {
            Options =
            [
                new AppOption { Label = "Norway", Value = "47" },
                new AppOption { Label = "Sweden", Value = "46" },
            ],
        };

        return Task.FromResult(options);
    }
}
```

Register the class as an `IAppOptionsProvider`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IAppOptionsProvider, CountryAppOptionsProvider>();
```

The app makes the code list available at `{org}/{app}/api/options/countries`. Set `optionsId` to the identifier on the component, and leave out `secure`:

{{< code-title >}}
App/ui/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[10]}
{
  "id": "dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Some title"
  },
  "dataModelBindings": {
    "simpleBinding": "some.field"
  },
  "optionsId": "countries"
}
```

## Query parameters

The options endpoint you create supports query parameters. The `language` parameter is sent automatically, and other parameters can be sent from the component configuration. These can be read from the `keyValuePairs` parameter in the implementation. This can be useful to filter the code list based on data in the data model, or in other ways vary the code list based on context.

The caller of the endpoint can send other parameters and values than the ones the form uses. This applies to both open and secured code lists. Check the parameters in your code before you use them.

As an example, consider a form with two `Dropdown` components that are linked together. The first lets the user choose a county, and the second lets the user choose a municipality. The municipalities shown in the second component should be filtered based on the county selected in the first component. This can be solved by sending the county as a query parameter to the code list for municipalities (and then filter the list based on this parameter in your implementation).

### Based on expressions

{{%notice info%}}
Query parameters based on expressions are available from app-frontend version 4.9.0 or higher. If your app is using the rolling release of major version 4, this is already available.
{{% /notice%}}

You can add both static and dynamic parameters by setting up `queryParameters` on the component:

```json {hl_lines=["11-15"]}
{
  "id": "dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Some title"
  },
  "dataModelBindings": {
    "simpleBinding": "some.field"
  },
  "optionsId": "countries",
  "queryParameters": {
    "country": "norway",
    "orgnumber": ["dataModel", "some.orgnumber"],
    "adult": ["greaterThanEq", ["dataModel", "some.age"], 18]
  }
}
```

In the example above the parameter `country=norway` will always be added to the request (this is entirely static and will not change). The parameter `orgnumber={nr}` will be added, where `{nr}` is the value of the field `some.orgnumber` in the data model. The parameter `adult={bool}` will be added, where `{bool}` will be either `true` or `false` based on whether the value of the field `some.age` is greater than or equal to 18.

More examples of expressions can be found in the [dynamics documentation](/en/altinn-studio/v8/guides/development/dynamics/), and the full list of available functions can be found in the [expression reference overview](/en/altinn-studio/v8/reference/logic/expressions/).

### Based on the data model

{{%notice warning%}}
This approach is discouraged. From app-frontend version 4.9.0, it is possible to use the `queryParameters` property instead. As explained above, `queryParameters` enables you to include both static and dynamic query parameters through expressions, offering greater flexibility compared to `mapping`.

At some point, the `mapping` property will be removed, but when that happens tools will be provided to migrate existing configurations to use `queryParameters` instead.
{{% /notice%}}

You can add dynamic parameters by setting the `mapping` property on the component:

```json {hl_lines=["12-14"]}
{
  "id": "some-dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "NyGarantiLoyvetype"
  },
  "dataModelBindings": {
    "simpleBinding": "soknad.nyGaranti.loyvetype"
  },
  "required": true,
  "optionsId": "loyvetyper",
  "mapping": {
    "soknad.transportorOrgnummer": "orgnummer"
  }
}
```

In the example above, the query parameter `orgnummer={nr}`, where `{nr}` is the value of `soknad.transportorOrgnummer`
will be set.
If an option is setup with mapping and the given data field changes app-frontend will refetch the option. This can be
used to dynamically decide which choices are available based on information given by the end user.

Passing query parameters from repeating groups is also supported by adding an index indicator for the relevant indexes.
Example for a group:

```json {hl_lines=[13]}
{
  "id": "dropdown-group",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Select city"
  },
  "dataModelBindings": {
    "simpleBinding": "Group.City"
  },
  "required": true,
  "optionsId": "cities",
  "mapping": {
    "Group[{0}].Country": "country"
  }
}
```

For nested groups follows the same pattern but with an additional index indicator for the nested group:

```json {hl_lines=[13]}
{
  "id": "dropdown-nested-group",
  "type": "Dropdown",
  "textResourceBindings": {
    "title": "Select city"
  },
  "dataModelBindings": {
    "simpleBinding": "Group.SubGroup.City"
  },
  "required": true,
  "optionsId": "cities",
  "mapping": {
    "Group[{0}].SubGroup[{1}].Country": "country"
  }
}
```

For a complete example of how this is setup see our [demo app.](https://altinn.studio/repos/ttd/dynamic-options-rep)

## Things to consider

- The `GetAppOptionsAsync` method accepts a language code through the `language` parameter. Language codes follow either the ISO 639-1 standard or the W3C IANA Language Subtag Registry. While ISO 639-1 may have conflicting usages for certain codes, the W3C IANA registry builds on ISO 639-1 and ensures the uniqueness of its codes.
- An app can have many implementations of these interfaces, one for each option list. The correct implementation is found by looking at the code list identifier that is requested, and comparing it to the `Id` property in the implementation. This is also the identifier used in the `optionsId` property in the component configuration. Therefore, the `Id` property in the implementation must be unique per app.
- It may be tempting to implement a dynamic option list that fetches data from the data model and produces the option list based on this. This is not recommended, as the app frontend only fetches the option list once for each unique set of query parameters. This means that the user interface showing the option list will not update in line with changes in the data model.
    - An alternative is to use the functionality for [dynamic code lists based on the data model](/en/altinn-studio/v8/guides/development/options/sources/from-data-model/), in some cases together with corresponding code in [DataProcessor](/en/altinn-studio/v8/reference/logic/dataprocessing/).
    - Another alternative may be to use query parameters, as described above.
- If you use query parameters, it may be wise to consider how many unique combinations of parameters will typically be used in the app. If there are many, consider using a different approach such as fetching all data and filtering valid values in the frontend using [`optionFilter`](/en/altinn-studio/v8/guides/development/options/functionality/filtering/). Many different combinations of query parameters can lead to the app having to do a lot of unnecessary work to fetch new option lists every time the user makes a change in the form.
