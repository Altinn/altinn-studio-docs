---
title: "ALTINNAPP0806: kode som kjører i arbeidsflytmotoren, forventer en annen kaller enn appen"
description: "Kode som appen kjører i arbeidsflytmotoren, sjekker om kalleren for eksempel er Authenticated.User, uten å håndtere Authenticated.App"
weight: 86
---

Denne feilen stopper bygget når kode som appen kjører i arbeidsflytmotoren, sjekker om kalleren er
`Authenticated.User`, `Authenticated.SystemUser`, `Authenticated.Org` eller `Authenticated.ServiceOwner`, eller caster
den til en av disse typene. Det gjelder `is`, `as`, en cast og `switch`-mønstre. Regelen ser på den samme koden som
[ALTINNAPP0805]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}).

I arbeidsflytmotoren er `IAuthenticationContext.Current` alltid `Authenticated.App`. En sjekk på en av de andre typene
slår derfor aldri til, så koden hopper over det den skulle gjøre uten å si fra. En cast til en av dem feiler.
Sjekker på `Authenticated.None` og `Authenticated.Unknown` er unntatt, siden de fanger opp en kaller som mangler
eller ikke gjenkjennes.

Regelen melder ikke fra om en metode som også sjekker `Authenticated.App`, for eksempel i en `switch` som håndterer
begge. Da kan koden virke både i forespørselen fra brukeren og i arbeidsflytmotoren, så lenge den håndterer alle som
kan ha startet arbeidet.

Kategori `Authorization`, alvorlighetsgrad **feil**.

Håndter også `Authenticated.App`, og hent den som startet arbeidet, fra `OnBehalfOf`. Det er en
`InitiatingClient.User`, en `InitiatingClient.SystemUser` eller en `InitiatingClient.ServiceOwner`:

```csharp
switch (authenticationContext.Current)
{
    case Authenticated.User user:
        // Forespørselen fra brukeren
        break;
    case Authenticated.App { OnBehalfOf: InitiatingClient.User user }:
        // Arbeidsflytmotoren, startet av en bruker
        break;
    case Authenticated.App:
        // Arbeidsflytmotoren, startet av en systembruker eller tjenesteeieren
        break;
}
```

Se [hvordan du bruker `IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#informasjon-i-appen).
