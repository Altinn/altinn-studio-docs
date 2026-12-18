---
title: Hvordan forhåndsutfylle og/eller prosessere data
linktitle: Dataprosessering
description: Følg stegene i denne guiden for å forhåndsutfylle data og/eller gjøre beregninger og annen dataprosessering for en stateless app.
weight: 3
tags: [Reviewed]
---

## Før du starter

Denne guiden tar utgangspunkt i at du har satt opp en stateless app, som beskrevet i [guide for oppsett av stateless app]({{< relref "/altinn-studio/v9/develop-a-service/process/stateless/how-to/configure-stateless" >}}).

## 1. Forhåndsutfylle data (valgfritt)

Forhåndsutfylling med `prefill.json` setter du opp på samme måte som i andre apper.
Se [Forhåndsutfylling]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill" >}}).
Appen kjører forhåndsutfyllingen før dataprosesseringen.
Egendefinert forhåndsutfylling med `DataCreation` kjører ikke i stateless-visningen, fordi appen ikke oppretter en instans. Fyll ut data i `ProcessDataRead` i steg 2 i stedet.

## 2. Lage en dataprosessor

Lag en klasse som arver fra `GenericDataProcessor<TModel>`, der `TModel` er datamodellen til stateless-visningen.
Appen kjører `ProcessDataRead` første gang skjemaet laster, og hver gang brukeren endrer noe.

Eksempelet fyller ut feltene `Fornavn` og `Etternavn` i datamodellen `StatelessV1`.
Bytt ut `StatelessV1`, `Fornavn` og `Etternavn` med klassen og feltene i din egen datamodell.

{{< code-title >}}
App/logic/StatelessProsessor.cs
{{< /code-title >}}

```c#
using Altinn.App.Core.Features.DataProcessing;
using Altinn.App.Models.StatelessV1; // Navnerommet til datamodellen din, vanligvis Altinn.App.Models.<modellnavn>
using Altinn.Platform.Storage.Interface.Models;

namespace Altinn.App.Logic;

public class StatelessProsessor : GenericDataProcessor<StatelessV1>
{
    public override Task ProcessDataRead(Instance instance, Guid? dataId, StatelessV1 model, string? language)
    {
        // Her kan du gjøre det du ønsker, for eksempel et API-kall
        // hvis tjenesten skal oppføre seg som en innsynstjeneste.
        model.Fornavn = "Test";
        model.Etternavn = "Testesten";
        return Task.CompletedTask;
    }

    public override Task ProcessDataWrite(Instance instance, Guid? dataId, StatelessV1 model, StatelessV1? previousModel, string? language) =>
        Task.CompletedTask;
}
```

`ProcessDataWrite` kjører ikke i stateless-visningen, fordi den ikke lagrer data. Metoden må likevel være med, men den kan stå tom.

## 3. Registrere prosessoren

Registrer prosessoren i `RegisterCustomAppServices` i `App/Program.cs`, og legg til `using` for navnerommet til klassen øverst i filen:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```c#
using Altinn.App.Logic;

// ...

services.AddTransient<IDataProcessor, StatelessProsessor>();
```
