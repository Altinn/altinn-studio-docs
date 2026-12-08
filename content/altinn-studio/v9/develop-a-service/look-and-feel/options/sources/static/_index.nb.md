---
title: Statiske svaralternativer og enkle kodelister
linktitle: Statisk
description: Svaralternativer som ikke endrer seg, men som kan filtreres
toc: false
weight: 50
tags: [Reviewed]
aliases:
  - /nb/altinn-studio/guides/development/options/static-codelists
---

Statiske svaralternativer og kodelister er lettest å sette opp. Du kan legge dem direkte i komponentkonfigurasjonen (vi kaller dette ofte svaralternativer) eller i en JSON-fil i app-repositoriet (den enkleste formen for kodeliste). Velg metode ut fra hvor mange komponenter som skal bruke dem. Hvis flere komponenter trenger de samme svaralternativene, bør du [legge dem i en JSON-fil](#fra-json-filer-kodeliste) og gjøre dem om til en kodeliste.

Du kan også gjøre statiske svaralternativer (litt mer) dynamiske ved å [filtrere dem](../../functionality/filtering/) med uttrykk. Trenger du enda mer fleksibilitet, kan du [lage en egen kodebasert kodeliste](../dynamic/).

## I komponentkonfigurasjonen (svaralternativer)

I dette eksempelet setter vi opp en Dropdown-komponent med statiske svaralternativer. Egenskapen `options` er en liste med objekter, der hvert objekt representerer et svaralternativ. `value` er verdien som appen lagrer i datamodellen når brukeren velger elementet. `label` er ledeteksten som vises til brukeren.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["8-21"]}
{
  "id": "some-dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {},
  "dataModelBindings": {
    "simpleBinding": "soknad.nyGaranti.loyvetype"
  },
  "options": [
    {
      "value": "1",
      "label": "Type 1"
    },
    {
      "value": "2",
      "label": "Type 2"
    },
    {
      "value": "3",
      "label": "Type 3"
    }
  ]
}
```

## Fra JSON-filer (kodeliste)

Legg JSON-lister i `options`-mappen i app-repositoriet. Appen leser filene automatisk og gjør dem tilgjengelige gjennom `options`-API-et. `Options`-filene må ligge under `App/options/`. Lager du for eksempel `land.json`, kan du sette opp en komponent med egenskapen `"optionsId": "land"`. Kodelisten er da tilgjengelig fra API-et via endepunktet `{org}/{app}/api/options/land`.

Kodelistene må følge et spesifikt format. Her er et eksempel på en kodeliste som inneholder land (`App/options/land.json`):

{{< code-title >}}
App/options/land.json
{{< /code-title >}}

```json
[
    {
        "value": "norway",
        "label": "Norge"
    },
    {
        "value": "denmark",
        "label": "Danmark"
    },
    {
        "value": "sweden",
        "label": "country.label.sweden"
    }
]
```

`label`-feltet kan inneholde en tekstnøkkel til tekstressursene eller ren tekst.

Referer til kodelisten ved å bruke egenskapen `optionsId` i komponentkonfigurasjonen:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=["8"]}
{
  "id": "some-dropdown-component",
  "type": "Dropdown",
  "textResourceBindings": {},
  "dataModelBindings": {
    "simpleBinding": "soknad.opphavsland"
  },
  "optionsId": "land"
}
```
