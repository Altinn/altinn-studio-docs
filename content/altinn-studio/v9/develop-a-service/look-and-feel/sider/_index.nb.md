---
title: Sider
description: Slik setter du opp en app med flere sider.
toc: true
tags: [Reviewed, translate]
---

Du kan enkelt sette opp flere sider i Altinn Studio Designer. Hvis du vil gjøre det manuelt, se [Oppsett](#oppsett). Noen innstillinger finnes ikke i Designer, og dem må du sette manuelt. Se [Innstillinger](#innstillinger).

## Oppsett

Du plasserer sidene i `layouts`-mappen under mappen for prosessteget. Mappenavnet under `App/ui/` må være nøyaktig det samme som prosesstegets ID i `process.bpmn`, for eksempel `Task_1`. Det er mappenavnet som kobler sidene til riktig prosessteg. Vil du endre rekkefølgen på sidene, se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#angi-rekkefølgen-på-sidene). Under ser du et eksempel på filstrukturen for en app med to prosessteg:

```
|- App/
  |- config/
    |- process/
      |- process.bpmn        <- her definerer du Task_1 og Task_2
  |- ui/
    |- Settings.json          <- valgfritt: globale innstillinger for hele appen
    |- Task_1/
      |- Settings.json
      |- layouts/
        |- side1.json
        |- side2.json
        |- side3.json
    |- Task_2/
      |- Settings.json
      |- layouts/
        |- side1.json
        |- side2.json
        |- side3.json
```

Mappenavnet skiller mellom store og små bokstaver og må være helt likt ID-en til prosessteget. ID-en har ofte stor forbokstav, for eksempel `Task_1`. Underskjemaer har sin egen mappe under `App/ui`. Se [Underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform" >}}).

Datamodellen til prosessteget setter du i `Settings.json`-filen til mappen, med egenskapen `defaultDataType`. Se [Innstillinger](#innstillinger) for de andre innstillingene du kan sette i denne filen.

`defaultDataType` må være nøyaktig lik ID-en til en datatype i `App/config/applicationmetadata.json`, med de samme store og små bokstavene. Mangler `defaultDataType` i en mappe med sider eller `pdfLayoutName`, eller finnes ikke datatypen, starter ikke appen. Appen velger ikke lenger en annen datatype i stedet. Unntaket er `CustomReceipt`: Mangler `defaultDataType` der, viser appen standardkvitteringen i stedet for den egendefinerte.

### Slik kontrollerer appen layoutene når den starter

Appen leser layoutene når den starter. Den starter ikke hvis en layout

- bruker en uttrykksfunksjon som verken frontend eller backend har
- bruker en funksjon som bare frontend har, i `hidden`, `removeWhenHidden`, `hiddenRow` eller `hidden` på en side
- bruker en funksjon som bare frontend har, i `required`, når `RequiredValidation` er slått på, som den er som standard
- har et underskjema der mappen i `layoutSet` ikke finnes eller mangler `Settings.json`
- har samme komponent-ID to ganger i samme mappe
- viser til en datatype som ikke finnes i `App/config/applicationmetadata.json`, i en binding eller i `["dataModel", felt, datatype]`

Appen starter, men skriver en advarsel i loggen, hvis

- en side i `layouts` ikke står i `pages.order` eller `pages.groups` og heller ikke er `pdfLayoutName`, slik at appen aldri viser den
- en mappe med layouter mangler `Settings.json`, slik at appen ser bort fra mappen
- `CustomReceipt` mangler `defaultDataType`

Appen kontrollerer også funksjonene i validering med uttrykk. Se [funksjonene i uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions/reference/functions" >}}).

## Innstillinger

Du kan sette opp flere innstillinger for sidene. Du gjør det under `pages` i `Settings.json`-filen til prosesstegmappen. Se mappestrukturen over. Hvert prosessteg har sin egen fil.

I tillegg finnes en valgfri, felles `Settings.json`-fil i `App/ui/` for innstillinger som gjelder hele appen, som `taskNavigation`, `showProgress` og `autoSaveBehavior`. Filen er flat: Innstillingene ligger direkte i roten av filen, ikke i et `pages`-objekt.

{{% notice warning %}}
Hvis du legger innstillingene i et `pages`-objekt i denne filen, slik du gjør i prosesstegets `Settings.json`, bruker ikke appen dem. Du får ingen feilmelding.
{{% /notice %}}

I denne filen kan du sette alle innstillingene i tabellen under, unntatt `order`, `groups`, `pdfLayoutName` og `excludeFromPdf`, som bare gjelder ett prosessteg. En verdi du setter for prosessteget, overstyrer den felles verdien. Se [Innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}).

**Eksempel på prosesstegets `Settings.json`:**

{{< code-title >}}
App/ui/{taskId}/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "Skjema",
  "pages": {
    "order": [
      "Info",
      "Form",
      "Summary"
    ],
    "excludeFromPdf": [
      "Info",
      "Summary"
    ],
    "hideCloseButton": false,
    "showLanguageSelector": false,
    "showExpandWidthButton": false,
    "showProgress": true,
    "pdfLayoutName": "PDFLayout"
  },
  ...
}
```

**Eksempel på den globale `App/ui/Settings.json`:**

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "taskNavigation": [
    {
      "name": "task.form",
      "taskId": "Task_1"
    },
    {
      "type": "receipt"
    }
  ],
  "showProgress": true,
  "autoSaveBehavior": "onChangePage"
}
```

Dette er innstillingene du har tilgjengelig:

| Egenskap              | Type    | Verdi                                                                                                                          |
| --------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| hideCloseButton       | Boolean | Om appen skal skjule knappen for å gå tilbake til innboksen, øverst til venstre.                                               |
| showLanguageSelector  | Boolean | Om appen skal vise språkvelgeren. Lar brukeren bytte språk etter at de har begynt å fylle ut skjemaet.                                    |
| showExpandWidthButton | Boolean | Om appen skal vise knappen for å utvide bredden. Lar brukeren utvide siden slik at den fyller hele nettleservinduet.           |
| showProgress          | Boolean | Se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#vise-en-fremdriftsindikator)                               |
| pdfLayoutName         | String  | Se [PDF]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#custom-pdf-layout)                                     |
| order                 | Array   | Se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#angi-rekkefølgen-på-sidene)         |
| groups                | Array   | Se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#gruppere-sider)                                            |
| excludeFromPdf        | Array   | Sider som appen ikke tar med i PDF-en.                                                                                         |
| expandedWidth         | Boolean | Se [Utvidet skjemabredde](#utvidet-skjemabredde)                                                                               |
| hideOptionalIndicator | Boolean | Se [Innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}#skjule-etiketten-for-valgfrie-felt) |
| requiredIndicatorStyle | String | Se [Innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}#markere-påkrevde-felt-med-stjerne) |
| autoSaveBehavior      | String  | Se [Innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}#automatisk-lagring) |
| navigationTitle       | String eller uttrykk | Se [Innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}#visning-og-navigasjon) |
| taskNavigation        | Array   | Se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#vise-prosess-og-oppgaver-i-navigasjonsmenyen) |
| validationOnNavigation | Object | Se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#angi-validering-ved-sidebytte) |
| validateOnBackToSummary | Object | Se [Navigasjon]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#validering-ved-retur-til-oppsummering-eller-en-annen-side) |
| hideAppNameInPdf      | Boolean eller uttrykk | Om appen skal skjule navnet på appen øverst i PDF-en. |

## Utvidet skjemabredde

Du kan sette standardverdien for sidebredden til utvidet ved å legge til `expandedWidth`-egenskapen i `data`-egenskapen til en layout. Da fyller siden hele bredden av nettleservinduet når brukeren åpner den. Setter du `expandedWidth` på flere nivåer, overskriver den mest spesifikke verdien de mer generelle. Hvis du også viser knappen for å utvide bredden (`showExpandWidthButton`), kan brukeren endre bredden selv. Da gjelder valget til brukeren.

`App/ui/Settings.json` (globalt, for hele appen):

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "expandedWidth": true
}
```

`Settings.json` (per prosessteg):

{{< code-title >}}
App/ui/{taskId}/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "pages": {
      "order": [
         ...
      ],
      "expandedWidth": true,
      ...
  },
  "components": {
    ...
  }
}
```

Layoutfil:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "expandedWidth": true,
    "layout": [
      components...
    ],
  }
}
```

{{<children />}}
