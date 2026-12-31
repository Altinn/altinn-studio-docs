---
title: SMS
description: How to create custom SMS notifications for apps.
weight: 400
---

{{% notice warning %}}
`ISmsNotificationClient` is obsolete. It uses an Altinn Notifications endpoint that is being removed. Use `INotificationOrderClient` instead. It orders both email and SMS, and arrived in version 8.11.0 of `Altinn.App.Core`. Use version [[FIX BEFORE MERGE: first v8 version of Altinn.App.Core with Altinn/app-lib-dotnet#1918]] or later for SMS, though: before it, an SMS can go out at night, and Altinn Notifications refuses an SMS with `SendingTimePolicy.Anytime`. The [v9 documentation](/nb/altinn-studio/v9/develop-a-service/integration/notifications/sms/) shows how to build the order. The interface and models in the example are also available in v8. Hooks in v8 have no `context.StepId`, so build the `IdempotencyId` from the instance id and something that tells the orders apart, such as `$"{instance.Id}-form-started-sms"`. The app then orders once per instance and order, even when the process returns to the task.
{{% /notice %}}

## Activate generation of SMS notifications in your application

The SMS client is automatically added to the application. To use it, inject the `IEmailNotificationClient`-interface. 
The interface defines a method used to order an email notification from the [Altinn Notifications](https://github.com/Altinn/altinn-notifications) API.

### Code example

Below we see an example of trying to send a SMS notification when a user starts to fill out a form, by using the `IProcessTaskStart` interface.

```csharp file=SmsOnStart.cs
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Internal.Notifications.Sms;
using Altinn.App.Core.Models.Notifications.Sms;
using Altinn.Platform.Storage.Interface.Models;
using Microsoft.Extensions.Logging;

namespace Altinn.App.Core;

public class SmsOnStart(ILogger<SmsOnStart> logger, ISmsNotificationClient smsNotificationClient)
    : IProcessTaskStart
{
    public async Task Start(string taskId, Instance instance, Dictionary<string, string> prefill)
    {
        // "Task_1" is the name of the schema step in the bpmn process
        if (taskId != "Task_1")
            return;

        try
        {
            var order = new SmsNotification
            {
                SenderNumber = "<sender>",
                Body = "You started filling out a form",
                SendersReference = "<my-schema-ref>",
                Recipients = [new("0047XXXXXXXX")],
            };
            using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
            var orderResult = await smsNotificationClient.Order(order, default);
            logger.LogInformation(
                "Task started, SMS sent to {MobileNumber} - OrderId={OrderId}",
                order.Recipients[0].MobileNumber,
                orderResult.OrderId
            );
        }
        catch (SmsNotificationException e)
        {
            logger.LogError(e, "Error sending SMS on task start");
        }
    }
}
```

Then we have to register the `SmsOnStart` class as `IProcessTaskStart` in `Program.cs`.

```csharp file=Program.cs
using Altinn.App.Core;
using Altinn.App.Core.Features;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddSingleton<IProcessTaskStart, SmsOnStart>();
}
```
