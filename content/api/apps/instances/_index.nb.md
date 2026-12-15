---
title: Instanser
description: API-et i appen for å jobbe med instanser av appen.
toc: true
tags: [api]
weight: 50
---

## Oversikt

En [instans](/nb/api/models/instance/) er som en konvolutt eller mappe der brukeren og tjenesteeieren samler og utveksler data. Med instansdokumentet kan Altinn og eksterne parter følge tilstanden til én bestemt datautveksling. Hvor lenge en instans lever, og hvor mange ganger tjenesteeieren og brukeren utveksler data, varierer fra app til app. Avanserte apper har sin egen dokumentasjon.

**basePath**
```http
{org}/{appname}/instances
```

## Hente en instans

Endepunktet laster ned metadatadokumentet for en bestemt instans. API-et i appen har ikke noe endepunkt som lister instanser. Til det kan du bruke spørreendepunktet i Storage-API-et i plattformen.

Bruk dette endepunktet for aktive instanser når du kjenner party-ID-en til instanseieren og GUID-en til instansen. Eksterne systemer som jobber med en instans over flere økter, bør lagre disse verdiene (eller hele URL-en) hos seg selv. Da slipper de å spørre etter dem flere ganger.

```http
GET {basePath}/{instanceOwnerPartyId}/{instanceGuid}
```

## Hente aktive instanser

Endepunktet lister de aktive instansene til en instanseier.

Du kan bruke endepunktet til å avgjøre om du skal opprette en ny instans av en app, eller om det er bedre å fortsette på en instans som finnes fra før.
Svaret er en liste med forenklede instansobjekter. `lastChangedBy` inneholder navnet på den som sist endret instansen, ikke ID-en.

```json
[
	{
		"id": "1337/bffd2c17-9d93-49f4-b504-3d0ece2402c7",
		"lastChanged": "2021-09-23T10:19:43",
		"lastChangedBy": "Sophie Salt"
	},
    {
		"instanceId": "1337/agfd2c17-4d93-49f4-b504-3d0ece2402d8",
		"lastChanged": "2021-07-11T22:14:02",
		"lastChangedBy": "Sophie Salt"
	}
]
```

```http
GET {basePath}/{instanceOwnerPartyId}/active
```

## Opprette en instans {#create-instance}

Altinn gir alle som skal rapportere data, en unik ID. Vi kaller den *instanceOwner.partyId*.
Kjenner du ikke denne ID-en, oppgir du det offisielle identitetsnummeret, altså fødselsnummeret for personer eller organisasjonsnummeret for organisasjoner,
og i noen tilfeller brukernavnet. Legg det i innholdet i forespørselen som oppretter instansen.
Altinn slår opp identitetsnummeret og erstatter det med instanceOwner.partyId. Det offisielle identitetsnummeret blir lagret i metadataene til instansen.

Du kan sende med dataelementer når du oppretter instansen, eller laste dem opp senere.

Klienten angir instanseieren, og kan sette flere av metadatafeltene på instansen, ved å legge ved dette skjemaet:

```json
{
    "appId" : "org/app",
    "instanceOwner": {
        "personNumber": "12247918309",
        "organisationNumber": null
    },
    "dueBefore": "2019-06-01T12:00:00Z",
    "visibleAfter": "2019-05-20T00:00:00Z"
}
```

### Om datoer

Alle datoer må være i tidssonen **UTC (Zulu)** og følge ISO 8601.

Altinn lagrer datoene du oppgir, som UTC-tid. Oppgi en tidssoneforskyvning hvis du vil uttrykke datoen i lokal tid.
Da bruker Altinn forskyvningen til å regne datoen om til UTC-tid.
Et eksempel med frist satt i `dueBefore`:

| Frist du oppgir | Frist som blir lagret | Frist i norsk lokal tid |
|-----------------|-----------------------|-------------------------|
| `2026-06-01T23:59:59Z`| `2026-06-01T23:59:59Z` | `2026-06-02T01:59:59` |
| `2026-06-01T21:59:59Z`| `2026-06-01T21:59:59Z` | `2026-06-01T23:59:59` |
| `2026-06-01T23:59:59+02:00`| `2026-06-01T21:59:59Z` | `2026-06-01T23:59:59` |


Vær oppmerksom på sommertid, som kan endre tidssoneforskyvningen.

### Vedlegg

Du kan legge ved dataelementer (filer) i den første forespørselen som *multipart/form-data* eller som *vedlegg*.
Navnene på delene må svare til datatypene som er definert i metadataene til appen.

```http
POST {basePath}
```

![Flytdiagram som viser hvordan en instans blir opprettet for en instanseier](./instantiate-for-an-instance-owner.png "Opprette en instans for en instanseier")

En multipart/form-data-forespørsel skal inneholde JSON-dokumentet for instansen og filene til dataelementene.
Den første delen skal hete *instance* og inneholde JSON-malen du oppretter instansen fra.

De neste delene må ha navn som svarer til datatypene som er definert i metadataene til appen.
De kan ha et filnavn. I eksempelet under svarer navnene *model1* og *certificate* til datatyper som er definert i metadataene til appen.
Trenger du flere dataelementer, må de være definert i metadataene til appen.

```http {linenos=false,hl_lines=[5,10,15]}
Content-Type: multipart/form-data; boundary="abcdefg"

--abcdefg
Content-Type: application/json; charset=utf-8
Content-Disposition: form-data; name="instance"
{ ... }

--abcdefg
Content-Type: application/xml
Content-Disposition: form-data; name="model1"
<xml> ... </xml>

--abcdefg
Content-Type: application/pdf
Content-Disposition: form-data; name="certificate"; filename=certificate.pdf
%PDF-1.4
%Óëéá
1 0 obj
...

--abcdefg--
```

Kallet returnerer metadatadokumentet for instansen som ble opprettet.

## Forenklet instansiering

Trenger du ikke multipart, kan du bruke et nyere og enklere API.
Med det kan du både forhåndsutfylle med nøkkel og verdi, og kopiere data fra en arkivert instans.

Endepunktet er

```http
POST {basePath}/create
```

De to funksjonene krever ulikt innhold i forespørselen. Eksemplene under viser begge.

### Opprette en instans med forhåndsutfylling

`prefill` er en `Dictionary<string,string>`. Har du nestede modeller, må du derfor bruke den samme nøkkelen som i `dataModelBindings`.

```json
{
    
    "instanceOwner": {
        "personNumber": "12247918309",
        "organisationNumber": null
    },
    "prefill": {
        "navnGarantist" : "Ole Hansen",
	"addresse.gatenavn": "Gateveien",
	"addresse.husnummer": "4"
     },
    "dueBefore": "2019-06-01T12:00:00Z",
    "visibleAfter": "2019-05-20T00:00:00Z"
}
```

### Opprette en instans fra en arkivert instans

```json
{
    
    "instanceOwner": {
        "partyId":"50002108",
        "personNumber": null,
        "organisationNumber": null
    },
    "sourceInstanceId": "50002108/049622b8-ea06-40f6-9f1b-26ceb7566232"
}
```

## Oppdatere substatus

[Substatusen](/nb/altinn-studio/v8/reference/api/instance/#substatus) til instansen gir sluttbrukeren flere detaljer
om tilstanden til instansen. Foreløpig er det bare tjenesteeieren som kan oppdatere substatusen til en instans.
Send den nye substatusen som JSON i innholdet i forespørselen.

```http
PUT {basePath}/{instanceOwnerPartyId}/{instanceGuid}/substatus
```

**Innhold i forespørselen**
```json
{
    "label": "some.label",
    "description": "Beskrivelse i klarteskst"
}
```
Verdiene kan være navn på tekstressurser i språkfilene eller vanlig tekst.

## Bekrefte at instansen er fullført {#complete-instance}

Tjenesteeieren bruker endepunktet til å merke en instans som fullført. Teknisk betyr det bare at tjenesteeieren ikke trenger instansen lenger.

Altinn sletter en instans og alle dataene permanent når både tjenesteeieren og en bruker med de nødvendige rettighetene har markert på instansen at de ikke trenger den lenger.

```http
POST {basePath}/{instanceOwnerPartyId}/{instanceGuid}/complete
```

Selv om dette er en POST-forespørsel, bruker ikke endepunktet innholdet i forespørselen til noe.

Les om hva du bruker bekreftelsen til, og hvordan du bekrefter mottak, under [Bekrefte at dataene er mottatt](/nb/altinn-studio/v9/receive-data/#bekrefte-mottak).


## Slette en instans

Endepunktet merker en instans som slettet. Både tjenesteeieren og brukeren kan slette en instans på denne måten. Med den valgfrie parameteren **hard** angir du hvilken type sletting du ønsker. Setter du parameteren til false, eller utelater den, flytter Altinn instansen til papirkurven. Setter du den til true, kan ingen gjenopprette instansen.

Instanser som var aktive, kan bli permanent slettet av Altinn i løpet av noen dager. Arkiverte instanser blir permanent slettet når både tjenesteeieren og en bruker med de nødvendige rettighetene har markert på instansen at de ikke trenger den lenger.

```http
DELETE {basePath}/{instanceOwnerPartyId}/{instanceGuid}?hard=true
```

Endepunktet bruker ikke innholdet i forespørselen til noe.

API-et i appen har ikke noe endepunkt som gjenoppretter instanser fra papirkurven.

