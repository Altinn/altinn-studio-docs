---
title: Automatically Prefill Data - Configuration File  
linktitle: Configuration  
description: How to set up automatic form data prefilling using a configuration file.
toc: false  
weight: 200  
---

## What does this feature do?  
Your Altinn app can automatically fill in parts of the form before the user begins. The data can be retrieved from:  
- The Business Register (for company info)  
- The Population Register (for personal info)  
- The user's Altinn profile.  

The app prefills the fields when it creates the form, using the data available at that point.

## When should I use this?
If you plan on using data from the sources listed above. There is a limited set of fields available. 
See [full list of available data fields for all sources](/en/altinn-studio/v8/reference/data/prefill/).

Do you need data from other sources? Go to [prefilling data using custom code](/en/altinn-studio/v8/guides/development/prefill/custom/).

## How to set it up
{.floating-bullet-numbers-sibling-ol}

1. **Create a new file**

   Navigate to the folder `App/models` in your app and create a new file named `[dataModelName].prefill.json`.

   If your data model is called _appModel_, you should now have the following files:
   - `appModel.cs` 
   - `appModel.schema.json` 
   - `appModel.prefill.json`  &larr; *the new file*

2. **Add the base configuration**

   Copy this configuration code into the new file:

   ```json
   {
      "$schema": "https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json",
      "allowOverwrite": true,
      "ER": {},
      "DSF": {},
      "UserProfile": {}
   }
   ```

3. **Configure which data should be filled automatically**

   The three groups in the code mirror the three available sources:  
   - `ER` - The Business Register  
   - `DSF` - The Population Register  
   - `UserProfile` - The user's Altinn profile  

   Choose which sources you want to use. If any (or all) of the sources should not be used, leave them empty.

   Within the group for the relevant source, add lines indicating:  
   - Which data field (from the source) you want to retrieve data from  
   - Which form field should be filled out  

   The format is `"datafield": "formfield"`, where:  
   - `datafield` is the name of the field _from the source_  
   - `formfield` is the name of the field in the form's data model.

   See [full list of available data fields for all sources](/en/altinn-studio/v8/reference/data/prefill/).


## Examples

All examples are based on the data model shown below:

![Data model for form](exampleModel.png "Data model for form")

### Retrieve Organization Number from the Business Register (ER)

This will fill the `Organization.OrgNo` field with the organization number from the Business Register:

```json
"ER": {
  "OrgNumber": "Organization.OrgNo"
}
```

### Example: Retrieve Personal Number from the Population Register (DSF)

This will fill the `Person.PersonNr` field with the personal number from the Population Register.

```json
"DSF": {
  "SSN": "Person.PersonNr"
}
```

### Example: Retrieve email from the user's Altinn profile

The app fills in `User.Email` with the email address of the signed-in user who creates the form.

```json
"UserProfile": {
  "Email": "User.Email"
}
```

### When a service owner creates the form

When an organisation creates a form for someone through Maskinporten, the service owner token identifies the organisation.
There is no signed-in user whose profile the app can use.
The app can still retrieve the person's name and address from `DSF`, but `UserProfile.Email` and `UserProfile.PhoneNumber` have no values.
Opening the form later does not trigger prefill again.

If you need the person's contact details, you can [send them when you create the instance]({{< relref "/altinn-studio/v8/guides/development/prefill/instantiation" >}})
or [use custom code]({{< relref "/altinn-studio/v8/guides/development/prefill/custom" >}}) in `IInstantiationProcessor.DataCreation` to retrieve them from a source you have access to.
