---
title: Hvordan forhåndsutfylle og/eller prosessere data
linktitle: Dataprosessering
description: Følg stegene i denne guiden for å forhåndsutfylle data og/eller gjøre beregninger og annen dataprosessering for en stateless app.
weight: 3
tags: [needsReview]
---

## Før du starter

## 1. Implementer dataprosessering

Eksempelet under fyller ut datamodellen `StatelessV1`. Prosessoren arver fra `GenericDataProcessor<TModel>`, som bare kjører metodene for datamodellen du oppgir:

```c#
using Altinn.App.Core.Features.DataProcessing;
using Altinn.App.Models; // Navnerommet til datamodellen din
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic;

public class StatelessProsessor : GenericDataProcessor<StatelessV1>
{
    public override Task ProcessDataRead(
        Instance instance,
        Guid? dataId,
        StatelessV1 model,
        string? language)
    {
        // Her kan du gjøre det du ønsker, for eksempel et API-kall
        // hvis tjenesten skal oppføre seg som en innsynstjeneste.
        model.Fornavn = "Test";
        model.Etternavn = "Testesten";
        return Task.CompletedTask;
    }

    // Kjører aldri i en stateless app, fordi appen ikke lagrer noe.
    public override Task ProcessDataWrite(
        Instance instance,
        Guid? dataId,
        StatelessV1 model,
        StatelessV1? previousModel,
        string? language) => Task.CompletedTask;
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

[Dokumentasjonen om dataprosessering]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}) forklarer `ProcessDataRead` nærmere.
