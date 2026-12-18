---
title: Forhåndsutfylle data med HTTP POST
linktitle: HTTP POST
description: Slik sender du med forhåndsutfylte data når du starter en instans med en HTTP POST-forespørsel.
tags: [Reviewed]
---

Du kan sende med data når et annet system, for eksempel et fagsystem, starter en instans av appen. Det finnes to måter å gjøre det på:

- Send hele skjemaet når du har mye data, eller vil legge ved filer.
- Send enkeltfelt når du bare skal fylle ut noen få felt.

I begge eksemplene starter du en instans for aktøren med `partyId` 12345. Du kan også oppgi `personNumber` eller `organisationNumber` i `instanceOwner` i stedet.

## Sende hele skjemaet

Send dataene som en egen del i en `multipart/form-data`-forespørsel:

- Delen som heter `instance`, sier hvem instansen er for.
- Delen med dataene har samme navn som datatypen, altså `id` i `applicationmetadata.json`. Her heter datatypen `appModel`.
- Innholdet må følge datamodellen i appen, og rotelementet i XML-en må ha samme navn som i modellen.
- Innholdstypen må stå i `allowedContentTypes` for datatypen. I nye apper er det `application/xml`.

```http {hl_lines=[17]}
POST https://{org}.apps.tt02.altinn.no/{org}/{app}/instances
Authorization: Bearer {token}
Content-Type: multipart/form-data; boundary="abcdefg"

--abcdefg
Content-Type: application/json; charset=utf-8
Content-Disposition: form-data; name="instance"

{
  "instanceOwner": {
    "partyId": "12345"
  }
}

--abcdefg
Content-Type: application/xml
Content-Disposition: form-data; name="appModel"

<?xml version="1.0" encoding="utf-8"?>
<appModel>
  <Person>
    <Navn>Ola Nordmann</Navn>
  </Person>
</appModel>

--abcdefg--
```

## Sende enkeltfelt

Send en JSON-forespørsel til `/instances/create`, og legg verdiene i `prefill`. Nøkkelen er stien til feltet i datamodellen, og verdien er alltid en tekststreng:

```http
POST https://{org}.apps.tt02.altinn.no/{org}/{app}/instances/create
Authorization: Bearer {token}
Content-Type: application/json

{
  "instanceOwner": {
    "partyId": "12345"
  },
  "prefill": {
    "Person.Navn": "Ola Nordmann"
  }
}
```

Appen hopper over felt som ikke finnes i datamodellen, uten å gi en feilmelding. Kontroller derfor at stiene er riktige.

Du kan ikke fylle ut felt i lister på denne måten, for eksempel `Items[0].Name`. Send i stedet hele skjemaet, eller bruk [egendefinert kode]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom" >}}).

## Bruke HTTP POST sammen med annen forhåndsutfylling

Appen legger først inn dataene du sender. Deretter kjører den forhåndsutfyllingen fra `prefill.json` og til slutt den egendefinerte koden din. Dataene du har sendt, blir stående hvis `allowOverwrite` ikke er `true` i `prefill.json`, og koden din ikke endrer dem. Har appen flere `prefill.json`-filer, bør du sette `allowOverwrite` i alle. Se [referansen for prefill.json]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/reference/config" >}}).

Les mer om [å opprette instanser med app-API-et](/nb/api/apps/instances/#create-instance).
