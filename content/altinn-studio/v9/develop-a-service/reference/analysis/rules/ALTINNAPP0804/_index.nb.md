---
title: "ALTINNAPP0804: kode som kjører for alle som leser skjemaet, krever en bruker"
description: "ProcessDataRead eller en options-provider kaller UserHelper.GetUserContext eller caster kalleren til Authenticated.User"
weight: 84
---

Bygget gir denne advarselen når en av disse metodene kaller `UserHelper.GetUserContext` eller caster kalleren til
`Authenticated.User`:

- `ProcessDataRead` i en `IDataProcessor` eller `GenericDataProcessor`
- `GetAppOptions` i en `IAppOptionsProvider`
- `GetInstanceAppOptions` i en `IInstanceAppOptionsProvider`

Det gjelder også når metoden overstyrer en av disse i en base-klasse i appen.

Appen kjører disse metodene for alle som leser skjemaet, også for tjenesteeieren. Appen lager PDF-er som
tjenesteeier. `GetUserContext` kaster et unntak når kalleren ikke er en bruker, og castingen feiler på samme måte. Da
får ikke appen laget PDF-en, og PDF-oppgaven feiler hver gang den prøver på nytt.

Regelen ser bare på koden i selve metoden, ikke på metodene den kaller.

Kategori `Authorization`, alvorlighetsgrad **advarsel**.

Sjekk kalleren først, og hopp over det som krever en bruker når kalleren er noe annet:

```csharp
if (authenticationContext.Current is Authenticated.User user)
{
    var details = await user.LoadDetails();
    // Bruk details her
}
```

Se [Appen lager PDF-en som tjenesteeier]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#appen-lager-pdf-en-som-tjenesteeier).
