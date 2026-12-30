---
title: Ordliste
linktitle: Ordliste
description: Oversikt over ord og begreper i Altinn Studio-dokumentasjonen, forklart for tjenesteeiere
toc: true
tags: [Reviewed]
---

Denne ordlisten inneholder forklaringer av ord og begreper som vi bruker i dokumentasjonen for Altinn Studio. Den er først og fremst rettet mot deg som er tjenesteeier. Ordene er sortert alfabetisk.

## A

### Alarmering
Å reagere automatisk på den overvåkede informasjonen, eller mønstre i dataene. Du kan sette opp regler som varsler deg når noe uvanlig skjer.

**Eksempel:** Du får en e-post eller SMS hvis feilraten i appen din plutselig øker til over 5 % av alle forespørsler.

### App
En tjeneste eller applikasjon utviklet i Altinn Studio. Vi bruker dette begrepet konsekvent i stedet for «applikasjon» i dokumentasjonen.

**Eksempel:** Du kan konfigurere appen til å sende e-postvarslinger.

### Appinstans
En kjørende kopi av en app. Som standard kjører hver app i minst to kopier, og flere når belastningen øker, slik at appen hele tiden er tilgjengelig.

**Eksempel:** Hvis den ene kopien av appen slutter å svare, tar den andre over automatisk, slik at brukerne ikke merker noe.

**Ikke å forveksle med:** Instans, som er en enkelt utfylling av et skjema.

### authLevel (autentiseringsnivå)
Hvor høyt sikkerhetsnivå brukeren har logget inn med, for eksempel nivå 3 eller 4 med ID-porten. Selvidentifiserte brukere har nivå 0.

**Eksempel:** En tjeneste som håndterer sensitive opplysninger, kan kreve et høyere autentiseringsnivå enn en enklere tjeneste.

### Autorisasjonspolicy
Regler som styrer hvem som har tilgang til å gjøre hva i en app.

**Eksempel:** Du må oppdatere autorisasjonspolicyen for å gi tjenesteeieren tilgang til beskyttede data.

## B

### Backend
Et system eller en tjeneste som kjører på en server og håndterer databehandling og lagring, i motsetning til frontend som brukeren ser og samhandler med.

**Eksempel:** Når du sender inn et skjema, sender appen dataene til en backend som behandler og lagrer dem.

### Bekreftelsesoppgave
Prosessoppgave der brukeren kan bekrefte data. Når brukeren bekrefter, får instansen en hendelse som viser hvem som bekreftet.

**Eksempel:** Du kan bruke en bekreftelsesoppgave til å la brukeren bekrefte at opplysningene stemmer, før brukeren sender inn skjemaet.

### Beskyttede data
Opplysninger som krever ekstra tilgangskontroll, for eksempel personopplysninger om andre enn brukeren, eller konfidensiell eller gradert informasjon. Du krever egne handlinger i autorisasjonspolicyen for å lese og endre dem.

### Betaling
Funksjonalitet for å integrere betalingsløsninger i en app.

**Eksempel:** Du kan sette opp betaling for et gebyr knyttet til søknaden, som brukeren betaler før de sender inn søknaden.

### BPMN (Business Process Model and Notation)
Standard for å modellere forretningsprosesser. Altinn Studio bruker den til å beskrive prosessen i en app.

### Bruker
Person som bruker eller fyller ut en app. Tidligere kalt «sluttbruker», men vi bruker nå det enklere «bruker».

## D

### Dataelement
En del av dataene i en instans, for eksempel selve skjemautfyllingen eller et vedlegg.

**Eksempel:** Skjemadataene, et vedlagt bilde og PDF-kvitteringen er alle egne dataelementer i samme instans.

### Datamodell
Strukturen som definerer hvilke data som kan lagres og behandles i en app.

**Eksempel:** Datamodellen kan definere at feltet «Fødselsdato» skal være en dato, og at feltet «Antall barn» skal være et helt tall.

### Dataoppgave
Prosessoppgave der brukeren kan lese, skrive og endre data i skjemaet.

**Eksempel:** Selve utfyllingsskjemaet brukeren fyller ut, er en dataoppgave.

### Dataprosessering
Automatisk behandling av data på serveren, for eksempel kalkuleringer eller validering.

**Eksempel:** Du kan bruke dataprosessering til å beregne en sum automatisk ut fra andre felter brukeren har fylt ut.

### Datatype
Definerer hvilken type data som kan lagres. Eksempler: skjemadata, vedlegg, PDF, signaturer.

### Deploy
Se **Publisere**.

### Dynamikk
Funksjonalitet som gjør at elementer i et skjema endres ut fra det brukeren fyller inn, for eksempel at felt blir skjult eller vist.

**Eksempel:** Et felt for «Beskriv årsaken» kan vises bare hvis brukeren har svart «Annet» på et tidligere spørsmål.

## F

### Filtrering
Funksjonalitet for å fjerne eller skjule visse svaralternativer ut fra betingelser eller dynamiske uttrykk.

**Eksempel:** Du kan filtrere bort kommuner som ikke ligger i det valgte fylket.

### Forhåndsutfylling
Automatisk utfylling av skjemafelt med data fra registre eller andre kilder før brukeren begynner å fylle ut.

**Eksempel:** Appen kan hente fødselsdato eller adresse fra Folkeregisteret og fylle dem ut for brukeren.

**Også kjent som:** Prefill (teknisk term)

### Forhåndsvalg
Et svaralternativ som er valgt på forhånd når komponenten vises for første gang.

**Eksempel:** I en liste med leveringsalternativer kan «Hjemlevering» være forhåndsvalgt.

### Frontend
Den delen av appen som brukeren ser og samhandler med i nettleseren.

**Eksempel:** Utformingen av skjemaet, slik brukeren ser det i nettleseren, er en del av frontend.

## G

### Gateway
Punkt i prosessen der flyten kan gå ulike veier ut fra betingelser eller brukervalg.

**Eksempel:** En gateway kan sende søknaden videre til godkjenning hvis beløpet er over en viss grense, og direkte til arkivering hvis ikke.

## H

### Hemmelighet
Sensitiv konfigurasjonsinformasjon (som passord eller API-nøkler) som plattformen lagrer sikkert i Azure Key Vault.

**Eksempel:** Lagre API-nøkler og andre sensitive konfigurasjonsverdier som hemmeligheter i Azure Key Vault. For Maskinporten trenger du ikke lage hemmeligheten selv. Altinn Studio oppretter klienten og leverer nøkkelen til appen som en hemmelighet.

## I

### Instans
Et konkret eksempel av en app som opprettes for en spesifikk bruker eller organisasjon — en enkelt utfylling av et skjema eller en prosess i Altinn. Hver gang en bruker starter en ny utfylling, lager appen en ny instans.

**Eksempel:** Når en virksomhet starter en ny søknad, får den en ny instans med egen historikk og eget sett med data.

**Ikke å forveksle med:** Appinstans, som er en kjørende kopi av selve appen.

### Instansiere (instansiering)
Å opprette en ny instans av appen – altså å starte en ny utfylling av skjemaet for en bruker.

### Instrumentering
Instrumentering betyr at programvaren din forteller hva den gjør mens den kjører. Dette er som å legge til måleinstrumenter i et system for å kunne se hva som skjer.

**Eksempel:** Når en bruker sender inn et skjema, kan appen registrere hvor lang tid det tok å behandle innsendingen og om det oppstod noen feil underveis.

## K

### Kodeliste
En liste med koder og tilhørende verdier som du bruker som kilde til svaralternativer. Kan være statiske (fra JSON-fil), dynamiske (lages av C#-kode), fra repeterende strukturer i datamodellen, eller felles standard kodelister (som land, fylker, kommuner).

**Eksempel:** Du kan hente kommunekodelisten fra SSB og bruke den i en nedtrekksliste.

**Se også:** Svaralternativer

### Komponent
En byggekloss du setter sammen for å lage et skjema, for eksempel et tekstfelt, en nedtrekksliste eller en knapp.

**Eksempel:** Et tekstfelt for «Fornavn» og en nedtrekksliste for «Fylke» er begge komponenter.

## L

### Layout
Visningen og plasseringen av komponenter på en side i appen.

### Layoutsett
Utgått konsept fra eldre versjoner (v4) av app-frontend: en samling layoutfiler og tilhørende konfigurasjon som definerte hvordan en side eller en gruppe sider skulle presenteres for brukeren, for eksempel selve skjemaet eller kvitteringen. Filen `layout-sets.json` koblet layoutsettet til riktig prosessteg. I v9 er layoutsett fjernet — mappenavnet under `App/ui/` er nå det samme som prosesstegets ID, og kobler sidene direkte og entydig til ett prosessteg.

**Eksempel:** I v4 kunne du la flere prosessteg, for eksempel hovedskjemaet og en kvitteringsside, bruke det samme layoutsettet ved å koble begge til samme konfigurasjon i `layout-sets.json`. Dette var lite brukt i praksis, og er ikke mulig i v9.

### Ledetekst
Teksten som du viser til brukeren for et felt, en komponent eller et svaralternativ. Også kalt «label» i kode og konfigurasjon.

**Eksempel:** For et svaralternativ med verdi «NO» kan ledeteksten være «Norge».

### Logger (logs)
Tekstmeldinger som programmet skriver ut mens det kjører, for å dokumentere hva som skjer. Loggene hjelper deg å feilsøke og forstå hva appen gjør.

**Eksempel:** Hvis en bruker melder om en feil, kan utviklerne se i loggene hva som skjedde da feilen oppstod.

## M

### Maskinporten
Digdirs autentiseringstjeneste for maskin-til-maskin-kommunikasjon.

**Eksempel:** Du må konfigurere Maskinporten for at appen skal kunne utføre handlinger på vegne av tjenesteeier.

### Målinger (metrics)
Tall og statistikk som appen samler inn automatisk mens den kjører. De gir deg oversikt over hva som skjer i appen din.

**Eksempel:** I stedet for å måtte lese gjennom tusenvis av loggmeldinger, kan du se en enkel måling som viser at 150 instanser ble opprettet i dag, og at 5 av dem feilet.

## O

### Oppsummering
En oversiktsside som viser all informasjon brukeren har fylt ut før innsending.

**Eksempel:** Før brukeren sender inn søknaden, får de se en oppsummering av alt de har fylt ut.

### Overvåking (monitorering)
Å motta telemetri fra instrumenteringen og gjøre den synlig, for eksempel gjennom grafer, tabeller eller dashbord.

**Eksempel:** I et overvåkingsverktøy kan du se en graf som viser hvor mange brukere som har logget inn i løpet av den siste uken.

## P

### Prosess
Hele flyten fra start til slutt for en instans, inkludert alle stegene brukeren må gjennom.

**Eksempel:** En søknadsprosess kan bestå av et utfyllingssteg, en signeringsoppgave og til slutt en bekreftelse.

### Prosessoppgave
Et steg i prosessen. Typer: dataoppgave, bekreftelsesoppgave, signeringsoppgave, tilbakemeldingsoppgave, betalingsoppgave og systemoppgave.

### Publisere (deploy)
Å publisere en app vil si å gjøre en versjon tilgjengelig i et miljø, for eksempel TT02 eller produksjon. I Altinn Studio gjør du det under **Publiser**.

**Eksempel:** Når du publiserer en ny versjon av appen, blir den tilgjengelig for brukerne uten at de merker noe avbrudd.

## R

### Repeterende gruppe
En gruppe felt som du kan gjenta flere ganger i et skjema, for eksempel for å legge til flere familiemedlemmer. Du kan også bruke den repeterende strukturen i datamodellen som kilde til svaralternativer.

**Eksempel:** Du kan bruke en repeterende gruppe til å la brukeren legge til flere familiemedlemmer, hver med sin egen adresse.

### Responskode
Et tall som serveren sender tilbake for å vise om forespørselen var vellykket eller ikke. For eksempel betyr 200 «OK», mens 404 betyr «ikke funnet» og 500 betyr «serverfeil».

## S

### Sampling
Se **Utvalgsmetode**.

### Signering
Funksjonalitet for å signere data elektronisk i en app.

**Eksempel:** Du kan kreve at daglig leder signerer søknaden før den blir sendt inn.

### Signeringsoppgave
Prosessoppgave der brukeren kan signere data. Genererer et signaturobjekt.

### Spørringsparametre
Verdier som du sender med når appen henter en kodeliste. Du bruker dem for å filtrere eller tilpasse innholdet i kodelisten ut fra konteksten eller valgene til brukeren.

**Eksempel:** Du kan sende fylkesnummer som spørringsparameter for å få bare kommunene i det valgte fylket.

### Stateless app
En app som ikke lagrer data permanent, typisk brukt for innsynstjenester.

**Eksempel:** En tjeneste der brukeren bare skal slå opp og se informasjon, uten å lagre noe, kan du lage som en stateless app.

**Også kjent som:** Tilstandsløs app, innsynstjeneste

### Svaralternativer
Valgmuligheter brukeren kan velge fra, for eksempel i en nedtrekksliste eller radioknapper. Du kan sette dem direkte i komponentkonfigurasjonen eller hente dem fra en kodeliste. Hvert svaralternativ består av en verdi (som du lagrer i datamodellen) og en ledetekst (som du viser til brukeren).

**Eksempel:** En nedtrekksliste med fylker har svaralternativer der hver verdi er fylkesnummeret og ledeteksten er fylkesnavnet.

**Se også:** Kodeliste

### Systemoppgave
En prosessoppgave som appen kjører automatisk på serveren, uten at brukeren gjør noe. Plattformen har innebygde systemoppgaver for PDF-generering, eFormidling og Fiks Arkiv, og utviklerne kan skrive egne.

## T

### Tekstressurs
En tekst som er lagret i en tekstressursfil, slik at den kan gjenbrukes og oversettes til flere språk i appen.

**Eksempel:** Teksten på en knapp, eller feilmeldingen som vises hvis et felt er tomt, er begge tekstressurser.

### Telemetri
Informasjonen som appen samler inn fra instrumenteringen.

**Eksempel:** Appen din kan sende løpende informasjon om antall innlogginger per time til et overvåkingsverktøy.

### Testbruker
Fiktiv bruker som du kan bruke til å teste i testmiljøet TT02.

**Eksempel:** Du kan bruke en testbruker for å prøve ut tjenesten i TT02 uten å bruke fødselsnummeret eller organisasjonsnummeret ditt.

### Tilbakemeldingsoppgave
Prosessoppgave der tjenesteeieren kan gi tilbakemeldinger til rapporterende enhet.

**Eksempel:** Hvis en søknad mangler informasjon, kan tjenesteeieren bruke en tilbakemeldingsoppgave til å sende den tilbake til brukeren med en kommentar.

### Tillateliste
Liste over IP-adresser som har tilgang til en ressurs. Tidligere kalt hviteliste.

**Eksempel:** Du kan sette opp en tillateliste slik at bare kjente IP-adresser fra en samarbeidspartner får kalle et API.

### Tjenesteeier
Organisasjonen som eier og drifter en app i Altinn.

**Eksempel:** Tjenesteeieren kan gi de ansatte tilgang til logger og hemmeligheter.

### TT02
Altinns testmiljø der du tester apper før du setter dem i produksjon.

**Eksempel:** Før du setter tjenesten i produksjon, bør du teste den grundig i TT02.

## U

### Underskjema
Et lite skjema inne i hovedskjemaet, som brukeren kan fylle ut flere ganger. Hver utfylling blir en egen oppføring, og hovedskjemaet viser oppføringene i en tabell.

**Eksempel:** I en søknad kan brukeren legge inn hvert kjøretøy til virksomheten i et eget underskjema.

### Unntak (exception)
En feil som oppstår når programmet kjører, for eksempel når det prøver å dele på null eller lese en fil som ikke finnes.

### Utforming
Menyvalget i Altinn Studio der du lager og setter opp skjemaet.

**Tidligere kjent som:** «Lage»-fanen

### Utvalgsmetode (sampling)
Å velge ut bare en del av telemetrien som skal samles inn. Dette kan redusere kostnader og datamengde.

**Eksempel:** I stedet for å lagre informasjon om hver eneste forespørsel, lagrer du bare hver tiende forespørsel, eller bare forespørsler som tar over 1 sekund.

## V

### Validering
Kontroll av at dataene brukeren har fylt inn, er korrekte og følger reglene du har satt opp.

**Eksempel:** Du kan sette opp validering som krever at et fødselsnummer består av 11 siffer før brukeren kan gå videre.
