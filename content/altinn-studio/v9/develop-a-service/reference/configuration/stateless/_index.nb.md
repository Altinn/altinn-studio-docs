---
title: Stateless app (innsynstjeneste)
linktitle: Stateless
description: Slik konfigurerer du en stateless app
tags: [needsReview]
toc: true

---

## Introduksjon til stateless apper

En stateless app, eller tilstandsløs app, skiller seg fra vanlige apper ved at den ikke lagrer noe data - hverken skjemadata eller metadata om instanser av appen. Appen havner heller ikke i innboksen til brukeren. En stateless app tilsvarer en innsynstjeneste i Altinn 2.

Stateless apper passer godt som innsynstjenester der en bruker eller et system gjør et oppslag mot en ressurs, eller presenterer data fra en tredjepart basert på identiteten til brukeren. Du kan også konfigurere en stateless app til å tillate anonyme brukere, det vil si brukere som ikke er pålogget.

## Konfigurasjon

Du kan styre hvordan appen oppfører seg ved oppstart, og konfigurere den som en stateless app. Dette gjør du i filen `applicationmetadata.json`.

Eksempel på konfigurasjon:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json{hl_lines=[31]}
{
  "id": "ttd/stateless-app-demo",
  "org": "ttd",
  "title": {
    "nb": "Stateless App Demo"
  },
  "dataTypes": [
    {
      "id": "ref-data-as-pdf",
      "allowedContentTypes": [
        "application/pdf"
      ],
      "maxCount": 0,
      "minCount": 0
    },
    {
      "id": "Stateless-model",
      "allowedContentTypes": [
        "application/xml"
      ],
      "appLogic": {
        "autoCreate": true,
        "classRef": "Altinn.App.Models.StatelessV1"
      },
      "maxCount": 1,
      "minCount": 1
    }
  ],
  ...
  "onEntry": { "show": "stateless" } // legg til denne linjen
}
```

I feltet `onEntry.show` oppgir du navnet på mappen under `App/ui` som skal vises når appen starter.

Opprett mappen `App/ui/stateless`, og legg til `Settings.json`. Sett `defaultDataType` til datamodellen som stateless-visningen skal bruke:

{{< code-title >}}
App/ui/stateless/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "Stateless-model",
  "pages": {
    "order": ["{page}"]
  }
}
```

Eksempel app-struktur for en app som er satt opp på denne måten:

```text
├───App
    ├───config
    ├───logic
    ├───models
    │       Stateless-model.cs
    │       Stateless-model.metadata.json
    │       Stateless-model.schema.json
    │       Stateless-model.xsd
    └───ui
        └───stateless
            │   Settings.json
            │
            └───layouts
                  {page}.json
```

`{page}.json` kan settes opp på samme måte som en vanlig side i appen, og støtter alle komponenter med unntak av:
- Filopplaster
- Knapp

Appens frontend leser konfigurasjonen fra `applicationmetadata.json` og forstår at den ikke skal opprette en instans. I stedet henter den layout-filene og tilhørende datamodeller, og presenterer dem for brukeren.

### Konfigurere tilgang uten innlogging

{{%notice warning%}}
OBS! Skjemakomponenter som påvirker prosess (knapp for innsending eller instansiering) er ikke støttet for anonyme brukere!
{{%/notice%}}

For å tillate bruk av appen for brukere som ikke er innlogget, følger du stegene beskrevet over. _I tillegg_ må du angi at datatypen som er satt opp til å brukes for stateless-visningen, tillater anonym (ikke innlogget) bruk. Dette gjør du ved å endre det aktuelle `dataType`-elementet i `applicationMetadata.json`. Datatypens `appLogic`-objekt må få en ny innstilling: `"allowAnonymousOnStateless": true`. Se eksempel under:


{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json{hl_lines=[24]}
{
  "id": "ttd/stateless-app-demo",
  "org": "ttd",
  "title": {
    "nb": "Stateless App Demo"
  },
  "dataTypes": [
    {
      "id": "ref-data-as-pdf",
      "allowedContentTypes": [
        "application/pdf"
      ],
      "maxCount": 0,
      "minCount": 0
    },
    {
      "id": "Stateless-model",
      "allowedContentTypes": [
        "application/xml"
      ],
      "appLogic": {
        "autoCreate": true,
        "classRef": "Altinn.App.Models.StatelessV1",
        "allowAnonymousOnStateless": true
      },
      "maxCount": 1,
      "minCount": 1
    }
  ],
  ...
  "onEntry": { "show": "stateless" } 
}
```

## Fylle ut data

Når du bruker en stateless datatype, kan du fylle ut datamodellen når app-frontend henter skjemadataen.

Første gang frontend henter data (GET), skjer dette i to steg:
1. [Forhåndsutfylling]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill" >}})
2. [Dataprosessering](/nb/altinn-studio/v9/develop-a-service/data/dataprocessing/)

Når brukeren endrer noe i skjemaet, sender frontend alle dataene til appen (POST). Appen kjører forhåndsutfyllingen på nytt og deretter dataprosesseringen (`ProcessDataRead`), og sender de oppdaterte dataene tilbake uten å lagre dem. Tillater appen anonyme brukere, kjører appen bare dataprosesseringen ved disse oppdateringene, ikke forhåndsutfyllingen. Dermed kan du endre dataene ut fra det brukeren skriver inn.

Eksempelet under fyller ut datamodellen `StatelessV1` fra eksempelet over. Prosessoren arver fra `GenericDataProcessor<TModel>`, som bare kjører metodene for datamodellen du oppgir:

```c#
using Altinn.App.Core.Features.DataProcessing;
using Altinn.App.Models; // Navnerommet til datamodellen din
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic;

public class StatelessProsessor : GenericDataProcessor<StatelessV1>
{
    public override Task ProcessDataRead(
        Instance instance,
        Guid? dataId,
        StatelessV1 model,
        string? language)
    {
        // Her kan du gjøre det du ønsker, for eksempel et API-kall
        // hvis tjenesten skal oppføre seg som en innsynstjeneste.
        model.Fornavn = "Test";
        model.Etternavn = "Testesten";
        return Task.CompletedTask;
    }

    // Kjører aldri i en stateless app, fordi appen ikke lagrer noe.
    public override Task ProcessDataWrite(
        Instance instance,
        Guid? dataId,
        StatelessV1 model,
        StatelessV1? previousModel,
        string? language) => Task.CompletedTask;
}
```

Registrer prosessoren i `RegisterCustomAppServices` i `App/Program.cs`, og legg til `using` for navnerommet til klassen øverst i filen:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```c#
using Altinn.App.Logic;

// ...

services.AddTransient<IDataProcessor, StatelessProsessor>();
```

[Dokumentasjonen om dataprosessering]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}) forklarer `ProcessDataRead` nærmere.

## Autorisasjon med tredjepartsløsninger

Tilgangsstyring for stateless apper kan løses med [standard app-autorisasjon](/nb/altinn-studio/v9/develop-a-service/reference/configuration/authorization/), der du ved hjelp av Altinn-roller definerer hvem som har tilgang til å bruke tjenesten. Hvis du har behov for ytterligere sikring av tjenesten, kan du skrive logikk for autorisasjon av brukere med tredjepartsløsninger. Dette kan være API-er som er eksponert innenfor egen virksomhet, eller åpne API fra andre tilbydere.

Eksempelet nedenfor bruker Finanstilsynets API til å fastslå om virksomheten som en bruker representerer i Altinn, har tilstrekkelige lisenser til å bruke tjenesten.

![GUI for autorisert bruker](extra-credentials-example-allowed.png "GUI for autorisert bruker")

![GUI for ikke-autorisert bruker](extra-credentials-example-denied.png "GUI for ikke-autorisert bruker")


[Se kildekoden til appen som eksempelet er basert på](https://altinn.studio/repos/ttd/extra-credentials-demo) (krever bruker i Altinn Studio).

Videre i eksempelet vil betegnelsen *bruker* være synonymt med en virksomhet representert av en person i Altinn.

1. **Utvid datamodellen med felter for autorisasjon**

    I tillegg til et felt for inndata fra brukeren og et felt for å vise resultatet, har vi i dette eksempelet et felt for å holde på informasjon om hvorvidt brukeren er autentisert, og et felt for å holde på en dynamisk feilmelding.

    {{< code-title >}}
    App/models/{model}.xsd
    {{< /code-title >}}

    ```xml
    <xs:sequence>
        <xs:element name="searchString" type="xs:string" />
        <xs:element name="result" type="xs:string" />
        <xs:element name="userAuthorized" type="xs:boolean" />
        <xs:element name="errorMessage" type="xs:string" />
    </xs:sequence>
    ```

    *Hopp til steg 4 hvis appen kun skal brukes via API.*
  
2. **Legg til felt for å vise feilmelding i brukergrensesnittet**

    I brukergrensesnittet til appen er det tre komponenter: Et søkefelt der brukeren skriver inn søkeord, et tekstfelt dedikert til å vise søkeresultatet, og en paragraf som er reservert for feilmeldinger.

    ![GUI i Altinn Studio](extra-credentials-example-layout.png "GUI i Altinn Studio")

    Komponentene er koblet til datamodell og tekstressurs på følgende måte i `{page}.json`:


    {{< code-title >}}
    App/ui/stateless/layouts/{page}.json
    {{< /code-title >}}

    ```json
    "layout": [
      {
        "id": "sokeBoks",
        "type": "Input",
        "textResourceBindings": {
          "title": "SearchString"
        },
        "dataModelBindings": {
          "simpleBinding": "searchString"
        },
        "hidden": ["equals", ["dataModel", "userAuthorized"], false],
        "required": false,
        "readOnly": false
      },
      {
        "id": "resultatBoks",
        "type": "TextArea",
        "textResourceBindings": {
          "title": "Result"
        },
        "dataModelBindings": {
          "simpleBinding": "result"
        },
        "hidden": ["equals", ["dataModel", "userAuthorized"], false],
        "required": false,
        "readOnly": true
      },
      {
        "id": "errorBoks",
        "type": "Paragraph",
        "textResourceBindings": {
          "title": "ErrorMessage"
        },
        "hidden": [
          "or",
          ["equals", ["dataModel", "userAuthorized"], true],
          ["equals", ["dataModel", "userAuthorized"], null]
        ],
        "required": false,
        "readOnly": true
      }
    ]
    ```

3. **Vis eller skjul felter med uttrykk**

    Komponentenes `hidden`-egenskap styrer hvilke felter brukeren ser. Feltet `userAuthorized` formidler resultatet av kontrollen som er beskrevet i steg 5. Feltet og uttrykkene styrer bare visningen og gir ikke i seg selv tilgang til tjenesten.

    - Søkefeltet og resultatfeltet skjules når `userAuthorized` er `false`.
    - Feilmeldingen skjules når `userAuthorized` er `true` eller ikke har fått en verdi.

    Dermed er søke- og resultatfeltene synlige som standard. Hvis autorisasjonen mislykkes, skjules disse feltene, og feilmeldingen vises. Se [dokumentasjonen for uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}) for flere eksempler.

4. **Legg til tekstressurser**

   I tillegg til navnet på tjenesten er det lagt inn tre tekstressurser.

   Tekstressursen for feilmelding inneholder en plassholder for navnet på brukeren. Variabelen `errorMessage` legges inn i datamodellen når det registreres at en bruker ikke er autorisert til å bruke tjenesten.

    {{< code-title >}}
    App/config/texts/resource.{language}.json
    {{< /code-title >}}

    ```json
     {
      "id": "ErrorMessage",
      "value": "{0} mangler rettigheter til å bruke denne tjenesten.",
      "variables": [
        {
          "key": "errorMessage",
          "dataSource": "dataModel.lookup"
        }
      ]
    },
    {
      "id": "Result",
      "value": "Resultat"
    },
    {
      "id": "SearchString",
      "value": "Legg inn søkeord her:"
    },
    ```
5. **Legg til autorisasjonslogikk**

    Autorisasjonslogikken legger du i en klasse som implementerer `IDataProcessor`, for eksempel i mappen `App/logic`. Malen for nye apper har ingen slik klasse, så du lager den selv og registrerer den i `App/Program.cs`, slik eksempelet i [Fylle ut data](#fylle-ut-data) viser. Klassen må også ha metoden `ProcessDataWrite`, men den kjører aldri i en stateless app og kan stå tom.

    Logikk for å slå opp data og autorisere brukeren ligger i metoden `ProcessDataRead`. Denne kalles hver gang en bruker åpner appen eller sender inn input-data.

    ```cs
     public async Task ProcessDataRead(Instance instance, Guid? dataId, object data, string? language)
     {
         lookup lookup = (lookup)data;
         
         // Check if user is authorized to use service
         Party party = await _register.GetParty(int.Parse(instance.InstanceOwner.PartyId)); 

         if (string.IsNullOrEmpty(party.OrgNumber) || !await _finanstilsynet.HasReqiuiredLicence(_settings.LicenseCode, party.OrgNumber))
         {
             lookup.userAuthorized = false;
             lookup.errorMessage = $"{party.Name}";
             return;
         }         
          
         // logic for looking up data
         if (!string.IsNullOrEmpty(lookup.searchString))
         {
             lookup.result = $"You typed \"{lookup.searchString}\". This is the result.";
         }
     }
    ```

    Metoden starter med logikk for å hente ut skjemadataen slik at denne kan brukes videre i metoden.

    ```cs
    lookup lookup = (lookup)data
    ```

    Videre kommer logikken for å sjekke om brukeren er autorisert.

    ```cs
    // Check if user is authorized to use service
    Party party = await _register.GetParty(int.Parse(instance.InstanceOwner.PartyId))

    if (string.IsNullOrEmpty(party.OrgNumber) || !await _finanstilsynet.HasReqiuiredLicence(_settings.LicenseCode, party.OrgNumber))
    {
        lookup.userAuthorized = false;
        lookup.errorMessage = $"{party.Name}";
        return;
    }
    ```

    For å vite hvem brukeren er, bruker vi identifikatoren `instance.InstanceOwner.PartyId`, som metoden mottar som parameter. Vi slår opp i Altinns register for å hente ut party-objektet som representerer brukeren. Dette kan inneholde en organisasjon eller en person.

    ```cs
    Party party = await _register.GetParty(int.Parse(instance.InstanceOwner.PartyId))
    ```

    Det gjøres to sjekker for å avgjøre om en bruker er autorisert eller ikke. Først verifiseres det at party-objektet har definert et organisasjonsnummer. Hvis dette ikke er tilfellet, er brukeren en person, og dermed ikke autorisert.

    Den andre sjekken kaller `_finanstilsynet.HasReqiuiredLicence()`, en metode som slår opp i Finanstilsynets API for å avgjøre om organisasjonen har en gitt lisens. Implementasjonen av servicen er tilgjengelig [her](https://altinn.studio/repos/ttd/extra-credentials-demo/src/branch/master/App/services/FinanstilsynetService.cs).

    Hvis ingen av sjekkene er vellykkede, fyller metoden to felter i datamodellen:
    - en indikator på at brukeren ikke er autorisert
    - en feilmelding, her kun navnet til brukeren

    og så stopper metoden. Appen sender de endrede dataene tilbake til brukeren.

    ```cs
    lookup.userAuthorized = false;
    lookup.errorMessage = $"{party.Name}";
    return;
    ```

    Helt til slutt kommer logikken for å vise et resultat basert på søkestrengen.

    ```cs
    // logic for looking up data
    if (!string.IsNullOrEmpty(lookup.searchString))
    {
        lookup.result = $"You typed \"{lookup.searchString}\". This is the result.";
    }
    ```

    `lookup.result` fylles med verdien av oppslaget. I dette tilfellet skriver vi bare søkestrengen tilbake til brukeren. Metoden trenger ikke å si fra om at den har endret dataene. Appen sender alltid tilbake dataene slik de er når metoden er ferdig.

## Starte instans fra et stateless skjema

{{%notice warning%}}
Dette er helt ny funksjonalitet. Oppsett må gjøres manuelt inntil videre og vil ikke være støttet i Altinn Studio.
{{%/notice%}}

Fra en stateless app kan du bruke `InstantiationButton`-komponenten til å starte en instans. Foreløpig støtter vi kun å starte en instans innad i samme appen som stateless-skjemaet vises i. Muligheten til å starte en instans i en annen app kommer senere.

Det er laget en eksempelapp som er satt opp som en innsynstjeneste hvor brukeren kan velge å starte en instans på den aktuelle appen. Denne kan brukes til inspirasjon for videre utvikling. [Se appen med kildekode](https://altinn.studio/repos/ttd/start-from-stateless).

### Instansiere med forhåndsutfylling

Et bruksområde for å starte en instans fra en stateless visning kan være at du først ønsker at appen skal oppføre seg som en innsynstjeneste der brukeren blir presentert for aktuelle data. Fra disse dataene kan brukeren velge å gå videre, og appen går da over til en vanlig innsendingstjeneste.

For å få til en slik flyt må du først sette opp appen som en stateless app som beskrevet under [konfigurasjon](#konfigurasjon). Når dette er gjort, kan du utvide stateless-visningen til å inkludere `InstantiationButton`, som starter en ny instans når brukeren klikker på knappen. Knappen sender bare med data til den nye instansen hvis du ber om det. Du velger ut feltene fra datamodellen i stateless-steget ved å legge til `queryParameters` på `InstantiationButton`-komponenten. Hver verdi er et uttrykk. For eksempel:

{{< code-title >}}
App/ui/stateless/layouts/{page}.json
{{< /code-title >}}

```json
 {
    "id": "instantiation-button",
    "type": "InstantiationButton",
    "textResourceBindings": {
      "title": "Start instans"
    },
    "queryParameters": {
      "name": ["dataModel", "some.source.field"],
      "id": ["dataModel", "some.other.field"]
    }
  }
```

Når brukeren velger å starte en instans, henter app-frontend ut feltene `some.source.field` og `some.other.field` fra datamodellen i stateless-steget, og sender dem med som `name` og `id` i feltet `prefill` i instansieringskallet. Eksempel på request som går mot backend:

```json
{
    "prefill": {
        "name": "Ola Nordmann",
        "id": "12345"
    },
    ...
}

```

Hvis nøklene i `queryParameters` er stier til felt i datamodellen til innsendingsdelen, for eksempel `"Sender.Name"`, fyller appen ut feltene automatisk når instansen starter. Da trenger du ikke å skrive kode.

Hvis du trenger mer kontroll, kan du bruke verdiene for forhåndsutfylling i metoden `DataCreation` i en klasse som implementerer `IInstantiationProcessor`. Der fyller du ut feltene du trenger i datamodellen til innsendingsdelen av appen.

Bruk varianten av `DataCreation` som tar inn `IInstanceDataMutator`. Grensesnittet krever at klassen også har den eldre varianten, som tar inn `Instance`. Appen kaller den eldre varianten bare når den kopierer en instans, og da uten verdier for forhåndsutfylling. Derfor kan den stå tom. Eksempel:

```c#
using Altinn.App.Core.Features;
using Altinn.App.Models.model; // Navnerommet til datamodellen din, vanligvis Altinn.App.Models.<modellnavn>
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic;

public class InstantiationProcessor : IInstantiationProcessor
{
    public Task DataCreation(
        IInstanceDataMutator instanceDataMutator,
        object data,
        Dictionary<string, string>? prefill)
    {
        if (data is MessageV1 skjema && prefill is not null)
        {
            if (prefill.TryGetValue("name", out var name))
            {
                skjema.Sender = name;
            }
            if (prefill.TryGetValue("id", out var id))
            {
                skjema.Reference = id;
            }
        }
        return Task.CompletedTask;
    }

    // Grensesnittet krever denne varianten. Appen kaller denne bare når den kopierer en instans.
    public Task DataCreation(Instance instance, object data, Dictionary<string, string>? prefill) =>
        Task.CompletedTask;
}
```

Husk å registrere klassen i metoden `RegisterCustomAppServices` i `Program.cs`, og legg til `using` for navnerommet til klassen øverst i filen:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```c#
using Altinn.App.Logic;

// ...

services.AddTransient<IInstantiationProcessor, InstantiationProcessor>();
```

#### Instansiere fra en repeterende gruppe

Hvis du i stateless-steget ønsker at brukeren for eksempel velger et element fra en repeterende gruppe og jobber videre på et gitt element, kan du sette opp `InstantiationButton`-komponenten som en del av den repeterende gruppen. Uttrykkene i `queryParameters` henter da verdiene fra raden brukeren starter instansen fra. Du trenger ikke å oppgi indeksen til raden. Eksempel:

{{< code-title >}}
App/ui/stateless/layouts/{page}.json
{{< /code-title >}}

```json
 {
    "id": "instantiation-button",
    "type": "InstantiationButton",
    "textResourceBindings": {
      "title": "Start ny instans"
    },
    "queryParameters": {
      "name": ["dataModel", "people.name"],
      "age": ["dataModel", "people.age"]
    }
  }
```
