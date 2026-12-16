---
draft: true
title: "ALTINNAPP0806: code that runs in the workflow engine expects a caller other than the app"
description: "Code the app runs in the workflow engine checks whether the caller is, for example, Authenticated.User, without handling Authenticated.App"
weight: 86
---

The build fails with this error when code that the app runs in the workflow engine checks whether the caller is
`Authenticated.User`, `Authenticated.SystemUser`, `Authenticated.Org` or `Authenticated.ServiceOwner`, or casts it to
one of these types. That covers `is`, `as`, a cast and `switch` patterns. The rule looks at
the same code as [ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}).

In the workflow engine, `IAuthenticationContext.Current` is always `Authenticated.App`. A check for one of the other
types is therefore never true, so the code silently skips what it was meant to do. A cast to one of them fails. Checks
for `Authenticated.None` and `Authenticated.Unknown` are exempt, since they catch a caller that is missing or not
recognised.

The rule does not report a method that also checks for `Authenticated.App`, for example in a `switch` that handles
both. The code can then work both in the user's request and in the workflow engine, as long as it handles everyone who
can have started the work.

Category `Authorization`, severity **error**.

Handle `Authenticated.App` too, and read who started the work from `OnBehalfOf`. It is an `InitiatingClient.User`, an
`InitiatingClient.SystemUser` or an `InitiatingClient.ServiceOwner`:

```csharp
switch (authenticationContext.Current)
{
    case Authenticated.User user:
        // The user's request
        break;
    case Authenticated.App { OnBehalfOf: InitiatingClient.User user }:
        // The workflow engine, started by a user
        break;
    case Authenticated.App:
        // The workflow engine, started by a system user or the service owner
        break;
}
```

See [how to use `IAuthenticationContext`](/nb/altinn-studio/v9/develop-a-service/reference/api/auth/#informasjon-i-appen) (documentation available in Norwegian only).
