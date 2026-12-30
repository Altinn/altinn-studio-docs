---
title: Assistent
description: Slik bruker du KI-assistenten i Studio
hidden: true
tags: [Reviewed]
---

{{% notice info %}}
Assistenten er i lukket beta og bare tilgjengelig for noen få tjenesteeiere. Vil organisasjonen din også bli med i betaen? [Kontakt oss](https://altinn.studio/info/contact).
{{% /notice %}}

Assistenten er en KI-agent som kan hjelpe deg med å bygge apper i Altinn Studio. Den kan blant annet hjelpe deg med å

- generere en app ut fra et eksisterende PDF-skjema
- oversette appen til andre språk
- sette opp dynamisk visning av elementer
- finne og rette opp feil i appen

Den har tilgang til Studio-dokumentasjonen og kan også svare på spørsmål om skjemaoppsett, tilgangsstyring og andre funksjoner i verktøyet.

Assistenten er spesielt tilpasset Altinn og apputvikling, og egner seg ikke for andre bruksområder. Den kan gi svar som ikke alltid er helt presise, så kontroller alltid endringene før du publiserer appen.

## Tilgang

Du kan bruke assistenten hvis du er medlem av en tjenesteeier som er med i den lukkede betaen. Da kan du bruke den i appene til tjenesteeieren og i apper du eier selv.

Har du ikke tilgang, viser ikke Studio **Assistent** i menylinjen, selv om du har slått på funksjonsflagget.

## Slå på assistenten

Assistenten er skjult bak et funksjonsflagg mens den er i lukket beta. Slik slår du den på:

1. Gå til [altinn.studio/info/flags](https://altinn.studio/info/flags).
2. Slå på bryteren for **aiAssistant**.
3. Åpne en app i Studio. Har du tilgang, ser du **Assistent** i menylinjen øverst.

## Stille spørsmål

Når **Tillat endringer** er av, fungerer assistenten som en chatbot og svarer ut fra Altinn-dokumentasjonen.

Trenger assistenten å endre appen for å svare deg, spør den om lov først. Klikk på **Tillat endringer** for å la den gjøre endringene, eller **Ikke nå** for å la være.

## Endre appen

Når **Tillat endringer** er på, gjør assistenten endringer i appen ut fra instruksjonene dine. Jo tydeligere instruksjonene er, desto bedre blir resultatet.

Assistenten jobber med appen slik du har den i Altinn Studio, også med endringer du ikke har delt. Når assistenten er ferdig, ligger endringene i grenen du står i, men de er ikke delt ennå. Du ser over og deler dem [på samme måte som endringene dine]({{< relref "/altinn-studio/v9/getting-started/development/basic-form#lagre-og-dele-endringer" >}}). Når du har delt dem, viser historikken til appen at assistenten var med på å lage dem.

Har du endringer som ikke er delt, spør Studio om du vil fortsette før assistenten begynner. Assistenten bygger videre på endringene dine. Sletter du endringene til assistenten etterpå, sletter du også dine egne. Vil du kunne gå tilbake til endringene dine, klikker du på **Avbryt** og deler dem først.

Endrer assistenten filer som styrer tilgangen til appen, hvordan appen lagrer data, eller hvilke tredjepartsbiblioteker appen bruker, viser Studio varselet **Viktige filer er endret**. Kontroller disse endringene ekstra nøye før du publiserer.

### Når assistenten ikke legger inn endringene

Endrer du en fil som assistenten også endrer, eller bytter du gren mens assistenten jobber, legger den ikke inn noen av endringene sine. Den forteller deg det i svaret. Be om endringene på nytt hvis du fortsatt vil ha dem.

## Legge ved filer

Du kan legge ved filer i meldingene til assistenten, for eksempel et PDF-skjema du vil lage en app av. Klikk på **Last opp vedlegg** og velg filene. Assistenten godtar

- PDF-filer (`.pdf`)
- tekstfiler (`.md` og `.txt`)
- bilder (`.png`, `.jpg`, `.jpeg`, `.gif` og `.webp`)

Andre filtyper kan du ikke legge ved. Hver fil kan være på opptil 20 MB, og alle vedleggene i én melding kan til sammen være på opptil 45 MB.

## Tråder

Med tråder kan du starte nye samtaler uten kontekst fra gamle meldinger. Klikk på **Ny tråd** for å starte en ny tråd. Vi anbefaler at du bruker én tråd per tema og lager nye tråder ofte.

Du kan slette en tråd selv med **Slett tråden**, men da kan du ikke gjenopprette den. Studio sletter inaktive tråder automatisk etter 90 dager.

## Personvern

Ikke send personopplysninger eller sensitiv informasjon til assistenten. Det gjelder også vedlegg og innholdet i appen.

Vi lagrer meldinger i 90 dager og bruker dataene til å feilsøke og forbedre assistenten. Vi bruker dem også til fakturering, men ikke til å trene KI-modeller.

## KI-modeller

Assistenten bruker OpenAI-modeller som kjører på Microsofts infrastruktur i EØS.

## Kostnad

Assistenten er gratis å bruke i den lukkede betaen. Etter betaperioden kan det påløpe kostnader for tjenesteeiere som bruker assistenten.

## Gi tilbakemelding

Vi vil gjerne høre hva du synes. Klikk på tommel opp eller tommel ned under et svar fra assistenten for å fortelle oss om svaret var nyttig. Du kan også skrive en kommentar. Har du et forslag til forbedring? Opprett en sak i [Altinn Studio-repositoriet på GitHub](https://github.com/Altinn/altinn-studio/issues).
