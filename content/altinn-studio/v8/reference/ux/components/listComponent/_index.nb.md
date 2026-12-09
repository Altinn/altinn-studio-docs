---
title: List
description: Listekomponenten kan brukes til å presentere innholdsrike data til bruker i tabellformat. Hver rad i tabellen er velgbar.
  Komponenten støtter søk, sortering og paginering.
toc: false
weight: 10
---

{{%notice warning%}}
Dette er helt ny funksjonalitet. Oppsett må gjøres manuelt inntil videre. Støtte for oppsett via Altinn Studio kommer 
senere.
{{%/notice%}}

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
Listekomponenten populeres med dynamiske data. Dataene defineres i en egen fil som implementerer interfacet `IDataListProvider`. 
Dette fungerer tilsvarende kodelister/options. Feltet `dataListId` må legges til på komponenten som definerer hvilken dataliste komponenten referer til. 
Dynamiske datalister kan enten være åpne eller sikrede. Alle kan hente en åpen dataliste uten å logge inn, så [velg riktig type før du lager listen](#sikrede-datalister).
Etter at du er laget ferdig din implementasjon reigstreres denne som en service i metoden `RegisterCustomAppServices` i filen `Program.cs`
Eksempel på en klasse som implementerer interfacet `IDataListProvider`

```csharp
public class ListCases : IDataListProvider
{
    public string Id { get; set; } = "people";

    public Task<DataList> GetDataListAsync(string language, Dictionary<string, string> keyValuePairs)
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
For å registrere eksemplet over som en service legger man til `services.AddTransient<IDataListProvider, ListCases>();` i metoden `RegisterCustomAppServices` i filen `Program.cs`
Her blir listen laget i koden, men her kan man istedet kalle på et annet API som returnerer data man vil vise i tabellen.
Hvis dette APIet støtter sortering og paginering kan man videresende disse verdiene til APIet slik at man ikke henter unødvendig data. 

## Sikrede datalister

{{%notice warning%}}
En dataliste du lager med `IDataListProvider`, er et åpent API. Hvem som helst kan hente den på
`{org}/{app}/api/datalists/{dataListId}` uten å logge inn og uten å starte tjenesten.
Den som kaller API-et, bestemmer selv alle verdiene i `keyValuePairs`.
{{%/notice%}}

Bruk `IDataListProvider` bare til data som alle kan se, for eksempel en liste over yrker eller kommuner.

Bruk en sikret dataliste med `IInstanceDataListProvider` når listen bygger på data om brukeren eller avgiveren, eller på
oppslag i et register eller et fagsystem. Før koden din kjører, sjekker appen at brukeren har lesetilgang til instansen
etter reglene i `policy.xml`. En sikret dataliste trenger derfor en instans.

Finn ut fra instansen hvem listen gjelder, ikke fra `keyValuePairs`. Også i en sikret dataliste kommer verdiene i
`keyValuePairs` fra den som kaller API-et, og brukeren kan endre dem. Et organisasjonsnummer i `keyValuePairs` betyr
altså ikke at brukeren har tilgang til den organisasjonen. Det gjelder også verdier du sender fra datamodellen med
`mapping`.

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

Registrer klassen i metoden `RegisterCustomAppServices`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IInstanceDataListProvider, EmployeesDataListProvider>();
```

Sett `secure` til `true` på komponenten. Da henter komponenten listen fra
`{org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/datalists/{dataListId}`:

{{< code-title >}}
App/ui/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["4-5"]}
{
  "id": "employee-list",
  "type": "List",
  "dataListId": "employees",
  "secure": true
}
```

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
Selve sorteringslogikken må man selv implementere. Metoden `GetDataListAsync` tar inn parameteren keyValuePairs som
inneholder sortDirection og sortColumn til dette formålet.
For eksempel direkte i metoden GetDataListAsync slik som gjort i eksempelet over, eller ved å videresende sortDirection. 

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