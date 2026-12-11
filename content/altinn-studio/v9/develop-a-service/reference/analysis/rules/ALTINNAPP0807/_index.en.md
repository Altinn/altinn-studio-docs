---
draft: true
title: "ALTINNAPP0807: code reads the user from HttpContext"
description: "App code outside controllers and middleware reads the user from the HTTP context"
weight: 87
---

The build reports this warning when app code reads the user from the HTTP context as
[ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}})
describes, in code that rule does not look at.

The rule does not report controllers, MVC and endpoint filters, middleware or the top-level statements in
`Program.cs`. There, the HTTP context belongs to the user's request. Nor does it report `UserHelper.GetUserContext`,
since the compiler already warns that the method is obsolete.

The code works as long as it runs in the user's request. But v9 runs some app code in the workflow engine, where the
HTTP context holds no user. Examples are `IProcessExclusiveGateway` after a service task,
`IPaymentProcessor.TerminatePayment`, and helper classes called from code in the workflow engine.
`IAuthenticationContext` works in both places, and also tells users, system users and service owners apart.

Category `Authorization`, severity **warning**.

Read the user from `IAuthenticationContext` instead:

```csharp
if (authenticationContext.Current is Authenticated.User user)
{
    var userId = user.UserId;
}
```

If the code can also run in the workflow engine, use the `switch` in
[ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}).

See [how to use `IAuthenticationContext`](/nb/altinn-studio/v9/develop-a-service/reference/api/auth/#informasjon-i-appen) (documentation available in Norwegian only).
