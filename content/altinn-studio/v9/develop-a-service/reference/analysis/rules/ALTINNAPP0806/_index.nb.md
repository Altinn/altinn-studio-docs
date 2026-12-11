---
title: "ALTINNAPP0806: kode som kjører i arbeidsflytmotoren, forventer at kalleren er en bruker"
description: "Kode som appen kjører i arbeidsflytmotoren, sjekker om kalleren er Authenticated.User uten å håndtere Authenticated.App"
weight: 86
---

Denne feilen stopper bygget når kode som appen kjører i arbeidsflytmotoren, sjekker om kalleren er
`Authenticated.User`, eller caster den til denne typen. Det gjelder `is`, `as`, en cast og `switch`-mønstre. Regelen
ser på den samme koden som
[ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}).

I arbeidsflytmotoren er `IAuthenticationContext.Current` alltid `Authenticated.App`, aldri `Authenticated.User`. En
sjekk på brukeren slår derfor aldri til, så koden hopper over det den skulle gjøre uten å si fra. En cast til
`Authenticated.User` feiler.

Regelen melder ikke fra om en metode som også sjekker `Authenticated.App`, for eksempel i en `switch` som håndterer
begge. Da virker koden både i forespørselen fra brukeren og i arbeidsflytmotoren.

Kategori `Authorization`, alvorlighetsgrad **feil**.

Håndter også `Authenticated.App`, og hent brukeren fra `OnBehalfOf`:

```csharp
switch (authenticationContext.Current)
{
    case Authenticated.User user:
        // Forespørselen fra brukeren
        break;
    case Authenticated.App { OnBehalfOf: InitiatingClient.User user }:
        // Arbeidsflytmotoren, startet av en bruker
        break;
}
```

Se [hvordan du bruker `IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#informasjon-i-appen).
