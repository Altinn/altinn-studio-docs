---
title: Prefill - reference
linktitle: Prefill
description: Reference of available fields when using prefill configuration file.
weight: 10
---
Read more about prefill [here](/en/altinn-studio/v8/concepts/prefill/), and see the guide for how to set it up in your app
[here](/en/altinn-studio/v8/guides/development/prefill/config/).

## Fields in the  _prefill.json_ file

- **$schema** points to the json schema definition of the file. The current version is v1.
  Because of this file, Visual Studio Code will validate and offer intellisense/autocomplete when you edit the file locally.

- **allowOverwrite** determines whether prefill defined in this file can overwrite a field in the data model if it already has a value.

- **ER** here you enter fields from the data model that are to be prefilled with data from the Central Coordinating Register.
Fields that are prefilled with ER-data will only have a value if you instantiate on behalf of an organization.
If no organization is available, the app skips the ER fields and logs an error.

- **DSF** here you enter fields from the data model that are to be prefilled with data from the National Population
  Register.
  The field that is prefilled with DSF-data will only have a value if you instantiate on behalf of a person.
  If no person is available, the app skips the DSF fields and logs an error.

- **UserProfile** uses the Altinn profile of the user who is signed in when the app prefills the form.
  With a service owner token, the app skips the configured `UserProfile` fields and logs an error.

- **QueryParameters** here you can define fields from the datamodel that can be prefilled based on query parameters from the url. Note that this requires custom setup to work, see instructions [here](/en/altinn-studio/v8/guides/development/prefill/config/). 

## Available prefill values

The JSON-schema definition of the prefill file is also available [here](https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json).
The use of a schema enables editors, [e.g. Visual Studio Code](https://code.visualstudio.com/docs/languages/json#_mapping-in-the-json),
to validate and offer intellisense for faster editing.

### The National Population Register (DSF)

`DSF` uses the details of the person who owns the instance.
If Ola creates a form on behalf of Kari, `DSF` provides Kari's name and address.
Altinn Register does not supply phone numbers for people through `DSF.TelephoneNumber` or `DSF.MobileNumber`.

Available values for prefill include:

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

### The Central Coordinating Register (ER)

The unit exposed is that which is attached to the organization a form is instantiated on behalf of.
Available values for prefill includes:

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

### User profile (UserProfile)

`UserProfile` retrieves information from the signed-in user's Altinn profile.
If Ola creates a form on behalf of Kari, the app retrieves Ola's contact details.

When the service owner creates an instance on someone's behalf through Maskinporten, no user is signed in.
The app therefore cannot prefill fields from `UserProfile`.

`Party.Organization` and `Party.Person` have the same fields as `ER` and `DSF`, respectively.
For an individual user, `Party.Organization` is `null`. For a business user, `Party.Person` is `null`.
Prefill can fail if you select a field in an object that is `null`.
Use [custom code]({{< relref "/altinn-studio/v8/guides/development/prefill/custom" >}}) if the app needs to check which object is available.

Available values for prefill include:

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


