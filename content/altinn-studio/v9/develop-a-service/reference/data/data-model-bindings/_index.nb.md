---
title: Datamodellbindinger
linktitle: Datamodellbindinger
description: Slik kobler du komponenter i en layout til felter i en datamodell
toc: true
tags: [Reviewed]
---

En datamodellbinding kobler en komponent til et felt i en datamodell. Komponenten bruker bindingen til å lese eller lagre data.

Du angir bindingene i `dataModelBindings` på komponenten. Hvilke bindinger en komponent støtter, står på siden om komponenten. Du finner den i [oversikten over komponentene]({{< relref "/altinn-studio/v9/develop-a-service/components" >}}). En `Input` bruker for eksempel `simpleBinding`, mens en `RepeatingGroup` bruker `group`.

## Kort format

Skriv feltstien som en streng når feltet ligger i standarddatamodellen for oppgaven:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "fornavn",
  "type": "Input",
  "dataModelBindings": {
    "simpleBinding": "person.fornavn"
  }
}
```

Feltstien bruker punktnotasjon. I eksempelet peker `person.fornavn` på feltet `fornavn` i objektet `person`.

Standarddatamodellen er verdien i `defaultDataType` i `App/ui/{taskId}/Settings.json`. Et underskjema har sin egen `Settings.json` i mappen sin under `App/ui`, for eksempel `App/ui/kjoretoy/Settings.json`.

## Utvidet format

Bruk et objekt med `dataType` og `field` når bindingen skal peke til en annen datamodell enn standarddatamodellen:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "fornavn",
  "type": "Input",
  "dataModelBindings": {
    "simpleBinding": {
      "dataType": "kontaktinformasjon",
      "field": "person.fornavn"
    }
  }
}
```

`dataType` er ID-en til datatypen i `App/config/applicationmetadata.json`. `field` er feltstien i datamodellen. Finnes ikke datatypen der, starter ikke appen. Det samme gjelder `defaultDataType`.

Med det utvidede formatet kan komponenter i samme skjema være bundet til forskjellige datamodeller.

I en app med instans må datamodellen du binder til, ha nøyaktig ett dataelement i instansen. Har datatypen `taskIds` i `applicationmetadata.json`, og listen ikke inneholder oppgaven brukeren er på, kan komponenten bare vise verdien. Brukeren kan ikke endre den.

## Bindingnøkler

Nøkkelen i `dataModelBindings` forteller hvilken verdi komponenten skal lese eller lagre. Vanlige nøkler er:

| Nøkkel | Lagrer |
| --- | --- |
| `simpleBinding` | Én verdi, for eksempel tekst, tall eller en boolsk verdi |
| `list` | En liste med enkle verdier, for eksempel ID-ene til vedleggene i `FileUpload` |
| `group` | En liste med objekter i en repeterende struktur |

Noen komponenter har egne bindingnøkler. `Address` har for eksempel egne bindinger for adresse, postnummer og poststed. I egenskapsoversikten for komponenten ser du hvilke nøkler den støtter, og hvilke som er påkrevde.

## Bindinger i repeterende grupper

Du binder en `RepeatingGroup` til listen den skal vise, og komponentene i gruppen til feltene i hvert objekt i listen. Hvis gruppen er bundet til `personer`, binder du et navnefelt i gruppen til `personer.navn`:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
[
  {
    "id": "personer",
    "type": "RepeatingGroup",
    "children": ["person-navn"],
    "dataModelBindings": {
      "group": "personer"
    },
    "maxCount": 10
  },
  {
    "id": "person-navn",
    "type": "Input",
    "dataModelBindings": {
      "simpleBinding": "personer.navn"
    }
  }
]
```
