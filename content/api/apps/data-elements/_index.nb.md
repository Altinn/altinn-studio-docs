---
title: Dataelementer
description: API-et for å jobbe med dataelementene som hører til en instans av appen.
toc: true
tags: [api]
weight: 100
---

## Oversikt

Et dataelement består av to deler: metadatadokumentet og selve datablobben. Dette API-et jobber først og fremst med blobben, og holder samtidig metadatadokumentet oppdatert.

**basePath**
```http
{org}/{appname}/instances/{instanceOwnerPartyId}/{instanceGuid}/data
```

## Hente data

Endepunktet laster ned datablobben.

```http
GET basePath/{dataGuid}
Accept: application/{xml/json}
```

Svaret avhenger av typen blob. Foreløpig finnes det to hovedtyper: skjemadata som bygger på en modell, og vedlegg. Altinn tar bare hensyn til Accept-headeren når dataelementet du ber om, er knyttet til en datamodell. Da bestemmer headeren hvilket format Altinn serialiserer dataene til.

### Svar med skjemadata

Svaret er datamodellen serialisert som JSON eller XML, avhengig av **Accept**-headeren i forespørselen. Verdien **application/xml** gir et XML-dokument, og verdien **application/json** gir et JSON-dokument.

### Svar med vedlegg

Svaret er en filstrøm. Content-Type er den samme som da filen ble lastet opp. Det samme gjelder filnavnet.

```http
Content-Disposition: attachment; filename=cute_cat.png; filename*=UTF-8''cute_cat.png
Content-Length: 16994
Content-Type: image/png
```

## Laste opp data

Endepunktet laster opp et nytt dataelement til en bestemt instans.

```http
POST basePath?dataType={data type name}
```

Parameteren **dataType** er obligatorisk og skal vise til en av [datatypene som er definert for appen](/nb/api/models/app-metadata/#datatype). Datatyper med egenskapen **appLogic** er knyttet til et skjema og har regler for validering og beregning. Datatyper uten **appLogic** blir behandlet som vedlegg og strømmet rett til lagring.

Altinn behandler Content-Type i forespørselen litt ulikt i de to tilfellene:

1. Laster du opp skjemadata, bruker Altinn Content-Type til å deserialisere forespørselen til et sterkt typet objekt. Forespørselen må være enten **application/json** eller **application/xml**. Ingen andre Content-Type-verdier er støttet. Altinn kontrollerer **ikke** Content-Type mot de tillatte verdiene på datatypen.
2. Laster du opp et vedlegg, avhenger kontrollen av Content-Type av reglene på datatypen.
    1. Har datatypen ingen krav til Content-Type, kontrollerer ikke Altinn verdien, og forespørselen kan ha en hvilken som helst Content-Type.
    2. Har datatypen krav til Content-Type, gjør Altinn flere kontroller.
        1. Content-Type i forespørselen må enten være **application/octet-stream** eller stemme med MIME-typen til filen du laster opp. Altinn [oversetter filendelsen til en MIME-type](https://github.com/Altinn/altinn-studio/blob/master/src/Altinn.Apps/AppTemplates/AspNet/Altinn.App.PlatformServices/Helpers/MimeTypeMap.cs) før sammenligningen med Content-Type. For eksempel gir .xml *text/xml* og ikke *application/xml*.
        2. Tillater datatypen Content-Type **application/octet-stream**, gjør ikke Altinn flere kontroller.
        3. Hvis ikke må MIME-typen Altinn fant, stemme med en av de tillatte Content-Type-verdiene på datatypen.

### Laste opp skjemadata som application/json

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

### Laste opp skjemadata som application/xml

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

### Laste opp et vedlegg

Et eksempel på en forespørsel som laster opp en PDF-fil.

```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="receipt.pdf"; filename*=UTF-8''receipt.pdf
Content-Length: 16994

%PDF-1.4
%Óëéá
1 0 obj
...
```

### Eksempel på svar

Endepunktet returnerer metadatadokumentet for dataelementet som ble opprettet.

```json
{
    "id": "692ee7df-82a9-4bba-b2f2-c8c4dac69aff",
    "instanceGuid": "762011d1-d341-4c0a-8641-d8a104e83d30",
    "dataType": "default",
    "contentType": "application/xml",
    "blobStoragePath": "org/app/762011d1-d341-4c0a-8641-d8a104e83d30/data/692ee7df-82a9-4bba-b2f2-c8c4dac69aff",
    "selfLinks": {
        "apps": "{basePath}/api/v1/instances/347829/762011d1-d341-4c0a-8641-d8a104e83d30/data/692ee7df-82a9-4bba-b2f2-c8c4dac69aff",
        "platform": "{storagePath}/instances/347829/762011d1-d341-4c0a-8641-d8a104e83d30/data/692ee7df-82a9-4bba-b2f2-c8c4dac69aff"
    },
    "filename": "default.xml",
    "created": "2019-03-06T15:00:23Z",
    "createdBy": "org23",
    "lastChanged": "2019-03-07T15:00:23Z",
    "lastChangedBy": "org23",
    "size": 20001,
    "locked": false
}
```

## Erstatte data

Endepunktet erstatter innholdet i et dataelement som finnes fra før, med nye data. De nye dataene må ha samme datatype som dataelementet de erstatter.

```http
PUT basePath/{dataGuid}
```

Endepunktet virker akkurat som endepunktet for å laste opp et nytt dataelement.

## Slette data

Endepunktet sletter et dataelement som finnes fra før. Foreløpig kan du ikke slette dataene til et skjema på denne måten.

```http
DELETE basePath/{dataGuid}
```

{{<children />}}
