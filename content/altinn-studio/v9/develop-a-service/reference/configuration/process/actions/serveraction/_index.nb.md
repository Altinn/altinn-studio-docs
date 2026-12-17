---
title: Serverhandlinger
linktitle: Serverhandlinger
description: Slik lager du serverhandlinger som brukeren kan utføre med en knapp eller gjennom API-et.
toc: true
tags: [Reviewed]
weight: 20
aliases:
  - /altinn-studio/v9/develop-a-service/reference/process/actions/serveraction/
---

## Oversikt

En serverhandling er kode på serveren som brukeren kan kjøre med en knapp i skjemaet eller med en API-forespørsel. Den ligner på en [prosesshandling]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/actions/process-actions" >}}), men flytter ikke prosessen videre.

Du knytter serverhandlingen til én eller flere oppgaver i prosessen og gir brukerne rett til å utføre den. Bruk det samme navnet i prosessen, i policyen, i koden og på knappen.

## Lage en serverhandling

### 1. Legg til handlingen i prosessen

Legg handlingen til på oppgaven, og sett `type` til `serverAction`. Her heter handlingen `myServerAction`:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<!-- Beginning of process definition omitted for brevity -->
        <bpmn:task id="Task_1" name="Utfylling">
            <bpmn:incoming>SequenceFlow_1</bpmn:incoming>
            <bpmn:outgoing>SequenceFlow_2</bpmn:outgoing>
            <bpmn:extensionElements>
                <altinn:taskExtension>
                    <altinn:taskType>data</altinn:taskType>
                    <altinn:actions>
                        <altinn:action type="serverAction">myServerAction</altinn:action>
                    </altinn:actions>
                </altinn:taskExtension>
            </bpmn:extensionElements>
        </bpmn:task>
<!-- End of process definition omitted for brevity -->
```

### 2. Gi brukerne rett til å utføre handlingen

Regelen nedenfor gir brukere med rollen `DAGL` rett til å utføre `myServerAction` når prosessen er i `Task_1`:

{{< code-title >}}
App/config/authorization/policy.xml
{{< /code-title >}}

```xml
<!-- Beginning of policy.xml definition omitted for brevity -->
    <xacml:Rule RuleId="urn:altinn:example:ruleid:2" Effect="Permit">
        <xacml:Description>Rule that defines that user with role DAGL can execute myServerAction for
            [ORG]/[APP] when it is in Task_1
        </xacml:Description>
        <xacml:Target>
            <xacml:AnyOf>
                <xacml:AllOf>
                    <xacml:Match MatchId="urn:oasis:names:tc:xacml:3.0:function:string-equal-ignore-case">
                        <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">DAGL</xacml:AttributeValue>
                        <xacml:AttributeDesignator AttributeId="urn:altinn:rolecode"
                                                   Category="urn:oasis:names:tc:xacml:1.0:subject-category:access-subject"
                                                   DataType="http://www.w3.org/2001/XMLSchema#string"
                                                   MustBePresent="false"/>
                    </xacml:Match>
                </xacml:AllOf>
            </xacml:AnyOf>
            <xacml:AnyOf>
                <xacml:AllOf>
                    <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                        <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">[ORG]</xacml:AttributeValue>
                        <xacml:AttributeDesignator AttributeId="urn:altinn:org"
                                                   Category="urn:oasis:names:tc:xacml:3.0:attribute-category:resource"
                                                   DataType="http://www.w3.org/2001/XMLSchema#string"
                                                   MustBePresent="false"/>
                    </xacml:Match>
                    <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                        <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">[APP]</xacml:AttributeValue>
                        <xacml:AttributeDesignator AttributeId="urn:altinn:app"
                                                   Category="urn:oasis:names:tc:xacml:3.0:attribute-category:resource"
                                                   DataType="http://www.w3.org/2001/XMLSchema#string"
                                                   MustBePresent="false"/>
                    </xacml:Match>
                    <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                        <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">Task_1</xacml:AttributeValue>
                        <xacml:AttributeDesignator AttributeId="urn:altinn:task"
                                                   Category="urn:oasis:names:tc:xacml:3.0:attribute-category:resource"
                                                   DataType="http://www.w3.org/2001/XMLSchema#string"
                                                   MustBePresent="false"/>
                    </xacml:Match>
                </xacml:AllOf>
            </xacml:AnyOf>
            <xacml:AnyOf>
                <xacml:AllOf>
                    <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                        <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">myServerAction</xacml:AttributeValue>
                        <xacml:AttributeDesignator AttributeId="urn:oasis:names:tc:xacml:1.0:action:action-id"
                                                   Category="urn:oasis:names:tc:xacml:3.0:attribute-category:action"
                                                   DataType="http://www.w3.org/2001/XMLSchema#string"
                                                   MustBePresent="false"/>
                    </xacml:Match>
                </xacml:AllOf>
            </xacml:AnyOf>
        </xacml:Target>
    </xacml:Rule>
<!-- End of policy.xml definition omitted for brevity -->
```

### 3. Skriv koden

Lag en klasse som implementerer `Altinn.App.Core.Features.IUserAction`. `Id` må være det samme som navnet på handlingen i prosessen. Dette eksempelet logger bruker-ID-en og instans-ID-en:

{{< code-title >}}
App/logic/MyServerAction.cs
{{< /code-title >}}

```csharp
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models.UserAction;
using Microsoft.Extensions.Logging;

namespace Altinn.App.Logic;

public class MyServerAction(ILogger<MyServerAction> logger) : IUserAction
{
    public string Id => "myServerAction";

    public Task<UserActionResult> HandleAction(UserActionContext context)
    {
        logger.LogInformation("UserId: {UserId}, InstanceId: {InstanceId}", context.UserId, context.Instance.Id);
        return Task.FromResult(UserActionResult.SuccessResult());
    }
}
```

`context.UserId` er bare satt når en person utfører handlingen. Hvis for eksempel en systembruker utfører handlingen, er den `null`. Bruk `context.Authentication` hvis du trenger å vite hvem som utførte handlingen.

Skal koden lese eller endre skjemadata, bruker du `context.DataMutator`. Da lagrer appen endringene og oppdaterer skjemaet for brukeren.

### 4. Registrer klassen

Registrer klassen som `IUserAction` i `Program.cs`:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
using Altinn.App.Core.Features;
using Altinn.App.Logic;

// ...

void RegisterCustomAppServices(IServiceCollection services, IConfiguration config, IWebHostEnvironment env)
{
    services.AddTransient<IUserAction, MyServerAction>();
}
```

### 5. Legg til en knapp i skjemaet

Bruk komponenten [CustomButton]({{< relref "/altinn-studio/v9/develop-a-service/components/CustomButton" >}}), og sett `id` i `actions` til navnet på handlingen. Knappen er bare aktiv når handlingen står på oppgaven i prosessen og brukeren har rett til å utføre den.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "my-button",
  "type": "CustomButton",
  "textResourceBindings": {
    "title": "my-button.title"
  },
  "actions": [
    {
      "id": "myServerAction",
      "type": "ServerAction"
    }
  ]
}
```

## Resultatet av handlingen

`HandleAction` returnerer en `UserActionResult`. Bruk en av disse metodene for å lage resultatet:

- `UserActionResult.SuccessResult()`: Handlingen lyktes. Du kan også be skjemaet bytte side, for eksempel med `UserActionResult.SuccessResult([ClientAction.NextPage()])`.
- `UserActionResult.FailureResult(new ActionError { Message = "..." })`: Handlingen mislyktes, og API-et returnerer en feil. `CustomButton` viser `Message` til brukeren. Det kan være en tekstnøkkel. `errorType` bestemmer statuskoden, for eksempel `ProcessErrorType.BadRequest` for 400. Standard er 500.
- `UserActionResult.RedirectResult(uri)`: API-et returnerer adressen i `redirectUrl`. `CustomButton` sender ikke brukeren dit, så dette er bare nyttig for klienter som leser svaret selv.
