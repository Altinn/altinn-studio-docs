---
title: Events
description: How the app sends events to Altinn Events.
toc: true
weight: 400
---

## Turn on the app's events {#activate-generation-of-events-in-your-application}

By default, the app sends no events. Turn them on in the section _AppSettings_:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
"RegisterEventsWithEventsComponent": true
```

The app then sends these events:

| Event | When the app sends it |
| --- | --- |
| `app.instance.created` | When the app has created an instance. |
| `app.instance.substatus.changed` | When the service owner has changed the instance's substatus. |
| `app.instance.process.movedTo.<task ID>` | When the process moves on to a new task, for example `app.instance.process.movedTo.Task_2`. The app does not send it for the first task when it creates the instance. |
| `app.instance.process.completed` | When the process has ended. |

## Send your own events {#pushing-self-defined-events-into-your-application}

The service `IEventsClient` in the namespace `Altinn.App.Core.Internal.Events` sends an event with a type you choose. Take it in the constructor of your class, as in the example below. `IEventsClient` sends the event even when `RegisterEventsWithEventsComponent` is `false`.

The method `AddEvent` takes the event type and the instance. It sends the token from the request the app is handling, so call it from code that runs during a request, such as a [process hook]({{< relref "/altinn-studio/v8/reference/configuration/process/pre-post-hooks" >}}).

### Code example

The example sends the event `app.test.event` when the process moves on from the task `Task_1`.

1. Create a class that implements `IProcessTaskEnd`:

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

    The app calls `End` for every task that ends, so the code checks `taskId`.

    The app calls `End` before it stores that the process has moved on. If a later step fails, the instance stays in the task, but the app has already sent the event, and sends it again when the user retries. Use `app.instance.process.movedTo.<task ID>` to know that the process has moved on, since the app sends it only after it has stored the move.

2. Register the class in `RegisterCustomAppServices`:

    {{< code-title >}}
    App/Program.cs
    {{< /code-title >}}

    ```cs
    services.AddTransient<IProcessTaskEnd, SendEventOnTaskEnd>();
    ```

    Also add `using Altinn.App.Core.Features;` and `using Altinn.App.Logic;` at the top of the file.

3. The app now sends the event when the process moves on from `Task_1`.
[Test the app locally]({{< relref "/altinn-studio/v8/guides/development/local-dev#local-testing" >}}) before you deploy it to a test environment.
