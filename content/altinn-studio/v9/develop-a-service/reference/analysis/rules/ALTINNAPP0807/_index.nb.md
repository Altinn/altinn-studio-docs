---
title: "ALTINNAPP0807: kode henter brukeren fra HttpContext"
description: "App-kode utenom controllere og mellomvare henter brukeren fra HTTP-konteksten"
weight: 87
---

Bygget gir denne advarselen når app-kode henter brukeren fra HTTP-konteksten slik
[ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}})
beskriver, i kode som den regelen ikke ser på.

Regelen melder ikke fra om controllere, MVC- og endepunktfiltre, mellomvare og toppnivåkoden i `Program.cs`. Der
hører HTTP-konteksten til forespørselen fra brukeren. Den melder heller ikke fra om `UserHelper.GetUserContext`,
siden kompilatoren allerede advarer om at metoden er utdatert.

Koden virker så lenge den kjører i forespørselen fra brukeren. Men i v9 kjører en del app-kode i arbeidsflytmotoren,
der HTTP-konteksten ikke har noen bruker. Det gjelder for eksempel `IProcessExclusiveGateway` etter en systemoppgave,
`IPaymentProcessor.TerminatePayment` og hjelpeklasser som blir kalt fra kode i arbeidsflytmotoren.
`IAuthenticationContext` virker begge steder og skiller også mellom brukere, systembrukere og tjenesteeiere.

Kategori `Authorization`, alvorlighetsgrad **advarsel**.

Hent brukeren fra `IAuthenticationContext` i stedet:

```csharp
if (authenticationContext.Current is Authenticated.User user)
{
    var userId = user.UserId;
}
```

Kan koden også kjøre i arbeidsflytmotoren, bruk `switch`-en i
[ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}).

Se [hvordan du bruker `IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#informasjon-i-appen).
