---
draft: true
title: "ALTINNAPP0804: code that runs for everyone who reads the form requires a user"
description: "ProcessDataRead or an options provider calls UserHelper.GetUserContext or casts the caller to Authenticated.User"
weight: 84
---

The build reports this warning when one of these methods calls `UserHelper.GetUserContext` or casts the caller to
`Authenticated.User`:

- `ProcessDataRead` in an `IDataProcessor` or `GenericDataProcessor`
- `GetAppOptions` in an `IAppOptionsProvider`
- `GetInstanceAppOptions` in an `IInstanceAppOptionsProvider`

This includes a method that overrides one of these in a base class in the app.

The app runs these methods for everyone who reads the form, the service owner included, and it creates PDFs as the
service owner. `GetUserContext` throws when the caller is not a user, and the cast fails the same way. The app then
cannot create the PDF, and the PDF task fails every time it retries.

The rule looks only at the code in the method itself, not at the methods it calls.

Category `Authorization`, severity **warning**.

Check the caller first, and skip what needs a user when the caller is something else:

```csharp
if (authenticationContext.Current is Authenticated.User user)
{
    var details = await user.LoadDetails();
    // Use details here
}
```

See [The app creates the PDF as the service owner]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#the-app-creates-the-pdf-as-the-service-owner).
