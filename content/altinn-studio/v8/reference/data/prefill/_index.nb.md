---
title: Forhåndsutfylling - referanse
linktitle: Forhåndsutfylling
description: Oversikt over tilgjengelige felter for forhåndsutfylling med konfigurasjonsfil
weight: 10
---
Les mer om forhåndsutfylling [her](/nb/altinn-studio/v8/concepts/prefill/), og se veiledning for hvordan det settes opp
[her](/nb/altinn-studio/v8/guides/development/prefill/config/).

## Felter i _prefill.json_-filen

- **$schema** peker på json schema definisjonen til filen. Nåværende versjon er v1.  
  Visual Studio Code vil pga. denne validere og tilby intellisense/autocomplete når du editerer filen lokalt.

- **allowOverwrite** avgjør om prefill definert i denne filen kan overskrive et felt i datamodellen dersom det 
  allerede har en verdi.

- **ER** her legger man inn felter fra datamodellen som skal preutfylles med data fra enhetsregisteret.
Felt som preutfylles med ER-data vil kun få en verdi dersom man instansierer på vegne av en organisasjon.
Har man ikke en organisasjon tilgjengelig, hopper appen over ER-feltene og skriver en feil i loggen.

- **DSF** her legger man inn felter fra datamodellen som skal preutfylles med data fra folkeregistret.
Feltet som preutfylles med DSF-data vil kun få en verdi dersom man instansierer på vegne av en person.
Har man ikke en person tilgjengelig, hopper appen over DSF-feltene og skriver en feil i loggen.

- **UserProfile** henter opplysninger fra Altinn-profilen til brukeren som er innlogget når appen forhåndsutfyller skjemaet.
  Hvis du har valgt felt fra `UserProfile` og bruker et tjenesteeiertoken, hopper appen over disse feltene og logger en feil.


## Tilgjengelige felter for forhåndsutfylling

JSON-schema definisjonen av prefill-filen er også tilgjengelig [her](https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json).  
Bruken av et schema gjør at editorer, [f.eks. Visual Studio Code](https://code.visualstudio.com/docs/languages/json#_mapping-in-the-json),
kan validere og tilby intellisense for raskere editering.

### Folkeregisteret (DSF)

`DSF` henter opplysninger om personen som eier instansen.
Hvis Ola oppretter et skjema på vegne av Kari, henter `DSF` navnet og adressen til Kari.
Altinn Register fyller ikke ut `DSF.TelephoneNumber` eller `DSF.MobileNumber` for personer.

Tilgjengelige verdier for forhåndsutfylling inkluderer:

- SSN
- Name
- FirstName
- MiddleName
- LastName
- MailingAddress
- MailingPostalCode
- MailingPostalCity
- AddressMunicipalNumber
- AddressMunicipalName
- AddressStreetName
- AddressHouseNumber
- AddressHouseLetter
- AddressPostalCode
- AddressCity

### Enhetsregisteret (ER)

Enheten som eksponeres er tilknyttet organisasjon som et skjema blir instansiert på vegne av.
Tilgjengelige verdier for prefill inkluderer:

- OrgNumber
- Name
- UnitType
- TelephoneNumber
- MobileNumber
- FaxNumber
- EMailAddress
- InternetAddress
- MailingAddress
- MailingPostalCode
- MailingPostalCity
- BusinessAddress
- BusinessPostalCode
- BusinessPostalCity

### Brukerprofil (UserProfile)

`UserProfile` henter opplysninger fra Altinn-profilen til den innloggede brukeren.
Hvis Ola oppretter et skjema på vegne av Kari, henter appen kontaktopplysningene til Ola.

Når tjenesteeieren oppretter en instans på vegne av en person via Maskinporten, er det ingen innlogget bruker.
Appen kan derfor ikke forhåndsutfylle felt fra `UserProfile`.

`Party.Organization` og `Party.Person` har de samme feltene som henholdsvis `ER` og `DSF`.
For en privatperson er `Party.Organization` lik `null`. For en virksomhetsbruker er `Party.Person` lik `null`.
Hvis du velger et felt i et objekt som er `null`, kan forhåndsutfyllingen feile.
Bruk [egen kode]({{< relref "/altinn-studio/v8/guides/development/prefill/custom" >}}) hvis appen må sjekke hvilket objekt som finnes.

Tilgjengelige verdier for forhåndsutfylling inkluderer:

- UserId
- UserName
- PhoneNumber
- Email
- PartyId
- Party.PartyId
- Party.PartyTypeName
- Party.OrgNumber
- Party.SSN
- Party.UnitType
- Party.Name
- Party.IsDeleted
- Party.OnlyHierarchyElementWithNoAccess
- Party.Person
- Party.Organization
- Party.ChildParties
- UserType
- ProfileSettingPreference.Language
- ProfileSettingPreference.PreSelectedPartyId
- ProfileSettingPreference.DoNotPromptForParty

