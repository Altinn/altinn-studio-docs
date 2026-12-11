---
title: Instance
description: En instans er en metadatabeholder som holder oversikt over statusen og fremdriften i én samhandling mellom en bruker og tjenesteeieren.
toc: true
tags: [api]
weight: 40
---

## Instance

Instance er hovedmodellen for en instans. En instans er som en konvolutt eller mappe der brukeren og tjenesteeieren samler og utveksler data. Med instansdokumentet kan Altinn og eksterne parter følge tilstanden til én bestemt datautveksling.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| id | En globalt unik ID for instansen. Verdien har to deler, skilt med `/`. Den første delen er den interne unike ID-en til instanseieren, og den andre delen er en generert UUID. |
| instanceOwner | Et sammensatt objekt som identifiserer eieren av instansen. Se [InstanceOwner](#instanceowner). |
| appId | ID-en til appen instansen hører til. Verdien har to deler, skilt med `/`. Den første delen er kortnavnet til tjenesteeieren, og den andre delen er navnet på appen. |
| org | Kortnavnet til tjenesteeieren. |
| selfLinks | Et sammensatt objekt med et sett navngitte URL-er. Se [ResourceLinks](#resourcelinks). |
| dueBefore | Tjenesteeieren kan bruke feltet til å sette en frist for når en bruker som kan representere instanseieren, må ha fullført og sendt inn instansen. |
| visibleAfter | Tjenesteeieren kan bruke feltet til å gjøre en instans synlig for brukerne fra et gitt tidspunkt. Da kan tjenesteeieren opprette instansen på forhånd og fylle den med data før brukerne får tilgang. |
| process | Et sammensatt objekt som holder oversikt over prosesstilstanden til instansen. Se [ProcessState](#processstate). |
| status | Et sammensatt objekt med flere opplysninger om tilstanden. Se [InstanceStatus](#instancestatus). |
| completeConfirmations | En liste over bekreftelser på at instansen er fullført. Se [CompleteConfirmation](#completeconfirmation). |
| data | En liste over dataelementer. Den omfatter alle skjemaer, vedlegg og andre datatyper instansen samler inn. Se [DataElement](/nb/api/models/data-element/). |
| presentationTexts | En ordbok med tekstverdier hentet fra skjemaer som er lagret på instansen. Hvilke verdier som blir hentet ut, følger av PresentationField-verdiene i metadataene til appen. Se også [PresentationField](/nb/api/models/app-metadata#presentationfield). |
| dataValues | En ordbok med dataverdier hentet fra skjemaer som er lagret på instansen. Hvilke verdier som blir hentet ut, følger av datafeltene som er satt opp i metadataene til appen. Se også [DataField](/nb/api/models/app-metadata#datafield). |
| created | Datoen og klokkeslettet instansen ble opprettet. |
| createdBy | En ID som viser hvem som opprettet instansen. |
| lastChanged | Datoen og klokkeslettet instansen sist ble endret. |
| lastChangedBy | En ID som viser hvem som sist endret instansen. |

## InstanceOwner

InstanceOwner er en enkel modell. Det eneste formålet er å holde en allment kjent identifikator for instanseieren.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| partyId | En verdi Altinn bruker internt til å identifisere en aktør entydig, enten det er en organisasjon, en person eller en selvidentifisert bruker. |
| personNumber | Er instanseieren en person, inneholder feltet fødselsnummeret fra Folkeregisteret. |
| organisationNumber | Er instanseieren en organisasjon, inneholder feltet organisasjonsnummeret fra Enhetsregisteret. |
| username | Er instanseieren en selvidentifisert bruker, inneholder feltet brukernavnet. |

## InstanceStatus

InstanceStatus inneholder sentrale statusopplysninger om en instans. Alle opplysningene finnes også i instanshendelsene, men dette er et lett tilgjengelig sammendrag av de siste hendelsene.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| archived | Datoen og klokkeslettet instansen ble arkivert. |
| softDeleted | Datoen og klokkeslettet en slettet instans ble flyttet til papirkurven. |
| hardDeleted | Datoen og klokkeslettet instansen ble umulig å gjenopprette gjennom API-ene. Noen dager senere sletter Altinn instansen og alle dataene fysisk fra lageret, og da er de borte for godt. |
| readStatus | Viser om en bruker noen gang har åpnet instansen. Innboksen bruker feltet internt til å vise om et element er lest. |
| substatus | Statusinformasjon i klartekst som innboksen viser. |

## CompleteConfirmation

CompleteConfirmation er en enkel type som viser hvem som har gitt Altinn beskjed om at de ikke trenger instansen lenger, og når de gjorde det. De har da hentet alle opplysningene de trengte fra instansen. Instansen kan bli slettet permanent hvis en bruker velger å slette den. Foreløpig kan bare én part gi en slik bekreftelse på en instans, og det er tjenesteeieren.

Les om hva du bruker bekreftelsen til, og hvordan du bekrefter mottak, under [Bekrefte at dataene er mottatt](/nb/altinn-studio/v9/receive-data/#bekrefte-mottak).

## DataValues

Dataverdier er verdier som er hentet fra dataene i instansen eller fra andre kilder. De blir lagret sammen med instansen, slik at de er lette å få tak i. Du kan for eksempel bruke dem til å rute instansen hos mottakeren.

Appen henter automatisk ut datafeltene du har satt opp i [metadataene til appen](/nb/api/models/app-metadata/#datafield). Du kan også legge til verdier selv med metoden UpdateDataValues i grensesnittet IInstance. Du kan kombinere datafelter fra oppsettet med verdier du legger til selv. I begge tilfeller er det UpdateDataValues som blir kalt. UpdateDataValues slår sammen den nye samlingen med det som er lagret fra før. Oppgir du den samme ID-en begge steder, overskriver den ene verdien den andre, og du har ingen garanti for hvilken som blir lagret.

Verdiene du sender til UpdateDataValues, kan komme fra en hvilken som helst kilde og trenger ikke være data som er lagret i appen. Du kan kalle metoden fra hvor som helst, men vi anbefaler at du ikke kaller den oftere enn nødvendig. Et godt sted er å overstyre metoden RunProcessTaskEnd fra AppBase. Da blir metoden kalt når en oppgave er fullført.


### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| stakeholderId | Kortnavnet til en tjenesteeier. |
| confirmedOn | Datoen og klokkeslettet tjenesteeieren bekreftet at de ikke trenger instansen i Altinn lenger. |

## ProcessState

ProcessState holder oversikt over prosessen til en bestemt instans.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| started | Datoen og klokkeslettet prosessen startet. |
| startEvent | Navnet på starthendelsen som satte i gang prosessen. |
| currentTask | Et sammensatt objekt som holder oversikt over det gjeldende steget i prosessen. Se [ProcessElementInfo](#processelementinfo). |
| ended | Datoen og klokkeslettet prosessen ble avsluttet. |
| endEvent | Navnet på slutthendelsen prosessen endte med. |

## ProcessElementInfo

ProcessElementInfo inneholder opplysninger om den gjeldende oppgaven i prosessen.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| flow | En stegteller som øker hver gang prosessen går videre. |
| started | Datoen og klokkeslettet instansen kom til det gjeldende steget. |
| elementId | Den unike ID-en til den gjeldende oppgaven i prosessen. |
| name | Navnet på oppgaven, i klartekst. |
| altinnTaskType | Typen oppgave. |
| validated | Datoen og klokkeslettet instansen ble validert, og en verdi som viser om det går an å fullføre oppgaven uten flere endringer og en ny validering. |


## ResourceLinks

ResourceLinks inneholder en samling URL-er du kan bruke til å hente en kopi av instansdokumentet gjennom ulike API-er. Formålet er å gjøre det lett å bytte mellom API-ene, særlig når du har hentet dokumentet fra spørre-API-et for instanser i Storage og trenger API-et i appen for å endre instansen.

### Egenskaper

| Navn | Beskrivelse |
| ---- | ----------- |
| apps | URL-en til endepunktet som gir en kopi av det gjeldende instansdokumentet gjennom API-et i appen. |
| platform | URL-en til endepunktet som gir en kopi av det gjeldende instansdokumentet gjennom Storage-API-et i plattformen. |


## Fullstendig eksempel {#complete-example}

Eksempelet er laget ved å opprette en instans i en app som kjører lokalt på en utviklermaskin med LocalTest. Prosessen står i det første steget, Task_1, og instansen har ett dataelement, som er hovedskjemaet i appen.

```json
{
    "id": "1337/bd9edd59-b18c-4726-aa9e-6b150eade814",
    "instanceOwner": {
        "partyId": "1337",
        "personNumber": "01039012345",
        "organisationNumber": null,
        "username": null
    },
    "appId": "ttd/bli-applikasjonseier",
    "org": "ttd",
    "selfLinks": {
        "apps": "https://local.altinn.cloud/ttd/bli-applikasjonseier/instances/1337/bd9edd59-b18c-4726-aa9e-6b150eade814",
        "platform": "https://local.altinn.cloud/storage/api/v1/instances/1337/bd9edd59-b18c-4726-aa9e-6b150eade814"
    },
    "dueBefore": null,
    "visibleAfter": null,
    "process": {
        "started": "2020-11-18T15:56:41.5662973Z",
        "startEvent": "StartEvent_1",
        "currentTask": {
            "flow": 2,
            "started": "2020-11-18T15:56:41.5664762Z",
            "elementId": "Task_1",
            "name": "Utfylling",
            "altinnTaskType": "data",
            "ended": null,
            "validated": {
                "timestamp": "2020-11-20T13:00:05.1800273+00:00",
                "canCompleteTask": true
            }
        },
        "ended": null,
        "endEvent": null
    },
    "status": null,
    "completeConfirmations": null,
    "data": [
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
    ],
    "created": "2020-11-18T15:56:42.1972942Z",
    "createdBy": "1337",
    "lastChanged": "2020-11-18T15:56:42.1972942Z",
    "lastChangedBy": "1337"
}
```
