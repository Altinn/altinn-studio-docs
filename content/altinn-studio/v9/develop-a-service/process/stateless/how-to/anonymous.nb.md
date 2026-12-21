---
title: Hvordan konfigurere tilgang uten innlogging
linktitle: Anonym tilgang
description: Følg denne guiden for å konfigurere tilgang til appen uten innlogging.
weight: 2
tags: [Reviewed]
---

## Før du starter
Tilgang til en tjeneste uten innlogging (anonym tilgang) er kun mulig å sette opp for apper som er stateless.
Følg eventuelt [guiden for oppsett av en stateless app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/configure-stateless" >}}) før du starter på denne guiden.

{{%notice warning%}}
Knappen Start eksemplar (`InstantiationButton`), som starter en instans, virker ikke når brukeren ikke er logget inn.
{{%/notice%}}

## 1. Angi at datamodellen tillater anonym bruk

Det gjør du på datatypen i `applicationmetadata.json`. Malen har allerede innstillingen `allowAnonymousOnStateless` i `appLogic` på datatypen `model`. Endre den til `true`:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"allowAnonymousOnStateless": true
```

Se eksempel under:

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
      "id": "model",
      "allowedContentTypes": [
        "application/xml"
      ],
      "appLogic": {
        "autoCreate": true,
        "classRef": "Altinn.App.Models.model.model",
        "allowAnonymousOnStateless": true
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
