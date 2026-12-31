---
title: Definere egne prosess-hooks
linktitle: Prosess-hooks
description: Slik kjører du egen kode når en oppgave starter, blir avsluttet eller blir avbrutt, og etter at prosessen er avsluttet.
toc: true
tags: [Reviewed]
weight: 40
---

Med prosess-hooks kan appen kjøre egen kode på faste punkter i prosessen. Det finnes fire:

| Hook | Kjører | Gjelder |
| --- | --- | --- |
| `IOnTaskStartingHandler` | når en oppgave starter | oppgavene du velger |
| `IOnTaskEndingHandler` | når en oppgave blir avsluttet, før prosessen går videre | oppgavene du velger |
| `IOnTaskAbandoningHandler` | når en oppgave blir avbrutt, for eksempel når brukeren avviser | oppgavene du velger |
| `IOnProcessEndedHandler` | etter at prosessen er avsluttet og lagret | hele instansen |

Alle grensesnittene ligger i `Altinn.App.Core.Features.Process`. Andre steder appen kan kjøre egen kode, for eksempel i gateways, systemoppgaver og handlinger, finner du i [Grensesnitt for egen kode]({{< relref "/altinn-studio/v9/develop-a-service/reference/extension-points" >}}).

## Slik fungerer hookene

Du lager en klasse som implementerer grensesnittet, og registrerer den som en transient tjeneste i `RegisterCustomAppServices` i `App/Program.cs`. Hver hook kjører som et eget steg i arbeidsflytmotoren, og metoden `Execute` får et kontekstobjekt med:

- en `IInstanceDataMutator` som du leser og endrer instansdata med
- en `CancellationToken`
- ID-en til oppgaven, for de tre oppgave-hookene
- `StepId` og `WorkflowId`, ID-ene til steget og arbeidsflyten hooken kjører i

Endringer du gjør gjennom `context.InstanceDataMutator`, blir lagret når hooken er ferdig uten feil. Skriv alle endringer gjennom den. Mens arbeidsflyten behandler instansen, avviser Storage endringer som kommer direkte gjennom `IDataClient` eller `IInstanceClient`.

Hooken kjører i arbeidsflytmotoren, ikke i forespørselen fra brukeren. `IAuthenticationContext.Current` er derfor appen selv, ikke brukeren som sendte inn, og `HttpContext` gir deg ikke brukerens språk eller pålogging.

`Execute` returnerer et `HandlerResult`:

- `HandlerResult.Success()` når alt gikk bra.
- `HandlerResult.FailedRetryable("melding")` når feilen er forbigående, for eksempel at en ekstern tjeneste ikke svarer. Plattformen prøver steget på nytt.
- `HandlerResult.FailedPermanent("melding")` når feilen ikke går over av seg selv. Plattformen prøver ikke på nytt.

Kaster `Execute` et unntak som koden din ikke håndterer, behandler plattformen det som `FailedRetryable`. Hvor ofte og hvor lenge plattformen prøver på nytt, står i [Overstyre tidsavbrudd og gjenforsøksstrategi](#overstyre-tidsavbrudd-og-gjenforsøksstrategi).

Fordi en hook kan bli kjørt flere ganger, må koden tåle det. Den skal gi samme resultat hver gang, og for eksempel ikke sende den samme e-posten eller opprette de samme dataene to ganger. Se [Gjøre hooken trygg å kjøre om igjen](#gjøre-hooken-trygg-å-kjøre-om-igjen).

## Kjøre kode når en oppgave starter

Implementer `IOnTaskStartingHandler`. `ShouldRunForTask` bestemmer hvilke oppgaver hooken gjelder for, og `Execute` inneholder koden.

{{< code-title >}}
App/logic/MyTaskStartHandler.cs
{{< /code-title >}}

```csharp
public class MyTaskStartHandler : IOnTaskStartingHandler
{
    public bool ShouldRunForTask(string taskId) => taskId == "Task_1";

    public async Task<HandlerResult> Execute(OnTaskStartingContext context)
    {
        // Les og endre data gjennom context.InstanceDataMutator

        return HandlerResult.Success();
    }
}
```

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IOnTaskStartingHandler, MyTaskStartHandler>();
```

Du kan registrere flere klasser for samme hook, også for samme oppgave. Se [Registrere flere klasser for samme hook](#registrere-flere-klasser-for-samme-hook).

[Se grensesnittet IOnTaskStartingHandler på GitHub](https://github.com/Altinn/altinn-studio/blob/main/src/App/backend/src/Altinn.App.Core/Features/Process/IOnTaskStartingHandler.cs)

## Kjøre kode når en oppgave blir avsluttet

Implementer `IOnTaskEndingHandler`. Den følger samme mønster som `IOnTaskStartingHandler`, med `Execute(OnTaskEndingContext context)`.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IOnTaskEndingHandler, MyTaskEndHandler>();
```

Hooken kjører før dataene i oppgaven blir låst, så det er siste mulighet til å endre dem. Er oppgaven den siste i prosessen, kjører hooken også før prosessen blir avsluttet. Feiler den, blir ikke prosessen avsluttet. Kode som skal kunne stoppe avslutningen, hører derfor hjemme her.

[Se grensesnittet IOnTaskEndingHandler på GitHub](https://github.com/Altinn/altinn-studio/blob/main/src/App/backend/src/Altinn.App.Core/Features/Process/IOnTaskEndingHandler.cs)

## Kjøre kode når en oppgave blir avbrutt

Implementer `IOnTaskAbandoningHandler`. Den følger samme mønster, med `Execute(OnTaskAbandoningContext context)`.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IOnTaskAbandoningHandler, MyTaskAbandoningHandler>();
```

Når brukeren avviser en oppgave, kjører denne hooken i stedet for `IOnTaskEndingHandler`. Skal koden kjøre uansett om oppgaven blir sendt videre eller avvist, trenger du begge hookene.

[Se grensesnittet IOnTaskAbandoningHandler på GitHub](https://github.com/Altinn/altinn-studio/blob/main/src/App/backend/src/Altinn.App.Core/Features/Process/IOnTaskAbandoningHandler.cs)

## Kjøre kode etter at prosessen er avsluttet

Implementer `IOnProcessEndedHandler`. Hooken kjører én gang for hele instansen, når prosessen har nådd en sluttilstand (`endEvent`) og dette er lagret. Den kjører uansett hvilken vei prosessen tok til slutten. Bruk den til kode som først skal kjøre når avslutningen er lagret, for eksempel for å varsle et eksternt system.

{{< code-title >}}
App/logic/MyProcessEndedHandler.cs
{{< /code-title >}}

```csharp
public class MyProcessEndedHandler : IOnProcessEndedHandler
{
    public async Task<HandlerResult> Execute(OnProcessEndedContext context)
    {
        // Les og endre data gjennom context.InstanceDataMutator

        return HandlerResult.Success();
    }
}
```

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddTransient<IOnProcessEndedHandler, MyProcessEndedHandler>();
```

Du kan registrere flere klasser. Se [Registrere flere klasser for samme hook](#registrere-flere-klasser-for-samme-hook). Hooken har ingen `ShouldRunForTask`, og konteksten har ingen oppgave-ID. Hvilken sluttilstand prosessen nådde, finner du i `context.InstanceDataMutator.Instance.Process.EndEvent`.

Hooken kjører før datatyper med `autoDeleteOnProcessEnd` blir slettet, så den ser alle dataene. Er `autoDeleteOnProcessEnd` slått på for hele appen, blir instansen slettet etter at hooken er ferdig.

Hooken kan ikke bekrefte instansen som mottatt for tjenesteeieren. Slå på `onProcessEnd.confirm` i stedet, så bekrefter appen etter at hooken er ferdig. Se [Bekrefte mottak når prosessen er avsluttet]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/confirm-on-process-end" >}}).

Feiler hooken, er prosessen likevel avsluttet. Instansen blir værende under behandling til arbeidsflyten blir startet på nytt fra arbeidsflytmotoren. Skal en feil kunne stoppe avslutningen, bruk `IOnTaskEndingHandler` for den siste oppgaven i stedet. Avslutter en avvisning prosessen, kjører `IOnTaskAbandoningHandler` for oppgaven i stedet.

[Se grensesnittet IOnProcessEndedHandler på GitHub](https://github.com/Altinn/altinn-studio/blob/main/src/App/backend/src/Altinn.App.Core/Features/Process/IOnProcessEndedHandler.cs)

{{% notice info %}}
`IProcessEnd` fra v8 finnes ikke i v9. Flytt koden til `IOnProcessEndedHandler`, eller til en `IOnTaskEndingHandler` for den siste oppgaven hvis den skal kjøre før avslutningen er lagret. `studioctl app upgrade v9` viser hvilke klasser og registreringer du må flytte.
{{% /notice %}}

## Registrere flere klasser for samme hook

Svarer flere klasser for samme hook `true` fra `ShouldRunForTask` for en oppgave, kjører appen alle. Registrerer du flere `IOnProcessEndedHandler`, kjører alle når prosessen er avsluttet. Klassene kjører i den rekkefølgen du registrerer dem i `Program.cs`, i det samme steget:

- En klasse ser endringene i skjemadata fra klassene som kjørte før den. Appen lagrer alle endringene samlet når den siste klassen er ferdig uten feil.
- Feiler en klasse, kjører ikke klassene etter den, og appen lagrer ingen av endringene. Feilmeldingen på steget starter med navnet på klassen som feilet. Et nytt forsøk kjører alle klassene på nytt, fra den første.
- Alle klassene får samme `StepId`. Kaller to av dem det samme systemet, kan de ikke begge bruke `StepId` alene som nøkkel. Se [Gjøre hooken trygg å kjøre om igjen](#gjøre-hooken-trygg-å-kjøre-om-igjen).

Registrer hver klasse bare én gang for samme hook. Står den samme klassen på to linjer, for eksempel `services.AddTransient<IOnTaskEndingHandler, MyTaskEndHandler>();` to ganger, starter ikke appen.

## Gjøre hooken trygg å kjøre om igjen

Plattformen kan kjøre en hook flere ganger. Kaller hooken et annet system som ikke skal få det samme kallet to ganger, bruker du `context.StepId` som nøkkel mot systemet (idempotency key). Verdien er den samme gjennom alle forsøk på steget, så mottakeren kan kjenne igjen et kall den allerede har fått.

{{< code-title >}}
App/logic/CreateCaseOnTaskEnd.cs
{{< /code-title >}}

```csharp
public class CreateCaseOnTaskEnd : IOnTaskEndingHandler
{
    // ICaseSystemClient er din egen klient mot fagsystemet.
    private readonly ICaseSystemClient _caseSystem;

    public CreateCaseOnTaskEnd(ICaseSystemClient caseSystem) => _caseSystem = caseSystem;

    public bool ShouldRunForTask(string taskId) => taskId == "Task_1";

    public async Task<HandlerResult> Execute(OnTaskEndingContext context)
    {
        // context.StepId er den samme gjennom alle forsøk på dette steget.
        await _caseSystem.CreateCase(context.StepId, context.InstanceDataMutator.Instance);

        return HandlerResult.Success();
    }
}
```

Dette bør du vite om nøkkelen:

- **Hele hooken er ett steg, også når du har registrert flere klasser for den.** Et nytt forsøk kjører hele steget på nytt, også kallene som lyktes før det som feilet. Gjør steget flere kall, fra én klasse eller flere, lager du én nøkkel for hvert kall, for eksempel av `StepId` og et navn på kallet. Da kan mottakerne skille kallene fra hverandre.
- **`WorkflowId` er ikke en nøkkel.** Alle stegene i den samme prosessovergangen har samme `WorkflowId`, så verdien skiller ikke ett kall fra et annet.
- **Et nytt besøk i oppgaven gir en ny `StepId`.** Nøkkelen hindrer bare at det samme steget gjentar kallet. Om kallet skal gå ut på nytt når prosessen kommer tilbake til oppgaven, er en faglig avgjørelse. Skal det ikke det, lagrer hooken i instansdataene at kallet er gjort, gjennom `context.InstanceDataMutator`, og sjekker det før den kaller.

Må hvert kall kjøre bare én gang, for eksempel når appen først sender noe og deretter spør etter svaret, bruker du en systemoppgave med flere arbeidssteg i stedet for en hook. Et arbeidssteg som er ferdig, kjører ikke på nytt. Se [Systemoppgaver med flere steg]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}).

## Overstyre tidsavbrudd og gjenforsøksstrategi

Alle fire hookene kan overstyre standard tidsavbrudd og gjenforsøk for steget sitt med egenskapen `StepOptions`. Setter du den ikke, gjelder standardverdiene i plattformen. De kan avvike mellom miljøene:

| Verdi | Standard | Grense |
| --- | --- | --- |
| `MaxExecutionTime` for en hook | 100 sekunder | 2 timer |
| Nye forsøk etter `FailedRetryable` eller et uhåndtert unntak | økende pause fra ett sekund, maks fem minutter mellom forsøkene, i opptil ett døgn | — |

Eksempelet under gir hooken to minutter per forsøk, og prøver på nytt opptil fem ganger med økende pause:

{{< code-title >}}
App/logic/MyTaskStartHandler.cs
{{< /code-title >}}

```csharp
public class MyTaskStartHandler : IOnTaskStartingHandler
{
    public ProcessStepOptions? StepOptions =>
        new()
        {
            MaxExecutionTime = TimeSpan.FromMinutes(2),
            RetryStrategy = ProcessStepRetryStrategy.Exponential(
                baseInterval: TimeSpan.FromSeconds(5),
                maxRetries: 5,
                maxDelay: TimeSpan.FromMinutes(1)
            ),
        };

    public bool ShouldRunForTask(string taskId) => taskId == "Task_1";

    public async Task<HandlerResult> Execute(OnTaskStartingContext context)
    {
        // Egendefinert logikk her

        return HandlerResult.Success();
    }
}
```

- `MaxExecutionTime` er hvor lenge ett forsøk får bruke før plattformen avbryter det og regner det som feilet.
- `RetryStrategy` styrer hvor mange nye forsøk plattformen gjør, og hvor lang pausen mellom dem er. Du kan velge `Exponential`, `Linear` eller `Constant`. `ProcessStepRetryStrategy.None()` slår av nye forsøk.

Felt du ikke setter, får standardverdien.

Kjører flere klasser i det samme steget, bruker steget `StepOptions` fra den første av dem som setter egenskapen, og ser bort fra det de andre setter. `MaxExecutionTime` gjelder da for alle klassene til sammen.

Systemoppgaver har ikke `StepOptions`. I en systemoppgave gir du `ProcessStepOptions` til hvert steg når du setter sammen oppgaven, og standard tidsavbrudd er lengre. Se [Lage en egendefinert systemoppgave]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}#styre-tidsbruk-og-nye-forsøk).
