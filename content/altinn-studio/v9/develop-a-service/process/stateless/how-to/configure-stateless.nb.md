---
title: Hvordan sette opp en stateless app
linktitle: Oppsett
description: Følg stegene i denne guiden for å sette opp en stateless app.
weight: 1
tags: [Reviewed]
---

## Før du starter

Denne guiden tar utgangspunkt i at du har laget en ny, tom app i Altinn Studio. Se
[Kom i gang]({{<relref "/altinn-studio/v9/getting-started">}}) hvis du er usikker på hvordan du gjør det.

## 1. Konfigurasjon

Du forteller appen at den ikke skal starte en prosess, men gå rett til sidene du vil vise.
Det gjør du i filen `applicationmetadata.json`.

Legg til følgende linje i `App/config/applicationmetadata.json`:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"onEntry": { "show": "stateless" }
```

{{% notice info %}}
Her forteller du appen hvilken mappe under `App/ui` den skal vise sidene fra, i stedet for å starte en prosessflyt. I denne veiledningen kaller du mappen `stateless`. Du lager mappen i steg 2.
{{% /notice %}}

Stateless-visningen kan bruke datatypen `model` som malen lager. Du trenger ikke endre den.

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
      "id": "model",
      "allowedContentTypes": [
        "application/xml"
      ],
      "appLogic": {
        "autoCreate": true,
        "classRef": "Altinn.App.Models.model.model"
      },
      "taskIds": ["Task_1"],
      "maxCount": 1,
      "minCount": 1
    }
  ],
  ...
  "onEntry": { "show": "stateless" }
}
```

## 2. Utform visningen

Opprett mappen `App/ui/stateless`, og legg til `Settings.json`. Sett `defaultDataType` til datamodellen som stateless-visningen skal bruke:

{{< code-title >}}
App/ui/stateless/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "model",
  "pages": {
    "order": ["Side1"]
  }
}
```

Sidene legger du i `App/ui/stateless/layouts/`, for eksempel `App/ui/stateless/layouts/Side1.json`:

```text
App
├── config
│   └── applicationmetadata.json
├── models
│   └── model.cs
└── ui
    └── stateless
        ├── Settings.json
        └── layouts
            └── Side1.json
```

Malen har også mappen `App/ui/Task_1` med sidene til prosessen. Den trenger du bare hvis brukeren skal kunne
[starte en instans]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/instantiate" >}}) fra stateless-visningen. Ellers kan du slette den.

Du utformer sidene på vanlig måte, for eksempel i Utforming i Altinn Studio.
Se [Kom i gang]({{<relref "/altinn-studio/v9/getting-started" >}}) hvis du er usikker på hvordan du gjør det.
En stateless app støtter alle komponenter, med unntak av

- Vedlegg (`FileUpload`)
- Knapp for innsending (`Button`)
- Egendefinert knapp (`CustomButton`)
- Handlingsknapp (`ActionButton`)

