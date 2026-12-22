---
title: Tilstandsløse data
description: API-et for å jobbe med tilstandsløse dataelementer, som ikke er knyttet til en instans.
toc: true
tags: [api]
weight: 100
---

## Oversikt

Et tilstandsløst dataelement er et dataobjekt som bygger på en datamodell, uten kobling til en instans, en instanseier eller en tilstand.
Dataene blir aldri lagret. Endepunktene oppretter et dataobjekt, forhåndsutfyller det og/eller kjører beregninger på det,
og returnerer det til den som kaller.

**basePath**
```http
{org}/{app}/v1/data
```

## Opprette nye data

Endepunktet oppretter et nytt tilstandsløst dataelement ut fra en datatype.

```http
POST basePath?dataType=[dataTypeId]
Accept: application/{xml/json}
```

Parameteren **dataType** er obligatorisk og skal vise til en av [datatypene som er definert for appen](/nb/api/models/app-metadata/#datatype) og som krever app-logikk.

Har datatypen forhåndsutfylling eller beregninger, kjører appen dem på dataelementet før den returnerer det.

### Svar

Oppgir du en gyldig datatype, får du et svar med dataelementet i innholdet.

## Beregne data

Endepunktet kjører beregninger på et dataelement.

```http
PUT basePath?dataType=[dataTypeId]
Accept: application/{xml/json}
```

Parameteren **dataType** er obligatorisk og skal vise til en av [datatypene som er definert for appen](/nb/api/models/app-metadata/#datatype) og som krever app-logikk.

Altinn bruker Content-Type til å deserialisere forespørselen til et sterkt typet objekt. Forespørselen må være enten **application/json** eller **application/xml**.
Ingen andre Content-Type-verdier er støttet. Altinn kontrollerer **ikke** Content-Type mot de tillatte verdiene på datatypen.

### Sende data som application/json

```json
Content-Type: application/json

{
    "dataFormatProvider": "SERES",
    "dataFormatId": "5703",
    "dataFormatVersion": "34553",
    "Tjenesteeier": null,
    "Kontaktperson": {
        "navn": "Sophie Salt",
        "epost": "1337@altinnstudiotestusers.com",
        "telefonnummer": "90001337"
    },
    "OEnsketBruk": null
}
```

### Sende data som application/xml

```xml
Content-Type: application/xml

<BliTjenesteeier_M xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" dataFormatProvider="SERES" dataFormatId="5703" dataFormatVersion="34553">
    <Kontaktperson>
        <navn>Sophie Salt</navn>
        <epost>1337@altinnstudiotestusers.com</epost>
        <telefonnummer>90001337</telefonnummer>
    </Kontaktperson>
</BliTjenesteeier_M>
```
