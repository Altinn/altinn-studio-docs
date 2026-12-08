---
title: Prosess
linktitle: Prosess
description: Hva prosessen i en app er, og hvordan prosessmotoren flytter den videre fra steg til steg.
weight: 60
toc: true
---

Prosessen bestemmer hvilke steg en instans går gjennom, fra brukeren starter tjenesten til innsendingen er ferdig. Den bestemmer hvilke steg brukeren fyller ut, signerer eller betaler i, hvilke steg appen gjør selv, og hvilken vei prosessen tar når den kan gå flere veier.

I v9 er det prosessmotoren som flytter prosessen fra ett steg til det neste. Denne siden forklarer hvordan det virker, og hva det betyr for deg som eier eller utvikler en tjeneste.

## Slik er en prosess bygget opp

Prosessen ligger i filen `App/config/process/process.bpmn` i app-repoet. Filen bruker [BPMN](https://en.wikipedia.org/wiki/Business_Process_Model_and_Notation), en standard for å beskrive arbeidsprosesser. Du kan [endre prosessen]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process" >}}) under **Prosess** i Altinn Studio Designer, eller direkte i filen.

En prosess har en start, en slutt og oppgaver imellom. Oppgavene er stegene i prosessen. Brukeren gjør noen av dem selv, og appen gjør resten. Kan prosessen gå flere veier, [velger en gateway vei]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/flowcontrol" >}}), for eksempel ut fra svarene i skjemaet, eller om brukeren signerte eller avviste. Når prosessen går fra en oppgave til den neste, kaller vi det en overgang.

## Oppgavetyper

Brukeren gjør disse oppgavene:

- **Utfylling** (`data`): Brukeren fyller ut skjemaet og laster opp vedlegg.
- **[Signering]({{< relref "/altinn-studio/v9/develop-a-service/process/signing" >}})** (`signing`): Brukeren, eller andre som skal signere, signerer det som er fylt ut.
- **[Betaling]({{< relref "/altinn-studio/v9/develop-a-service/process/payment" >}})** (`payment`): Brukeren betaler før innsendingen.
- **Bekreftelse** (`confirmation`): Brukeren bekrefter opplysningene i instansen.

Appen gjør [systemoppgavene]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks" >}}) selv, uten at brukeren gjør noe:

- **[PDF]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}})** (`pdf`) lager en PDF av svarene.
- **[PDF av underskjema]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/subform/subform-pdf" >}})** (`subformPdf`) lager en PDF for hver oppføring i et underskjema.
- **[eFormidling]({{< relref "/altinn-studio/v9/receive-data/eFormidling" >}})** (`eFormidling`) sender dataene til en mottaker gjennom eFormidling.
- **[Fiks Arkiv]({{< relref "/altinn-studio/v9/receive-data/fiks-arkiv" >}})** (`fiksArkiv`) sender dataene til et arkivsystem gjennom KS Fiks.
- **[Egne systemoppgaver]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}})** gjør det utviklerne har skrevet kode for, for eksempel å melde saken inn i et fagsystem.

Innstillingene til hver oppgave finner du under [Oppgavetyper]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types" >}}).

Eldre apper kan også ha en tilbakemeldingsoppgave (`feedback`), der instansen venter til et system hos tjenesteeieren flytter prosessen videre. Oppgavetypen virker fortsatt i v9, men vi faser den ut, og nye apper bør ikke bruke den. Skal prosessen vente på et system, bruker dere en [systemoppgave som venter på svar]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}#vente-på-svar-fra-et-annet-system) i stedet.

## Prosessmotoren flytter prosessen videre

Appen bestemmer hva som skal skje, og prosessmotoren sørger for at det blir gjort. Prosessmotoren er en egen tjeneste i Altinn-plattformen. Når prosessen skal videre, deler appen overgangen opp i steg og gir dem til prosessmotoren. Prosessmotoren kaller appen for hvert steg, så det er fortsatt appen som gjør selve arbeidet. Etter hvert steg lagrer prosessmotoren hvor langt den har kommet, så arbeidet fortsetter der det stoppet hvis noe går galt underveis.

![Altinn-appen sier hva som skal skje, og prosessmotoren ber appen gjøre ett steg om gangen. Prosessmotoren lagrer hvert steg: to er fullført, ett kjører, og ett står i kø.](./prosessmotor-oversikt.png "Appen sier hva som skal skje. Prosessmotoren sørger for at det blir gjort.")

Alle apper på v9 bruker prosessmotoren. Den er ikke noe du slår av eller på.

Prosessmotoren samler stegene i *arbeidsflyter*. En overgang består av én eller flere arbeidsflyter, og det er dem du ser i Altinn Studio når noe har feilet.

### Slik går det fra start til slutt

Bildet under viser prosessen i en ny app, med stegene prosessmotoren kjører i hver overgang.

![Prosessen Start, Utfylling, systemoppgaven Lag PDF og Slutt. Under hver overgang står stegene prosessmotoren kjører. Under Utfylling står det appen gjør selv mens brukeren fyller ut. Nederst står hendelsene, som går som egne jobber i bakgrunnen hvis appen sender hendelser.](./prosessmotor-steg.png "Prosessen, stegene prosessmotoren kjører, og jobbene i bakgrunnen")

Mens brukeren fyller ut skjemaet, svarer appen selv på validering, beregninger og lagring underveis, som før. Prosessmotoren er bare med når prosessen skal videre. Når brukeren sender inn, sjekker appen svarene først, så brukeren får beskjed om feil med en gang. Deretter gir appen overgangen til prosessmotoren, som avslutter utfyllingen, lagrer at prosessen har gått videre og kjører systemoppgaven som lager PDF-en.

Mens prosessmotoren jobber med en overgang, er instansen låst. Verken brukeren, appen eller andre systemer kan endre skjemadataene eller vedleggene før overgangen er ferdig.

## Brukeren venter på svaret

Når brukeren sender inn, venter appen til prosessmotoren er ferdig med overgangen, og viser en lastevisning imens.

Venter en systemoppgave på svar fra et annet system, for eksempel en kvittering fra eFormidling, venter ikke appen på svaret. Brukeren [ser at oppgaven venter]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/visning" >}}), og kan trygt lukke siden og komme tilbake senere. Appen sender brukeren videre når oppgaven er ferdig.

Et system som flytter prosessen med API-et til appen, venter på samme måte. [Slik svarer appen systemet]({{< relref "/altinn-studio/v9/develop-a-service/process/process-api" >}}).

## Prosessmotoren prøver på nytt

Feiler et steg fordi noe er midlertidig nede, for eksempel et annet system eller en tjeneste i plattformen, prøver prosessmotoren steget på nytt. Pausen mellom forsøkene øker gradvis fra ett sekund til fem minutter, og som standard prøver prosessmotoren i opptil ett døgn.

Et steg som er fullført, kjører ikke på nytt. Men et steg kan gjøre jobben sin og bli avbrutt før prosessmotoren får vite at det er ferdig, for eksempel hvis appen starter på nytt akkurat da. Da kjører steget en gang til. Prosessmotoren sørger altså for at hvert steg kjører minst én gang, men den kan ikke love at et steg bare kjører én gang.

Plattformens egne steg tåler dette. Har appen egen kode i prosessen, for eksempel [kode som kjører når en oppgave starter eller slutter]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/pre-post-hooks" >}}) eller [egne systemoppgaver]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}), må den også tåle det. Sender koden en melding eller oppretter en sak i et annet system, må den sørge for at det ikke skjer to ganger.

Nyttige spørsmål til utviklerne:

- Hva skjer hvis koden vår kjører to ganger for den samme instansen?
- Hvordan ser koden at jobben allerede er gjort?
- Kan systemene vi sender til, kjenne igjen et kall de allerede har fått? Plattformen gir hvert steg en nøkkel, `StepId`, som er den samme i alle forsøkene på steget. [Slik bruker utviklerne nøkkelen]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/custom" >}}#gjøre-oppgaven-trygg-å-kjøre-om-igjen).

## Når noe feiler

Noen feil går over av seg selv, og da går prosessen videre når prosessmotoren prøver på nytt. Andre feil, som en feil i koden eller en tilgang som mangler, retter seg ikke selv. Prosessmotoren ser ikke alltid forskjell, så det kan ta en stund før den gir opp.

Når prosessmotoren har gitt opp, står instansen stille til noen har rettet feilen og startet arbeidsflyten på nytt:

- Har en systemoppgave feilet, kan brukeren ofte klikke **Prøv igjen** selv.
- Ellers ser brukeren siden «Noe gikk galt», med referanser til brukerservice. Da må dere eventuelt [starte arbeidsflyten på nytt]({{< relref "/altinn-studio/v9/manage-a-service/failed-workflows" >}}) fra **Instanser med problemer** i Altinn Studio.

Under **Varslinger** i innstillingene for organisasjonen i Altinn Studio kan dere få varsel når appen ikke klarer å opprette en instans eller flytte prosessen videre. Ikke alle feil gir varsel, så følg også med på **Instanser med problemer**.

## Når du publiserer en ny versjon av appen

Publiserer du en ny versjon mens prosessmotoren er midt i en overgang, fortsetter overgangen på den nye versjonen. Stegene som gjenstår, kjører med koden i den nye versjonen. Men hvilke steg som gjenstår, og hvilken oppgave overgangen går til, bestemte den gamle versjonen da overgangen startet. Det samme gjelder en arbeidsflyt som har feilet: Den kjører på versjonen som er publisert når noen starter den på nytt.

Det kan gå galt når den nye versjonen

- fjerner eller gjør om en oppgave som instanser står i
- setter inn, fjerner eller bytter om på arbeidsstegene i en systemoppgave
- legger til eller fjerner kode som skal kjøre når en oppgave starter, slutter eller blir avbrutt, eller når prosessen er ferdig

Da kan instansen feile, hoppe over arbeid eller gjøre arbeid om igjen. Det gjelder særlig instanser som står lenge i et steg, for eksempel i en systemoppgave som venter på svar, og arbeidsflyter som har feilet og venter på at noen starter dem på nytt. [Planlegg slike endringer]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}#endre-en-oppgave-mens-instanser-er-underveis) sammen med utviklerne.

Har dere publisert en v9-versjon av appen, skal dere ikke gå tilbake til v8. Versjon 8 [kan ikke gjøre ferdig]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}#v8-kan-ikke-gjøre-ferdig-det-v9-har-begynt-på) det prosessmotoren har begynt på.

{{<children />}}
