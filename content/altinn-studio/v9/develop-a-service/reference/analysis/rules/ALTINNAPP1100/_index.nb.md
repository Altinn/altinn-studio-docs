---
title: "ALTINNAPP1100: ValidationIssue setter Field uten DataElementId eller RowIndexes uten ComponentId"
description: "En valideringsmelding mangler egenskapen som sier hvor feltet eller raden er, og valideringen feiler når appen kjører"
weight: 200
---

Denne diagnostikken melder fra når C#-koden lager en `ValidationIssue` som setter `Field` uten
`DataElementId`, eller `RowIndexes` uten `ComponentId`. Meldingen navngir egenskapen som er satt, og
egenskapen som mangler.

Valideringen feiler med status 500 når en validator returnerer en slik melding:

- `Field` er en sti i ett av dataelementene i instansen, så appen må vite hvilket.
- `RowIndexes` er radene til komponenten i `ComponentId`, så de betyr ingenting uten den.

En melding med `ComponentId` uten `DataElementId` er tillatt. Komponenten er da i layouten til
oppgaven.

Kategori `Validation`, alvorlighetsgrad **advarsel**.

Sett egenskapen som mangler:

```csharp
new ValidationIssue
{
    Severity = ValidationIssueSeverity.Error,
    Field = "Navn",
    DataElementId = dataElement.Id,
    CustomTextKey = "validation.navn",
};

new ValidationIssue
{
    Severity = ValidationIssueSeverity.Error,
    ComponentId = "navnInput",
    RowIndexes = [rad],
    CustomTextKey = "validation.navn",
};
```

Regelen sjekker bare objektinitialiseringen. Setter koden egenskapen senere på samme variabel i
samme metode, melder den ikke fra. Setter koden den i en hjelpemetode eller på en kopi, melder den
fra likevel, og da kan du se bort fra advarselen.

I en fil med en `IFormDataValidator` eller `IDataElementValidator` melder regelen ikke fra om
`Field` uten `DataElementId`. Appen setter dataelementet disse validatorene sjekker, på meldingene
deres. `RowIndexes` uten `ComponentId` melder den fra om også der.

Se [validering i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}).
