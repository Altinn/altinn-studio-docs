---
title: Events
description: How the app sends events to Altinn Events.
toc: true
weight: 400
---

## Turn on the app's events {#activate-generation-of-events-in-your-application}

The app sends none of the default events until you turn them on. Set `RegisterEventsWithEventsComponent` to `true` in the _AppSettings_ section:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
"RegisterEventsWithEventsComponent": true
```

The app template has the setting with the value `false`. Change the value that is there.

See [which events the app then sends]({{< relref "/events/subscribe-to-events/developer-guides/process-app-events#default-altinn-app-event-types" >}}).

## Send your own events {#pushing-self-defined-events-into-your-application}

With `IEventsClient`, in the `Altinn.App.Core.Internal.Events` namespace, you can send an event with a type you choose. Add it as a constructor parameter of your class, as in the example below. `IEventsClient` sends the event even when `RegisterEventsWithEventsComponent` is `false`.

The `AddEvent` method takes the event type and the instance. It sends the token from the request the app is handling, so call it from code that runs during a request, such as a [process hook]({{< relref "/altinn-studio/v8/reference/configuration/process/pre-post-hooks" >}}).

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

    The app calls `End` before it stores that the process has moved on. If a later step fails, the instance stays in the task. The event has already gone out by then, and the app sends it again when the user retries.

    If sending fails, `AddEvent` throws a `PlatformHttpException`. The instance then stays in the task, and the user can't move on until Altinn Events accepts the event.

2. Register the class in `RegisterCustomAppServices`:

    {{< code-title >}}
    App/Program.cs
    {{< /code-title >}}

    ```cs
    services.AddTransient<IProcessTaskEnd, SendEventOnTaskEnd>();
    ```

    Also add `using Altinn.App.Core.Features;` and `using Altinn.App.Logic;` at the top of the file.

3. [Test the app locally]({{< relref "/altinn-studio/v8/guides/development/local-dev#local-testing" >}}) before you deploy it to a test environment.
