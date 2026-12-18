---
title: Dette endrer oppgraderingen i appen din
linktitle: Hva oppgraderingen endrer
weight: 20
description: Hva oppgraderingen fra v8 til v9 endrer i appen og hva du må gjøre selv.
toc: true
tags: [Reviewed]
---

Bruk [oversikten over endringene i v9]({{< relref "/altinn-studio/v9/new-in-v9" >}}) for å finne det som gjelder appen din. [Kjør oppgraderingen]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}) før du begynner å skrive om koden selv.

## Dette må du gjøre

Les rapporten fra `studioctl`. Verktøyet viser hvilke filer det har endret, og hvor du må ta en beslutning. Må du fullføre et steg selv, kan andre steg vente på det. Gjør det rapporten ber om. Kontroller og commit endringene før du kjører oppgraderingen på nytt.

Kjører du oppgraderingen fra et skript, kan kommandoen avslutte med status `0` selv om det gjenstår arbeid. Med `--json` betyr `exitCode` lik `3` at du må fullføre deler av oppgraderingen selv.

Selv om verktøyet har gjort alle endringene, må du teste at appen fortsatt gjør det dere forventer. Sjekk særlig [hva PDF-en viser](#pdf-en-viser-det-tjenesteeieren-kan-se), [hvilke data appen beholder](#v9-sletter-data-i-skjulte-felt-som-standard), [hva appen har tilgang til](#hemmeligheter) og [hvordan andre systemer håndterer svar fra appen](#systemer-som-bruker-api-et-til-appen-får-nye-svar).

## Prosessen

### PDF-en har fått sitt eget steg i prosessen

I v8 laget appen PDF-kvitteringen samtidig som brukeren gikk ut av et utfyllingssteg, hvis prosessen ikke hadde en egen PDF-oppgave. PDF-en var altså en del av det steget. Feilet PDF-en, kunne hele innsendingen feile, og det var ikke lett å starte prosessen på nytt fra punktet som gikk galt. I v9 er PDF-en en egen oppgave i prosessen. Da er det enklere å håndtere feil og lage PDF-en på nytt.

Oppgraderingen gjør dette for deg:

- Den legger til en PDF-oppgave der v8 laget en PDF, vanligvis rett etter utfyllingssteget.
- Den legger ikke til en PDF-oppgave når ingenting i appen lager datatypen som PDF-en hørte til. Da laget heller ikke v8 noen PDF. Det gjelder for eksempel en datatype med `autoCreate: false` som verken koden, et underskjema, et betalingssteg eller hjelpefelt (`shadowFields`) lager.
- Kommer det en gateway rett etter et signeringssteg og velger den vei ut fra `gatewayAction` med én flyt for `sign` og én for `reject`, legger oppgraderingen PDF-oppgaven på `sign`-flyten. Som i v8 lager signering en PDF, men avvisning gjør det ikke.
- Legger den også til en eFormidling-oppgave etter det samme steget, kommer eFormidling-oppgaven etter PDF-oppgaven, også på `sign`-flyten.

Dette må du se på selv:

- **Datatyper som bare koden lager.** Kan det hende at bare koden i appen lager datatypen, legger oppgraderingen til PDF-oppgaven og gir deg en TODO. Fjern PDF-oppgaven hvis ingenting lager datatypen.
- **Andre gatewayer rett etter steget.** Kommer det rett etter steget en annen gateway som velger vei ut fra `gatewayAction`, legger ikke oppgraderingen til en PDF-oppgave. Du får en advarsel og må selv legge PDF-oppgaven på flyten som skal lage PDF-en.

{{% notice warning %}}
**PDF-en kan se annerledes ut etter oppgraderingen.** Tidligere kunne du sette funksjonsflagget `BetaPDFenabled` for å la `Summary2`-komponenten lage PDF-en automatisk. Dette er nå standardinnstillingen, og flagget forsvinner. Brukte appen ikke flagget, kan PDF-en derfor se annerledes ut, med mindre du har tilpasset utseendet selv.

V9 støtter i tillegg egenskapen `pageBreak` på `Summary2`-komponenter. Det gjorde ikke app-frontend v4. Se etter om PDF-en har fått flere sideskift enn du ønsker.
{{% /notice %}}

Du kan også fjerne PDF-oppgaven hvis du ikke vil ha en PDF, eller flytte den helt bakerst i større prosesser når PDF-en skal inneholde data fra flere steg. Flytter du en PDF-oppgave, må den ikke stå rett foran en gateway som velger vei ut fra `gatewayAction`. Bygget stopper med [ALTINNAPP1030]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1030" >}}) hvis en slik gateway står rett etter en `pdf`-, `subformPdf`- eller `eFormidling`-oppgave. Disse oppgavene sender ingen handling videre, så gatewayen kan for eksempel ikke se `reject`.

Som standard lager appen en PDF som oppsummerer det brukeren har fylt ut, slik skjemaet er satt opp. Du kan overstyre dette og bestemme selv hvordan appen lager PDF-en. Se [veiledningen for å sette opp PDF-generering som systemoppgave]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}).

### PDF-en viser det tjenesteeieren kan se

I v8 laget appen PDF-en med rettighetene til den som flyttet prosessen videre, som regel brukeren. I v9 lager PDF-oppgaven PDF-en som tjenesteeier. For de fleste skjemaer blir PDF-en lik, men innholdet kan endre seg:

- **Data som krever en egen handling for å leses.** Viser PDF-en data fra en datatype med `actionRequiredToRead`, kommer data fra datamodellene sidene binder til, med også når brukeren ikke har handlingen. Det gjelder også oppføringene en `subformPdf`-oppgave lager PDF av. Da ser alle som kan lese PDF-ene på instansen, dataene. Hold dataene utenfor PDF-en, eller gi `ref-data-as-pdf` den samme `actionRequiredToRead`. Da gjelder handlingen alle PDF-ene på instansen, også kvitteringen til brukeren som sendte inn. Oppføringer i underskjemaer som en `Subform`-komponent eller et sammendrag viser, og vedlegg, kommer derimot med bare når `App/config/authorization/policy.xml` gir organisasjonen handlingen. Ellers mangler PDF-en dem, eller PDF-oppgaven feiler. I v8 kom de med når brukeren som flyttet prosessen videre, hadde handlingen.
- **`authContext` i uttrykk.** I PDF-en svarer `["authContext", ...]` for tjenesteeieren, ikke for brukeren.
- **Kode som krever en innlogget bruker.** Krever `ProcessDataRead` eller en options-provider en bruker, feiler PDF-oppgaven. Advarselen fra bygget ser bare på selve metoden, så sjekk også metodene den kaller.

Forhåndsvisningen fra en vanlig utfyllingsoppgave bruker fortsatt rettighetene til brukeren. Forhåndsviser du en `pdf`- eller `subformPdf`-oppgave og har tilgang til å lese `ref-data-as-pdf`, bruker appen tjenesteeierens rettigheter. Uttrykk med `authContext` tar fortsatt utgangspunkt i oppgaven instansen står i. Kontroller derfor også PDF-en som appen har lagret på instansen.

Bygget gir advarslene [ALTINNAPP0802]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0802" >}}), [ALTINNAPP0803]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0803" >}}) og [ALTINNAPP0804]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0804" >}}) for disse tilfellene. Se [Appen lager PDF-en som tjenesteeier]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#appen-lager-pdf-en-som-tjenesteeier) for hva du gjør med dem.

### PDF av underskjema bruker UI-mappen til underskjemaet

En `subformPdf`-oppgave peker nå på UI-mappen til underskjemaet med `subformUiFolder`, i stedet for `subformComponentId` og `subformDataTypeId`. V9 støtter ikke de gamle innstillingene, og bygget stopper med [ALTINNAPP0602]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0602" >}}) til de er borte. Oppgaven trenger ingen UI-mappe selv.

Oppgraderingen gjør dette for deg:

- Den skriver om oppgaven til `subformUiFolder`.
- Den fjerner den skjulte kopien av komponenten **Tabell for underskjema** fra UI-mappen til oppgaven. Resten av mappen rydder den slik den gjør for [alle systemoppgaver](#systemoppgaver-viser-sidene-i-ui-mappen-mens-de-kjører).
- Den legger til `"type": "subform"` og en manglende `defaultDataType` i `Settings.json` for underskjemaet.

Dette må du se på selv:

- **En annen `defaultDataType`.** Står det en annen `defaultDataType` enn `subformDataTypeId` i `Settings.json` for underskjemaet, får du en TODO. `defaultDataType` skal være datatypen til oppføringene i underskjemaet. Oppgaven lager én PDF for hver oppføring av denne datatypen.
- **Oppgaver oppgraderingen ikke kan skrive om.** Mangler kopien, finnes den flere ganger eller peker den ikke på en UI-mappe, lar oppgraderingen oppgaven stå uendret og gir deg en TODO. Da bytter du ut innstillingene med `subformUiFolder` for hånd og fjerner komponentkopien. Sjekk også at `Settings.json` for underskjemaet har `"type": "subform"` og riktig `defaultDataType`.
- **Systemer som leser metadata på PDF-ene.** PDF-ene har metadatafeltet `subformUiFolder` i stedet for `subformComponentId`. Leser et system det gamle feltet, må det bytte til `subformUiFolder`.

Se [PDF-generering for underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform/subform-pdf" >}}).

### Systemoppgaver viser sidene i UI-mappen mens de kjører

I v9 viser appen sidene i `pages.order` mens en systemoppgave kjører. Brukeren ser dem fra prosessen kommer til oppgaven og til neste steg står på skjermen. Sidene er skrivebeskyttet. Feiler oppgaven for godt, for eksempel når den har brukt opp forsøkene eller ventetiden sin, viser appen den innebygde siden **Noe gikk galt** i stedet. Lister mappen ingen sider, ser brukeren den innebygde lastevisningen. I apper fra v8 kan disse mappene ha sider som aldri var ment for brukere som venter på oppgaven.

Oppgraderingen gjør dette for deg, i UI-mappen til alle systemoppgaver:

- Den fjerner siden **Noe gikk galt**, som Altinn Studio laget for PDF-oppgaver i v8, med knapper for å prøve igjen og gå tilbake. Den tar siden ut av `pages.order` og sletter layoutfilen, men bare når siden er nøyaktig slik Altinn Studio laget den. `pdfLayoutName` beholder den.
- Den fjerner sider uten komponenter på samme måte. En slik side ville vist brukeren en tom side, for eksempel når den bare hadde den skjulte kopien av **Tabell for underskjema**.
- Står mappen igjen med bare `Settings.json`, uten sider og uten `pdfLayoutName`, sletter den hele mappen. Appen bruker ingenting i en slik mappe.
- PDF-oppgavene den legger til, får en tom `pages.order` og ingen venteside. Det gjelder også når den kopierer hele UI-mappen fra dataoppgaven for å beholde PDF-en.

Dette må du se på selv:

- **Andre sider i en PDF-oppgave.** Har du endret siden Altinn Studio laget eller lister mappen andre sider, lar oppgraderingen dem stå, og du får en TODO. Sidene blir aldri en del av PDF-en. Fjern dem fra `pages.order` hvis de ikke er ment for brukere som venter på PDF-en, og behold `pdfLayoutName`.
- **Sider i andre systemoppgaver.** Lister UI-mappen til en annen systemoppgave andre sider i `pages.order`, lar oppgraderingen sidene stå og gir deg en TODO. Det gjelder for eksempel eFormidling-, Fiks Arkiv-, underskjema-PDF- og egendefinerte oppgaver. Behold sidene bare hvis de er ment for brukere som venter på oppgaven. Ellers tømmer du `pages.order`.
- **Ventesider fra forhåndsversjonene av v9.** Oppgraderingen behandler dem som sider du har laget selv, så du får en TODO for dem også.

Se [Hva brukeren ser mens en systemoppgave kjører]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/visning" >}}).

### eFormidling har fått sitt eget steg i prosessen

Tidligere sendte appen eFormidling-meldingen når prosessen gikk ut av oppgaven i `sendAfterTaskId`. Oppsettet lå i `eFormidling`-seksjonen i `applicationmetadata.json`, og flagget `EnableEFormidling` i `appsettings` slo sendingen av og på. I v9 er sendingen en egen systemoppgave i prosessen, og all konfigurasjonen ligger på den oppgaven.

Oppgraderingen gjør dette for deg:

- Den legger til en eFormidling-oppgave etter oppgaven i `sendAfterTaskId`, med konfigurasjonen fra `applicationmetadata.json`. Har oppgraderingen lagt til en PDF-oppgave etter den samme oppgaven, kommer eFormidling-oppgaven etter PDF-oppgaven.
- Den gjør `EnableEFormidling` om til `<altinn:disabled>` på oppgaven. Var flagget ulikt i ulike miljøer, får oppgaven ett `<altinn:disabled env="…">` for hvert miljø der sendingen var slått av.
- Den fjerner `eFormidling`-seksjonen fra `applicationmetadata.json` og `EnableEFormidling` fra `appsettings`-filene.
- Den skriver om registreringen i `Program.cs` fra `AddEFormidlingServices<...>(config)` til `AddEFormidling().WithMetadata<...>()`, med `WithReceivers<...>()` hvis appen har sin egen mottakerklasse.
- Den gir `GetEFormidlingReceivers` i mottakerklassen den nye parameteren `receiverFromConfig`, som er mottakeren fra `<altinn:receiver>` på oppgaven.

Dette må du se på selv:

- **Oppgaven kan mangle.** Mangler `sendAfterTaskId` eller klarer ikke oppgraderingen å sette inn oppgaven, lar den `applicationmetadata.json` stå urørt og ber deg legge til oppgaven selv.
- **Sendingen kan være slått av.** Var `EnableEFormidling` ikke slått på i noe miljø, sendte appen aldri noe. Den nye oppgaven er da slått av med `<altinn:disabled>`. Fjern elementet når du vil begynne å sende.
- **`serviceId` forsvinner.** Den har ingen erstatning i v9. eFormidling henter tjenesten fra kapabilitetene til mottakeren.
- **Kode som bruker de gamle grensesnittene.** Oppgraderingen lister opp kall til `SendEFormidlingShipment(instance)` og kode som leser `EnableEFormidling`, men skriver dem ikke om.
- **[Et tilbakemeldingssteg etter systemoppgaven](#eformidling-og-fiks-arkiv-trenger-ikke-lenger-et-tilbakemeldingssteg).** Fjern det, med mindre det er et eget steg som systemet deres avslutter.

Se [veiledningen for eFormidling]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}}) for hele oppsettet.

### eFormidling og Fiks Arkiv trenger ikke lenger et tilbakemeldingssteg

I v8 la noen apper til et tilbakemeldingssteg (en `feedback`-oppgave) etter eFormidling eller Fiks Arkiv for å vente på kvitteringen. I v9 venter eFormidling- og Fiks Arkiv-oppgaven selv på kvitteringen, og ingenting flytter instansen videre fra tilbakemeldingssteget.

Oppgraderingen ber deg fjerne slike `feedback`-oppgaver, men fjerner dem ikke selv. Behold oppgaven bare hvis den er et eget steg som systemet deres avslutter med `process/next`, for eksempel når dere behandler innsendingen.

En instans som allerede venter i tilbakemeldingssteget når du publiserer den første v9-versjonen, blir stående, også når du har fjernet steget. [Publiser derfor når ingen instanser venter der]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}#5-publiser-den-første-v9-versjonen).

### Appen bekrefter mottak når prosessen er ferdig

I v8 bekreftet eFormidling mottak på vegne av tjenesteeieren når meldingen var levert. Fiks Arkiv gjorde det samme når arkivet hadde kvittert, hvis `MarkInstanceComplete` var slått på. I v9 bekrefter ingen av oppgavene selv. Appen bekrefter i stedet når prosessen er ferdig, hvis `"onProcessEnd": { "confirm": true }` står i `applicationmetadata.json`.

Oppgraderingen gjør dette for deg:

- Den setter `"onProcessEnd": { "confirm": true }` hvis eFormidling eller Fiks Arkiv bekreftet mottak i v8. Innstillingen gjelder i alle miljøer, også der oppgaven er slått av.
- Den fjerner `MarkInstanceComplete` fra Fiks Arkiv-innstillingene i `appsettings`-filene.

Går prosessen videre til flere oppgaver etter eFormidling eller Fiks Arkiv, kommer bekreftelsen nå først når prosessen er ferdig. Se [Bekrefte mottak når prosessen er avsluttet]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/confirm-on-process-end" >}}).

### Signering og betaling {#signering-og-betaling}

V9 stopper bygget hvis andre enn appen kan skrive signaturer, data om hvem som skal signere, eller betalingsdata. Sjekk at disse datatypene har `allowedContributors` satt til `["app:owned"]` i `App/config/applicationmetadata.json`.

For signaturer og data om hvem som skal signere, setter `studioctl` også opp `actionRequiredToRead` og `actionRequiredToWrite` og gir tjenesteeieren de tilhørende rettighetene i `policy.xml`. Kontroller hvem som har disse rettighetene, særlig hvis dere har egne regler.

- **Antall signaturer.** Når oppgaven har handlingen `sign`, men ikke krever en signatur, setter verktøyet `minCount` til én der det går. Har oppgaven en klasse som finner dem som skal signere, slår verktøyet også på `runDefaultValidator` der det går. Følg opp det rapporten ber deg om. Kontroller at `maxCount` gir plass til alle som skal signere. Bruker flere oppgaver samme datatype for signaturer, kan bygget stoppe med `ALTINNAPP1031`. Gi hver signeringsoppgave sin egen datatype.
- **Signering i samme oppgave som utfyllingen.** Når oppgaven signerer skjemadata som er knyttet til selve oppgaven, må du [sende inn med handlingen `sign`]({{< relref "/altinn-studio/v9/develop-a-service/process/signing/how-to/sign-and-submit" >}}). Bruk `ActionButton` eller `PUT .../process/next`. Med `SigningActions` eller `POST .../actions` svarer appen `409 Conflict` med `SignBySubmitting`.
- **Hjelpefelt i dataene som skal signeres.** Appen kan ikke fjerne hjelpefelt etter at brukeren har signert. Stopper bygget med `ALTINNAPP1033`, flytter du hjelpefeltene til en egen datamodell som oppgaven ikke signerer. Fjern `appLogic.shadowFields` fra modellen som skal signeres.
- **Betaling.** Gi hver [betalingsoppgave]({{< relref "/altinn-studio/v9/develop-a-service/process/payment" >}}) sin egen `paymentDataType`. Skal brukeren kunne gå tilbake før betalingen er ferdig, må du ta med `reject` blant handlingene i oppgaven. Ellers kontrollerer appen at brukeren har betalt før den lar brukeren gå tilbake.

## Koden i appen

### Egendefinerte systemoppgaver trenger ny form og nye svarverdier

Har appen din en egen systemoppgave, altså en C#-klasse som implementerer `IServiceTask`, må du tilpasse den. Oppgraderingen bytter navnerommet fra `Altinn.App.Core.Internal.Process.ProcessTasks.ServiceTasks` til `Altinn.App.Core.Features.Process`. Du må selv bestemme hvordan oppgaven håndterer feil.

**Kontroller verdien i `Type`.** Oppgraderingen lister opp de egendefinerte oppgavetypene. Behold navnene slik at instanser som er i gang, kan fullføre oppgavene. Har en oppgave samme type som en innebygd oppgave, for eksempel `pdf` eller `signing`, starter ikke appen. La instansene fullføre oppgaven før dere bytter navn i både koden og `process.bpmn`.

**Skriv om `Execute`.** I v8 hadde `IServiceTask` metoden `Execute(ServiceTaskContext context)`. I v9 har grensesnittet `DefineExecute(PipelineBuilder.ServiceTask pipeline)`, der du setter sammen arbeidet oppgaven gjør. En oppgave som gjør én ting, beholder `Execute` som en egen metode, bytter typen på parameteren til `StageContext` og setter sammen `pipeline.Stage(Execute)` i `DefineExecute`:

{{< code-title >}}
App/logic/MinSystemoppgave.cs
{{< /code-title >}}

```csharp
// Før (v8)
public async Task<ServiceTaskResult> Execute(ServiceTaskContext context)
{
    // Arbeidet oppgaven gjør
}

// Etter (v9)
public void DefineExecute(PipelineBuilder.ServiceTask pipeline) =>
    pipeline.Stage(Execute);

public async Task<ServiceTaskResult> Execute(StageContext context)
{
    // Arbeidet oppgaven gjør, som før
}
```

Svaret som betyr at oppgaven er ferdig, heter `Completed()` i v9, der det het `Success()` i v8.

**Velg nye svarverdier for feil.** `ServiceTaskErrorHandling` og `ServiceTaskErrorStrategy` forsvinner, sammen med `Failed(...)`, `FailedAbortProcessNext()` og `FailedContinueProcessNext(...)`. Oppgraderingen lister opp stedene i koden den fant, men du må velge erstatningen selv. Hva en feil skal føre til, er et faglig valg, så du kan ikke bare bytte ett kall med et annet:

| Slik svarte oppgaven i v8 | Slik svarer den i v9 |
| --- | --- |
| `FailedAbortProcessNext()` | `FailedPermanent("melding")` når feilen ikke går over av seg selv. Kan den gå over av seg selv, for eksempel fordi et system er nede akkurat nå, bruker du `FailedRetryable("melding")`, så prøver prosessmotoren på nytt før den gir opp. |
| `FailedContinueProcessNext("reject")` | `EndTask("reject")`. Oppgaven er ferdig, og prosessen går videre med handlingen du oppgir. |
| `Failed(new ServiceTaskErrorHandling(...))` | Velg blant svarene over, ut fra hva strategien din faktisk skulle oppnå. |

**Sørg for at oppgaven tåler å kjøre flere ganger.** Det gjaldt også i v8. Der kjørte oppgaven på nytt hver gang brukeren prøvde igjen etter en feil, og to kall til `process/next` som kom samtidig, kunne kjøre den parallelt. I v9 kjører prosessmotoren oppgaven som egne steg og prøver i tillegg på nytt av seg selv når et steg feiler. Oppgaven må tåle dette uten å sende den samme meldingen eller opprette den samme saken to ganger. `context.StepId` er den samme i alle forsøkene, og systemet du kaller, kan bruke den til å kjenne igjen et kall det allerede har fått.

Se [Lage en egendefinert systemoppgave]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}) for hele oppsettet, og [Systemoppgaver med flere steg]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}) hvis oppgaven sender noe og venter på svar.

### Oppgave-hookene har fått nye grensesnitt

`studioctl` skriver om oppgave-hookene og registreringene det kjenner igjen. Det flytter også støttede kall til Storage over til `IInstanceDataMutator`. Gå gjennom kallene som står igjen i rapporten. Bruker appen `ITaskEvents`, må du flytte koden selv.

Oppgraderingen bruker disse grensesnittene i `Altinn.App.Core.Features.Process`.

| Gammelt grensesnitt | Nytt grensesnitt |
| --- | --- |
| `IProcessTaskStart` | `IOnTaskStartingHandler` |
| `IProcessTaskEnd` | `IOnTaskEndingHandler` |
| `IProcessTaskAbandon` | `IOnTaskAbandoningHandler` |

Utover navnet er det fire forskjeller du må ta hensyn til:

- **Hooken bestemmer selv hvilken oppgave den gjelder for.** Før kjørte hver registrerte handler for *alle* oppgaver i prosessen, og koden måtte selv sjekke `taskId`. Nå implementerer hooken `ShouldRunForTask(string taskId)`, og bare handlerne som svarer `true` for oppgaven, kjører.
- **Hooken kjører som et steg i prosessmotoren**, akkurat som systemoppgavene. Prosessmotoren prøver steget på nytt av seg selv når det feiler, så koden må tåle å kjøre mer enn én gang. `context.StepId` er den samme i alle forsøkene, og systemer hooken kaller, kan bruke den til å kjenne igjen et kall de allerede har fått. I stedet for å kaste unntak returnerer hooken et `HandlerResult`: `HandlerResult.Success()`, `HandlerResult.FailedRetryable("melding")` for en feil som kan gå over av seg selv, eller `HandlerResult.FailedPermanent("melding")` for en feil som noen må rette.
- **Hooken leser og endrer instansdata gjennom `IInstanceDataMutator`** i stedet for et `Instance`-objekt. Kontekstobjektet hooken får, for eksempel `OnTaskStartingContext`, gir deg oppgave-ID-en og mutatoren. Instansen finner du i `context.InstanceDataMutator.Instance`. Endringer du gjør gjennom mutatoren, lagrer appen når hooken er ferdig uten feil.
- **Start-hooken får ikke lenger `prefill`.** Har du brukt prefill-data i `IProcessTaskStart.Start`, flytter du den koden til `IInstantiationProcessor.DataCreation`, som fortsatt får prefill-dataene.

Kontroller at hver handler er registrert én gang per hook, i riktig rekkefølge. Flere handlere for samme hook kjører i samme steg. Ved et nytt forsøk kan alle kjøre igjen. Skal flere kall gå til samme system, kombiner `context.StepId` med et fast navn for hvert kall. Da kan mottakeren skille kallene fra hverandre og kjenne igjen nye forsøk. Se [Registrere flere klasser for samme hook]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks#registrere-flere-klasser-for-samme-hook" >}}).

{{< code-title >}}
App/logic/MyTaskStartHandler.cs
{{< /code-title >}}

```csharp
// Før (v8)
public class MyTaskStartHandler : IProcessTaskStart
{
    public Task Start(string taskId, Instance instance, Dictionary<string, string>? prefill)
    {
        if (taskId != "Task_1")
        {
            return Task.CompletedTask;
        }

        // Egendefinert logikk her

        return Task.CompletedTask;
    }
}

// Etter (v9)
public class MyTaskStartHandler : IOnTaskStartingHandler
{
    public bool ShouldRunForTask(string taskId) => taskId == "Task_1";

    public async Task<HandlerResult> Execute(OnTaskStartingContext context)
    {
        // Egendefinert logikk her, for eksempel med context.InstanceDataMutator

        return HandlerResult.Success();
    }
}
```

`IOnTaskEndingHandler` og `IOnTaskAbandoningHandler` følger samme mønster, med `Execute(OnTaskEndingContext)` og `Execute(OnTaskAbandoningContext)`. Registreringen i `Program.cs` er den samme som før, bortsett fra navnet på grensesnittet: `services.AddTransient<IOnTaskStartingHandler, MyTaskStartHandler>();`

Med egenskapen `StepOptions` kan hooken også overstyre hvor lenge steget kan kjøre før prosessmotoren avbryter det, og hvordan prosessmotoren prøver på nytt. Det er nytt i v9, så du trenger ikke sette det for å oppgradere.

### `IProcessEnd` er erstattet av `IOnProcessEndedHandler`

`studioctl` flytter koden fra `IProcessEnd` til `IOnProcessEndedHandler` der det går. Hvis koden bare sletter ett dataelement per datatype og appen eier disse dataelementene, kan verktøyet erstatte hooken med `autoDeleteOnProcessEnd` på datatypen. Se etter hvilke endringer verktøyet gjorde, før du legger til en ny handler.

Har appen `IAppEvents`, viser rapporten hvor du må flytte koden selv. Velg tidspunkt ut fra hva som skal skje hvis koden feiler.

| Når koden skal kjøre | Nytt grensesnitt |
| --- | --- |
| Etter at prosessen er avsluttet og lagret | `IOnProcessEndedHandler` |
| Når den siste oppgaven avsluttes | `IOnTaskEndingHandler` for den siste oppgaven |

Skal brukeren kunne rette en feil i skjemaet, må du validere dataene før prosessmotoren overtar. En feil i en hook stopper arbeidet i prosessmotoren.

`IOnProcessEndedHandler` har samme `Execute` og `HandlerResult` som oppgave-hookene over, men kjører for hele instansen når prosessen er ferdig, ikke for hver oppgave. Den har ingen `ShouldRunForTask`, og konteksten har ingen oppgave-ID.

Når du flytter koden fra `IProcessEnd`, må du ta hensyn til dette:

- `Execute` får et kontekstobjekt i stedet for `Instance` og listen med hendelser. Du leser og endrer data gjennom `context.InstanceDataMutator` i stedet for `IDataClient` eller `IInstanceClient`.
- Koden kjører i prosessmotoren, ikke i forespørselen fra brukeren, så `HttpContext` gir deg ikke brukerens språk eller pålogging.
- Du kan registrere flere `IOnProcessEndedHandler`. De kjører i den rekkefølgen du registrerer dem, i det samme steget.

Se [Prosess-hooks]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}) for detaljene.

## Skjemaene

### UI-mappen følger nå prosessen

Tidligere hadde `App/ui` én mappe per layoutsett, med sidene i undermappen `layouts`. Filen `layout-sets.json` koblet layoutsettet til steget i prosessen. Den koblingen så du ellers bare igjen i URL-en:

```text
https://eksempel.apps.tt02.altinn.no/eksempel/turkort/#/instance/51757388/769c64af-0c52-4db6-839c-36f8284ea1d6/Task_1/Side1
```

Oppgraderingen gir mappen for hver oppgave samme navn som oppgaven i prosessen. Underskjemaer og layoutsett uten oppgave beholder mappenavnet. Sidene ligger fortsatt under `layouts`.

```text
App/
  ui/
    Task_1/
      layouts/
        Side1.json
        Side2.json
      Settings.json
    Task_2/
      layouts/
        Side1.json
      Settings.json
```

Oppgraderingen flytter felles innstillinger til `App/ui/Settings.json` og sletter `layout-sets.json` når den har flyttet layoutsettene. Ligger filen igjen, sjekker du rapporten og retter det som hindrer flyttingen før du kjører oppgraderingen igjen.

Se [innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}) for felles innstillinger og overstyringer per oppgave.

### Egne stilark og skript får nye plasseringer

Har du lagt til egne stilark eller skript i `Index.cshtml`? Se [slik flytter oppgraderingen eksisterende CSS- og JavaScript-tilpasninger]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/custom-css-js#oppgrader-til-v9-med-eksisterende-tilpasninger" >}}).

### Regelfilene forsvinner

Vi har lenge anbefalt å sette opp dynamikk i skjemaer med dynamiske uttrykk i JSON-filene, men vi har fortsatt støttet de eldre reglene som er skrevet i JavaScript. Den støtten forsvinner i v9.

Oppgraderingen skriver reglene om til dynamiske uttrykk eller C#-kode og sletter regelfilene der det lykkes. Klarer den ikke å konvertere en regel, beholder den regelfilene og sier fra, og da må du bygge dynamikken selv. Se [introduksjonen til uttrykksspråket]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}) hvis du trenger å skrive om en regel.

{{% notice warning %}}
Gå gjennom uttrykkene oppgraderingen har laget, og test at dynamikken i skjemaet virker som den skal.
{{% /notice %}}

### V9 sletter data i skjulte felt som standard

I v9 sletter appen som standard data som bare skjulte komponenter viser, når den avslutter et steg. Det gjelder også skjulte rader i repeterende grupper, og rader brukeren ikke har krysset av for i avkrysningsbokser og flervalgslister med datamodellkoblingen `checked`. I v8 ble dataene liggende.

Kan appen skjule felt med data, setter oppgraderingen `RemoveHiddenData` til `false` under `AppSettings` i `appsettings.json`, og appen beholder dataene som i v8. Har appen valgt verdien selv, lar oppgraderingen den stå.

Vil du bruke det nye standardvalget, fjerner du innstillingen. Sett da `"removeWhenHidden": false` på komponenter med data appen må beholde selv om de er skjult. Sjekk at valideringen av dataene du beholder, ikke hindrer brukeren i å sende inn skjemaet med et felt de ikke kan se.

### Navigasjonskomponenter bruker egne valideringsinnstillinger

I v9 har valideringsregler på `NavigationButtons`, `NavigationBar` og `CustomButton`-handlinger i layoutfilen forrang fremfor reglene for siden, oppgaven og appen. Dette kan endre når brukeren kan gå videre eller tilbake. Oppgraderingen beholder innstillingene og gir TODO-er når navigeringen kan endre seg eller du må vurdere den selv. Gå gjennom TODO-ene og test berørte knapper og handlinger.

Se [hvordan valideringsreglene virker ved sidebytte]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon#angi-validering-ved-sidebytte" >}}).

### Returknapper følger valideringen for Neste

**Tilbake til oppsummering** og **Tilbake til side** på `NavigationButtons` bruker nå valideringsregelen for **Neste** når du ikke har satt `validateOnBackToSummary`. Feil som tidligere ikke hindret navigeringen, kan derfor stoppe returen.

Test returknappene både når brukeren redigerer fra en oppsummering og fra en lenke. Sett `validateOnBackToSummary` med `"page": "current"` og `"show": []` på `NavigationButtons` hvis knappen fortsatt skal tillate retur uten å vise nye valideringsfeil. Du kan også sette regelen på redigeringssiden, oppgaven eller appen. En regel på et mer spesifikt nivå har forrang, også når den gjelder **Neste**.

Hvis redigeringen viser tidligere skjulte sider mellom redigeringssiden og retursiden eller gjør retursiden utilgjengelig, fjerner appen returknappen. Brukeren fortsetter da med vanlig sidenavigering.

Se [validering ved retur]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon#validering-ved-retur-til-oppsummering-eller-en-annen-side" >}}) for prioritetsrekkefølge og eksempler.

### Mindre endringer i komponentene og tekstene

Oppgraderingen gjør disse endringene for deg:

- Komponenten `OrganisationLookup` heter nå `OrganizationLookup`.
- Komponenten `Header` heter nå `Heading`.
- Knappetekstene i `RepeatingGroup` har fått nye navn i camelCase under `textResourceBindings`, for eksempel `addButton` i stedet for `add_button`. Det gjelder `addButton`, `addButtonFull`, `saveButton`, `saveAndNextButton`, `editButtonOpen`, `editButtonClose`, `paginationNextButton`, `paginationBackButton`, `multipageNextButton` og `multipageBackButton`.
- Datamodellkoblingene i `PersonLookup` og `OrganizationLookup` har fått nye navn i camelCase, uten prefiksene `person_lookup_`, `organization_lookup_` og `organisation_lookup_`. I `PersonLookup` heter de nå `ssn`, `fullName`, `firstName`, `middleName` og `lastName`. Legg merke til at `person_lookup_name` har blitt til `fullName`. I `OrganizationLookup` heter de `orgnr` og `name`.
- Appen merker nå alle felt som enten påkrevde eller valgfrie og viser **Valgfritt** som standard. Derfor fjerner oppgraderingen `"optionalIndicator": true` fra `labelSettings` i layoutfilene. Se [Skjemaene er lettere å lese og fylle ut]({{< relref "/altinn-studio/v9/new-in-v9#skjemaene-er-lettere-å-lese-og-fylle-ut" >}}).
- Appen viser ikke lenger banneret om påkrevde felt. Oppgraderingen lar egne tekster for `form_filler.required_description` stå. Den fjerner alle overstyringer av `form_filler.required_label` og viser den gamle teksten i rapporten.

Dette må du se på selv:

- **Tilbakeknappen.** `NavigationButtons` viser nå tilbakeknappen som standard. Vil du skjule den, setter du `"showBackButton": false`.
- **Tabeller og lister.** Verktøyet viser hvor appen bruker `AddToList` og `SimpleTable`. Bytt til [`RepeatingGroup`]({{< relref "/altinn-studio/v9/develop-a-service/components/RepeatingGroup" >}}) for rader i datamodellen. Hentet `SimpleTable` radene fra en annen kilde, bruker du [`List`]({{< relref "/altinn-studio/v9/develop-a-service/components/List" >}}) med `secure: true` og en `IInstanceDataListProvider`.

## Lenker og API-et til appen

### URL-er bruker ikke lenger hash-ruting

I v8 begynte stien inne i appen med `#/`:

```text
https://eksempel.apps.tt02.altinn.no/eksempel/turkort/#/instance/51757388/769c64af-0c52-4db6-839c-36f8284ea1d6/Task_1/Side1
```

I v9 ligger den samme stien direkte i URL-en:

```text
https://eksempel.apps.tt02.altinn.no/eksempel/turkort/instance/51757388/769c64af-0c52-4db6-839c-36f8284ea1d6/Task_1/Side1
```

Appen omdirigerer gamle lenker med `#/` til den nye adressen. Bruk det nye formatet når du lager lenker til appen. [Språkvalg]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/oversettelse" >}}#slik-velger-appen-språk) viser hvordan du åpner appen på et bestemt språk med `lang`-parameteren.

### Systemer som bruker API-et til appen, får nye svar

I v9 er det prosessmotoren som flytter prosessen videre. Et system som kaller `PUT .../process/next`, kan derfor få nye svar. Appen svarer for eksempel `202 Accepted` når prosessen står i en systemoppgave som venter på svar fra et annet system, og `409 Conflict` når prosessmotoren fortsatt jobber med instansen. Mens prosessmotoren jobber, kan systemet heller ikke endre data i instansen.

[Flytte prosessen videre fra et system]({{< relref "/altinn-studio/v9/develop-a-service/process/process-api" >}}) beskriver alle svarene og hvordan systemet følger med til prosessen er ferdig.

Etter `202 Accepted` eller `504 Gateway Timeout` kan prosessmotoren fortsatt jobbe. Sjekk status med `GET .../process` før systemet sender en ny handling.

- **Autentisering.** Et Maskinporten-token for en virksomhet uten tjenesteeierscope eller systembruker gir ikke lenger adgang til å opprette instanser eller flytte prosessen videre. [Bruk en systembruker]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#systembrukere) når systemet handler på vegne av virksomheten.
- **Feilmeldinger.** Data-API-et svarer med feil i JSON. Bruk `code` for å skille valideringsfeil fra hverandre. `description` inneholder nå oversatt tekst. I [egne validatorer]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#lage-valideringsmeldinger) bruker du `CustomTextKey` for tekstnøkler. Angir du `Field`, må du også angi `DataElementId`. Angir du `RowIndexes`, må du angi `ComponentId`. Ellers kan valideringen feile med `500 Internal Server Error`.

### Vi har fjernet `POST .../process/start` og `GET .../process/next`

Opprett instansen gjennom [API-et til appen]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/instance" >}}). Da starter prosessen samtidig. Hent handlingene fra `GET .../process` og send den valgte handlingen med `PUT .../process/next`.

### Vi har fjernet `process/completeProcess`

Appen har ikke lenger endepunktet `PUT .../process/completeProcess`. Bruker systemet deres det til å avslutte et tilbakemeldingssteg når dere har behandlet innsendingen, kaller dere `PUT .../process/next` i stedet.

### Vi har fjernet `data/{dataGuid}/validate`

Appen har ikke lenger endepunktet `GET .../data/{dataGuid}/validate`. Bruk `GET .../instances/{instanceOwnerPartyId}/{instanceGuid}/validate` i stedet. Det godtar disse parameterne:

- `onlyIncrementalValidators`: `true` kjører bare validatorene for inkrementell validering, `false` bare de andre. Uten parameteren kjører alle.
- `ignoredValidators`: en kommaseparert liste med `ValidationSource` for validatorer som ikke skal kjøre.
- `language`: språket på valideringsmeldingene.

## Slik kjører appen etter oppgraderingen

### Innstillinger ved oppstart {#innstillinger-ved-oppstart}

Altinn gir appen adressene til plattformen og porten appen skal lytte på. `studioctl` fjerner innstillingene Altinn styrer fra `appsettings`-filene. Behold egne innstillinger, for eksempel adressen til et fagsystem.

Appen leser innstillingene i denne rekkefølgen. Hvis flere kilder har samme nøkkel, bruker appen verdien fra den siste kilden.

| Rekkefølge | Kilde |
| --- | --- |
| 1 | Standardverdier fra appbibliotekene |
| 2 | `appsettings.json` og deretter filen for miljøet |
| 3 | `user secrets` og deretter `appsettings.Local.json`, bare i `Development` |
| 4 | Miljøvariabler og deretter kommandolinjeargumenter |
| 5 | Appens hemmeligheter i `app-secrets` |
| 6 | Innstillinger for tjenester som Altinn har satt opp for appen i `provisioned-secrets` |
| 7 | Innstillinger fra kjøremiljøet i `runtime-config` |

`ALTINN_RUNTIME_DIRECTORY` peker på mappen med de tre siste kildene. Appen stopper ved oppstart hvis mappen mangler, en påkrevd innstilling mangler eller egen kode legger til en konfigurasjonskilde etter disse. Sjekk feilmeldingen og gå gjennom `Program.cs`. Hvis du trenger en egen kilde, legg den til før det første kallet til `AddAltinnAppServices` eller `ConfigureAppWebHost`. Oppgraderingen fjerner `LoadAppConfig()` fordi bibliotekene nå setter opp konfigurasjonen.

Kjør appen lokalt med `studioctl app run`. Bruk `studioctl app env` for å hente oppsettet til utviklingsverktøyet ditt. Hvis `studioctl` trenger hjelp til å finne kjøremiljøet for en v9-app, kan du angi `--runtime-version 9`. Test eFormidling i TT02. Oppgraderingen slår av eFormidling-oppgaven den legger til, i `Development`.

### Hemmeligheter {#hemmeligheter}

Du lagrer fortsatt hemmelighetene i Key Vault. Altinn gjør dem tilgjengelige i konfigurasjonen til appen. Du trenger ikke gi appen påloggingsinformasjon til Key Vault.

- **Appens egne hemmeligheter.** Altinn tar med hemmeligheter som begynner med appnavnet og `--`. I en app som heter `turkort`, får hemmeligheten `turkort--Kart--ApiKey` nøkkelen `Kart:ApiKey`.
- **Delte hemmeligheter.** Oppgi navnene fra Key Vault i `spec.secrets.names` i `deployment/app.yaml`. Oppgraderingen fyller inn navnene den finner i koden. Legg bare inn navn, aldri verdier.
- **Tilgang til hele hvelvet.** Hvis appen bruker Key Vault som konfigurasjonskilde eller setter sammen et navn i koden, kan oppgraderingen sette `spec.secrets.all` til `true`. Det gir tilgang til alle aktive hemmeligheter i hvelvet. Finn ut hvilke hemmeligheter appen bruker, og erstatt `all` med `names` når du kjenner navnene.

Oppgraderingen fjerner `AddAzureKeyVaultAsConfigProvider()` og bytter ut `ISecretsClient` med `IConfiguration` der det går. For eksempel blir `await secrets.GetSecretAsync("Kart--ApiKey")` til `secrets["Kart:ApiKey"]`. Sjekk kallene som står igjen, og test at appen finner verdiene i hvert miljø.

**Sjekk nøklene før du begrenser tilgangen.** Leser koden `turkort:Kart:ApiKey`, må du beholde `turkort--Kart--ApiKey` i `names` eller endre koden til å lese `Kart:ApiKey`. Bruker appen bare egne hemmeligheter og leser dem uten appnavnet, kan du fjerne `secrets`.

Altinn håndterer klienten i `maskinporten-settings.json` og kodene i `app-codes.json` for appen. Bibliotekene leser disse filene selv. Innstillinger for andre tjenester Altinn har satt opp, for eksempel en database i `postgresql.json`, kan du lese med `IConfiguration`. Du skal ikke legge disse filene i app-repoet.

### Kall til plattformen {#kall-til-plattformen}

Bruk adressene fra `PlatformSettings` også når du har skrevet HTTP-klienten selv. Kallene går via en mellomtjener som legger til abonnementsnøkkelen og appens tilgangstoken. Du må fortsatt velge hvem appen gjør kallet på vegne av.

`studioctl` fjerner abonnementsnøkkelen der det går. Fjern gjenværende kode som setter `Ocp-Apim-Subscription-Key` eller `PlatformAccessToken`, og kall til `IAccessTokenGenerator`. Appbibliotekene håndterer nå autentiseringen selv. Bruk [`IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#informasjon-i-appen) i stedet for `JWTCookieAuthentication`.

Når prosessmotoren kaller koden, er `IAuthenticationContext.Current` en `Authenticated.App`. Bruk `OnBehalfOf` for å finne ut hvem som startet arbeidet. Bygget kan stoppe hvis koden [henter brukeren fra HTTP-konteksten]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0805" >}}) eller [forutsetter at kalleren er en bruker]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0806" >}}).

Ta vare på listen over Maskinporten-scopes i rapporten før du sletter gammel konfigurasjon. [Velg scopene appen trenger i Altinn Studio]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten/add-scopes" >}}) før du bygger og publiserer. Bruker du en egen lokal klient mot et eksternt API, må den ha tilgangene i testmiljøet også.

### Bygging og pakker {#bygging}

`studioctl` oppdaterer pakkene til appen. Noen pakker som fulgte med appbibliotekene i v8, blant annet Azure SDK-pakker og MSAL, følger ikke med i v9. Verktøyet fjerner ubrukte `using`-direktiver og viser hvilke pakker egen kode fortsatt trenger. Legg til en direkte pakkereferanse hvis appen fortsatt trenger pakken.

Uten en egen `Dockerfile` bygger Altinn Studio `App/App.csproj` med standardoppsettet for appens versjon av .NET og starter `Altinn.Application.dll`. Oppgraderingen kan fjerne en `Dockerfile` som gjør det samme, med mindre en Compose-fil i roten bruker den.

Behold en egen `Dockerfile` hvis appen trenger ekstra byggesteg. Studio ser først etter filen i roten, deretter i `App/`. Oppgraderingen endrer ikke `App/Dockerfile`. Oppdater i så fall basisimagene selv, eller fjern filen hvis standardoppsettet dekker behovet. Sjekk advarslene om installasjon av egne pakker. Standardimaget som kjører appen, har tidssoner og språkdata, men mangler kommandoskall og kjører med bruker-ID `1654`. Test med `studioctl app run --mode container`.

Altinn Studio legger til opplysningene som trengs for å publisere imaget, også når dere har en egen `Dockerfile`. Bygger dere imaget utenfor Studio, må dere selv ta med disse opplysningene som etiketter på imaget.

- Sett `studio.altinn.app-runtime.version` til `9`. Uten både denne etiketten og appspesifikasjonen får appen oppsettet for v8. Mangler bare én av dem, feiler publiseringen.
- Oppgi versjonen av appbibliotekene i `studio.altinn.forms-app.library.version` og innstillingene fra `deployment/app.yaml` i `studio.altinn.app.spec` som JSON. Ta med spesifikasjonen også når dere bruker standardinnstillingene. For en skjemaapp bestemmer bibliotekversjonen kjøremiljøet. Utelat derfor `spec.runtimeVersion`.
- Oppgi Maskinporten-scopene i `studio.altinn.maskinporten.scopes` som en JSON-liste med strenger. Uten scopes oppretter ikke Altinn klienten ved publisering.

### Publisering og helsesjekker {#publisering}

En app som bruker standardinnstillingene, trenger ingen `deployment/app.yaml`. `studioctl` flytter innstillinger fra `deployment/values*.yaml` til denne filen og beholder innstillingene som allerede står der. Hvis en gammel fil inneholder noe verktøyet ikke kan flytte, kan den bli liggende. **V9 leser ikke verdiene i den gamle filen.** Gå gjennom advarslene før dere publiserer.

Sammenlign antall kopier, CPU, minne, identitet, stier, helsesjekker, tid til avslutning og hemmeligheter i hvert miljø. I `spec.environments` erstatter en innstilling hele gruppen den gjelder. Setter du for eksempel `scaling.horizontal` for TT02, beholder miljøet felles `scaling.vertical`, men du må oppgi hele det horisontale oppsettet for TT02.

Altinn sjekker om appen har startet med `/health/startup`, om den kan ta imot trafikk med `/health/ready` og om den fortsatt kjører med `/health/live`. En publisert app kan ha startet uten å være klar for trafikk. Kontroller at den har fått Maskinporten-klienten og gyldige koder for tilbakekall. Merk egne helsesjekker med `ready` eller `live` hvis de skal inngå i den aktuelle sjekken.

### Sporing, målinger og logger {#overvaking}

V9 sender bare telemetri med OpenTelemetry-protokollen OTLP. Verktøyet fjerner gamle innstillinger som `UseOpenTelemetry`. Altinn sender fortsatt dataene videre til Application Insights. Lokalt kan du starte med `studioctl env up --monitoring` og deretter `studioctl app run`. Uten `OTEL_EXPORTER_OTLP_ENDPOINT` sender ikke appen telemetri.

- **Tell med målinger.** Altinn tar vare på et utvalg av sporene. Bruk for eksempel `altinn.app_lib.instances.created` for å telle nye instanser. Antallet forespørsler i sporene gir ikke totalen.
- **Sjekk filtre og varsler.** Se etter `altinn.instance.guid`, `altinn.process.task.id` og `service.version`. Feil i målingene har `error.type` i stedet for `result`. Behold også de gamle navnene i spørringer som dekker v8.
- **Sjekk navnene på operasjoner i sporene.** Når dere går videre fra `9.0.0-preview.19`, se etter navn på formen `område.operasjon`, for eksempel `process.get_next_elements` og `data.process_write`. Oppdater filtre som bruker de gamle navnene på appbibliotekenes operasjoner (spans).
- **Kontroller egne logger.** Bibliotekene utelater blant annet fødselsnumre og e-postadresser. Gå gjennom hva deres egen kode logger. Som standard beholder Application Insights bare logger fra og med nivået `Warning`.
