---
title: Dette endrer oppgraderingen i appen din
linktitle: Hva oppgraderingen endrer
weight: 20
description: Hva oppgraderingen fra v8 til v9 endrer i appen og hva du må gjøre selv.
toc: true
tags: [Reviewed]
---

Oppgraderingen gjør de fleste endringene på denne siden for deg. Det den ikke klarer selv, lister den opp i utskriften. Noen av endringene gjelder hvordan appen ser ut eller oppfører seg, så les gjennom dem før du publiserer.

## Dette må du gjøre

Noen endringer må du gjøre selv:

- Skriv om [egendefinerte systemoppgaver](#egendefinerte-systemoppgaver-trenger-ny-form-og-nye-svarverdier).
- Skriv om [oppgave-hookene](#oppgave-hookene-har-fått-nye-grensesnitt).
- Flytt [koden som kjører når prosessen er ferdig](#iprocessend-er-erstattet-av-ionprocessendedhandler).
- Oppdater [systemer som bruker API-et til appen](#systemer-som-bruker-api-et-til-appen-får-nye-svar).
- Følg opp [TODO-ene for signeringsoppgavene](#dette-må-du-sjekke-selv).
- Rett [oppgaver som signerer egne skjemadata](#brukeren-signerer-skjemadataene-slik-appen-lagrer-dem) hvis de har hjelpefelter eller bruker `SigningActions`.
- Sett `allowedContributors` på [datatypen for betalingen](#datatypen-for-betalingen-må-være-eid-av-appen) hvis den ikke er `["app:owned"]`.

Andre endringer gjør oppgraderingen for deg, men du bør se over og teste dem:

- Se over [PDF-oppgavene og hvordan PDF-en ser ut](#pdf-en-har-fått-sitt-eget-steg-i-prosessen).
- Se over [sidene i systemoppgavene](#systemoppgaver-viser-sidene-i-ui-mappen-mens-de-kjører).
- Test [eFormidling-oppgaven](#eformidling-har-fått-sitt-eget-steg-i-prosessen).
- Test [dynamikken oppgraderingen har laget av regelfilene](#regelfilene-forsvinner).
- Test valideringen på [navigasjonskomponentene](#navigasjonskomponenter-bruker-egne-valideringsinnstillinger) og [returknappene](#returknapper-følger-valideringen-for-neste).
- Bestem om [tilbakeknappen](#mindre-endringer-i-komponentene-og-tekstene) skal vises. `NavigationButtons` viser den nå som standard.

Resten ordner oppgraderingen for deg, for eksempel [URL-ene](#url-er-bruker-ikke-lenger-hash-ruting), [UI-mappene](#ui-mappen-følger-nå-prosessen), [data i skjulte felt](#v9-sletter-data-i-skjulte-felt-som-standard), [mottaksbekreftelsen](#appen-bekrefter-mottak-når-prosessen-er-ferdig) og [navnene på komponenter og tekster](#mindre-endringer-i-komponentene-og-tekstene).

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
- **Et tilbakemeldingssteg etter systemoppgaven.** I v8 la noen apper til en `feedback`-oppgave etter eFormidling for å vente på kvitteringen. I v9 venter eFormidling-oppgaven selv på kvitteringen, og ingenting flytter instansen videre fra tilbakemeldingssteget. Oppgraderingen ber deg fjerne slike `feedback`-oppgaver, også etter en Fiks Arkiv-oppgave, men fjerner dem ikke selv. Behold oppgaven bare hvis den er et eget steg som systemet deres avslutter med `process/next`, for eksempel når dere behandler innsendingen. Se også [når du bør publisere den første v9-versjonen]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}#5-publiser-den-første-v9-versjonen).

Se [veiledningen for eFormidling]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}}) for hele oppsettet.

### Appen bekrefter mottak når prosessen er ferdig

I v8 bekreftet eFormidling mottak på vegne av tjenesteeieren når meldingen var levert. Fiks Arkiv gjorde det samme når arkivet hadde kvittert, hvis `MarkInstanceComplete` var slått på. I v9 bekrefter ingen av oppgavene selv. Appen bekrefter i stedet når prosessen er ferdig, hvis `"onProcessEnd": { "confirm": true }` står i `applicationmetadata.json`.

Oppgraderingen gjør dette for deg:

- Den setter `"onProcessEnd": { "confirm": true }` hvis eFormidling eller Fiks Arkiv bekreftet mottak i v8. Innstillingen gjelder i alle miljøer, også der oppgaven er slått av.
- Den fjerner `MarkInstanceComplete` fra Fiks Arkiv-innstillingene i `appsettings`-filene.

Går prosessen videre til flere oppgaver etter eFormidling eller Fiks Arkiv, kommer bekreftelsen nå først når prosessen er ferdig. Se [Bekrefte mottak når prosessen er avsluttet]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/confirm-on-process-end" >}}).

### Signeringsoppgaver krever signatur og holder signaturene i appen

Har appen en signeringsoppgave, sjekker bygget i v9 at oppgaven krever en signatur, og at appen holder signaturene og signeringsstatusene for seg selv. Bygget sjekker også datatypen for signaturene i andre oppgaver som har `<altinn:signatureConfig>`. Mangler noe av dette, stopper bygget med en feil. Oppgraderingen setter opp det meste av dette for deg.

#### Dette setter oppgraderingen opp

Datatypene i `signatureDataType` og `signeeStatesDataTypeId` får

- `allowedContributors` satt til `["app:owned"]`, slik at bare appen skriver dataene (se [ALTINNAPP1016]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1016" >}}))
- `actionRequiredToRead` og `actionRequiredToWrite` satt til `signature-access`, hvis de ikke krever en handling fra før (se [ALTINNAPP1032]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1032" >}}))

Har en oppgave av en annen type `<altinn:signatureConfig>`, setter oppgraderingen opp datatypen i `signatureDataType` på samme måte, og sier fra om oppgaven i utskriften.

Oppgraderingen legger også til en regel i `App/config/authorization/policy.xml` som gir tjenesteeieren handlingene i alle steg i prosessen. Da holder appen signaturene og signeringsstatusene for seg selv. Appen leser og skriver dem som tjenesteeier, med [Maskinporten-klienten]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten" >}}) som alle v9-apper har.

En signeringsoppgave som har handlingen `sign`, men ikke krever noen signatur, endrer oppgraderingen slik (se [ALTINNAPP1031]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1031" >}})):

- Signaturdatatypen får `minCount` 1 hvis den ikke har en `minCount` over 0.
- Har oppgaven ingen `signeeProviderId`, og signaturdatatypen ingen `taskIds`, setter oppgraderingen `taskIds` til oppgaven. Da gjelder `minCount` og `maxCount` på datatypen i den oppgaven, og dataene kan bare endre seg i den oppgaven. Har datatypen en `maxCount` over 0, tar oppgaven ikke imot flere signaturer enn det. Da får du en TODO som oppgir grensen. Skal flere signere i oppgaven, øker du `maxCount`.
- Har oppgaven en `signeeProviderId`, legger oppgraderingen også til `runDefaultValidator`. Da må alle som `ISigneeProvider` oppgir, signere, og hver signatur må ha et fødselsnummer eller et organisasjonsnummer. Du får en TODO om å sjekke dette. Lar en egen validator i appen oppgaven bli ferdig med færre signaturer, eller signerer noen uten et av disse numrene, setter du `runDefaultValidator` til `false`. Da må du føre opp oppgaven i `taskIds` på signaturdatatypen, slik at `minCount` fortsatt gjelder i oppgaven, med mindre den egne validatoren krever signaturene. Bruker andre oppgaver samme signaturdatatype, fører du opp dem også.

Hver signeringsoppgave trenger en egen signaturdatatype. En signeringsoppgave som mangler handlingen `sign`, får en egen signaturdatatype når en instans kan gå videre fra den til en signeringsoppgave som har `sign` og bruker samme signaturdatatype, ingen oppgave med den datatypen kommer før, og ingen oppgave av en annen type bruker datatypen. Den nye datatypen får innstillingene fra den delte datatypen, men `minCount` 0. Oppgaven får også TODO-en for oppgaver som mangler `sign`, se under.

Utskriften fra oppgraderingen viser hvilke oppgaver og datatyper den har endret. En oppgave som oppgraderingen har endret, går ikke videre før den er signert. Skal appen la en instans gå videre fra oppgaven uten signatur, endrer du innstillingene tilbake.

#### Dette må du sjekke selv

Oppgraderingen lar en signeringsoppgave som ikke krever noen signatur, være som den er, og gir deg en TODO, når

- oppgaven mangler handlingen `sign`, også når `reject` er den eneste handlingen
- `runDefaultValidator` står som `false`
- `taskIds` på signaturdatatypen bare inneholder andre oppgaver
- `minCount` på signaturdatatypen også ville gjelde i en oppgave som oppgraderingen ikke endrer
- oppgaven bruker samme signaturdatatype som en tidligere signeringsoppgave, altså en som en instans kan gå videre fra til denne uten å avslå den
- oppgaven bruker samme signaturdatatype som en oppgave av en annen type som har `<altinn:signatureConfig>`

Har appen en egen validator som krever signaturene, kan du la oppgaven være. Da legger du til `ALTINNAPP1031` i `NoWarn` i prosjektfilen, som beskrevet i [ALTINNAPP1031]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1031" >}}). Ellers følger du TODO-en:

- Mangler oppgaven `sign` og er den til for signering, legger du til `sign` og sørger for at oppgaven krever en signatur. Signerer ingen i oppgaven, passer en annen oppgavetype enn signering bedre.
- Bruker oppgaven samme signaturdatatype som en annen signeringsoppgave eller en oppgave av en annen type, gir du den en egen signaturdatatype med oppgaven i `taskIds` og `minCount` på minst 1.
- Ville `minCount` eller `taskIds` på signaturdatatypen også gjelde i andre signeringsoppgaver, oppgir TODO-en hvilke. Er samme `minCount` riktig i dem også, fører du dem og oppgaven opp i `taskIds` på datatypen. Ellers gir du oppgaven en egen signaturdatatype med oppgaven i `taskIds` og `minCount` på minst 1.

Du får også en TODO i disse tilfellene:

- Oppgraderingen finner ikke `policy.xml`, klarer ikke å lese den, eller policyen har regler med `Deny`. Da setter oppgraderingen handlingene på datatypene, men du må selv gi dem til tjenesteeieren. Signeringen virker ikke før du har gjort det.
- En regel i `policy.xml` kan gi handlingen til andre enn tjenesteeieren. Det gjelder også en handling som en datatype krevde fra før. Sørg for at bare tjenesteeieren har handlingen datatypen krever for å skrive. Skal brukere lese de lagrede dataene, må datatypen kreve en annen handling for å lese, som du gir til dem og tjenesteeieren. Se [ALTINNAPP1032]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1032" >}}).
- En signeringsoppgave, eller en annen oppgave med `<altinn:signatureConfig>`, oppgir en datatype som ikke finnes i `applicationmetadata.json`.
- Oppgraderingen klarer ikke å lese eller skrive `applicationmetadata.json` eller `process.bpmn`. Da lar den som regel begge filene være som de var, og du kan kjøre oppgraderingen på nytt. Klarer den ikke å sette `applicationmetadata.json` tilbake, oppgir TODO-en hvilke endringer i `process.bpmn` du må gjøre selv. Kjører du oppgraderingen på nytt, gjør den ikke disse endringene.

Har appen egen kode som leser eller skriver signaturene eller signeringsstatusene, må koden gjøre det som tjenesteeier.

Se [referansen for signeringsoppgaven]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}}) for eksempler.

### Brukeren signerer skjemadataene slik appen lagrer dem

Signerer en oppgave skjemadata som hører til oppgaven selv, rydder appen nå dataene når brukeren signerer, ikke når oppgaven er ferdig. Den fjerner `altinnRowId` og [data i skjulte felt](#v9-sletter-data-i-skjulte-felt-som-standard), og signaturen gjelder dataene slik appen lagrer dem.

Datamodellen kan derfor ikke ha hjelpefelter (`shadowFields`). Har den det, stopper bygget med [ALTINNAPP1033]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1033" >}}). Flytt da hjelpefeltene til en egen datamodell som oppgaven ikke signerer.

Brukeren må signere med en `ActionButton` med `sign`, som i [Signer og send inn]({{< relref "/altinn-studio/v9/develop-a-service/process/signing/how-to/sign-and-submit" >}}). `SigningActions` og `POST .../actions` med `sign` signerer ikke lenger slike data.

### Datatypen for betalingen må være eid av appen

I v9 stopper bygget med feilen [ALTINNAPP1016]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1016" >}}) hvis datatypen i `paymentDataType` i en betalingsoppgave ikke har `allowedContributors` satt til `["app:owned"]`. Oppgraderingen endrer ikke denne datatypen, så du setter `allowedContributors` selv.

## Koden i appen

Disse endringene må du gjøre selv i C#-koden, og appen kompilerer ikke før du har gjort dem.

### Egendefinerte systemoppgaver trenger ny form og nye svarverdier

Har appen din en egen systemoppgave, altså en C#-klasse som implementerer `IServiceTask`, må du skrive den om. Oppgraderingen bytter bare navnerommet, fra `Altinn.App.Core.Internal.Process.ProcessTasks.ServiceTasks` til `Altinn.App.Core.Features.Process`.

**Behold verdien i `Type`.** Instansene lagrer oppgavetypen, så en instans som er i gang, kan ikke gjøre ferdig oppgaven hvis typen har fått nytt navn. Oppgraderingen lister opp de egendefinerte oppgavetypene i prosessen.

**Skriv om `Execute`.** I v8 hadde `IServiceTask` metoden `Execute(ServiceTaskContext context)`. I v9 har grensesnittet `DefineExecute(PipelineBuilder.ServiceTask pipeline)`, der du setter sammen arbeidet oppgaven gjør. En oppgave som gjør én ting, beholder `Execute` som en egen metode, bytter typen på parameteren til `StageContext` og setter sammen `pipeline.Stage(Execute)` i `DefineExecute`:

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

Har appen din en klasse som implementerer `IProcessTaskStart`, `IProcessTaskEnd`, `IProcessTaskAbandon` eller `ITaskEvents`, altså kode som kjører når en oppgave starter, slutter eller blir avbrutt, må du skrive den om selv. Grensesnittene finnes ikke i v9, så koden kompilerer ikke før du har gjort det. Oppgraderingen lister opp klassene og registreringene du må skrive om.

Bruk de nye grensesnittene i `Altinn.App.Core.Features.Process` i stedet:

| Gammelt grensesnitt | Nytt grensesnitt |
| --- | --- |
| `IProcessTaskStart` | `IOnTaskStartingHandler` |
| `IProcessTaskEnd` | `IOnTaskEndingHandler` |
| `IProcessTaskAbandon` | `IOnTaskAbandoningHandler` |

Utover navnet er det fire forskjeller du må ta hensyn til:

- **Hooken bestemmer selv hvilken oppgave den gjelder for.** Før kjørte hver registrerte handler for *alle* oppgaver i prosessen, og koden måtte selv sjekke `taskId`. Nå implementerer hooken `ShouldRunForTask(string taskId)`, og bare handleren som svarer `true` for oppgaven, kjører.
- **Hooken kjører som et steg i prosessmotoren**, akkurat som systemoppgavene. Prosessmotoren prøver steget på nytt av seg selv når det feiler, så koden må tåle å kjøre mer enn én gang. `context.StepId` er den samme i alle forsøkene, og systemer hooken kaller, kan bruke den til å kjenne igjen et kall de allerede har fått. I stedet for å kaste unntak returnerer hooken et `HandlerResult`: `HandlerResult.Success()`, `HandlerResult.FailedRetryable("melding")` for en feil som kan gå over av seg selv, eller `HandlerResult.FailedPermanent("melding")` for en feil som noen må rette.
- **Hooken leser og endrer instansdata gjennom `IInstanceDataMutator`** i stedet for et `Instance`-objekt. Kontekstobjektet hooken får, for eksempel `OnTaskStartingContext`, gir deg oppgave-ID-en og mutatoren. Instansen finner du i `context.InstanceDataMutator.Instance`. Endringer du gjør gjennom mutatoren, lagrer appen når hooken er ferdig uten feil.
- **Start-hooken får ikke lenger `prefill`.** Har du brukt prefill-data i `IProcessTaskStart.Start`, flytter du den koden til `IInstantiationProcessor.DataCreation`, som fortsatt får prefill-dataene.

{{% notice warning %}}
Bare én handler av hver type kan kjøre for en oppgave. Svarer to registrerte handlere av samme type `true` for den samme oppgaven i `process.bpmn`, starter ikke appen. Det gjelder for eksempel to `IOnTaskStartingHandler`. Hadde du flere handlere for ulike oppgaver, må du passe på at `ShouldRunForTask` i dem ikke overlapper. Virket to av de gamle handlerne på samme oppgave, slår du dem sammen til én.
{{% /notice %}}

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

Hvis appen din har en klasse som implementerer `IProcessEnd`, må du flytte koden til en av disse hookene i `Altinn.App.Core.Features.Process`:

| Når koden skal kjøre | Nytt grensesnitt |
| --- | --- |
| etter at prosessen er avsluttet og lagret | `IOnProcessEndedHandler` |
| før prosessen slutter, slik at en feil kan stoppe avslutningen | `IOnTaskEndingHandler` for den siste oppgaven |

Oppgraderingen lister opp klassene og registreringene du må flytte, men skriver ikke om koden for deg.

`IOnProcessEndedHandler` har samme `Execute` og `HandlerResult` som oppgave-hookene over, men kjører for hele instansen når prosessen er ferdig, ikke for hver oppgave. Den har ingen `ShouldRunForTask`, og konteksten har ingen oppgave-ID.

Når du flytter koden fra `IProcessEnd`, må du ta hensyn til dette:

- `Execute` får et kontekstobjekt i stedet for `Instance` og listen med hendelser. Du leser og endrer data gjennom `context.InstanceDataMutator` i stedet for `IDataClient` eller `IInstanceClient`.
- Koden kjører i prosessmotoren, ikke i forespørselen fra brukeren, så `HttpContext` gir deg ikke brukerens språk eller pålogging.
- Du kan bare registrere én `IOnProcessEndedHandler`. Med flere starter ikke appen.

Se [Prosess-hooks]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}) for detaljene.

## Skjemaene

### UI-mappen følger nå prosessen

Tidligere hadde `App/ui` én mappe per layoutsett, med sidene i undermappen `layouts`. Filen `layout-sets.json` koblet layoutsettet til steget i prosessen. Den koblingen så du ellers bare igjen i URL-en:

```text
https://ttd.apps.tt02.altinn.no/ttd/min-app/#/instance/51757388/769c64af-0c52-4db6-839c-36f8284ea1d6/Task_1/Side1
```

Etter oppgraderingen heter hver mappe under `App/ui` det samme som oppgaven i prosessen, og sidene ligger fortsatt under `layouts`:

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

Mappestrukturen viser dermed selv hvilket skjema som hører til hvilket steg. Da trenger ikke appen `layout-sets.json` lenger, og oppgraderingen sletter filen.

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

Vil du bruke det nye standardvalget, fjerner du innstillingen. Sett da `"removeWhenHidden": false` på komponenter med data appen må beholde selv om de er skjult.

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
- Appen viser ikke lenger banneret om påkrevde felt, så oppgraderingen fjerner teksten `form_filler.required_description` fra tekstfilene. Den fjerner også `form_filler.required_label` hvis verdien er `*`.

Dette må du se på selv:

- **Tilbakeknappen.** `NavigationButtons` viser nå tilbakeknappen som standard. Tidligere måtte du slå den på selv. Oppgraderingen legger ikke til `"showBackButton": false` for deg, så vil du skjule knappen, må du sette det selv.
- **Egen tekst for påkrevde felt.** Har du skrevet en annen tekst enn `*` i `form_filler.required_label`, beholder oppgraderingen den og gir en advarsel, slik at du kan vurdere ordlyden.

## Lenker og API-et til appen

### URL-er bruker ikke lenger hash-ruting

I v8 begynte stien inne i appen med `#/`:

```text
https://ttd.apps.tt02.altinn.no/ttd/min-app/#/instance/51757388/769c64af-0c52-4db6-839c-36f8284ea1d6/Task_1/Side1
```

I v9 ligger den samme stien direkte i URL-en:

```text
https://ttd.apps.tt02.altinn.no/ttd/min-app/instance/51757388/769c64af-0c52-4db6-839c-36f8284ea1d6/Task_1/Side1
```

Appen omdirigerer gamle lenker med `#/` til den nye adressen. Bruk det nye formatet når du lager lenker til appen. [Språkvalg]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/oversettelse" >}}#hvordan-appen-velger-språk) viser hvordan du åpner appen på et bestemt språk med `lang`-parameteren.

### Systemer som bruker API-et til appen, får nye svar

I v9 er det prosessmotoren som flytter prosessen videre. Et system som kaller `process/next`, kan derfor få nye svar. Appen svarer for eksempel `202 Accepted` når prosessen står i en systemoppgave som venter på svar fra et annet system, og `409 Conflict` når prosessmotoren fortsatt jobber med instansen. Mens prosessmotoren jobber, kan systemet heller ikke endre data i instansen.

[Flytte prosessen videre fra et system]({{< relref "/altinn-studio/v9/develop-a-service/process/process-api" >}}) beskriver alle svarene og hvordan systemet følger med til prosessen er ferdig.

### Vi har fjernet `process/completeProcess`

Appen har ikke lenger endepunktet `PUT .../process/completeProcess`. Bruker systemet deres det til å avslutte et tilbakemeldingssteg når dere har behandlet innsendingen, kaller dere `PUT .../process/next` i stedet.

### Vi har fjernet `data/{dataGuid}/validate`

Appen har ikke lenger endepunktet `GET .../data/{dataGuid}/validate`. Bruk `GET .../instances/{instanceOwnerPartyId}/{instanceGuid}/validate` i stedet. Det godtar disse parameterne:

- `onlyIncrementalValidators`: `true` kjører bare validatorene for inkrementell validering, `false` bare de andre. Uten parameteren kjører alle.
- `ignoredValidators`: en kommaseparert liste med `ValidationSource` for validatorer som ikke skal kjøre.
- `language`: språket på valideringsmeldingene.
