---
title: Hvorfor v9?
linktitle: Nytt i v9
description: Bakgrunnen for v9 og hva den nye versjonen betyr for deg som eier eller utvikler en Altinn-app.
weight: 2
toc: true
tags: [Reviewed]
---

Med v9 tåler appen feil bedre, systemoppgavene kan gjøre mer, og du ser i Altinn Studio når noe har stoppet. Altinn er i full drift for alle innbyggere og virksomheter i Norge, og da må innsendingene komme helt frem, også når noe feiler underveis.

{{% notice info %}}
Skal du oppgradere en app fra v8? Følg [veiledningen for å oppgradere appen fra v8 til v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}).
{{% /notice %}}

## Dette er de største endringene

- En ny prosessmotor flytter prosessen videre og prøver på nytt når noe feiler.
- Altinn Studio viser instansene der prosessen har stoppet, og du kan prøve på nytt derfra.
- Systemoppgavene kan gjøre arbeidet i flere steg og vente på svar fra andre systemer.
- Frontenden følger med appen og har samme versjon som backenden.
- Skjemaene har fått en skrifttype som er lettere å lese, og de viser tydeligere hvilke felt som er påkrevde.
- `studioctl` er kommandolinjeverktøyet for å utvikle og oppgradere apper.

## En ny prosessmotor flytter prosessen videre

I v9 er det prosessmotoren som flytter prosessen fra ett steg til det neste. Den er en egen tjeneste i Altinn-plattformen. Appen bestemmer hva som skal skje, og prosessmotoren kaller appen for å gjøre hvert steg. Etter hvert steg lagrer prosessmotoren hvor langt den har kommet.

Det gir disse fordelene:

- Feiler et steg fordi noe er midlertidig nede, prøver prosessmotoren på nytt. Steg som allerede er fullført, kjører ikke en gang til.
- Gir prosessmotoren opp, stopper instansen der feilen skjedde. Du finner den under **Instanser med problemer** i Altinn Studio og kan prøve på nytt derfra når feilen er rettet.
- En systemoppgave kan gjøre arbeidet i flere steg og vente på svar fra et annet system, for eksempel en kvittering fra eFormidling. Brukeren trenger ikke vente imens. [Slik lager du en systemoppgave med flere steg]({{< relref "/altinn-studio/v9/develop-a-service/process/service-tasks/flere-steg" >}}).

Det betyr dette for deg:

- Brukeren som sender inn, venter fortsatt til prosessen har gått videre.
- Et steg kan kjøre mer enn én gang. Har appen egen kode i prosessen, må koden tåle det. [Slik prøver prosessmotoren på nytt]({{< relref "/altinn-studio/v9/develop-a-service/process" >}}#prosessmotoren-prøver-på-nytt).
- Mens prosessmotoren flytter prosessen videre, er instansen låst, og ingen kan endre dataene i den.
- Systemer som flytter prosessen med API-et til appen, kan få nye svar. [Slik svarer appen systemet]({{< relref "/altinn-studio/v9/develop-a-service/process/process-api" >}}).

Siden om [prosessen]({{< relref "/altinn-studio/v9/develop-a-service/process" >}}) forklarer hvordan prosessmotoren virker.

## Frontenden følger med appen

I v8 hentet appene frontenden fra ett felles sted hos Altinn. Rettelser og forbedringer i frontenden kom dermed ut til alle appene uten at tjenesteeierne gjorde noe.

I v9 er frontenden en del av pakkene appen bygger på, og appen leverer den selv. Det betyr dette for deg:

- Frontenden og backenden har alltid samme versjonsnummer. Du slipper å finne ut hvilken frontend-versjon som passer med hvilken backend-versjon.
- Rettelser og forbedringer i frontenden kommer ikke lenger av seg selv. Appen får dem når dere [oppdaterer den til en nyere versjon av v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}#oppdatere-til-en-nyere-versjon-av-v9) og publiserer den.

Appen bygger også HTML-siden selv, så de fleste apper har ikke lenger filen `Index.cshtml` etter oppgraderingen. Det gir to fordeler:

- Appen kan gjøre klar mer av informasjonen med en gang og laster derfor raskere i nettleseren til brukeren.
- Vi kan videreutvikle bibliotekene uten å be deg endre denne filen. Du kan fortsatt [legge til egne JavaScript- og CSS-filer]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/custom-css-js" >}}) hvis du vil overstyre noe.

Noen apper beholder `Index.cshtml`. Det gjelder apper som

- ikke tilbyr brukeropplevelsen fra app-frontenden vår
- har bygget sin egen versjon av app-frontenden
- har en helt egen frontend

Har appen din fortsatt filen etter oppgraderingen, går vi ut fra at du vil styre innholdet og frontenden selv.

## Skjemaene er lettere å lese og fylle ut

Skjemaene har fått en ny skrifttype som er lettere å lese.

Alle felt har også fått en etikett etter ledeteksten:

- Påkrevde felt har **Må fylles ut** i stedet for `*`.
- Andre felt har **Valgfritt**.

Banneret «Påkrevde felter er markert med *» er borte. Du kan [skjule etiketten **Valgfritt** på enkeltfelt]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/felt-innstillinger" >}}) eller [i hele appen eller i en oppgave]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings#skjule-etiketten-for-valgfrie-felt" >}}).

Både den nye skrifttypen og etikettene kan gjøre at tekst går over flere linjer enn før. Se gjennom skjemaene etter oppgraderingen, og sjekk at du er fornøyd med hvordan de ser ut.

## studioctl er kommandolinjeverktøyet

Du bruker `studioctl` til å logge inn, hente appen, starte en lokal testplattform og kjøre appen på egen maskin. Det er også `studioctl` som oppgraderer appen din fra v8 til v9 og til nyere versjoner av v9.

[Veiledningen for å jobbe med tjenesten lokalt på egen maskin]({{< relref "/altinn-studio/v9/getting-started/development/localtest" >}}) viser hvordan du bruker verktøyet i det daglige.

{{<children />}}
