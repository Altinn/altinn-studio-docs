---
title: Validering
description: API-endepunktene for å validere instanser og dataelementer.
toc: true
tags: [api]
weight: 200
---

## Oversikt

Flere endepunkter kan starte en validering og gi tilbakemelding om tilstanden til en instans og dataene i den.
Noen av dem validerer data som allerede er lastet opp og lagret i Altinn, mens andre validerer data du sender inn.

## Validere en lagret instans {#validate-stored-instance}

Handlingen validerer en hel instans, med alle dataelementene som allerede er lastet opp og lagret i Altinn.
Valideringen tar utgangspunkt i den gjeldende oppgaven i prosessen. Den sjekker at alle de obligatoriske dataelementene, slik metadataene til appen definerer dem,
er lastet opp og gyldige.
Finner valideringen ingen feil eller mangler, oppdaterer handlingen instansen med informasjon om at den er gyldig.
Svaret er da en tom liste. Finner valideringen feil, inneholder svaret en liste over dem.
Når appen validerer en hel instans, validerer den dataene slik avsnittet under beskriver.

```http
GET https://{org}.apps.at21.altinn.cloud/{org}/{app}/instances/{instanceOwnerPartyId}/{instanceId}/validate
```

Eksempel på svar:

```json
[
    {
        "severity": "Error",
        "scope": "INSTANCE",
        "targetId": null,
        "field": null,
        "code": "TooManyDataElementsOfType",
        "description": "TooManyDataElementsOfType"
    }
]
```

## Validere lagrede data

Handlingen validerer et bestemt dataelement som allerede er lastet opp og lagret i Altinn.
Logikken sjekker blant annet at dataelementet har riktig Content-Type og ikke er for stort. Dataelementer
som er knyttet til en modell, blir validert mot modellen (Schema).

Valideringen sjekker også at dataelementet er påkrevd i den gjeldende oppgaven i prosessen.
Validerer du dataene i en annen oppgave enn den de er ment for, gir validatoren en advarsel.

```http
GET https://{org}.apps.at21.altinn.cloud/{org}/{app}/instances/{instanceOwnerPartyId}/{instanceId}/data/{dataid}/validate
```

Eksempel på svar:

```json
[
    {
        "severity": "Error",
        "scope": "default",
        "targetId": null,
        "field": null,
        "code": "MissingContentType",
        "description": "MissingContentType"
    }
]
```

### Validere data

Appen har en metode som validerer data mot datamodellen uten å opprette en instans. Du må sende dataene som form-data.
Metoden tar en datafil av en datatype, validerer filen og returnerer en valideringsrapport.

![Flytdiagram for datavalidering](./data-validate.png "Validere data")

```http
PUT {basePath}/api/v1/validate?dataType=modelA
```
