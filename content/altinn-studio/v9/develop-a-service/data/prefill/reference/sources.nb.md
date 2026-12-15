---
title: Tilgjengelige kilder for forhåndsutfylling via konfigurasjon
linktitle: Tilgjengelige kilder
description: Oversikt over tilgjengelige kilder og tilhørende felter for forhåndsutfylling med konfigurasjonsfil
tags: [Reviewed]
---

Skriv feltnavnene nøyaktig slik de står her, også med store og små bokstaver. Finner ikke appen feltet i kilden, feiler forhåndsutfyllingen.

## Folkeregisteret (DSF)

Dataene gjelder personen som brukeren starter appen på vegne av. Hvis Ola Nordmann starter en app på vegne av Kari Nordmann, henter appen dataene til Kari.

Du kan bruke disse feltene:

- SSN
- Name
- FirstName
- MiddleName
- LastName
- TelephoneNumber
- MobileNumber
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

Dataene gjelder organisasjonen som brukeren starter appen på vegne av.

Du kan bruke disse feltene:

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

Dataene gjelder brukeren som er logget inn og starter appen. Hvis Ola Nordmann starter en app på vegne av Kari Nordmann, henter appen dataene til Ola.

Du kan bruke disse feltene:

- UserId
- UserName
- PhoneNumber
- Email
- PartyId
- UserType
- ProfileSettingPreference.Language
- ProfileSettingPreference.PreSelectedPartyId
- ProfileSettingPreference.DoNotPromptForParty
- Party.PartyId
- Party.PartyUuid
- Party.PartyTypeName
- Party.OrgNumber
- Party.SSN
- Party.UnitType
- Party.Name
- Party.IsDeleted
- Party.OnlyHierarchyElementWithNoAccess

### Felt fra Party.Person og Party.Organization

`Party` er brukerens egen aktør, ikke den brukeren starter appen på vegne av. Du kan også hente enkeltfelt fra objektene under `Party`:

- `Party.Person` har de samme feltene som [Folkeregisteret (DSF)](#folkeregisteret-dsf), for eksempel `Party.Person.FirstName`.
- `Party.Organization` har de samme feltene som [Enhetsregisteret (ER)](#enhetsregisteret-er), for eksempel `Party.Organization.Name`.

Du må alltid peke på et enkeltfelt. Bruker du hele objektet, for eksempel `Party.Person`, feiler forhåndsutfyllingen.

Forhåndsutfyllingen feiler også hvis objektet er tomt. `Party.Organization` er tomt når brukeren er logget inn som privatperson. Vil du fylle ut data om organisasjonen brukeren starter appen på vegne av, bruker du `ER`.

Må appen velge kilde ut fra hvem brukeren er, setter du opp [egendefinert forhåndsutfylling]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom" >}}).
