---
title: PDF
linktitle: PDF
description: Slik setter du opp PDF-generering som systemoppgave
tags: [altinn-apps, process, bpmn, task, service task, pdf, systemoppgave, Reviewed]
weight: 20
---

## Oversikt

Appen genererer PDF gjennom en **systemoppgave** du legger til som et steg i prosessen. Oppgaven bestemmer hvilket innhold PDF-en skal ha, og hvor i prosessen appen lager den.

PDF-oppgaven henter innholdet fra ett av to steder:

- Har UI-mappen til oppgaven `pdfLayoutName` i `Settings.json`, blir PDF-en den siden. Da ser appen bort fra `autoPdfTaskIds`.
- Ellers lager appen PDF-en automatisk av oppgavene du lister i `autoPdfTaskIds`. Appen hopper over tomme oppføringer, oppgaver uten egen UI-mappe og PDF-oppgaven selv.

Sidene i `pages.order` blir aldri en del av PDF-en. Brukeren ser dem som en venteside mens oppgaven kjører.

Bygget sjekker oppsettet:

- Har oppgaven verken `pdfLayoutName` eller noen oppgave i `autoPdfTaskIds`, stopper bygget med [ALTINNAPP1000]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1000" >}}). Tomme oppføringer teller ikke.
- Peker `pdfLayoutName` på en side som ikke finnes i UI-mappen til oppgaven, stopper bygget med [ALTINNAPP1026]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1026" >}}).
- Lister `autoPdfTaskIds` noe som ikke gir innhold i PDF-en, gir bygget advarselen [ALTINNAPP1002]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1002" >}}). Det gjelder PDF-oppgaven selv, oppgaver uten egen UI-mappe og tomme oppføringer ved siden av andre oppføringer.

Appen sjekker de to feilene også når den starter, og starter ikke med en slik PDF-oppgave.

Skal du generere PDF av underskjema, finnes det en egen systemoppgave for det. Se [PDF-generering for underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform/subform-pdf" >}}).

## Appen lager PDF-en som tjenesteeier

Appen lager PDF-en med rettighetene til tjenesteeieren, ikke til brukeren som sendte inn. PDF-en viser altså det tjenesteeieren kan se, og alle som kan lese PDF-ene på instansen, ser det samme. Det gjelder også når PDF-oppgaven kjører rett etter at brukeren har sendt inn.

For de fleste skjemaer blir PDF-en lik det brukeren så. Tre ting kan likevel gi et annet innhold:

- **Data som krever en egen handling for å leses.** Har en datatype `actionRequiredToRead`, ser bare de som har den handlingen dataene i skjemaet. Data fra datamodellene sidene i PDF-en binder til, kommer med likevel, enten `App/config/authorization/policy.xml` gir organisasjonen den handlingen eller ikke. Oppføringer i underskjemaer som en `Subform`-komponent eller et sammendrag viser, og vedlegg, kommer med bare når `policy.xml` gir organisasjonen handlingen. Ellers mangler PDF-en dem, eller PDF-oppgaven feiler. Alle som kan lese PDF-ene på instansen, ser det PDF-en viser. Hold dataene utenfor PDF-en, eller gi `ref-data-as-pdf` den samme `actionRequiredToRead` i `applicationmetadata.json`. Da gjelder handlingen alle PDF-ene på instansen, fra alle `pdf`- og `subformPdf`-oppgaver: alle som ikke har den, også brukeren som sendte inn, kan ikke lenger lese dem. Viser PDF-en data fra flere datatyper som krever ulike handlinger, må du holde noe av det utenfor PDF-en, fordi `ref-data-as-pdf` bare kan kreve én handling.
- **`authContext` i uttrykk.** I en PDF svarer `["authContext", ...]` for tjenesteeieren, ikke for brukeren. Styr innholdet med data fra skjemaet eller prosessen i stedet.
- **Kode som krever en innlogget bruker.** Appen kjører `ProcessDataRead` og options-providere også når den lager PDF-en. Kode som krever en bruker, for eksempel `UserHelper.GetUserContext`, feiler da, og PDF-oppgaven feiler med den. Sjekk kalleren først, også i metodene koden kaller. Advarselen fra bygget ser bare på selve metoden.

Forhåndsviser du en PDF-oppgave, lager appen forhåndsvisningen som tjenesteeier, slik den lager PDF-en den lagrer. Du velger PDF-oppgaven under **Forhåndsvis PDF** i utviklerverktøyene (`Ctrl + Shift + K`, eller `Cmd + Shift + K` på Mac). Har du ikke lov til å lese PDF-ene på instansen (`ref-data-as-pdf`), lages forhåndsvisningen med dine egne rettigheter.

Forhåndsvisningen av en skjemaoppgave, for eksempel med `PDFPreviewButton`, og skjemaet åpnet med `pdf=1`, lages alltid med rettighetene til brukeren som åpner dem. De kan vise innhold som den lagrede PDF-en ikke viser, og mangle innhold eller feil som kommer av rettighetene til tjenesteeieren.

Bygget gir en advarsel for hver av disse: [ALTINNAPP0802]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0802" >}}), [ALTINNAPP0803]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0803" >}}) og [ALTINNAPP0804]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0804" >}}).

## Oppsett

Nye apper på versjon 9 har allerede en PDF-systemoppgave, **Lag PDF**, rett etter utfyllingsoppgaven. Den bruker standard oppsett med utfyllingsoppgaven. Du endrer den, eller legger til flere, under **Prosess** i Altinn Studio.

![Prosessen med PDF-systemoppgaven Lag PDF etter Utfylling](./add-pdf-step.png "Prosessen med PDF-systemoppgaven Lag PDF etter Utfylling")

Vil du legge til en ny, drar du **Lag PDF-systemoppgave** fra verktøylinjen til stedet i prosessen der appen skal lage PDF-en, ofte rett etter en utfyllingsoppgave.

Når du klikker på oppgaven, viser Studio innstillingene for den til høyre.
Under **PDF-generering** velger du **Standard** eller **Eget oppsett**.

{{% expandlarge id="auto-generated-pdf" header="Standard: PDF basert på tidligere oppgaver" %}}

Velger du dette alternativet, angir du hvilke tidligere oppgaver som skal inngå i PDF-en. Innholdet bygger på komponentene i de valgte oppgavene, vist i oppsummeringsmodus. Du velger oppgavene under **Velg oppgaver**.

![Standard valgt under PDF-generering, med Utfylling (Task_1) valgt under Velg oppgaver](./auto-pdf.png "Standard PDF")

Altinn Studio setter inn en systemoppgave i `process.bpmn`. Resultatet kan avvike noe fra eksempelet nedenfor.

{{< code-title >}}
  App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Pdf" name="PDF">
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>pdf</altinn:taskType>
            <altinn:pdfConfig>
                <altinn:filenameTextResourceKey>pdfFileName</altinn:filenameTextResourceKey>
                <altinn:autoPdfTaskIds>
                    <altinn:taskId>Task_Utfylling1</altinn:taskId>
                </altinn:autoPdfTaskIds>
            </altinn:pdfConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>Flow_0er70tq</bpmn:incoming>
    <bpmn:outgoing>Flow_19ikt1z</bpmn:outgoing>
</bpmn:serviceTask>
```

{{% /expandlarge %}}

{{% expandlarge id="custom-pdf-layout" header="Eget oppsett: PDF med egendefinert innhold" %}}

Velger du dette alternativet, bestemmer du selv innholdet i PDF-en med en egen side i UI-mappen til PDF-systemoppgaven. Siden er den `pdfLayoutName` peker på.

Du velger en datamodell under **Datamodell** og klikker **Opprett**. Du kan for eksempel velge modellen til en av oppgavene som inngår i PDF-en. Deretter klikker du **Utform PDF** for å lage innholdet i Utforming.

![Eget oppsett valgt under PDF-generering, med datamodellen model og knappen Opprett](./manual-pdf.png "Eget oppsett for PDF")

Altinn Studio setter inn en systemoppgave i `process.bpmn` og lager UI-mappen til oppgaven med en tom `PdfLayout.json`. Studio kan la `autoPdfTaskIds` stå, men appen ser bort fra den når oppgaven har `pdfLayoutName`.

{{< code-title >}}
  App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Pdf" name="PDF">
    <bpmn:extensionElements>
        <altinn:taskExtension>
        <altinn:taskType>pdf</altinn:taskType>
        <altinn:pdfConfig>
            <altinn:filenameTextResourceKey>pdfFileName</altinn:filenameTextResourceKey>
        </altinn:pdfConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>SequenceFlow_0c458hu</bpmn:incoming>
    <bpmn:outgoing>SequenceFlow_5assd2s</bpmn:outgoing>
</bpmn:serviceTask>
```

### Mappestruktur og filer

PDF-systemoppgaven trenger en egen UI-mappe med siden som blir PDF-en. Bruker du **Prosess** i Altinn Studio, lager Studio mappen når du klikker **Opprett**. Da trenger du bare å redigere innholdet i `PdfLayout.json`.

Filene og mappestrukturen skal se omtrent slik ut:

```text
App/ui/
├── Task_Utfylling1/
│   ├── Settings.json
│   └── layouts/
│       └── ...
└── Pdf/
    ├── Settings.json
    └── layouts/
        └── PdfLayout.json
```

#### Settings.json

{{< code-title >}}
  App/ui/Pdf/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "model",
  "pages": {
    "pdfLayoutName": "PdfLayout",
    "taskNavigation": [
      {
        "taskId": "Task_Utfylling1",
        "name": "Utfylling"
      },
      {
        "type": "receipt"
      }
    ],
    "order": []
  }
}
```

#### PdfLayout.json

I denne filen definerer du innholdet i PDF-en. Vanligvis bruker du Summary2-komponenten, enten mot enkeltkomponenter eller mot hele sider og oppgaver.

{{< code-title >}}
  App/ui/Pdf/layouts/PdfLayout.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "layout": [
      {
        "id": "InstanceInformation",
        "type": "InstanceInformation"
      },
      {
        "id": "SummaryTaskUtfylling1",
        "type": "Summary2",
        "target": {
          "type": "layoutSet",
          "taskId": "Task_Utfylling1"
        }
      }
    ]
  }
}
```

#### Venteside

Altinn Studio lager ingen venteside. Mens appen lager PDF-en, ser brukeren den vanlige lastevisningen. Hvis PDF-genereringen feiler, viser appen sin egen feilside med **Prøv igjen**. Vil du vise en egen side mens oppgaven kjører, legger du den til i `pages.order`. Den blir aldri en del av PDF-en. Se [Hva brukeren ser mens en systemoppgave kjører]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/visning" >}}).

{{% /expandlarge %}}

## Filnavn

`<altinn:filenameTextResourceKey>` er valgfri. Her oppgir du en tekstressursnøkkel som appen bruker som filnavn, med støtte for språk og variabler. I Studio legger du den inn under **Filnavn for PDF**. Utelater du den, får PDF-en navnet på appen som filnavn.

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json
{
  "id": "pdfFileName",
  "value": "Mitt filnavn {0}",
  "variables": [
    {
      "key": "EtDatamodellfelt",
      "dataSource": "dataModel.model"
    }
  ]
}
```

{{<notice warning>}}
  Når du bruker **Standard**, kan du ikke bruke `dataModel.default`. Bruk ID-en til datamodellen, for eksempel `dataModel.model`.
{{</notice>}}

## Teste PDF-en

Fyll ut skjemaet og gå videre. Når du når PDF-systemoppgaven i prosessen, genererer appen PDF-en og går automatisk videre til neste steg i prosessen, for eksempel kvittering.

## Feilsøke

Hvis appen viser en feilmelding om at PDF-genereringen feilet, kan du åpne instansen og legge til URL-parameteren `pdf=1` i adressen til PDF-oppgaven, for eksempel `…/PdfTask_Task_1?pdf=1`. Bruker oppgaven **Standard**, legger du også til `&task=` med ID-en til hver oppgave som skal være med, for eksempel `&task=Task_1`. Da ser du sidene PDF-en viser, og eventuelle feilmeldinger. Står adressen på en annen oppgave, ser du PDF-visningen av den oppgaven i stedet. Siden lages med dine rettigheter, ikke med rettighetene til tjenesteeieren, så innhold og feil som avhenger av hvem som leser, kan avvike. Når oppgaven lykkes, sjekker du PDF-en den laget på instansen.
