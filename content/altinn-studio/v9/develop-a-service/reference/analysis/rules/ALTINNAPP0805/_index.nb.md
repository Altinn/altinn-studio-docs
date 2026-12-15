---
title: "ALTINNAPP0805: kode som kjører i arbeidsflytmotoren, henter brukeren fra HttpContext"
description: "En hook, en systemoppgave eller annen kode som appen kjører i arbeidsflytmotoren, henter brukeren fra HTTP-konteksten"
weight: 85
---

Denne feilen stopper bygget når kode som appen kjører i arbeidsflytmotoren, henter brukeren fra HTTP-konteksten.
Det gjelder `HttpContext.User`, `Authorization`-headeren, `HttpContext.GetTokenAsync`, `UserHelper.GetUserContext`,
`AuthenticationHelper.GetUserId`, `IUserTokenProvider.GetUserToken` og `JwtTokenUtil.GetTokenFromContext`.

Appen kjører denne koden i arbeidsflytmotoren:

- `DataCreation` i en `IInstantiationProcessor`, når en oppgave starter, også ved instansiering
- `IOnTaskStartingHandler`, `IOnTaskEndingHandler`, `IOnTaskAbandoningHandler` og `IOnProcessEndedHandler`
- `IServiceTask`, `IProcessTask` og metoder som tar en `StageContext`
- `ISigneeProvider`, `IEFormidlingMetadata`, `IEFormidlingReceivers`, `IFiksArkivPayloadGenerator` og
  `IFiksArkivMessageHandler`

Regelen ser også på konstruktøren til klassen og på metoder i samme klasse som denne koden kaller, men ikke på
metoder i andre klasser.

Koden kjører i et kall fra arbeidsflytmotoren, ikke i forespørselen fra brukeren. HTTP-konteksten har da verken
brukeren eller brukerens token, så koden finner ingen bruker, eller den feiler. Uten denne regelen ville en v8-app med
slik kode bygge uten feil etter oppgraderingen, og feilen ville først vise seg når appen kjører.

Kategori `Authorization`, alvorlighetsgrad **feil**.

Hent brukeren fra `IAuthenticationContext` i stedet. I arbeidsflytmotoren er `Current` en `Authenticated.App`, og
`OnBehalfOf` viser hvem som startet arbeidet: en bruker (`InitiatingClient.User`), en systembruker eller tjenesteeieren.

```csharp
int? userId = authenticationContext.Current switch
{
    Authenticated.User user => user.UserId, // forespørselen fra brukeren
    Authenticated.App app => (app.OnBehalfOf as InitiatingClient.User)?.UserId, // arbeidsflytmotoren
    _ => null,
};
```

Se [hvordan du bruker `IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#informasjon-i-appen).
