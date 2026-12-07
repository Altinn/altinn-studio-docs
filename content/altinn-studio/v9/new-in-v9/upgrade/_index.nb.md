---
title: Slik oppgraderer du appen fra v8 til v9
linktitle: Oppgradere fra v8
description: Slik oppgraderer du en Altinn-app fra v8 til v9 med studioctl.
weight: 10
toc: true
tags: [Reviewed]
---

Vi anbefaler at du oppgraderer appen med kommandolinjeverktøyet studioctl. `studioctl app upgrade` gjør mesteparten av jobben for deg. Verktøyet går gjennom appen og endrer de filene som trenger det. Hva det endrer, og hva du må gjøre selv, står i [Dette endrer oppgraderingen i appen din]({{< relref "/altinn-studio/v9/new-in-v9/upgrade/changes" >}}).

## Dette gjør du som tjenesteeier

Det er som regel utvikleren eller leverandøren din som kjører oppgraderingen. Som tjenesteeier bør du

- avtale med dem når dere skal oppgradere appen
- lese [Dette endrer oppgraderingen i appen din]({{< relref "/altinn-studio/v9/new-in-v9/upgrade/changes" >}}) og vurdere hva endringene betyr for brukerne
- teste appen grundig i testmiljøet før dere publiserer den i produksjon
- avtale når dere skal [publisere den første v9-versjonen](#5-publiser-den-første-v9-versjonen)

## 1. Sett opp studioctl og hent appen

Har du ikke appen på maskinen din, følger du [veiledningen for å sette opp utviklingsmiljøet på egen maskin]({{< relref "/altinn-studio/v9/getting-started/studioctl" >}}). Der installerer du studioctl, logger inn og henter appen.

Har du appen på maskinen fra før, trenger du ikke hente den på nytt. Har du ikke studioctl ennå, [installerer du verktøyet]({{< relref "/altinn-studio/v9/getting-started/studioctl#installer-studioctl" >}}). Har du studioctl fra før, oppdaterer du til siste versjon:

```bash
studioctl self update
```

## 2. Gjør appen klar

Slik gjør du appen klar før du oppgraderer:

- Commit alt du har jobbet med. Oppgraderingen stopper hvis repositoriet har endringer du ikke har committet.
- Lukk appen i editoren din, for eksempel Visual Studio eller Visual Studio Code.
- Lag en egen branch, slik at du har et punkt å gå tilbake til hvis du vil angre oppgraderingen.
- Kontroller at du har .NET SDK 11 eller nyere. Kjør `dotnet --version` i rotmappen til appen. Bruker du en forhåndsversjon av .NET 11, må den være 11.0.100-rc.2 eller nyere. Har appen en `global.json` som velger en eldre versjon, må du endre den. Oppgraderingen stopper og sier fra hvis versjonen er for gammel.

## 3. Kjør oppgraderingen

Gå til rotmappen i prosjektet ditt og kjør:

```bash
studioctl app upgrade v9
```

v9 er standardvalget, så `studioctl app upgrade` gjør det samme.

Verktøyet går gjennom appen steg for steg og skriver ut hva det endrer. Les gjennom utskriften. Der oppgraderingen ikke klarer å gjøre en endring selv, sier den fra om hva du må ordne manuelt. [Dette endrer oppgraderingen i appen din]({{< relref "/altinn-studio/v9/new-in-v9/upgrade/changes" >}}) forklarer endringene og hva du må gjøre selv.

## 4. Kontroller at appen fungerer

Start den lokale testplattformen og kjør appen:

```bash
studioctl env up
studioctl app run
```

Fyll ut skjemaet, gå gjennom hele prosessen og se at PDF-en og kvitteringen blir slik du forventer. Se [veiledningen for å jobbe med tjenesten lokalt på egen maskin]({{< relref "/altinn-studio/v9/getting-started/development/localtest" >}}) hvis du trenger hjelp til det lokale oppsettet.

Bruker et system API-et til appen, for eksempel et sluttbrukersystem eller et fagsystem hos dere, tester dere det også. Appen kan [svare systemet på nye måter]({{< relref "/altinn-studio/v9/new-in-v9/upgrade/changes" >}}#systemer-som-bruker-api-et-til-appen-får-nye-svar) i v9.

## 5. Publiser den første v9-versjonen

Når du publiserer den første v9-versjonen, tar den over instansene som brukerne startet i v8. Tenk på tre ting før du publiserer.

### Instanser som venter på en kvittering, blir stående

I v8 flyttet appen en instans videre fra et tilbakemeldingssteg (en `feedback`-oppgave) når kvitteringen fra eFormidling eller Fiks Arkiv kom. Det gjør ikke v9. En instans som venter på en slik kvittering i et tilbakemeldingssteg når du publiserer, blir stående der.

Publiser derfor når ingen instanser venter i tilbakemeldingssteget, for eksempel om natten. Kvitteringene kommer som regel i løpet av noen minutter, så steget tømmer seg raskt når det er lite trafikk. [Søk etter instansene til appen i Storage]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/instance" >}}) med `process.currentTask` satt til ID-en til steget, så ser du hvilke som venter. Oppgraderingen lister opp alle tilbakemeldingsstegene i appen.

### Instanser som stod i en systemoppgave i v8, kjører oppgaven på nytt

Hadde appen systemoppgaver i v8, for eksempel en PDF-oppgave, kan det finnes instanser som står i en slik oppgave når du publiserer v9-versjonen. I v8 ble instansen stående i systemoppgaven når oppgaven feilet, og appen kjørte oppgaven på nytt ved neste kall til `process/next`. I v9 kjører prosessmotoren systemoppgavene, og den har ingen arbeidsflyt for en oppgave som startet i v8.

Appen kjenner igjen disse instansene og behandler dem som en systemoppgave som har feilet:

- Brukeren ser siden «Noe gikk galt» med knappen **Prøv igjen**.
- **Prøv igjen** starter oppgaven på nytt. Det samme gjør et system som kaller `process/next` eller `process/resume`. Når oppgaven er ferdig, går prosessen videre som vanlig.
- Instansen går ikke videre av seg selv. Den blir stående til brukeren klikker på **Prøv igjen**, eller til et system kaller ett av de to endepunktene. Instansen har ingen arbeidsflyt, så Altinn Studio viser den ikke under **Instanser med problemer**, og du kan ikke starte oppgaven på nytt derfra.

Oppgaven starter som et nytt besøk i oppgaven. Det betyr dette:

- Har oppgaven en `IOnTaskStartingHandler`, kjører den, selv om oppgaven allerede startet én gang i v8.
- Appen registrerer at oppgaven har startet en gang til. Sender appen hendelser, kommer `app.instance.process.movedTo.{taskId}` også en gang til.
- Appen fjerner dataelementene som er merket som laget av oppgaven, for eksempel PDF-en fra PDF-oppgaven, før oppgaven lager dem på nytt. Det en egendefinert systemoppgave har lagret uten en slik merking, blir liggende.
- Lager oppgaven en PDF etter at brukeren har klikket på **Prøv igjen**, får PDF-en språket fra brukerprofilen, ikke språket brukeren har valgt i appen.

Dette må du passe på:

- **Behold systemoppgaven i `process.bpmn`.** Fjerner du oppgaven eller gjør den om til noe annet enn en systemoppgave, svarer appen `409 Conflict` og kjører den ikke. Da blir instansen stående.
- **Kontroller at koden tåler å kjøre en gang til.** Spør utviklerne om start-hooken og systemoppgaven tåler å kjøre på nytt for en instans som feilet i v8, uten å sende den samme meldingen eller opprette den samme saken to ganger.
- **Kontroller systemer som sender handlinger med `process/next`.** Tillater prosessen `reject` fra oppgaven, avbryter `reject` oppgaven uten å kjøre den, som i v8. Alle andre handlinger enn `write` og navnet på oppgavetypen avviser appen med `409 Conflict`.

Se [Hva brukeren ser mens en systemoppgave kjører]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/visning" >}}) for hvem som kan bruke **Prøv igjen**.

### v8 kan ikke gjøre ferdig det v9 har begynt på

Finner du en feil i v9-versjonen, retter du den og publiserer en ny v9-versjon. Ikke gå tilbake til v8. Er v9 midt i arbeidet med en instans når du går tilbake, kan ikke v8 gjøre det ferdig, og instansen står fast. Publiserer du v9 igjen innen et døgn, fortsetter arbeidet av seg selv. Etter det må dere få hver instans i gang igjen med `process/resume`.

## 6. Følg med etter at dere har publisert

Følg med på **Instanser med problemer** i Altinn Studio de første dagene etter at v9-versjonen er i produksjon. Der ser dere instansene der prosessmotoren har gitt opp, og dere kan [starte arbeidsflyten på nytt]({{< relref "/altinn-studio/v9/manage-a-service/failed-workflows" >}}) når feilen er rettet.

Under **Varslinger** i innstillingene for organisasjonen i Altinn Studio kan dere få varsel når appen ikke klarer å opprette en instans eller flytte prosessen videre.

## Oppdatere til en nyere versjon av v9

Kommer det en nyere versjon av v9, kjører du oppgraderingen på nytt. Gjør appen klar som i [steg 2](#2-gjør-appen-klar) først, og kjør deretter:

```bash
studioctl self update
studioctl app upgrade v9
```

Oppgraderingen flytter appen til den nyeste versjonen av v9. Har noe endret seg siden versjonen appen bruker, skriver oppgraderingen om koden for deg, eller sier fra om hva du må gjøre selv. Den nye versjonen har også med seg rettelsene i frontenden. Brukerne får dem når dere publiserer appen.

{{<children />}}
