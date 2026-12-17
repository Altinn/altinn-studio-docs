---
title: Prosesshandlinger
linktitle: Prosesshandlinger
description: Slik gir du brukere rett til å utføre prosesshandlinger, og slik kjører du egen kode når de gjør det.
tags: [altinn-apps, process, bpmn, gateway, action, actions, Reviewed]
toc: true
weight: 10
aliases:
  - /altinn-studio/v9/develop-a-service/reference/process/actions/process-actions/
---

En prosesshandling flytter vanligvis prosessen videre til neste oppgave når den lykkes. Unntaket er `pay`, som bare starter betalingen. Du kan kjøre egen kode før prosessen flytter seg, og styre hvem som kan utføre hver handling.

## Ferdig definerte handlinger

### write
Gir rett til å endre data i appen og til å sende inn dataoppgaver og tilbakemeldingsoppgaver.

### confirm
Brukeren bekrefter i en bekreftelsesoppgave.

### sign
Brukeren signerer. Appen lager et signaturobjekt ut fra oppsettet av oppgaven. Se [Signering]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}}).

### pay
Starter betalingen i en betalingsoppgave, men flytter ikke prosessen. Når betalingen er fullført, flytter `confirm` prosessen videre. Se [Betaling]({{< relref "/altinn-studio/v9/develop-a-service/process/payment" >}}).

### reject
Brukeren avviser og forlater oppgaven, for eksempel for å gå tilbake til utfyllingen. Appen validerer ikke dataene, og den kjører ikke en `IUserAction` for denne handlingen. `reject` må stå på oppgaven i `process.bpmn`, og du må bruke en gateway til å styre hvor prosessen skal gå. Se [hvordan du styrer flyten med brukerhandlingen]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/flowcontrol" >}}).

## Lage en egendefinert handling

Eksemplene viser hvordan du lager handlingen `myProcessAction` i oppgaven `Task_1`. Bruk det samme navnet i prosessen, i policyen og i koden.

### 1. Legg til handlingen i prosessen

Legg handlingen til i `altinn:actions` på oppgaven:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml {hl_lines=["7-9"]}
<bpmn:task id="Task_1" name="Utfylling">
  <bpmn:incoming>Flow1</bpmn:incoming>
  <bpmn:outgoing>Flow2</bpmn:outgoing>
  <bpmn:extensionElements>
    <altinn:taskExtension>
      <altinn:taskType>data</altinn:taskType>
      <altinn:actions>
        <altinn:action>myProcessAction</altinn:action>
      </altinn:actions>
    </altinn:taskExtension>
  </bpmn:extensionElements>
</bpmn:task>
```

`processAction` er standardtypen, så du trenger ikke å oppgi `type`.

### 2. Gi brukerne rett til å utføre handlingen

Brukeren må ha rett til både handlingen din og handlingen som hører til oppgavetypen. I en dataoppgave må brukeren altså ha både `myProcessAction` og `write`. I en bekreftelsesoppgave er det `myProcessAction` og `confirm`.

Regelen nedenfor gir brukere med rollen `DAGL` rett til å utføre `myProcessAction` i `Task_1`:

{{< code-title >}}
App/config/authorization/policy.xml
{{< /code-title >}}

```xml
<!-- Beginning of policy.xml definition omitted for brevity -->
    <xacml:Rule RuleId="urn:altinn:example:ruleid:2" Effect="Permit">
        <xacml:Description>Rule that defines that user with role DAGL can execute myProcessAction for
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
                        <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">myProcessAction</xacml:AttributeValue>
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
App/logic/MyProcessAction.cs
{{< /code-title >}}

```csharp
using System.Threading.Tasks;
using Altinn.App.Core.Features;
using Altinn.App.Core.Models.UserAction;
using Microsoft.Extensions.Logging;

namespace Altinn.App.Logic;

public class MyProcessAction(ILogger<MyProcessAction> logger) : IUserAction
{
    public string Id => "myProcessAction";

    public Task<UserActionResult> HandleAction(UserActionContext context)
    {
        logger.LogInformation("UserId: {UserId}, InstanceId: {InstanceId}", context.UserId, context.Instance.Id);
        return Task.FromResult(UserActionResult.SuccessResult());
    }
}
```

`context.UserId` er `null` når det ikke er en person som utfører handlingen, for eksempel når det er en systembruker.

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
    services.AddTransient<IUserAction, MyProcessAction>();
}
```

Glemmer du dette, kjører ikke koden. Prosessen går likevel videre, og du får ingen feilmelding.

### 5. Utfør handlingen

Send navnet på handlingen når du flytter prosessen videre med API-et:

```http
PUT {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process/next
Content-Type: application/json

{
  "action": "myProcessAction"
}
```

Komponenten [ActionButton]({{< relref "/altinn-studio/v9/develop-a-service/components/ActionButton" >}}) støtter bare `instantiate`, `confirm`, `sign` og `reject`, ikke egendefinerte handlinger. Skal brukeren kjøre egen kode fra en knapp i skjemaet, kan du lage en [serverhandling]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/actions/serveraction" >}}). Den flytter ikke prosessen.

## Resultatet av handlingen

- Returnerer koden `UserActionResult.SuccessResult()`, lagrer appen endringene du har gjort gjennom `context.DataMutator`. Deretter validerer den oppgaven. Er dataene gyldige, går prosessen videre.
- Returnerer koden `UserActionResult.FailureResult(...)`, blir prosessen stående i oppgaven, og API-et returnerer en feil.
