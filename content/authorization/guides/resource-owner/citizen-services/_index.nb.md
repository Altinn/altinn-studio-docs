---
title: Fullmakter og vergemål i tjenester for privatpersoner
linktitle: Tjenester for privatpersoner
description: Slik lager du en tjeneste for privatpersoner der brukeren kan handle på vegne av andre, og slik bruker du tjenesteeier-API-ene til å gi, be om og sjekke fullmakter
toc: true
hidden: true
---

Denne veiledningen er for deg som er tjenesteeier og lager en tjeneste for privatpersoner. Den forklarer hvordan en innlogget privatperson kan bruke tjenesten din på vegne av en annen person, enten som verge eller med en fullmakt. Veiledningen viser hvordan du

- setter opp tjenesten i ressursregisteret
- kobler deg til Altinn med Maskinporten
- gir og ber om fullmakt på vegne av brukeren med tjenesteeier-API-et
- lar en saksbehandler gi digital tilgang på grunnlag av en fullmakt på papir
- lar brukeren velge hvem de skal representere, og sjekker at brukeren har tilgang

Vi forutsetter at du allerede har innlogging med ID-porten i tjenesten din. Alle eksemplene bruker testmiljøet TT02 (`platform.tt02.altinn.no`). I produksjon bruker du `platform.altinn.no`.

## Generell informasjon

En privatperson kan bruke tjenesten for seg selv, med en fullmakt eller som verge. Tjenesten din bestemmer i tilgangsreglene (policyen) hvilke av disse som gir tilgang.

### Privatperson (egen tilgang)

Alle personer i Folkeregisteret har rollen **privatperson**, med rollekoden `priv`. Rollen gir personen tilgang til sine egne tjenester. Du kan ikke delegere rollen, og Altinn henter den automatisk fra Folkeregisteret. Hvis tjenesten din skal være tilgjengelig for privatpersonen selv, må tilgangsreglene gi tilgang til rollen `priv`.

Les mer om [privatpersonrollen og tilgangspakkene som følger med]({{< relref "/authorization/what-do-you-get/accesspackages/citizens/privatperson" >}}).

### Tilgangspakker for privatpersoner (fullmakt)

En tilgangspakke er en samling tjenester innen et område, for eksempel «Skatt, avgift, bank og forsikring». En privatperson kan gi en annen person fullmakt ved å delegere en tilgangspakke i Altinn. Den som får pakken, får tilgang til alle tjenestene som er knyttet til pakken.

Tilgangspakkene for privatpersoner har URN-er som begynner med `urn:altinn:accesspackage:innbygger-`. Se [oversikten over tilgangspakker for privatpersoner]({{< relref "/authorization/what-do-you-get/accesspackages/citizens" >}}).

Du kan også la privatpersonen gi fullmakt til én enkelt tjeneste (enkelttjeneste) i stedet for en hel pakke.

Fullmakten kan gis av privatpersonen selv i Altinn, eller av tjenesten din med [tjenesteeier-API-et](#gi-og-be-om-fullmakt-med-tjenesteeier-api-et).

### Fullmakt på papir (saksbehandler)

Mange tjenesteeiere tar i dag imot fullmakter på papir, for eksempel fremtidsfullmakter. En saksbehandler hos dere kan vurdere en slik fullmakt og så gi representanten digital tilgang, uten at personen som gir fullmakten, må gjøre noe i Altinn. Se [Gi tilgang på grunnlag av en fullmakt på papir](#gi-tilgang-på-grunnlag-av-en-fullmakt-på-papir).

### Vergemål

Statsforvalteren vedtar vergemål og oppdaterer Folkeregisteret med dem. Sivilrettsforvaltningen forvalter vergefullmaktene, det vil si hva en verge kan gjøre for personen som har verge (vergehaveren). Altinn henter vergemålene fra Folkeregisteret og gjør dem om til tilgangspakker med URN-er som begynner med `urn:altinn:accesspackage:vergemal-`, for eksempel `urn:altinn:accesspackage:vergemal-husbanken-bostotte`.

Verken vergehaveren, vergen eller tjenesteeieren kan gi eller trekke tilbake vergemålsfullmakter i Altinn. Det gjør bare Statsforvalteren. Tjenesten din må derfor bare knytte seg til de riktige vergemålspakkene, og så får vergene tilgang automatisk.

Les mer om [hvordan vergemål fungerer i Altinn]({{< relref "/authorization/what-do-you-get/guardianship" >}}), og se [listen over alle vergemålspakker]({{< relref "/authorization/what-do-you-get/accesspackages/citizens/verger" >}}).

## Opprette tjenesten i ressursregisteret

Før Altinn kan gi tilgang til tjenesten din, må du registrere den som en ressurs i ressursregisteret og lage tilgangsregler for den. Den generelle fremgangsmåten står i [Opprette ressurs i Ressursadministrasjon]({{< relref "/authorization/guides/resource-owner/create-resource-resource-admin" >}}). Her beskriver vi det som gjelder spesielt når tjenesten er for privatpersoner.

### Gjøre ressursen delegerbar

Ressursen må være delegerbar (`delegable: true`) hvis noen skal kunne gi eller be om fullmakt til akkurat denne tjenesten (enkelttjeneste), enten brukeren gjør det i Altinn, eller du gjør det med tjenesteeier-API-et.

Tilgang som rollen `priv`, tilgangspakker for privatpersoner og vergemålspakker gir, avhenger ikke av at ressursen er delegerbar.

### Gi tilgang til rollen privatperson

Under **Emne** i policyeditoren velger du rollen **Privatperson**. I policyfilen ser regelen slik ut:

```xml
<xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
  <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">priv</xacml:AttributeValue>
  <xacml:AttributeDesignator AttributeId="urn:altinn:rolecode"
    Category="urn:oasis:names:tc:xacml:1.0:subject-category:access-subject"
    DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
</xacml:Match>
```

### Gi tilgang til tilgangspakker for privatpersoner

Under **Emne** velger du tilgangspakken eller -pakkene som passer til tjenesten din, for eksempel **Støtte og tilskudd**. I policyfilen bruker du `AttributeId="urn:altinn:accesspackage"` med pakkens URN som verdi.

### Gi tilgang til vergemålspakker

Under **Emne** velger du vergemålspakkene som gjelder tjenesten din. Hvis tjenesten for eksempel gjelder bostøtte fra Husbanken, velger du **Husbanken – bostøtte** (`vergemal-husbanken-bostotte`).

Tenk på hvilke handlinger vergen skal få. Ofte skal vergen kunne både lese (`read`) og sende inn (`write`) på vegne av vergehaveren.

## Koble til Altinn med Maskinporten

Alle API-ene i denne veiledningen krever et Maskinporten-token som tjenesten din henter på egne vegne. Slik setter du opp tilgangen:

1. Lag en Maskinporten-klient i Samarbeidsportalen. Følg veiledningen [Opprette Maskinporten-klient]({{< relref "/authorization/getting-started/maskinportenclient" >}}).
2. Be om tilgang til scopene i tabellen nedenfor. Du bestiller scopene ved å sende en e-post til servicedesk@altinn.no.
3. Legg scopene til på Maskinporten-klienten.

Når du ber Maskinporten om et token, signerer du en JWT med den private nøkkelen til klienten. Husk å ta med `kid` (nøkkel-ID) i JWT-headeren, ellers avviser Maskinporten forespørselen. Du kan be om flere scopes i samme token. Ta vare på tokenet og gjenbruk det til det nesten er utløpt.

### Scopes

| Scope                                                     | Gir tilgang til                                                        |
| --------------------------------------------------------- | ---------------------------------------------------------------------- |
| `altinn:accessmanagement/authorizedparties.resourceowner` | Hente hvem en bruker kan representere (aktørvalg)                      |
| `altinn:authorization/authorize`                          | Sjekke om en bruker har tilgang (autorisasjonsoppslag, PDP)            |
| `altinn:serviceowner/delegations:accesspackage.write`     | Gi og trekke tilbake fullmakt til en tilgangspakke                     |
| `altinn:serviceowner/delegations:resource.write`          | Gi og trekke tilbake fullmakt til en enkelttjeneste, og hente rettighetene til tjenesten |
| `altinn:serviceowner/delegationrequests.write`            | Be om fullmakt og trekke tilbake en forespørsel                        |
| `altinn:serviceowner/delegationrequests.read`             | Hente status for en forespørsel                                        |

Du trenger bare scopene for det tjenesten din skal gjøre. Skal den bare vise aktørvalg og sjekke tilgang, holder det med de to første.

### Når du må veksle tokenet

Tjenesteeier-API-et og API-et for autoriserte parter godtar Maskinporten-tokenet direkte. Autorisasjonsoppslaget (PDP) godtar derimot bare et Altinn-token. Før du kaller PDP, veksler du Maskinporten-tokenet:

```http
GET https://platform.tt02.altinn.no/authentication/api/v1/exchange/maskinporten
Authorization: Bearer {maskinporten-token}
```

Svaret er et Altinn-token i ren tekst, som du bruker videre i `Authorization`-headeren.

## Gi og be om fullmakt med tjenesteeier-API-et

Med tjenesteeier-API-et kan tjenesten din hjelpe brukeren med å gi fullmakt til en annen person, uten at brukeren må gå inn i Altinn selv. Du kan bruke det når

- brukeren vil gi en annen person tilgang til tjenesten din rett fra tjenesten
- en person vil be en annen om fullmakt, og du vil sende forespørselen videre til Altinn
- en saksbehandler hos dere skal gi digital tilgang på grunnlag av en fullmakt på papir

API-et har to deler:

- **Gi fullmakt** oppretter fullmakten med en gang. Tjenesten din er ansvarlig for at brukeren faktisk ønsker å gi fullmakten, så du må vise hva som blir gitt, og be brukeren bekrefte.
- **Be om fullmakt** oppretter et utkast til en forespørsel. Brukeren som ber om fullmakt, må fullføre forespørselen i Altinn. Deretter må den som skal gi fullmakten, godkjenne den i Altinn.

Hva du kan gi fullmakt til:

- **Enkelttjenester:** bare ressurser som organisasjonen din eier.
- **Tilgangspakker:** bare pakker som organisasjonen din er hvitelistet for. Hvitelistingen gjelder hver enkelt pakke. Ta kontakt med servicedesk@altinn.no for å bli hvitelistet. Uten hvitelisting avviser API-et kallet.

Grunnadressen for alle kallene er `https://platform.tt02.altinn.no/accessmanagement/api/v1`. Du finner den fullstendige API-beskrivelsen i [Access Management Service Owner API]({{< relref "/api/accessmanagement/serviceownerOpenAPI" >}}).

Personer oppgir du som URN: `urn:altinn:person:identifier-no:{fødselsnummer}`. Virksomheter oppgir du som `urn:altinn:organization:identifier-no:{orgnr}`. Når du gir eller trekker tilbake fullmakt, godtar API-et også `urn:altinn:party:uuid:{partyUuid}`. Når du ber om fullmakt, godtar det bare fødselsnummer og organisasjonsnummer.

### Gi fullmakt til en tilgangspakke

`POST /serviceowner/connections/accesspackages`, med scope `altinn:serviceowner/delegations:accesspackage.write`. Organisasjonen din må være hvitelistet for pakken.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/accesspackages
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "packageUrn": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
}
```

`from` er personen som gir fullmakten, og `to` er personen som får den. Begge må være URN-er. Hvis du bare sender fødselsnummeret, avviser API-et kallet. Svaret er `200 OK` med den nye tildelingen.

### Gi fullmakt til en enkelttjeneste

Med scope `altinn:serviceowner/delegations:resource.write` gir du fullmakt i to steg:

1. Hent rettighetene til tjenesten med `GET /serviceowner/connections/resources/rights`.
2. Gi fullmakt med `POST /serviceowner/connections/resources`.

**Steg 1: Hent rettighetsnøklene**

En fullmakt til en enkelttjeneste gjelder én eller flere handlinger, for eksempel `read` eller `write`. API-et vil ikke ha handlingsnavnet, men en rettighetsnøkkel (en hash) for hver handling. Du henter nøklene slik:

```http
GET https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/resources/rights?resource=digdir-altinn-autorisasjon-demo-tilgangsressurs
Authorization: Bearer {maskinporten-token}
```

```json
[
  {
    "key": "01c4d5677a5b1e2c...",
    "name": "Les",
    "resource": [
      {
        "type": "urn:altinn:resource",
        "value": "digdir-altinn-autorisasjon-demo-tilgangsressurs"
      }
    ],
    "action": {
      "type": "urn:oasis:names:tc:xacml:1.0:action:action-id",
      "value": "read"
    }
  }
]
```

Finn elementet der `action.value` er handlingen du vil gi, og bruk `key`.

**Steg 2: Gi fullmakten**

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/resources
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "resource": "digdir-altinn-autorisasjon-demo-tilgangsressurs",
  "rightKeys": {
    "directRightKeys": ["01c4d5677a5b1e2c..."]
  }
}
```

Merk at `rightKeys` er et objekt med listen `directRightKeys`, ikke en liste.

{{% notice warning %}}
Hvis du sender handlingsnavn som `read` i `directRightKeys`, svarer API-et med feilen «Policy does not contain all rightkeys in delegation request». Bruk alltid nøklene fra steg 1.
{{% /notice %}}

### Trekke tilbake en fullmakt

Du trekker tilbake en fullmakt med `POST` til `/revoke`-varianten av kallet du brukte da du ga den:

| Kall                                                   | Scope                                                 |
| ------------------------------------------------------ | ----------------------------------------------------- |
| `POST /serviceowner/connections/accesspackages/revoke` | `altinn:serviceowner/delegations:accesspackage.write` |
| `POST /serviceowner/connections/resources/revoke`      | `altinn:serviceowner/delegations:resource.write`      |

Bodyen er den samme som da du ga fullmakten:

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/accesspackages/revoke
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "packageUrn": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
}
```

- Svaret er `204 No Content`. Du får samme svar hvis det ikke fantes noen fullmakt å trekke tilbake.
- Du kan bare trekke tilbake fullmakter som organisasjonen din har gitt. Fullmakter som privatpersonen har gitt selv i Altinn, avviser API-et.
- For tilgangspakker må organisasjonen din fortsatt være hvitelistet for pakken.
- For en enkelttjeneste trekker du tilbake hele fullmakten til tjenesten, med alle handlinger. Du trenger ikke sende med `rightKeys`.

### Gi tilgang på grunnlag av en fullmakt på papir

Saksbehandler-API-et er ikke et eget API. Det er de samme kallene som over, for å [gi fullmakt til en tilgangspakke](#gi-fullmakt-til-en-tilgangspakke) eller [til en enkelttjeneste](#gi-fullmakt-til-en-enkelttjeneste), og for å [trekke den tilbake](#trekke-tilbake-en-fullmakt). Forskjellen er hvem som fyller ut `from` og `to`:

- Når brukeren gir fullmakt i tjenesten din, er `from` den innloggede brukeren.
- Når en saksbehandler gir tilgang, legger saksbehandleren inn både `from` (personen som har gitt fullmakten) og `to` (representanten) i deres eget fagsystem.

Slik kan prosessen se ut:

1. Representanten legger frem en fullmakt, for eksempel en fremtidsfullmakt.
2. Saksbehandleren vurderer om fullmakten er gyldig, og hva den omfatter.
3. Saksbehandleren registrerer fødselsnummeret til begge personene og velger tilgangspakken eller tjenesten fullmakten gjelder. Fagsystemet ditt kaller tjenesteeier-API-et.
4. Representanten logger inn med sin egen elektroniske ID og bruker tjenesten på vegne av den andre personen.

{{% notice warning %}}
Organisasjonen din er ansvarlig for at det finnes et gyldig grunnlag for tilgangen. Ta vare på dokumentasjonen av fullmakten, og trekk tilbake tilgangen når fullmakten opphører eller blir kalt tilbake.
{{% /notice %}}

### Be om fullmakt til en tilgangspakke

`POST /serviceowner/delegationrequests/package`, med scope `altinn:serviceowner/delegationrequests.write`.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/delegationrequests/package
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "package": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
}
```

`from` er personen som skal gi fullmakten, og `to` er personen som ber om den. Legg merke til at feltet heter `package` her, mens det heter `packageUrn` når du gir fullmakt.

Svaret er `202 Accepted` med forespørselen som et **utkast** (`Draft`):

```json
{
  "id": "01a1e3ce-f1c9-7974-8d88-764a21a11ce0",
  "status": "Draft",
  "type": "package",
  "package": {
    "id": "3df18544-67ec-4725-a199-94aa998c5920",
    "referenceId": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
  },
  "links": {
    "detailsLink": "https://am.ui.tt02.altinn.no/accessmanagement/ui/requests/resource?requestId=01a1e3ce-f1c9-7974-8d88-764a21a11ce0",
    "statusLink": "https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/delegationrequests/01a1e3ce-f1c9-7974-8d88-764a21a11ce0/status"
  },
  "from": {
    "id": "dc663509-...",
    "name": "...",
    "type": "Person",
    "personIdentifier": "02013299997"
  },
  "to": {
    "id": "6b0631ba-...",
    "name": "...",
    "type": "Person",
    "personIdentifier": "16816199852"
  },
  "by": {
    "id": "cdda2f11-...",
    "name": "DIGITALISERINGSDIREKTORATET",
    "type": "Organisasjon"
  }
}
```

### Be om fullmakt til en enkelttjeneste

`POST /serviceowner/delegationrequests/resource`, med samme scope.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/delegationrequests/resource
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "resource": "digdir-altinn-autorisasjon-demo-tilgangsressurs"
}
```

Forespørselen gjelder hele tjenesten, med alle handlingene i tilgangsreglene. Det er foreløpig ikke mulig å be om bare noen av handlingene. API-et har et felt `rightKeys`, men det blir ikke brukt ennå. Den som godkjenner forespørselen i Altinn, kan selv velge å gi færre handlinger.

Svaret har samme form som for tilgangspakker.

### Slik fullfører brukeren forespørselen

Utkastet blir ikke sendt til den som skal gi fullmakten, før brukeren som ber om fullmakt, har bekreftet det i Altinn. Slik gjør du det:

1. Åpne `links.detailsLink` i en **ny fane**. Altinn har ingen retur-URL tilbake til tjenesten din, og viser bare en melding om at brukeren kan lukke vinduet.
2. Brukeren logger inn og bekrefter forespørselen. Status endres fra `Draft` til `Pending`.
3. Den som skal gi fullmakten, godkjenner eller avviser forespørselen i Altinn.

{{% notice tip %}}
Mange nettlesere blokkerer faner som åpnes etter et asynkront kall. Åpne en tom fane med en gang brukeren klikker, og send fanen til `detailsLink` når svaret fra API-et er kommet.
{{% /notice %}}

### Hente status og trekke tilbake en forespørsel

| Kall                                                 | Scope                                          |
| ---------------------------------------------------- | ---------------------------------------------- |
| `GET /serviceowner/delegationrequests/{id}/status`   | `altinn:serviceowner/delegationrequests.read`  |
| `PUT /serviceowner/delegationrequests/{id}/withdraw` | `altinn:serviceowner/delegationrequests.write` |

Begge kallene svarer med statusen som en ren JSON-streng, ikke som et objekt:

```json
"Approved"
```

Mulige statuser:

| Status      | Betyr                                                            |
| ----------- | ---------------------------------------------------------------- |
| `Draft`     | Utkast. Brukeren har ikke bekreftet forespørselen i Altinn ennå. |
| `Pending`   | Forespørselen venter på svar fra den som skal gi fullmakten.     |
| `Approved`  | Fullmakten er gitt, helt eller delvis. Se merknaden under.       |
| `Rejected`  | Forespørselen er avvist.                                         |
| `Withdrawn` | Forespørselen er trukket tilbake.                                |

Når den som godkjenner en forespørsel om en enkelttjeneste, gir færre handlinger enn det som ble bedt om, er statusen likevel `Approved`. Statuskallet sier ikke hvilke handlinger som ble gitt. Bruk [autorisasjonsoppslaget](#sjekke-om-brukeren-har-tilgang-pdp) for å finne ut om brukeren har tilgang til en bestemt handling.

Tjenesteeier-API-et har ingen kall som lister ut forespørsler. Ta vare på `id` fra svaret når du oppretter forespørselen, hvis du vil vise status senere.

### Feilmeldinger

Ved valideringsfeil svarer API-et med `400 Bad Request` og en ProblemDetails-body med en liste over feil:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "One or more validation errors occurred.",
  "code": "STD-00000",
  "validationErrors": [
    {
      "code": "AMSO.VLD-00006",
      "detail": "Requested resource is not owned by serviceowner",
      "paths": ["resource"]
    }
  ]
}
```

Vis feilen på en forståelig måte for brukeren, og legg gjerne ved den tekniske feilkoden for brukerstøtte.

## Aktørvalg og autorisasjonsoppslag

Når en bruker logger inn i tjenesten din, trenger du svar på to spørsmål:

- **Hvem kan brukeren representere?** Svaret bruker du til å vise et aktørvalg, der brukeren velger om de handler for seg selv eller for en annen.
- **Har brukeren tilgang til tjenesten for den valgte personen?** Svaret bruker du til å avgjøre om du skal vise eller lagre data.

### Hente hvem brukeren kan representere

`POST /resourceowner/authorizedparties`, med scope `altinn:accessmanagement/authorizedparties.resourceowner`.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/resourceowner/authorizedparties?includeAltinn2=false&includeAccessPackages=true&includeRoles=false&includeResources=false&includeInstances=false
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "type": "urn:altinn:person:identifier-no",
  "value": "16816199852"
}
```

Svaret er en liste over personer og virksomheter som brukeren kan handle på vegne av. Brukeren selv er alltid med. Hvis brukeren er verge, ser du vergemålspakkene i `authorizedAccessPackages`:

```json
[
  {
    "partyUuid": "dc663509-f690-4ab1-a941-98028811cf2b",
    "name": "REFLEKTERENDE HANDLINGSROM",
    "personId": "02013299997",
    "type": "Person",
    "authorizedAccessPackages": [
      "vergemal-husbanken-bostotte",
      "innbygger-stotte-tilskudd"
    ],
    "subunits": []
  }
]
```

Merk at pakkene her står med kortnavn (for eksempel `vergemal-husbanken-bostotte`), ikke med hele URN-en. Slik kan du bruke svaret:

- Vis bare personene som har en pakke som tjenesten din krever.
- Skill mellom vergemål (`vergemal-`) og fullmakt (`innbygger-`) hvis du vil forklare brukeren hvorfor de har tilgang.

Se [Access Management Resource Owner API]({{< relref "/api/accessmanagement/resourceownerOpenAPI" >}}) for alle parametere, og [Ekstern autorisasjon]({{< relref "/authorization/guides/resource-owner/generic-access-resource/integrating-link-service" >}}) for et fullstendig svareksempel.

### Sjekke om brukeren har tilgang (PDP)

Selv om aktørvalget viser at brukeren har en fullmakt, bør du spørre Altinn om tilgang før du viser eller lagrer data. Da får du alltid den gjeldende avgjørelsen, også hvis fullmakten er trukket tilbake.

`POST /authorization/api/v1/authorize`, med scope `altinn:authorization/authorize`. Husk å [veksle Maskinporten-tokenet til et Altinn-token](#når-du-må-veksle-tokenet) først.

```http
POST https://platform.tt02.altinn.no/authorization/api/v1/authorize
Authorization: Bearer {altinn-token}
Content-Type: application/json

{
  "Request": {
    "AccessSubject": [
      { "Attribute": [
        { "AttributeId": "urn:altinn:person:identifier-no", "Value": "16816199852" }
      ] }
    ],
    "Action": [
      { "Attribute": [
        { "AttributeId": "urn:oasis:names:tc:xacml:1.0:action:action-id", "Value": "read",
          "DataType": "http://www.w3.org/2001/XMLSchema#string" }
      ] }
    ],
    "Resource": [
      { "Attribute": [
        { "AttributeId": "urn:altinn:resource", "Value": "digdir-altinn-autorisasjon-demo-tilgangsressurs" },
        { "AttributeId": "urn:altinn:person:identifier-no", "Value": "02013299997" }
      ] }
    ]
  }
}
```

- `AccessSubject` er den innloggede brukeren (for eksempel vergen).
- `Resource` er tjenesten din og personen brukeren handler på vegne av (for eksempel vergehaveren).
- `Action` er handlingen brukeren vil gjøre.

Du må pakke inn forespørselen i et `Request`-objekt. Uten det svarer API-et med en feil.

Svaret er en liste med ett resultat per forespørsel:

```json
{
  "Response": [
    {
      "Decision": "Permit",
      "Status": {
        "StatusCode": {
          "Value": "urn:oasis:names:tc:xacml:1.0:status:ok"
        }
      },
      "Obligations": [
        {
          "id": "urn:altinn:obligation:authenticationLevel1",
          "attributeAssignment": [
            {
              "attributeId": "urn:altinn:obligation-assignment:1",
              "value": "3",
              "category": "urn:altinn:minimum-authenticationlevel",
              "dataType": "http://www.w3.org/2001/XMLSchema#integer"
            }
          ]
        }
      ]
    }
  ]
}
```

`Decision` kan ha disse verdiene:

| Verdi           | Betyr                                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| `Permit`        | Brukeren har tilgang.                                                                   |
| `Deny`          | Brukeren har ikke tilgang.                                                              |
| `NotApplicable` | Ingen regel i tilgangsreglene passer forespørselen, for eksempel fordi handlingen ikke finnes. |
| `Indeterminate` | Altinn kunne ikke ta en avgjørelse, for eksempel fordi forespørselen har feil format. Se `Status` for detaljer. |

Gi bare tilgang ved `Permit`. Behandle alle andre verdier som avslag.

`Obligations` kan inneholde krav du må følge opp selv, for eksempel hvilket sikkerhetsnivå brukeren minst må ha logget inn med (`urn:altinn:minimum-authenticationlevel`). Sjekk dette mot sikkerhetsnivået i ID-porten-innloggingen.

Se [Authorization API]({{< relref "/api/authorization/spec" >}}) for den fullstendige API-beskrivelsen, og [XACML-referansen]({{< relref "/authorization/reference/xacml" >}}) for mer om formatet.
