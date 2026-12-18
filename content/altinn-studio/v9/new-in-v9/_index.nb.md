---
title: Hvorfor v9?
linktitle: Nytt i v9
description: Hva som endrer seg for brukerne, tjenesteeieren og utviklerne når en Altinn-app går fra v8 til v9.
weight: 2
toc: true
tags: [Reviewed]
---

Med v9 kan en innsending fortsette selv om arkivet er nede en stund. Altinn prøver å sende på nytt. Som tjenesteeier ser du i Altinn Studio hvilke innsendinger som har stoppet, og kan starte dem igjen når feilen er rettet.

## Dette er de største endringene

- Prosessmotoren tar vare på fremdriften i hver innsending. En oppgave kan vente på svar fra et annet system.
- Skjemaene får ny skrifttype og tydeligere merking av felt. Dere bestemmer når brukerne får nye versjoner av frontenden.
- Altinn tar seg av flere innstillinger og gir appen tilgang til hemmelighetene den trenger.

Skal dere oppgradere? [Følg veiledningen fra v8 til v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}). Bruk oversikten nedenfor til å finne ut hva dere må teste før dere publiserer. Utvikleren kan [se hva `studioctl` endrer i filene, og hva som gjenstår]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}).

## En ny prosessmotor flytter prosessen videre

Prosessmotoren lagrer hvor langt den har kommet etter hvert steg. Hvis neste steg feiler, kan motoren prøve igjen uten å gjenta stegene som er ferdige. Mens motoren jobber, kan ingen andre endre dataene i instansen. Gir motoren opp, finner du saken under **Instanser med problemer** i Altinn Studio. Når du har rettet feilen, kan du [starte arbeidet igjen]({{< relref "/altinn-studio/v9/manage-a-service/failed-workflows" >}}).

En [systemoppgave kan bestå av flere steg]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}) og vente på svar fra et annet system. Har dere laget egne systemoppgaver, må utvikleren [tilpasse koden og velge når motoren skal prøve igjen]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#egendefinerte-systemoppgaver-trenger-ny-form-og-nye-svarverdier).

**Test hva som skjer hvis svaret uteblir.** Et arkiv kan ha opprettet saken selv om appen aldri fikk svaret. Sørg for at [systemet kjenner igjen et nytt forsøk]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}#gjøre-hooken-trygg-å-kjøre-om-igjen), slik at det ikke oppretter to saker.

## Kode som endrer data i prosessen

- **Kode ved starten og slutten av en oppgave.** `studioctl` skriver om [prosess-hookene]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#oppgave-hookene-har-fått-nye-grensesnitt) det kjenner igjen. Kontroller hvilke oppgaver koden kjører for, og i hvilken rekkefølge. Appen lagrer endringene fra `IInstanceDataMutator` når steget lykkes. Skal brukeren kunne rette en feil, må appen oppdage den før innsending.
- **Hvem som startet arbeidet.** Når prosessmotoren kaller appen, finner ikke koden brukeren i `HttpContext`. Bruk [`IAuthenticationContext`]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/auth" >}}#informasjon-i-appen) for å finne ut hvem appen handler på vegne av.
- **Tilgang til å endre data.** `studioctl` bytter ut `taskId` med `taskIds` i `applicationmetadata.json`. Har en datatype en liste med oppgaver, avviser appen endringer i andre oppgaver. [Sjekk hvilke oppgaver som trenger skrivetilgang]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/settings" >}}#innstillinger-med-nye-standardverdier-i-v9), også når egen kode endrer data.

## Signering, betaling og kvitteringer

**Signering.** En signeringsoppgave må kreve en signatur. Appen må selv eie dataene om signaturene og hvem som skal signere. `studioctl` setter opp krav og tilganger når verktøyet har nok informasjon. [Kontroller hvem som kan signere, hvor mange som må signere, og hvem som får lese signaturene]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#signering-og-betaling).

**Betaling.** Har appen flere betalingsoppgaver etter hverandre, må hver oppgave ha sin egen datatype for betalingen. Skal brukeren kunne gå tilbake før betaling, må du [gi betalingsoppgaven handlingen `reject`]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#signering-og-betaling).

**PDF.** `studioctl` legger inn [egne PDF-oppgaver]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#pdf-en-har-fått-sitt-eget-steg-i-prosessen). Appen lager PDF-en med tjenesteeierens rettigheter. Den kan derfor inneholde opplysninger brukeren ikke ser i skjemaet. [Kontroller innholdet i den lagrede PDF-en og hvem som kan lese den]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#pdf-en-viser-det-tjenesteeieren-kan-se).

**eFormidling og Fiks Arkiv.** Oppgavene venter selv på kvitteringen. [Fjern steget som bare ventet på svar]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#eformidling-og-fiks-arkiv-trenger-ikke-lenger-et-tilbakemeldingssteg). Sjekk når appen [bekrefter mottak]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#appen-bekrefter-mottak-når-prosessen-er-ferdig), og hvilke [opplysninger arkivet får]({{< relref "/altinn-studio/v9/receive-data/fiks-arkiv" >}}#fra-v8).

## Frontenden følger med appen

I v8 fikk appene rettelser i den felles frontenden automatisk. I v9 har frontenden og backenden samme versjonsnummer. Brukerne får rettelsene når dere [oppdaterer appen og publiserer den på nytt]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}#oppdatere-til-en-nyere-versjon-av-v9).

Appen lager nå HTML-siden selv. De fleste apper trenger derfor ikke `Index.cshtml`. Har dere endret siden selv, må dere [kontrollere egne stilark og skript]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/custom-css-js" >}}). Apper med en egen frontend kan beholde filen.

## Skjemaene er lettere å lese og fylle ut

Skjemaene får en ny skrifttype. **Må fylles ut** erstatter stjernen ved påkrevde felt. Valgfrie felt får som standard etiketten **Valgfritt**. Sjekk linjeskift på små skjermer. Du kan skjule **Valgfritt** [på enkeltfelt]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/felt-innstillinger" >}}) eller [i hele appen eller én oppgave]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}#skjule-etiketten-for-valgfrie-felt).

- **Sider og komponenter.** `studioctl` [ordner sidene etter oppgave]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#ui-mappen-følger-nå-prosessen). Se hva brukeren får se mens en systemoppgave kjører. [Erstatt `SimpleTable` og `AddToList`]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#mindre-endringer-i-komponentene-og-tekstene) hvis appen bruker dem.
- **Regler og skjulte felt.** Verktøyet gjør om [JavaScript-regler til uttrykk eller C#]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#regelfilene-forsvinner) der det går. V9 fjerner som standard data i skjulte felt når oppgaven slutter. [Kontroller hvilke data den oppgraderte appen beholder]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#v9-sletter-data-i-skjulte-felt-som-standard).
- **Validering.** Serveren kontrollerer som standard påkrevde felt og valideringsuttrykk. Test [egne feilmeldinger]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#lage-valideringsmeldinger) og [hvilke feil som hindrer brukeren i å gå videre eller tilbake]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#navigasjonskomponenter-bruker-egne-valideringsinnstillinger).

## Lenker, API-er og integrasjoner

- **Lenker.** Appen sender brukeren videre fra gamle adresser. [Lag nye lenker uten `#/`]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#url-er-bruker-ikke-lenger-hash-ruting).
- **Systemer som sender inn data.** Et system kan få `202 Accepted` mens appen venter på et svar. [Kontroller hvordan systemet følger prosessen, håndterer feil og bruker API-et]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#systemer-som-bruker-api-et-til-appen-får-nye-svar). Sjekk om systemet trenger en systembruker.
- **Hendelser og varsler.** Appen kan fortsatt sende hendelser. [Flytt mottak av hendelser]({{< relref "/altinn-studio/v9/develop-a-service/integration/events" >}}#fra-v8) ut av appen. `studioctl` flytter bestillinger av [e-post og SMS]({{< relref "/altinn-studio/v9/develop-a-service/integration/notifications" >}}) til `INotificationOrderClient` der det går. Bruker dere Altinn Melding, må dere også [kontrollere hvordan appen autentiserer seg]({{< relref "/altinn-studio/v9/develop-a-service/integration/correspondence/maskinporten" >}}#kommer-du-fra-v8).

## Innstillinger og hemmeligheter

- **Oppstart.** Altinn gir appen porten og adressene den skal bruke. Mangler nødvendige innstillinger, stopper appen ved oppstart. [Bruk `studioctl` når du kjører appen lokalt]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#innstillinger-ved-oppstart).
- **Hemmeligheter.** Altinn henter hemmelighetene fra Key Vault. Appen leser dem som andre innstillinger. [Kontroller hvilke hemmeligheter appen får tilgang til]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#hemmeligheter), særlig hvis oppgraderingen ga den tilgang til hele hvelvet.
- **Kall til Altinn.** Appen går via en mellomtjener som legger til abonnementsnøkkelen og appens tilgangstoken. [Gå gjennom egne kall til plattformen]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#kall-til-plattformen). [Sjekk hvilke tilganger appen trenger i Maskinporten]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten" >}}#fra-v8) før dere publiserer.

## Bygging og publisering

`studioctl` flytter innstillingene som v9 støtter, fra `deployment/values*.yaml` til `deployment/app.yaml`. V9 ignorerer de gamle filene, også når de ligger igjen etter oppgraderingen. [Kontroller innstillingene for test og produksjon]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#publisering).

Altinn Studio kan bygge appen uten en egen `Dockerfile`. [Sjekk om dere trenger egne byggesteg eller pakker]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#bygging) før dere fjerner noe.

**Planlegg den første publiseringen.** Vent til ingen instanser står i et steg dere fjerner. V8 kan ikke fullføre arbeid som prosessmotoren i v9 har begynt på. [Se hvordan dere håndterer instanser som er i gang]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}#5-publiser-den-første-v9-versjonen).

## Sporing, målinger og logger

Appen sender spor, målinger og logger med OpenTelemetry. Dere kan fortsatt følge med i Application Insights. Flere målinger og egenskaper har fått nye navn. Bruk målinger for å telle innsendinger, siden dere bare får et utvalg av sporene. [Oppdater spørringer og varsler]({{< relref "/altinn-studio/v9/new-in-v9/changes" >}}#overvaking) og kontroller at de fanger opp feil i testmiljøet.

## studioctl er kommandolinjeverktøyet

Bruk `studioctl` til å [hente og kjøre appen lokalt]({{< relref "/altinn-studio/v9/getting-started/development/localtest" >}}) og [oppgradere den til v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}). Oppgraderingen krever .NET SDK 11 eller nyere.

Les rapporten selv om kommandoen avslutter uten feil. Ber verktøyet deg om å fullføre et steg selv, følger du anvisningene og kjører oppgraderingen igjen når du har kontrollert og committet endringene. Bygg appen og [følg opp feil og advarsler fra analysen av koden]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis" >}}). Test hele innsendingen med de rollene som skal bruke tjenesten.
