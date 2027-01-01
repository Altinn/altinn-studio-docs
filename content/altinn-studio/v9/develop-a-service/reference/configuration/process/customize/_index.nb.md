---
title: Tilpasse visninger av steg
linktitle: Tilpasse visninger
description: Slik tilpasser du visninger i forskjellige steg av en prosess.
toc: true
tags: [Reviewed]
weight: 50
---

En app har en prosess som brukeren følger. Hva appen viser, avhenger av steget brukeren er i. Her ser du hvordan du tilpasser visningen i hvert steg.

## Data

I denne oppgavetypen viser appen et skjema som brukeren fyller ut. Du kan redigere skjemaet i Altinn Studio Designer eller ved å endre layoutfilene i `App/ui/{oppgave-ID}/layouts/` direkte.

## Bekreftelse

I denne oppgavetypen viser appen noen standardtekster, og brukeren kan velge å _bekrefte_ for å gå videre.

Du kan overstyre tekstene ved å legge inn tekstnøkkelen som hører til hver tekst i språkfilene for appen. [Slik legger du inn tekster i språkfilene]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}). Se under for oversikt over de forskjellige tekstnøklene du kan overstyre.

![Bekreftelsesvisningen](confirm-step.png "Tekster du kan endre/overstyre i bekreftelsesvisningen")

### Overstyre tekster

| Tekst nr. (se bilde over) | Tekstnøkkel         |
| ------------------------- | ------------------- |
| 1                         | confirm.title       |
| 2                         | confirm.sender      |
| 3                         | confirm.body        |
| 4                         | confirm.answers     |
| 5                         | confirm.attachments |
| 6                         | confirm.button_text |

Appen viser overskriften `confirm.answers` bare når den har laget en PDF av svarene før bekreftelsen. Vil du vise PDF-en her, plasserer du systemoppgaven **Lag PDF** foran bekreftelsen i prosessen. Se [PDF]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}).

Eksempel på overstyrte tekster i filen `resource.nb.json`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "confirm.title",
  "value": "Vennligst bekreft at du ønsker å sende inn"
},
{
  "id": "confirm.body",
  "value": "Du må kun trykke send inn om du er helt sikker på at du vil sende inn. <br/><br/>I det du trykker send inn kan du ikke gjøre endringer."
},
{
  "id": "confirm.attachments",
  "value": "Dokumenter med opplysninger"
},
{
  "id": "confirm.button_text",
  "value": "Lagre og fortsett"
}
```

Merk at i eksempelet over har vi brukt HTML-taggen `<br/>` for å lage linjeskift.
For lenke og utheving, [bruk markdown]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/formatere" >}}).

Slik ser visningen ut:

![Bekreftelsesvisningen](confirm-step-custom.png "Bekreftelsesvisningen med overstyrte tekster")

### Egendefinert bekreftelse

For bekreftelsessteget kan du som app-utvikler definere egne layouts og andre konfigurasjonsfiler som hører til datasteget.

Dette gjør det mulig å styre innholdet på bekreftelsessiden helt fritt, og du kan bruke komponentene du ellers har tilgjengelig i Altinn Studio.

Brukeren skal ikke fylle ut data i bekreftelsessteget. Derfor anbefaler vi å bruke statiske komponenter (`Heading`, `Paragraph`) og sette andre komponenter som `readOnly`.

Opprett mappen `App/ui/Task_2` for bekreftelsessteget. Mappen må ha samme navn som ID-en til oppgaven i `process.bpmn`. Legg til `Settings.json`, og bruk datatypen fra datasteget som `defaultDataType`:

{{< code-title >}}
App/ui/Task_2/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "simple",
  "pages": {
    "order": ["formLayout"]
  }
}
```

Legg merke til at `Settings.json` for `Task_2` refererer til datatypen til `Task_1`.

Eksempel `formLayout.json` som presenterer data som brukeren fylte ut i datasteget.

{{< code-title >}}
App/ui/Task_2/layouts/formLayout.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "layout": [
      {
        "id": "paragraph",
        "type": "Paragraph",
        "textResourceBindings": {
          "title": "paragraph"
        }
      },
      {
        "id": "name",
        "type": "Input",
        "textResourceBindings": {
          "title": "name.label"
        },
        "dataModelBindings": {
          "simpleBinding": "Felt1"
        },
        "readOnly": true
      },
      {
        "id": "lastname",
        "type": "Input",
        "textResourceBindings": {
          "title": "lastName.label"
        },
        "dataModelBindings": {
          "simpleBinding": "Felt2"
        },
        "readOnly": true
      },
      {
        "id": "confirm-button",
        "type": "Button",
        "textResourceBindings": {
          "title": "confirm.button_text"
        }
      }
    ]
  }
}
```

Siden må ha en knapp (`Button`), ellers kommer ikke brukeren videre i prosessen. Ikke sett `required` på felter som er `readOnly`. Er et slikt felt tomt, kan brukeren verken fylle det ut eller bekrefte.

Dette vil gi følgende app-struktur:

```text
App/
├── config/
├── logic/
├── models/
└── ui/
    ├── Task_1/
    │   └── ...
    └── Task_2/
        ├── Settings.json
        └── layouts/
            └── formLayout.json
```

Sluttresultatet i appen:

![Egendefinert bekreftelsesvisning](custom_confirm_nb.png "Egendefinert bekreftelsesvisning")

For et komplett oppsett av denne muligheten kan du se [eksempelappen vår](https://altinn.studio/repos/ttd/custom-view-confirm).

## Tilbakemelding {#feedback}

Dette er et prosessteg der app-eieren sjekker utfylte data for å generere en tilbakemelding før alle data kan arkiveres.

Du kan overstyre tekstene på siden ved å legge inn tekstnøkler som hører til hver tekst i språkfilene for appen. [Slik legger du inn tekster i språkfilene]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}). Se under for oversikt over de forskjellige tekstnøklene du kan overstyre.

![Tilbakemeldingsvisningen](feedback-default.png "Tekster du kan endre/overstyre i tilbakemeldingsvisningen")

### Overstyre tekster

| Tekst nr. (se bilde over) | Tekstnøkkel    |
| ------------------------- | -------------- |
| 1                         | feedback.title |
| 2                         | feedback.body  |

Eksempel på overstyrte tekster i filen `resource.nb.json`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "feedback.title",
  "value": "## Vent på at tjenesteeier sjekker data"
},
{
  "id": "feedback.body",
  "value": "Når tjenesteier har sjekket at alle data er godkjent vil du bli automatisk sendt videre til siste steg i prosessen."
}
```

Start teksten i `feedback.title` med `## `, slik standardteksten gjør. Uten dette viser appen teksten som et vanlig avsnitt, ikke som en overskrift.

## Kvittering

I denne oppgavetypen er prosessen ferdig og appen viser noen standardtekster.

Du kan overstyre tekstene ved å legge inn tekstnøkkelen som hører til hver tekst i språkfilene for appen. [Slik legger du inn tekster i språkfilene]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}).

Hvis den egentlige mottakeren av skjemaet er en annen organisasjon enn organisasjonen som eier appen, bør kvitteringen tydeliggjøre dette i `Mottaker`-feltet. Du kan gjøre dette ved å sette tekstressursen `appReceiver` til navnet på den egentlige mottakeren.

### Overstyre tekster

![Kvitteringsvisningen](receipt-step.png "Tekster du kan endre/overstyre i kvitteringsvisningen")

| Tekst nr. (se bilde over) | Tekstnøkkel             |
| ------------------------- | ----------------------- |
| 1                         | receipt.receipt         |
| 2                         | receipt.title           |
| 3                         | receipt.subtitle        |
| 4                         | receipt.body            |
| 5                         | receipt.title_submitted |
| 6                         | receipt.attachments     |

Eksempel på overstyrte tekster i filen `resource.nb.json`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "receipt.receipt",
  "value": "Søknad om flytting til Sogndal kommune"
},
{
  "id": "receipt.title",
  "value": "Takk, søknaden er sendt!"
},
{
  "id": "receipt.subtitle",
  "value": "Finn kopi av dine svar i Altinn Innboks"
},
{
  "id": "receipt.body",
  "value": "Saksbehandling av denne type søknader tar vanligvis opp til 4 uker. Du vil bli varslet når svaret er klart i din innboks."
},
{
  "id": "receipt.title_submitted",
  "value": "Last ned PDF med dine svar:"
}
```

Merk at hvis du endrer verdien til tekstnøkkelen `receipt.subtitle`, vil lenken uansett peke til Altinn Innboks.

Slik ser visningen ut:

![Kvitteringsvisningen](receipt-step-custom.png "Kvitteringsvisningen med overstyrte tekster")

### Kvittering i arkivet

Kvitteringen i arkivet er siden brukeren ser når de åpner et innsendt skjema i arkivet i Altinn. Du kan overstyre tekstene på denne siden ved å legge til tekstene i `App/config/texts/resource.{språk}.json`.

{{% notice info %}}
Når du overstyrer tekster i kvitteringen, påvirker det alle kvitteringer for appen. Det betyr at skjemaer som allerede er sendt inn, også får de oppdaterte tekstene på kvitteringssiden. Dette påvirker ikke den genererte PDF-filen.
{{% /notice %}}

Du kan bruke markdown og variabler i kvitteringstekstene. Variablene kan bare hente verdier fra instansen (`instanceContext`). Se [Datakilder]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/variabler" >}}#datakilder).

Dette er tekstnøklene du kan bruke til å overstyre standardtekstene:

```json
receipt_platform.attachments
receipt_platform.date_sent
receipt_platform.helper_text
receipt_platform.is_sent
receipt_platform.receipt
receipt_platform.receiver
receipt_platform.reference_number
receipt_platform.sender
receipt_platform.sent_content

```

Vil du for eksempel overstyre hjelpeteksten, legger du dette til i `App/config/texts/resource.nb.json`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "language": "nb",
  "resources": [
    {
      "id": "receipt_platform.helper_text",
      "value": "Min egendefinerte hjelpetekst"
    }
  ]
}
```

Bildet under viser hvilke tekstnøkler som styrer hvilken del av brukergrensesnittet:

![Tekster og tekstnøkler](./archive-receipt-texts.png "Tekster og tekstnøkler")

{{% notice info %}}
Du ser ikke disse tekstendringene når du tester appen lokalt, bare i et testmiljø som **TT02**. Åpne et arkivert skjema i arkivet, og klikk på **Se innsendt skjema**. Endringene gjelder bare kvitteringen i arkivet, ikke kvitteringen brukeren ser rett etter innsending. Se [Overstyre tekster](#overstyre-tekster) og [Egendefinert kvittering](#egendefinert-kvittering) for hvordan du tilpasser kvitteringen i appen.
{{% /notice %}}

### Egendefinert kvittering

Du lager en egendefinert kvittering på samme måte som andre skjemasider.

Du kan også opprette kvitteringen i Altinn Studio. Gå til **Prosess**, klikk på slutthendelsen og velg **Kvittering** og deretter **Opprett din egen kvittering**. Velg datamodellen under **Datamodellfelt**, og klikk på **Opprett**.

Opprett mappen `App/ui/CustomReceipt`. Mappenavnet er fast og forteller appen at den skal bruke layoutene som kvittering. Opprett en `layouts`-mappe og legg til sidene som skal inngå i kvitteringen. Du kan bruke flere sider. Legg i så fall til komponenten `NavigationButtons` på sidene, slik at brukeren kan bla mellom dem.

Legg til `Settings.json` i `CustomReceipt`. Sett `defaultDataType` til datamodellen som skal være tilgjengelig i kvitteringen, og oppgi sidene i `pages.order`. Mangler `defaultDataType`, viser appen standardkvitteringen i stedet og skriver en advarsel i loggen.

{{<content-version-selector classes="border-box">}}
{{<content-version-container version-label="Mappestruktur">}}

```text
|- App/
  |- ui/
    |- CustomReceipt/
      |- layouts/
        |- side1.json
        |- side2.json
      |- Settings.json
```

{{</content-version-container>}}
{{</content-version-selector>}}

{{<content-version-selector classes="border-box">}}
{{<content-version-container version-label="Kode">}}

{{<code-title>}}
App/ui/CustomReceipt/Settings.json
{{</code-title>}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "fields",
  "pages": {
    "order": ["side1", "side2"]
  }
}
```

{{</content-version-container>}}
{{</content-version-selector>}}

Eksempel på en egendefinert layoutfil for kvittering:

{{<content-version-selector classes="border-box">}}
{{<content-version-container version-label="Kode">}}

{{<code-title>}}
App/ui/CustomReceipt/layouts/side1.json
{{</code-title>}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "layout": [
      {
        "id": "ReceiptHeader",
        "type": "Heading",
        "textResourceBindings": {
          "title": "receipt.title"
        },
        "size": "h2"
      },
      {
        "id": "fa796d12-49fc-457a-9d9a-d153998d55de",
        "type": "Image",
        "textResourceBindings": {
          "altTextImg": "Bilde"
        },
        "image": {
          "src": {
            "nb": "https://docs.altinn.studio/nb/altinn-studio/v8/getting-started/app-dev-course/case/kommune-logo.png"
          },
          "width": "100%",
          "align": "flex-start"
        },
        "grid": {
          "xs": 2
        }
      },
      {
        "id": "ReceiptParagraph",
        "type": "Paragraph",
        "textResourceBindings": {
          "title": "receipt.body"
        },
        "grid": {
          "xs": 10
        }
      },
      {
        "id": "ReceiptInstanceInformation",
        "type": "InstanceInformation",
        "elements": {
          "dateSent": false
        }
      },
      {
        "id": "ReceiptHeaderSubmitted",
        "type": "Heading",
        "textResourceBindings": {
          "title": "receipt.title_submitted"
        },
        "size": "h4"
      },
      {
        "id": "ReceiptAttachmentList",
        "type": "AttachmentList",
        "dataTypeIds": ["ref-data-as-pdf"]
      }
    ]
  }
}
```

{{</content-version-container>}}
{{</content-version-selector>}}

Sluttresultatet i appen:

![Egendefinert kvitteringsvisning](custom-receipt.png "Egendefinert kvitteringsvisning")

### Tilpasse tekster for enkel kvittering

Appen viser en enkel kvittering når den har `"autoDeleteOnProcessEnd": true` på øverste nivå i `App/config/applicationmetadata.json`. Setter du flagget bare på en datatype, viser appen den vanlige kvitteringen. [Slik fungerer automatisk sletting]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/auto-delete" >}}).

Du kan også overstyre tekstene i denne kvitteringen ved å manuelt legge til hver definerte tekstnøkkel i appens tekstressursfil. [Slik legger du inn tekster i språkfilene]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}). Følgende avsnitt viser en oversikt over hvilke tekster du kan tilpasse.

![Enkel kvitteringsvisning](simple-receipt-step.png "Tekster du kan endre/overstyre i den enkle kvitteringsvisningen")

| Tekst nr. (se bilde over) | Tekstnøkkel         |
| ------------------------- | ------------------- |
| 1                         | receipt.receipt     |
| 2                         | receipt.title       |
| 3                         | receipt.body_simple |

Eksempel på overstyrte tekster i filen `resource.nb.json`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
    "id": "receipt.receipt",
    "value": "Søknad om flytting til Sogndal kommune"
},
{
    "id": "receipt.title",
    "value": "Takk, søknaden er sendt!"
},
{
    "id": "receipt.body_simple",
    "value": "All data knyttet til denne innsendingen vil slettes etter tjenesteeieren har mottatt det."
}
```

Slik ser visningen ut:

![Enkel kvitteringsvisning](simple-receipt-step-custom.png "Den enkle kvitteringsvisningen med overstyrte tekster")
