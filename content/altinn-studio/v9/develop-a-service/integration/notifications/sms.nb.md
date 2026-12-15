---
title: SMS
description: Slik sender du SMS til brukere fra appen din.
weight: 20
tags: [Reviewed]
---

## Aktivere SMS-varsling i appen din

Varslingsklienten er allerede registrert i appen. Du bruker den ved å ta inn grensesnittet `INotificationOrderClient` i konstruktøren til klassen din.
Grensesnittet har metoden `Order`, som bestiller et varsel fra [Altinn Varslinger-API-et]({{< relref "/notifications" >}}). Den samme klienten sender både e-post og SMS. Mottakeren du oppgir i bestillingen, bestemmer kanalen.

{{% notice warning %}}
`ISmsNotificationClient` er fjernet i v9. Den brukte et endepunkt i Altinn Varslinger som blir fjernet. Brukte appen din `ISmsNotificationClient` i v8, bytter du til `INotificationOrderClient` slik eksempelet nedenfor viser.
{{% /notice %}}

### Kodeeksempel

Nedenfor ser du et eksempel der appen sender en SMS-varsling når brukeren har begynt å fylle ut skjemaet. Eksempelet bruker en [prosess-hook]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}) som implementerer `IOnTaskStartingHandler`.

Prosessen kan kjøre hooken på nytt hvis den feiler. Bruk derfor `context.StepId` som `IdempotencyId`. Id-en er den samme ved hvert forsøk, så Altinn Varslinger oppretter bare én bestilling selv om hooken kjører flere ganger.

Bestiller hooken mer enn ett varsel, gir du hver bestilling sin egen id, for eksempel `$"{context.StepId}-sms"`. Det gjelder også når to klasser for samme hook og oppgave bestiller hvert sitt varsel, for de får samme `StepId`. Altinn Varslinger svarer med den første bestillingen når den får en id den har sett før. [Gjøre hooken trygg å kjøre om igjen]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks#gjøre-hooken-trygg-å-kjøre-om-igjen" >}}) forklarer nøkkelen.

Eksempelet setter ikke `RequestedSendTime`, så Altinn Varslinger sender SMS-en så snart den kan. Vil du at SMS-en skal gå senere, setter du `RequestedSendTime` til et tidspunkt frem i tid, i UTC. Før versjon [[FIX BEFORE MERGE: første v9-versjon av Altinn.App.Core med Altinn/altinn-studio#22532]] avviser Altinn Varslinger en bestilling uten `RequestedSendTime`.

```csharp file=SmsOnStart.cs
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Features.Process;
using Altinn.App.Core.Models.Notifications.Future;
using Microsoft.Extensions.Logging;

namespace Altinn.App;

public class SmsOnStart(ILogger<SmsOnStart> logger, INotificationOrderClient notificationOrderClient)
    : IOnTaskStartingHandler
{
    // "Task_1" er id-en til skjemasteget i BPMN-prosessen
    public bool ShouldRunForTask(string taskId) => taskId == "Task_1";

    public async Task<HandlerResult> Execute(OnTaskStartingContext context)
    {
        var order = new NotificationOrderRequest
        {
            // Samme id ved hvert forsøk, slik at et nytt forsøk ikke sender SMS-en på nytt
            IdempotencyId = context.StepId.ToString(),
            SendersReference = "<min-skjema-ref>",
            Recipient = new NotificationRecipient
            {
                RecipientSms = new RecipientSms
                {
                    PhoneNumber = "+47XXXXXXXX",
                    Settings = new SmsSendingOptions
                    {
                        Sender = "<avsender>",
                        Body = "Du har begynt å fylle ut skjemaet",
                    },
                },
            },
        };

        try
        {
            var orderResult = await notificationOrderClient.Order(order, context.CancellationToken);
            logger.LogInformation(
                "Task started, SMS ordered - OrderChainId={OrderChainId}, ShipmentId={ShipmentId}",
                orderResult.OrderChainId,
                orderResult.Notification.ShipmentId
            );
        }
        catch (NotificationOrderException e)
        {
            // Prosessen går videre selv om SMS-en ikke ble bestilt
            logger.LogError(e, "Error ordering SMS on task start");
        }

        return HandlerResult.Success();
    }
}
```

I eksempelet går prosessen videre selv om bestillingen feiler. Skal prosessen heller vente og prøve på nytt, returnerer du `HandlerResult.FailedRetryable("melding")` i `catch`-blokken. Da venter prosessen til bestillingen lykkes, og den stopper hvis alle forsøkene feiler.

Altinn Varslinger sender SMS bare på dagtid, med mindre du setter `SendingTimePolicy = SendingTimePolicy.Anytime` i `SmsSendingOptions`. En SMS du bestiller utenfor dagtid, sender Altinn Varslinger når dagtiden begynner igjen.

Deretter må du registrere klassen `SmsOnStart` som `IOnTaskStartingHandler` i `Program.cs`.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp file=Program.cs
using Altinn.App;
using Altinn.App.Core.Features.Process;

void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddTransient<IOnTaskStartingHandler, SmsOnStart>();
}
```

## Sende til en person eller en virksomhet

Du trenger ikke kjenne telefonnummeret til mottakeren. Oppgir du et fødselsnummer i `RecipientPerson`, henter Altinn Varslinger kontaktinformasjonen fra Kontakt- og reservasjonsregisteret. Oppgir du et organisasjonsnummer i `RecipientOrganization`, henter Altinn Varslinger adressene fra registeret Varslingsadresser for virksomheter. [Adresseoppslag]({{< relref "/notifications/explanation/address-lookup" >}}) forklarer hvordan oppslaget fungerer. Velg kanalen i `ChannelSchema`, og oppgi innholdet i `SmsSettings`.

Dette eksempelet bestiller SMS til personen som eier instansen. Det er bestillingen fra kodeeksempelet over, med en annen mottaker:

```csharp
var instanceOwner = context.InstanceDataMutator.Instance.InstanceOwner;

var order = new NotificationOrderRequest
{
    IdempotencyId = context.StepId.ToString(),
    SendersReference = "<min-skjema-ref>",
    Recipient = new NotificationRecipient
    {
        RecipientPerson = new RecipientPerson
        {
            NationalIdentityNumber = instanceOwner.PersonNumber,
            ChannelSchema = NotificationChannel.Sms,
            SmsSettings = new SmsSendingOptions
            {
                Sender = "<avsender>",
                Body = "Du har begynt å fylle ut skjemaet",
            },
        },
    },
};
```

Med `NotificationChannel.SmsPreferred` eller `NotificationChannel.EmailAndSms` kan varselet også gå som e-post. Da må du i tillegg oppgi `EmailSettings`. Se [E-post]({{< relref "/altinn-studio/v9/develop-a-service/integration/notifications/email" >}}).
