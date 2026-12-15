---
title: App-metadata
linktitle: Metadata
description: API-et i appen for å hente metadata om appen.
toc: true
tags: [api]
weight: 30
---

## Oversikt

Endepunktene på denne siden gir tilgang til metadata om selve appen og om datatypene som er tillatt i en instans av appen. Andre endepunkter gir tilgang til tekstressurser.

## Hente app-metadata

Endepunktet laster ned en kopi av dokumentet med [metadataene til appen](/nb/api/models/app-metadata/).

```http
GET {basePath}/api/v1/applicationmetadata
```

## Hente tekstene til appen

Endepunktet henter tekstressursene til appen for en bestemt språkkode. Finnes ikke språket du ber om, får du norsk bokmål (nb).
Stielementet **languageCode** i URL-en skal følge [ISO 639-1-standarden](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

```http
GET {basePath}/api/v1/texts/{languageCode}
```

Tekstene ligger mellomlagret i Platform Storage i 60 minutter før de blir hentet fra databasen på nytt.

## Hente JSON-skjemaet til en modell

Endepunktet laster ned JSON-skjemaet for en bestemt modell. Parameteren **id** må være navnet på et JSON-skjema i appen. Navnet er som regel generert ut fra verdier i den opprinnelige XSD-en som ble lastet opp til appen, for eksempel *Kursdomene_BliTjenesteeier_M_2020-05-25_5703_34553_SERES*.

```http
GET {basePath}/api/jsonschema/{id}
```

