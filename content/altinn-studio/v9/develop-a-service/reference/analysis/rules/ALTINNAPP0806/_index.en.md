---
draft: true
title: "ALTINNAPP0806: code that runs in the workflow engine expects the caller to be a user"
description: "Code the app runs in the workflow engine checks whether the caller is Authenticated.User without handling Authenticated.App"
weight: 86
---

The build fails with this error when code that the app runs in the workflow engine checks whether the caller is
`Authenticated.User`, or casts it to that type. That covers `is`, `as`, a cast and `switch` patterns. The rule looks at
the same code as [ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}).

In the workflow engine, `IAuthenticationContext.Current` is always `Authenticated.App`, never `Authenticated.User`.
A check for the user is therefore never true, so the code silently skips what it was meant to do. A cast to
`Authenticated.User` fails.

The rule does not report a method that also checks for `Authenticated.App`, for example in a `switch` that handles
both. The code then works both in the user's request and in the workflow engine.

Category `Authorization`, severity **error**.

Handle `Authenticated.App` too, and read the user from `OnBehalfOf`:

```csharp
switch (authenticationContext.Current)
{
    case Authenticated.User user:
        // The user's request
        break;
    case Authenticated.App { OnBehalfOf: InitiatingClient.User user }:
        // The workflow engine, started by a user
        break;
}
```

See [how to use `IAuthenticationContext`](/nb/altinn-studio/v9/develop-a-service/reference/api/auth/#informasjon-i-appen) (documentation available in Norwegian only).
