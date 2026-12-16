---
title: Tilganger for hver oppgave i Altinn Studio
linktitle: Tilganger per oppgave
description: Oversikt over hvilke team og rettigheter du trenger for hver oppgave i Altinn Studio, og hvem som gir dem.
toc: true
weight: 100
---

Altinn Studio bruker to slags tilgang:

- **Team i organisasjonen i Altinn Studio.** Eierne av organisasjonen, teamet Owners, legger brukere til i team. De fleste oppgavene krever et bestemt team. Se [Standardteam i Altinn Studio]({{< relref "/altinn-studio/v9/develop-a-service/reference/administration/access-management/studio" >}}).
- **Rettigheter i Altinn for virksomheten.** Du bruker dem når du logger inn med Ansattporten på vegne av virksomheten. Studio trenger dem bare når du legger til Maskinporten-scopes i en app.

For å bygge og publisere apper, bruke administrasjonen, publisere ressurser og endre tilgangslister sjekker Studio bare navnet på teamet, ikke innstillingene til teamet. Det spiller ingen rolle om navnet har store eller små bokstaver. For å endre apper og ressurser bestemmer innstillingene til teamet hvilke repoer medlemmene kan skrive til.

## Apper

| Oppgave | Det du trenger | Hvem gir tilgangen |
| --- | --- | --- |
| Se og endre apper i organisasjonen | Skrivetilgang til repoet. Devs gir det som standard | Owners |
| Lage nye apper | Devs, eller et annet team som kan lage repoer | Owners |
| Bygge en ny versjon av appen | Et av Deploy-teamene, eller Owners | Owners |
| Publisere appen til testmiljøet TT02 | Deploy-TT02 | Owners |
| Publisere appen til produksjonsmiljøet | Deploy-Production | Owners |
| Legge til Maskinporten-scopes i appen | Medlem av organisasjonen, og innlogging på vegne av virksomheten med rettigheten **Selvbetjening av klienter i ID-porten/Maskinporten** | Owners gir medlemskapet. Daglig leder og styrets leder har rettigheten. Andre får den av noen i virksomheten som kan delegere den i Altinn |

Owners kan bygge appen og se siden for publisering, men kan ikke publisere til et miljø uten Deploy-teamet for miljøet.

Siden [Legge til Maskinporten-scopes]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten/add-scopes" >}}) forklarer tilgangen du trenger, og hva du gjør hvis du mangler den.

## Administrasjonen av publiserte apper

| Oppgave | Det du trenger | Hvem gir tilgangen |
| --- | --- | --- |
| Se instanser, varsler, målinger og rapporter i TT02 | Admin-TT02 | Owners |
| Se instanser, varsler, målinger og rapporter i produksjonsmiljøet | Admin-Production | Owners |
| Slette en instans | Owners, og Admin-teamet for miljøet for å finne instansen | Owners |

## Ressurser og tilgangslister

| Oppgave | Det du trenger | Hvem gir tilgangen |
| --- | --- | --- |
| Lage og endre ressurser | Resources, som har skrivetilgang til repoet `{org}-resources` | Owners |
| Publisere ressurser til TT02 | Resources-Publish-TT02 | Owners |
| Publisere ressurser til produksjonsmiljøet | Resources-Publish-PROD | Owners |
| Velge tilgangslister i en regel i policyen til en ressurs | Et av Resources-Publish-teamene | Owners |
| Velge hvilke tilgangslister en ressurs bruker i TT02 | AccessLists-TT02 | Owners |
| Velge hvilke tilgangslister en ressurs bruker i produksjonsmiljøet | AccessLists-PROD | Owners |
| Lage og endre tilgangslister i TT02 | AccessLists-TT02 | Owners |
| Lage og endre tilgangslister i produksjonsmiljøet | AccessLists-PROD | Owners |

## Organisasjonen

| Oppgave | Det du trenger | Hvem gir tilgangen |
| --- | --- | --- |
| Legge til og fjerne brukere i team, og lage nye team | Owners | Owners |
| Lage bot-kontoer og API-nøkler | Owners | Owners |
| Få en ny organisasjon i Altinn Studio | | Digdir |

Digdir og Altinn kan ikke legge brukere til i team eller endre tilgangene i organisasjonen. Organisasjonen må selv sørge for at det alltid er noen i Owners som kan gi tilgang.

Siden [Altinn Studio-tilganger]({{< relref "/altinn-studio/v9/manage-a-service/access-management/studio" >}}) viser hvordan du legger brukere til i team.
