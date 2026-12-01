---
title: Varsling i Altinn 3 Formidling
linktitle: Varsling
description: Hvordan komme i gang med varslinger gjennom Altinn 3 Formidling, for utviklere
tags: [Formidling, guide, events, hendelser, Broker]
toc: true
weight: 40
---

{{<children />}}

For å bruke varslinger i en formidlingstjeneste, legges en varslingsbestilling til når en formidling opprettes.
Varslingen vil bli sendt ut 5 minutter etter publikasjonstidspunktet for formidlingen. Hvis publikasjonstidspunktet er i fortiden, vil varslingen bli sendt 5 minutter etter nåværende tidspunkt.
Hvis revarsel er aktivert, vil revarselet sendes ut etter 7 dager.

I test- og stagingmiljøet vil revarselet sendes ut etter 1 dag.
{{% notice info %}}
Merk: Tidsintervallet for revarsel i test- og stagingmiljøer er for øyeblikket satt til 1 dag på grunn av begrensninger i varslingstjenesten. Dette er en midlertidig endring, og det arbeides med å gjenopprette det tidligere 1-timers intervallet.
{{% /notice %}}


Varslinger kan bli sendt via enten e-post eller SMS. Mens e-post ikke har noe tidsvindu, vil SMS-varsler bli sendt mellom kl. 09:00 og 17:00.
Hvis avsendingstidspunktet faller utenfor dette tidsvinduet, vil varselet bli sendt neste dag dersom Altinn Formidlingen ikke har blitt lasted ned i mellomtiden.
{{% notice warning  %}}
I testmiljøet kan du bare sende SMS-varsler til hvitlistede telefonnumre.  
Send en e-post til [tjenesteeier@altinn.no](mailto:tjenesteeier@altinn.no?subject=Hvitlisting%20av%20telefonnummer) med telefonnummeret som skal hvitlistes.
{{% /notice %}}

En varslingsbestilling gjøres ved å legge til følgende når du initialiserer en formidling:

```json
{
  "fileName": string,
  "resourceId": string,
  "sendersFileTransferReference": string?,
  "sender": string,
  "recipients": [string],
  "propertyList": { string: string }?,
  "checksum": string?,
  "checksumAlgorithm": "MD5" | "SHA256",
  "disableVirusScan": boolean?,
  "notification": {
    "sendReminder": boolean,
    "customRecipients": [
      {
        "emailAddress": string?,
        "mobileNumber": string?,
        "relatedOrganizationNumber": string?
      }
    ]
  }
}
```

## Varslingskanaler
Varsel som blir opprettet gjennom Altinn Formidling initialiseres med varslingskanalen EmailPreferred for hovedvarselet og EmailAndSms for revarselet.

- **EmailPreferred:** Bruker e-post som hoved kommunikasjonskanal, og SMS som fallback hvis e-post ikke er tilgjengelig.
- **EmailAndSms:** Sender både e-post og SMS til mottakeren samtidig.


## Feil ved bestilling av varsling

Hvis det ikke finnes kontaktinformasjon for en mottaker, vil formidlingen fortsatt bli publisert som planlagt.
Informasjon om varslingen kan sees ved å hente detaljer om den spesifikke formidlingen, eller ved å benytte formidling sitt brukergrensesnitt.

## Valgfri mottakere for varsling

Når en formidling initialiseres med varsel aktivert sendes dette til mottakerorganisasjonens registrerte varslingsadresse.
Det er derimot mulig benytte valgfrie mottakere av varsling, som ikke nødvendigvis er mottaker av meldingen.
I praksis betyr dette at valgfrie mottakere vil motta varsler **i tillegg til** den opprinnelige meldingsmottakeren.

Dette gjøres ved å bruke `customRecipients`-feltet under `notification` for å spesifisere flere mottakere:

```json
{
  "notification": {
    ...,
    "customRecipients": [
      {
        "organizationNumber": "string?",
        "nationalIdentityNumber": "string?",
        "relatedOrganizationNumber": "string"
      },
      {

        "mobileNumber": "string?",
        "emailAddress": "string?",
        "relatedOrganizationNumber": "string"
      }
    ]
  }
}
```

**Merk**: Varsler vil bli sendt til både standard meldingsmottaker OG alle valgfrie mottakere som er listet ovenfor.


### Valideringsregler for valgfrie mottakere

Når du bruker valgfrie mottakere, gjelder følgende valideringsregler:

1. **Tilleggsmottakere**: Valgfrie mottakere får varsler **i tillegg til** standard meldingsmottaker, ikke i stedet for dem.

2. **Kun én identifikator påkrevd**: Hver valgfrie mottaker må ha nøyaktig ett identifikatorfelt fylt ut:
   - `emailAddress` (for direkte e-postvarsler)
   - `mobileNumber` (for direkte SMS-varsler)

3. **Tilknyttet formidlingsmottaker**: En valgfri mottaker må varsles på vegne av en av bedriftene som er mottaker av formidlingen. 

4. **Formatvalidering**:
   - **E-postadresser**: Må være i gyldig e-postformat (f.eks. `bruker@eksempel.com`)
   - **Mobilnumre**: Må følge E.164-standarden og være gyldige telefonnumre. Kan starte med `+` eller `00` for internasjonalt format. Norske numre som starter med 4 eller 9 får automatisk `+47`-prefiks hvis ingen landskode er oppgitt.
