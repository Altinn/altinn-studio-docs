---
title: DataElement
description: Et DataElement er en metadatabeholder som holder oversikt over statusen til selve datablobben.
toc: true
tags: [api]
weight: 60
---


## DataElement

DataElement er hovedmodellen for metadata om et bestemt dataelement. Et dataelement kan være alle slags data som hører til en instans.
De to vanligste typene er selve skjemadataene og vedlegg.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| id | En globalt unik ID for dataelementet. |
| instanceGuid | Den globalt unike ID-en til instansen dataelementet hører til. |
| dataType | Navnet på datatypen som beskriver kravene til dataelementet. |
| filename | Navnet på datablobben når den er en fil. |
| contentType | MIME-typen til innholdet i blobben. |
| blobStoragePath | Det fysiske stedet dataene er lagret i lagringskontoen til tjenesteeieren. |
| selfLinks | Et sammensatt objekt med et sett navngitte lenker du kan bruke til å hente en kopi av dataelementet. |
| size | Antallet byte i blobben. |
| locked | Viser om blobben er skrivebeskyttet. |
| refs | En liste med UUID-verdier. Du kan bruke den til å koble sammen dataelementer som hører sammen. |
| isRead | En boolsk verdi som viser om en bruker har lest dataelementet. |
| created | Datoen og klokkeslettet dataelementet ble opprettet. |
| createdBy | En ID som viser hvem som opprettet dataelementet. |
| lastChanged | Datoen og klokkeslettet dataelementet sist ble endret. |
| lastChangedBy | En ID som viser hvem som sist endret dataelementet. |

## Fullstendig eksempel {#complete-example}

Dette dataelementet er hentet fra [eksempelet på en instans](/nb/api/models/instance/#complete-example).

```json
{
    "id": "8a8a01ae-9533-4aa9-b914-8ab0fae6ea0d",
    "instanceGuid": "bd9edd59-b18c-4726-aa9e-6b150eade814",
    "dataType": "Kursdomene_BliTjenesteeier_M_2020-05-25_5703_34553_SERES",
    "filename": null,
    "contentType": "application/xml",
    "blobStoragePath": "ttd/bli-applikasjonseier/bd9edd59-b18c-4726-aa9e-6b150eade814/data/8a8a01ae-9533-4aa9-b914-8ab0fae6ea0d",
    "selfLinks": {
        "apps": "https://local.altinn.cloud/ttd/bli-applikasjonseier/instances/1337/bd9edd59-b18c-4726-aa9e-6b150eade814/data/8a8a01ae-9533-4aa9-b914-8ab0fae6ea0d",
        "platform": "https://local.altinn.cloud/storage/api/v1/instances/1337/bd9edd59-b18c-4726-aa9e-6b150eade814/data/8a8a01ae-9533-4aa9-b914-8ab0fae6ea0d"
    },
    "size": 401,
    "locked": false,
    "refs": [],
    "created": "2020-11-18T15:56:43.1089008Z",
    "createdBy": null,
    "lastChanged": "2020-11-18T15:56:43.1089008Z",
    "lastChangedBy": null
}
```
