---
title: Sendebetingelse
description: "Altinn Varslinger tilbyr en funksjon kalt Sendebetingelse,
som lar deg opprette varslingsordrer som kun sendes til mottakere når en spesifisert betingelse er oppfylt."
linktitle: Sendebetingelse
tags: [varslinger, sendebetingelser]
weight: 30
---

## Introduksjon

Funksjonen Sendebetingelse lar deg opprette en varslingsordre som kun vil bli sendt til mottaker(e)
hvis en spesifisert betingelse er oppfylt. Du kan velge å sende varselet umiddelbart eller planlegge det for en fremtidig dato.

### Eksempel på bruk

Et vanlig bruksområde er å sette påminnelser, der et varsel kun sendes
hvis en bruker ikke har fullført en bestemt handling. Med sendebetingelsen kan
både det opprinnelige varselet som ber om handlingen og påminnelsesvarselet bestilles samtidig med forskjellige sendingsdatoer.

### Betingelsesevaluering

En sendebetingelse blir evaluert som enten **sant** eller **usant**, og den anses som **sant** når betingelsen for å sende varselet er oppfylt.

Betingelsen evalueres separat for hvert varsel, på det tidspunktet varselet skal sendes.
Det betyr at betingelsesendepunktet kalles når varselet plukkes opp for utsending, ikke når ordren registreres eller behandles.
For varsler med sendetidspolicyen `Daytime` skjer dette når sendevinduet er åpent.
En ordre med flere mottakere kan derfor gi flere kall til betingelsesendepunktet, og resultatet kan variere mellom varslene i samme ordre.

- Hvis betingelsen er **sann**, sendes varselet.
- Hvis betingelsen er **usann**, sendes ikke varselet, og det får den endelige statusen `Email_SendConditionNotMet` eller `SMS_SendConditionNotMet`.
  Se [Statusverdier]({{< relref "/notifications/reference/notification-status" >}}).
- Hvis betingelsen ikke kunne evalueres, forsøkes varselet på nytt én gang. Se [Ubesluttet betingelsessjekk](#ubesluttet-betingelsessjekk).

## Betingelsesendepunkt

Sendebetingelsen blir sjekket av applikasjonen gjennom betingelsesendepunktet
spesifisert i varslingsordren. Nedenfor er et eksempel på en forespørsel om varslingsordre med betingelsesendepunktet:

```json {linenos=false,hl_lines="11"}
{
  "subject": "Påminnelse om å fullføre oppgave",
  "sendersReference": "application:qwerty",
  "requestedSendTime": "2024-07-24T12:00:00Z",
  "body": "Påminnelse om å fullføre søknaden innen 31.07. Vennlig hilsen, tjenesteeier",
  "recipients": [
    {
      "emailAddress": "recipient@domain.com"
    }
  ],
  "conditionEndpoint": "https://serviceowner.com/application/qwerty/reminderRequired"
}
```

### Forespørsel

API-klienten i Altinn Varslinger vil sende en GET-forespørsel til det oppgitte endepunktet med et bærertoken.
Tokenet vil være et Maskinporten-token som inkluderer Digitaliseringsdirektoratets organisasjonsnummer som en del av
forbruker-claimet, sammen med scopet `altinn:system/notifications.condition.check`.

- **Metode:** GET
- **Headers:**
  - `Authorization: Bearer <maskinporten_token>`
  - `Content-Type: application/json`
- **URL-parametre:** Ingen

#### Eksempel på forespørsel

```http
GET /application/qwerty/reminderRequired HTTP/1.1
Host: serviceowner.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI...
Content-Type: application/json
```

#### Eksempel på dekodet token

Her er et eksempel som viser noen av kravene i et dekodet Maskinporten-token fra Altinn Varslinger:

```json
{
  "scope": "altinn:system/notifications.condition.check",
  "iss": "https://maskinporten.no/",  
  "consumer": {
    "authority": "iso6523-actorid-upis",
    "ID": "0192:991825827"
  }
}
```
- scope: Spesifiserer scopet til tokenet. Dette vil alltid være `altinn:system/notifications.condition.check`
- iss: Spesifiserer utstederen av tokenet.
  - Produksjon: _https://maskinporten.no/_ 
  - Test: _https://test.maskinporten.no/_ 
- consumer: Spesifiserer forbrukerinformasjonen. ID vil alltid være `0192:991825827`, som representerer Digdir.


### Respons

Etter å ha evaluert betingelsen spesifisert i forespørselen,
skal endepunktet svare med et JSON-objekt som indikerer om varselet skal sendes.
Responskoden må være 200 OK, uavhengig av om betingelsen er oppfylt.

Enhver annen statuskode, eller manglende svar fra endepunktet, betyr at betingelsessjekken er ubesluttet.
Se [Ubesluttet betingelsessjekk](#ubesluttet-betingelsessjekk).

#### Eksempel på respons

```json
{
  "sendNotification": true
}
```

- sendNotification: En boolsk verdi (true eller false) som indikerer om varselet skal sendes (true) eller ikke (false).

### Ubesluttet betingelsessjekk

En betingelsessjekk er ubesluttet når endepunktet ikke svarer med `200 OK` og en gyldig respons, for eksempel fordi det er utilgjengelig eller returnerer en feil.
Altinn Varslinger håndterer da varselet slik:

1. Varselet sendes ikke, og statusen endres til `Email_Sending` eller `SMS_Sending` mens det venter på et nytt forsøk.
2. Etter omtrent 90 sekunder kalles betingelsesendepunktet på nytt for samme varsel. Varselet forsøkes bare på nytt hvis det ikke har utløpt.
3. Hvis det andre forsøket også feiler, regnes betingelsen som **oppfylt**, og varselet sendes.
   Et betingelsesendepunkt som er nede holder derfor ikke varsler tilbake, men det kan føre til at varsler sendes selv om betingelsen ville stoppet dem.

Varselet forsøkes på nytt én gang. Sørg for at betingelsesendepunktet er tilgjengelig og svarer med `200 OK` når betingelsen sjekkes.

