---
title: Tilgjengelige kilder for forhåndsutfylling via konfigurasjon
linktitle: Tilgjengelige kilder
description: Oversikt over tilgjengelige kilder og tilhørende felter for forhåndsutfylling med konfigurasjonsfil
tags: [needsReview]
---

## Folkeregisteret (DSF)

`DSF` henter opplysninger om personen som eier instansen.
Hvis Ola oppretter et skjema på vegne av Kari, henter `DSF` navnet og adressen til Kari.
Altinn Register fyller ikke ut `DSF.TelephoneNumber` eller `DSF.MobileNumber` for personer.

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

## Enhetsregisteret (ER)

Enheten som eksponeres er tilknyttet organisasjonen som appen startes på vegne av.
Tilgjengelige verdier for forhåndsutfylling inkluderer:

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

## Brukerprofil (UserProfile)

Hvis Ola logger inn og oppretter et skjema på vegne av Kari, gir `UserProfile.Email` deg e-postadressen til Ola.
Hvis tjenesteeieren oppretter skjemaet for Kari via Maskinporten, har `UserProfile` ingen verdier.
`instanceOwner.partyId` angir hvem som eier instansen. Appen bruker ikke denne ID-en til å slå opp en brukerprofil.

Fra `9.0.0-preview.17` kan appen hente brukerprofilen også når arbeidsflytmotoren kaller appen ved oppgavestart.
Appen bruker et tjenesteeiertoken til selve oppslaget. Hvem som startet handlingen, avgjør om appen har en profil å hente.

- Hvis `Authenticated.App.OnBehalfOf` er `InitiatingClient.User`, henter appen profilen til denne brukeren.
- Hvis `OnBehalfOf` er `InitiatingClient.ServiceOwner` eller `InitiatingClient.SystemUser`, hopper appen over feltene i `UserProfile`.

Objektene Party.Organization og Party.Person inneholder de samme feltene som ER og DSF-forhåndsutfylling. Party.Organization er null hvis brukeren er logget inn som privatperson.

Forhåndsutfyllingen feiler hvis objektet du bruker ikke finnes. Hvis du vil forhåndsutfylle dynamisk basert på disse verdiene, må du sette opp [egendefinert forhåndsutfylling]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom" >}}).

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

