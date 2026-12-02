---
title: Events
description: Slik sender appen hendelser til Altinn Events.
toc: true
weight: 400
---

## Slå på hendelsene fra appen {#activate-generation-of-events-in-your-application}

Appen sender ingen av standardhendelsene før du slår dem på. Sett `RegisterEventsWithEventsComponent` til `true` i seksjonen _AppSettings_:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
"RegisterEventsWithEventsComponent": true
```

App-malen har innstillingen med verdien `false`. Endre verdien som står der.

Se [hvilke hendelser appen da sender]({{< relref "/events/subscribe-to-events/developer-guides/process-app-events#standard-altinn-app-hendelsestyper" >}}).

## Sende egne hendelser {#pushing-self-defined-events-into-your-application}

Med `IEventsClient` i namespacet `Altinn.App.Core.Internal.Events` kan du sende en hendelse med en type du velger selv. Ta den inn i konstruktøren til klassen din, som i eksempelet under. `IEventsClient` sender hendelsen også når `RegisterEventsWithEventsComponent` er `false`.

Metoden `AddEvent` tar typen til hendelsen og instansen. Den sender med tokenet fra forespørselen appen behandler. Kall den derfor fra kode som kjører under en forespørsel, for eksempel en [prosess-hook]({{< relref "/altinn-studio/v8/reference/configuration/process/pre-post-hooks" >}}).

### Kodeeksempel

Eksempelet sender hendelsen `app.test.event` når prosessen går videre fra oppgaven `Task_1`.

1. Lag en klasse som implementerer `IProcessTaskEnd`:

    {{< code-title >}}
    App/logic/SendEventOnTaskEnd.cs
    {{< /code-title >}}

    ```cs
    using System.Threading.Tasks;
    using Altinn.App.Core.Features;
    using Altinn.App.Core.Internal.Events;
    using Altinn.Platform.Storage.Interface.Models;

    namespace Altinn.App.Logic;

    public class SendEventOnTaskEnd : IProcessTaskEnd
    {
        private readonly IEventsClient _eventsClient;

        public SendEventOnTaskEnd(IEventsClient eventsClient)
        {
            _eventsClient = eventsClient;
        }

        public async Task End(string taskId, Instance instance)
        {
            if (taskId == "Task_1")
            {
                await _eventsClient.AddEvent("app.test.event", instance);
            }
        }
    }
    ```

    Appen kaller `End` for hver oppgave som slutter, så koden sjekker `taskId`.

    Appen kaller `End` før den lagrer at prosessen har gått videre. Hvis et senere steg feiler, blir instansen stående i oppgaven. Hendelsen har da allerede gått ut, og appen sender den på nytt når brukeren prøver igjen.

    Hvis sendingen feiler, kaster `AddEvent` en `PlatformHttpException`. Da blir instansen stående i oppgaven, og brukeren kommer ikke videre før Altinn Events tar imot hendelsen.

2. Registrer klassen i `RegisterCustomAppServices`:

    {{< code-title >}}
    App/Program.cs
    {{< /code-title >}}

    ```cs
    services.AddTransient<IProcessTaskEnd, SendEventOnTaskEnd>();
    ```

    Legg også til `using Altinn.App.Core.Features;` og `using Altinn.App.Logic;` øverst i filen.

3. [Test appen lokalt]({{< relref "/altinn-studio/v8/guides/development/local-dev#lokal-testing" >}}) før du deployer den til et testmiljø.
