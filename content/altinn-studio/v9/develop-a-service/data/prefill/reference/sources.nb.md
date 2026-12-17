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

`UserProfile` henter opplysninger fra Altinn-profilen til brukeren som startet handlingen.
Hvis Ola oppretter et skjema på vegne av Kari, henter appen kontaktopplysningene til Ola.

Når tjenesteeieren oppretter en instans på vegne av en person via Maskinporten, er det ingen innlogget bruker.
Appen kan derfor ikke forhåndsutfylle felt fra `UserProfile`.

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

