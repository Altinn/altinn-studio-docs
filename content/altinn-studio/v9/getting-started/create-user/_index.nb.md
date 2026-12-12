---
title: Lage en bruker i Altinn Studio
linktitle: Lage en bruker
description: Slik lager du deg en bruker i Altinn Studio.
toc: true
weight: 1
tags: [Reviewed]
marp: true
headingDivider: 4
style: |
  section {
    color: #393b51
  }
header: 'Lag en bruker'
footer: 'Altinn Studio - kom i gang'
---
Alle som ønsker å teste og/eller bruke Altinn Studio må først lage en bruker. Dette er selvbetjent.
Altinn Studio-brukeren din er personlig for deg. Du kan knytte den til en eller flere organisasjoner for å samarbeide med andre og få tilgang til eksisterende apper.
Om du skal ha tilgang til å lage tjenester for en organisasjon, må du kontakte den som administrerer Altinn Studio
for organisasjonen din.

## Lag en bruker med Ansattporten
{.floating-bullet-numbers-sibling-ol}

1. Gå til [altinn.studio](https://altinn.studio) og klikk på **Logg inn**.
   ![Innlogging](./velkommen.png "Velkommen")

2. Du får spørsmål om du allerede har en konto i Altinn Studio. Velg **Nei**, og klikk på **Logg inn og registrer ny konto**.
   ![Veilederen for innlogging](./login-guide.png "Veilederen for innlogging")

3. Registrer deg eller logg inn gjennom Ansattporten.
   - Du registrerer deg ved å logge inn via Ansattporten.
   - Velg BankID, MinID eller en av de andre innloggingsmetodene.
   - *Av sikkerhetsmessige årsaker kan du bare bruke Ansattporten til innlogging og registrering. Du trenger ikke å være knyttet
      til en virksomhet i offentlig sektor.*

   ![Ansattporten innlogging](./ansattporten.png "Ansattporten innlogging")

   Ansattporten kan be deg velge hvilke virksomheter du representerer. Du trenger ikke å velge en virksomhet for å lage en bruker eller lage apper. Valget trenger du bare for å legge til Maskinporten-scopes i en app. Da må du velge virksomheten som eier appen. Hvis du vil bytte virksomhet senere, logger du ut og inn igjen. Se [Legge til Maskinporten-scopes]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten/add-scopes" >}}).

4. Når du har logget inn, lager Altinn Studio brukeren din automatisk. Du trenger ikke å fylle ut et skjema eller bekrefte e-postadressen din.

Du kommer rett til dashboardet, og er klar til å lage den første appen din.

![Dashboardet ved første innlogging](./empty-dashboard.png?width=500 "Dashboardet ved første innlogging")

## Bli del av en organisasjon

Organisasjoner i Altinn Studio eier appene og gjør det mulig for flere innen samme organisasjon å samarbeide.

For å bli del av en organisasjon må en administrator for organisasjonen din gi deg tilgang.
Hvis du er usikker på hvem som er administrator, eller du ikke vet om organisasjonen din er satt opp i Altinn Studio,
kan du spørre [Altinn Servicedesk](mailto:tjenesteeier@altinn.no) om hjelp.

_Er du administrator for organisasjonen din og skal legge inn brukere? Se [veiledning for hvordan du legger inn brukere](/nb/altinn-studio/v9/manage-a-service/access-management/studio/)._

## Opprette en organisasjon

Det er Digdir som oppretter organisasjoner i Altinn Studio.

For å kunne få en organisasjon i Altinn Studio må virksomheten din

- være tjenesteeier og ha inngått en avtale med Altinn, eller
- tilby tjenesteutvikling i Altinn Studio på vegne av offentlige virksomheter

Organisasjoner som ikke er tjenesteeiere får ikke tilgang til eget test- eller produksjonsmiljø.

For å opprette en ny organisasjon, send en e-post til [Altinn Servicedesk](mailto:tjenesteeier@altinn.no) med navn på organisasjonen og hvem som skal være administrator.
Det kan ta noen dager, og du får svar på e-post så snart det er gjort.
