---
title: Assistent
description: Slik bruker du KI-assistenten i Studio
hidden: true
tags: [needsReview]
---

{{% notice info %}}
Assistenten er i lukket beta og bare tilgjengelig for noen få tjenesteeiere. Vil organisasjonen din også bli med i betaen? [Kontakt oss](https://altinn.studio/info/contact).
{{% /notice %}}

Assistenten er en KI-agent som kan hjelpe deg med å bygge apper i Altinn Studio. Den kan blant annet hjelpe deg med å

- generere en app ut fra et eksisterende PDF-skjema
- oversette appen til andre språk
- sette opp dynamisk visning av elementer
- finne og rette opp feil i appen

Assistenten har tilgang til Studio-dokumentasjonen og kan også svare på spørsmål om skjemaoppsett, tilgangsstyring og andre funksjoner i verktøyet.

{{% notice warning %}}
Assistenten er spesielt tilpasset Altinn og apputvikling, og egner seg ikke for andre bruksområder. Den kan gi svar som ikke alltid er helt presise, så kontroller alltid endringene før du publiserer appen.
{{% /notice %}}

## Tilgang

Du kan bruke assistenten hvis du er medlem av en tjenesteeier som er med i den lukkede betaen. Da kan du bruke den i appene til tjenesteeieren og i apper du eier selv.

Har du ikke tilgang, viser Studio en melding om det når du åpner **Assistent**.

## Slå på assistenten

Assistenten er skjult bak et funksjonsflagg mens den er i lukket beta. Slik slår du den på:

1. Gå til [altinn.studio/info/flags](https://altinn.studio/info/flags).
2. Slå på bryteren for **ai-assistant**.
3. Åpne en app i Studio. Da ser du **Assistent** i menylinjen øverst.

## Stille spørsmål

Når **Tillat endringer i appen** er av, fungerer assistenten som en chatbot og svarer ut fra Altinn-dokumentasjonen.

## Endre appen

Når **Tillat endringer i appen** er på, gjør assistenten endringer i appen ut fra instruksjonene dine. Jo tydeligere instruksjonene er, desto bedre blir resultatet.

Assistenten jobber med appen slik du har den i Altinn Studio, også med endringer du ikke har delt. Når assistenten er ferdig, ligger endringene i grenen du står i, men de er ikke delt ennå. Slik ser du over endringene og deler dem:

1. Klikk på **Del dine endringer** i menylinjen.
2. Klikk på **Se siste endringer** for å se hva assistenten har endret.
3. Beskriv endringene i tekstboksen og klikk på **Del endringer**.

Når du har delt endringene, viser historikken til appen at assistenten var med på å lage dem.

Står du i en annen gren enn `master`, må du flette grenen inn i `master` før du kan publisere endringene. Les mer om [hvordan du jobber med grener i Altinn Studio]({{< relref "../../development/branching" >}}).

### Når du har endringer du ikke har delt

Har du endringer du ikke har delt når du sender en melding, varsler Altinn Studio deg først. Assistenten bygger videre på endringene dine, og hvis du sletter endringene til assistenten etterpå, sletter du også dine egne. Du kan

- klikke på **Fortsett uten å dele** for å sende meldingen
- klikke på **Avbryt** og dele endringene dine med **Del dine endringer** før du sender meldingen på nytt

### Når assistenten ikke legger inn endringene

Endrer du en fil som assistenten også endrer, eller bytter du gren mens assistenten jobber, legger den ikke inn noen av endringene sine. Den forteller deg det i svaret. Be om endringene på nytt hvis du fortsatt vil ha dem.

## Legge ved filer

Du kan legge ved filer i meldingene til assistenten, for eksempel et PDF-skjema du vil lage en app av. Klikk på **Last opp vedlegg** og velg filene. Assistenten godtar

- PDF-filer (`.pdf`)
- tekstfiler (`.md` og `.txt`)
- bilder (`.png`, `.jpg`, `.jpeg`, `.gif` og `.webp`)

Andre filtyper kan du ikke legge ved. Hver fil kan være på opptil 20 MB, og alle vedleggene i én melding kan til sammen være på opptil 45 MB.

## Tråder

Tråder lar deg opprette nye samtaler uten kontekst fra gamle meldinger. Vi anbefaler at du bruker én tråd per tema og lager nye tråder ofte. Inaktive tråder slettes automatisk etter 90 dager.

## Personvern

Ikke send personopplysninger eller sensitiv informasjon til assistenten. Vi lagrer meldingene dine i 90 dager. Vi bruker dataene til å feilsøke og forbedre assistenten, og også til fakturering. Vi bruker dem ikke til å trene KI-modeller.

## Data og KI-modeller

Assistenten bruker språkmodeller gjennom Microsoft Azure. I betaen kan vi behandle dataene dine utenfor EU. Vi skal gå over til å behandle alt kun i EU før betaperioden slutter.

## Kostnad

Assistenten er gratis å bruke i den lukkede betaen. Etter betaperioden kan bruk påløpe kostnader for tjenesteeiere.

## Gi tilbakemelding

Vi vil gjerne høre hva du synes. Bruk tilbakemeldingsfunksjonen under hver assistent-melding for å fortelle oss hvordan den fungerer for deg. Har du et forslag til forbedring? Opprett en sak i [Altinn Studio-repoet på GitHub](https://github.com/Altinn/altinn-studio/issues).
