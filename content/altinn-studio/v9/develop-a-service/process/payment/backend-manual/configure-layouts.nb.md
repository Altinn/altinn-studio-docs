---
hidden: true
tags: [Reviewed]
---

### Legge til PaymentDetails-komponenten i skjemaet ditt

Komponenten viser en tabell med det brukeren skal betale for.
Du kan plassere den hvor som helst i appen, men vi anbefaler den siste siden før betalingen.

Appen beregner ordrelinjene ut fra data i skjemaet. Når brukeren endrer disse dataene, må appen hente ordrelinjene på nytt. Derfor legger du til datafeltene som systemet bruker i beregningen, i `refetchDependencies`. Hver verdi er et uttrykk som peker på et felt i datamodellen. Navnet på nøkkelen kan du velge fritt, og appen sender ikke verdiene til serveren.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "paymentDetails",
  "type": "PaymentDetails",
  "textResourceBindings": {
    "title": "Oversikt over betaling",
    "description": "Her er en oversikt over hva du skal betale for."
  },
  "refetchDependencies": {
    "inventory": ["dataModel", "GoodsAndServicesProperties.Inventory.InventoryProperties"]
  }
}
```

### Legge til layout for kvitteringen (valgfritt)

Hvis du vil vise mer informasjon i betalingskvitteringen, lager du en egen layout for den. Betalingskvitteringen er PDF-en appen lager når betalingen er fullført.

Legg til en layoutfil, for eksempel `receiptLayout.json`.

Her er et minimalt eksempel:

{{< code-title >}}
App/ui/{taskId}/layouts/receiptLayout.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "layout": [
      {
        "id": "test",
        "type": "Payment",
        "renderAsSummary": true
      }
    ]
  }
}
```

Oppdater `Settings.json` i UI-mappen til betalingsoppgaven (`App/ui/{taskId}/Settings.json`), og angi kvitteringslayouten din i feltet `pdfLayoutName`:

{{< code-title >}}
App/ui/{taskId}/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "model",
  "pages": {
    "order": [
      "payment"
    ],
    "pdfLayoutName": "receiptLayout",
    "showProgress": true,
    "showLanguageSelector": true
  }
}
```

Mer trenger du ikke for en gyldig kvittering. Du kan også legge til flere komponenter i `receiptLayout.json`, for eksempel en `Paragraph` med mer informasjon.
