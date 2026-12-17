---
title: Hvordan forhåndsutfylle og/eller prosessere data
linktitle: Dataprosessering
description: Følg stegene i denne guiden for å forhåndsutfylle data og/eller gjøre beregninger og annen dataprosessering for en stateless app.
weight: 3
tags: [needsReview]
---

## Før du starter

## 1. Implementer dataprosessering

Eksempel på en kalkulering som populerer datamodellen ved navn `StatelessV1`:

```c#
using Altinn.App.Models; // Navnerommet til datamodellen din
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic;

public class StatelessProsessor : IDataProcessor
{
    public Task ProcessDataRead(Instance instance, Guid? dataId, object data, string? language)
    {
        if (data.GetType() == typeof(StatelessV1))
        {
            StatelessV1 form = (StatelessV1) data;
            // Her kan du gjøre det du ønsker, for eksempel et API-kall
            // hvis tjenesten skal oppføre seg som en innsynstjeneste.
            form.Fornavn = "Test";
            form.Etternavn = "Testesten";
        }
        return Task.CompletedTask;
    }

    public Task ProcessDataWrite(Instance instance, Guid? dataId, object data, object? previousData, string? language) =>
        Task.CompletedTask;
}
```

Registrer prosessoren i `RegisterCustomAppServices` i `App/Program.cs`, og legg til `using` for navnerommet til klassen øverst i filen:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```c#
using Altinn.App.Logic;

// ...

services.AddTransient<IDataProcessor, StatelessProsessor>();
```
