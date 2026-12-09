---
title: List
description: Listekomponenten kan brukes til å presentere innholdsrike data til bruker i tabellformat. Hver rad i tabellen er velgbar.
  Komponenten støtter søk, sortering og paginering.
toc: false
weight: 10
---

![ListComponent](listComponent.png "Eksempel på hvordan listekomponenten ser ut")

## Hvordan definere komponenten i skjema 
Komponenten er av typen `List`. Eksempel på hvordan man kan definere kompoenten i layout.json:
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

## Populering av tabell
Radene i tabellen kommer fra en dataliste som du lager i koden til appen, i en klasse som implementerer grensesnittet
`IInstanceDataListProvider`. Det fungerer omtrent som kodelister. Med `dataListId` på komponenten angir du hvilken
dataliste komponenten skal bruke, og med `"secure": true` henter komponenten listen som en sikret dataliste.
Les [hva appen sjekker før den sender en sikret dataliste](#sikrede-datalister), og
[når du kan bruke en åpen dataliste i stedet](#åpne-datalister).

Registrer klassen i metoden `RegisterCustomAppServices` i filen `Program.cs`. Her er et eksempel på en klasse som
implementerer `IInstanceDataListProvider`:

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
For å registrere eksemplet over som en service legger man til `services.AddTransient<IInstanceDataListProvider, ListCases>();` i metoden `RegisterCustomAppServices` i filen `Program.cs`
Her blir listen laget i koden, men her kan man istedet kalle på et annet API som returnerer data man vil vise i tabellen.
Hvis dette APIet støtter sortering og paginering kan man videresende disse verdiene til APIet slik at man ikke henter unødvendig data. 

## Sikrede datalister

Med `IInstanceDataListProvider` og `"secure": true` henter komponenten listen fra
`{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/datalists/{dataListId}`. Før koden din kjører, sjekker
appen at brukeren har lesetilgang til instansen etter reglene i `policy.xml`. En sikret dataliste trenger derfor en
instans.

Appen sjekker bare at brukeren kan lese instansen. Verdiene i `keyValuePairs` kommer fra den som kaller API-et, og
brukeren kan endre dem. Det gjelder også verdier du sender fra datamodellen med `mapping`. Finn derfor ut fra instansen
hvem listen gjelder. Et organisasjonsnummer i `keyValuePairs` betyr ikke at brukeren har tilgang til den organisasjonen.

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

    public async Task<DataList> GetInstanceDataListAsync(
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

## Åpne datalister

{{%notice warning%}}
En åpen dataliste er et åpent API. Hvem som helst kan hente den på `{org}/{app}/api/datalists/{dataListId}` uten å logge
inn og uten å starte tjenesten. Den som kaller API-et, bestemmer selv alle verdiene i `keyValuePairs`.
{{%/notice%}}

Bruk en åpen dataliste bare til data som alle kan se, for eksempel en liste over yrker eller kommuner. Bruk en sikret
dataliste hvis koden henter opplysninger om personer eller virksomheter, eller kaller andre systemer med appens egne
tilganger. En app uten
instans (stateless) kan bare bruke åpne datalister.

En åpen dataliste lager du med grensesnittet `IDataListProvider`. Metoden heter `GetDataListAsync` og får ikke vite
hvilken instans listen gjelder:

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

## Kolonner
Hvilke kolonner tabellen skal bestå av defineres med feltet `tableHeaders`. Dette feltet er et objekt. 
Nøkler i objektet skal tilsvare felter i modellen du har som representerer en rad.
I eksempelet over er det ListItem med name, age og profession. Verdiene knyttet til hver nøkkel er teksten som vises i header. For å støtte 
flere språk kan man bruke referanser til nøkler i språkfilene her. Det er innholdet her som vil stå i header av tabellen. 
Du må selv sørge for at dataene i tabellen populeres i samme rekkefølge, slik at innholdet i cellene stemmer med header.

## Sortering
I layout.json definerer du hvilke kolonner som skal være sorterbare gjennom feltet `sortableColumns`. 
Dette er en array av strings, og strings du bruker her må også være en nøkkel i feltet `tableHeaders`. Dette gjør 
at de valgte kolonnene får en pil som viser hvilken retning kolonnen er sortert, og kolonnen som styrer sortering nå blir markert. 
Selve sorteringslogikken må man selv implementere. Metoden `GetInstanceDataListAsync` tar inn parameteren keyValuePairs som
inneholder sortDirection og sortColumn til dette formålet.
For eksempel direkte i metoden GetInstanceDataListAsync slik som gjort i eksempelet over, eller ved å videresende sortDirection. 

## Paginering
For å definere paginering bruker du feltet `pagination` som har et objekt som verdi. I dette objektet defineres `alternatives` 
som er en array med number som representerer hvilke valg brukeren har for antall rader i listen. I tillegg definerer du 
`default` som er default på hvor mange rader som vises i listen. 
På samme måte som med sortering må pagineringslogikken implementeres slik at riktige data vises, dette gjennom verdiene size og page fra keuValuePairs.

## Søk
For at en bruker skal kunne søke i listen/tabellen må man legge til et tekstfelt av typen søk. Dette tekstfeltet knyttes til et felt i datamodellen, 
og videre bruker man denne verdien i datamodellen til søk. I listekomponenten må man legge til feltet `mapping`. 
Den kan se sånn her ut, hvor `soknad.navn` er et felt i datamodellen: 
```json
"mapping": {
    "soknad.navn": "search"
}
```
Verdien på `soknad.navn` vil da bli sendt i keyValuePairs med key `search`. OBS! Dette kan selvfølgelig brukes til andre ting enn søk.

## Data lagret i datamodellen
Valgt rad må lagres i datamodellen, hver kolonne/celle må lagres i eget felt i datamodellen. Dette defineres gjennom `dataModelBindings`: 
```json
"dataModelBindings": {
    "name": "SelectedItem",
    "profession": "SelectedItemProfession"
},
```
Her er SelectedItem og SelectedItemProfession felter i datamodellen, og name og profession er properties i modellen som brukes for å beskrive en rad. 
I eksempelet som er vist her er det laget en datamodell som representerer en rad, og den ser slik ut:
```csharp
public class ListItem
{
    public string Name { get; set; }
    public int Age { get; set; }
    public string Profession { get; set; }
}
```

## Komponenten i oppsummering
Dersom man ønsker å vise listekomponenten i oppsummering av skjema vil det vises enkelt med kun en verdi fra valgt rad.
Dette defineres med property `bindingToShowInSummary`, og vil se slik ut:

![ListComponentSummary](listComponentSummary.png "Eksempel på hvordan listekomponenten vises i oppsummering")


## Mobilvisning
Tabell i mobilvisning er ganske komprimert, og man kan derfor velge hvilke felter per rad man vil vise på mobil. Det gjør man 
med feltet `tableHeadersMobile` som er en array med strings som representerer de headerverdiene man vil vise på mobil. 

## Bruke avkrysningsbokser i list 

For å bruke avkrysningsbokser trenger du å legge til datamodellbindingen `group`.
Dette skal referere til en repeterende gruppe i datamodellen, med andre ord en liste med objekter.

De andre datamodellbindingene i `List` skal ha unike nøkler som henviser til felt i den repeterende gruppestrukturen.

{{<content-version-selector classes="border-box">}}
{{<content-version-container version-label="Datamodellbinding">}}

 ```json
"dataModelBindings": {
    "group": "person",
    "pofession": "person.profession",
    "name": "person.name",
    "age": "person.age"
}
```

{{</content-version-container>}}

{{<content-version-container version-label="Utseende">}}

![ListWithCheckboxes](listWithCheckboxes.png "Bilde av List komponenten med avkrysningsbokser")

{{</content-version-container>}}
{{</content-version-selector>}}