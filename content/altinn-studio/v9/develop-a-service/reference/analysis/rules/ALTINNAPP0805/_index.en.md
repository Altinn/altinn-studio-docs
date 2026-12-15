---
draft: true
title: "ALTINNAPP0805: code that runs in the workflow engine reads the user from HttpContext"
description: "A hook, a service task or other code the app runs in the workflow engine reads the user from the HTTP context"
weight: 85
---

The build fails with this error when code that the app runs in the workflow engine reads the user from the HTTP
context. That covers `HttpContext.User`, the `Authorization` header, `HttpContext.GetTokenAsync`,
`UserHelper.GetUserContext`, `AuthenticationHelper.GetUserId`, `IUserTokenProvider.GetUserToken` and
`JwtTokenUtil.GetTokenFromContext`.

The app runs this code in the workflow engine:

- `DataCreation` in an `IInstantiationProcessor`, when a task starts, instantiation included
- `IOnTaskStartingHandler`, `IOnTaskEndingHandler`, `IOnTaskAbandoningHandler` and `IOnProcessEndedHandler`
- `IServiceTask`, `IProcessTask` and methods that take a `StageContext`
- `ISigneeProvider`, `IEFormidlingMetadata`, `IEFormidlingReceivers`, `IFiksArkivPayloadGenerator` and
  `IFiksArkivMessageHandler`

The rule also looks at the class's constructor and at methods in the same class that this code calls, but not at
methods in other classes.

The code runs in a call from the workflow engine, not in the user's request. The HTTP context then holds neither the
user nor the user's token, so the code finds no user, or fails. Without this rule, a v8 app with such code would still
build after the upgrade, and the fault would only show when the app runs.

Category `Authorization`, severity **error**.

Read the user from `IAuthenticationContext` instead. In the workflow engine, `Current` is an `Authenticated.App`,
and `OnBehalfOf` shows who started the work: a user (`InitiatingClient.User`), a system user or the service owner.

```csharp
int? userId = authenticationContext.Current switch
{
    Authenticated.User user => user.UserId, // the user's request
    Authenticated.App app => (app.OnBehalfOf as InitiatingClient.User)?.UserId, // the workflow engine
    _ => null,
};
```

See [how to use `IAuthenticationContext`](/nb/altinn-studio/v9/develop-a-service/reference/api/auth/#informasjon-i-appen) (documentation available in Norwegian only).
