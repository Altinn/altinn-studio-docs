---
title: Standardteam i Altinn Studio
linktitle: Studio
description: Oversikt over standardteamene og tilgangene de gir i Altinn Studio.
tags: [Reviewed, translate]
toc: true
---

## Tilgangsstyring for organisasjonen

Som eier av en organisasjon i Altinn Studio kan du konfigurere tilgangene til de øvrige brukerne som er knyttet til organisasjonen.

Gå til `https://altinn.studio/repos/org/{org}/teams/` (erstatt `{org}` med organisasjonskoden din).

Altinn Studio har standardteam som bestemmer hva en bruker har lov til å gjøre i organisasjonen. Ved behov kan du som eier legge til eller fjerne brukere i team, opprette nye team og endre konfigurasjonen til eksisterende team.

## Oversikt over standardteamene

Når Digdir oppretter en ny organisasjon i Altinn Studio, får den disse teamene:

| Team                       | Hva medlemmene kan gjøre                                          |
| -------------------------- | ----------------------------------------------------------------- |
| **Owners**                 | Administrere organisasjonen og tilgangene i den                   |
| **Devs**                   | Utvikle apper og opprette nye repositorier                        |
| **Deploy-TT02**            | Publisere apper til testmiljøet TT02                              |
| **Deploy-Production**      | Publisere apper til produksjonsmiljøet                            |
| **Admin-TT02**             | Følge med på publiserte apper i testmiljøet TT02                  |
| **Admin-Production**       | Følge med på publiserte apper i produksjonsmiljøet                |
| **Resources**              | Jobbe med ressursene til organisasjonen i ressursadministrasjonen |
| **Resources-Publish-TT02** | Publisere ressurser til testmiljøet TT02                          |
| **Resources-Publish-PROD** | Publisere ressurser til produksjonsmiljøet                        |
| **AccessLists-TT02**       | Administrere tilgangslister i testmiljøet TT02                    |
| **AccessLists-PROD**       | Administrere tilgangslister i produksjonsmiljøet                  |

Siden [Tilganger for hver oppgave i Altinn Studio]({{< relref "/altinn-studio/v9/develop-a-service/reference/administration/access-management/access-by-task" >}}) viser hvilket team hver oppgave krever.

Listen over standardteam kan endre seg over tid. Eldre organisasjoner har kanskje bare Owners, Devs, Deploy-TT02 og Deploy-Production. Mangler organisasjonen din et team, kan du som eier opprette det selv med navnet fra tabellen.

## Team for å administrere organisasjonen

### Owners (eiere)

Medlemmer i dette teamet er administratorer for organisasjonen. De kan administrere tilgangsstyringen for alle team og repositorier som er knyttet til organisasjonen.

Som medlem i teamet kan du blant annet

- opprette og slette team
- legge til og fjerne brukere i ulike team
- endre konfigurasjonen til team
- bygge nye versjoner av appene, men ikke publisere dem uten Deploy-teamet for miljøet
- lage bot-kontoer og API-nøkler
- slette instanser i administrasjonen, hvis du også er med i Admin-teamet for miljøet

#### Konfigurasjon

Dette teamet finnes som standard i alle organisasjoner, og du kan ikke endre konfigurasjonen til teamet.

#### Anbefaling: Ha rutiner når eiere er borte

Organisasjonen må selv ha rutiner for hvordan den håndterer tilgangsstyring hvis en eller flere eiere er borte – for eksempel ved ferie, permisjon eller endring i rolle.

Av sikkerhetshensyn kan ikke Digdir og Altinn legge til brukere, endre team eller gjøre andre endringer i tilgangene til organisasjonen.

## Team for apper

### Devs (utviklere)

Medlemmer i dette teamet utvikler apper.

#### Konfigurasjon

Eierne kan justere konfigurasjonen til teamet ved behov, avhengig av hvor mye frihet app-utvikleren skal ha. Du kan blant annet angi hvilke repositorier teamet skal ha tilgang til.

Standardkonfigurasjonen til teamet gir rettighet til å

- opprette nye repositorier
- skrive til repositoriene teamet har tilgang til
- få tilgang til alle områder i Gitea

### Deploy-TT02 og Deploy-Production

Medlemmer i disse teamene kan bygge nye versjoner av appene og publisere dem til testmiljøet TT02 (Deploy-TT02) eller produksjonsmiljøet (Deploy-Production).

#### Konfigurasjon

Eierne kan justere konfigurasjonen til teamene ved behov. Muligheten til å publisere avhenger bare av at brukeren er medlem av teamet, ikke av den øvrige konfigurasjonen.

Standardkonfigurasjonen til teamene gir rettighet til å

- lese repositoriene teamet har tilgang til
- få tilgang til alle områder i Gitea

Teamene kan ikke opprette nye repositorier.

### Admin-TT02 og Admin-Production

Medlemmer i disse teamene kan følge med på apper som er publisert til testmiljøet TT02 (Admin-TT02) eller produksjonsmiljøet (Admin-Production). I administrasjonen i Altinn Studio kan de blant annet se

- instansene til en app
- varsler og målinger for en app
- rapporter

#### Konfigurasjon

Tilgangen til administrasjonen avhenger bare av at brukeren er medlem av teamet. Standardkonfigurasjonen gir lesetilgang til repositoriene teamet har tilgang til. Teamene kan ikke opprette nye repositorier.

## Team for ressurser og tilgangslister

Disse teamene gir tilgang til ressursadministrasjonen i Altinn Studio. Siden [Kom i gang med ressursadministrasjon]({{< relref "/authorization/getting-started/resourceadministration" >}}) forklarer hvordan du jobber med ressurser.

### Resources

Medlemmer i dette teamet kan jobbe med ressursene til organisasjonen. Teamet har skrivetilgang til repositoriet `{org}-resources`, der ressursene ligger.

### Resources-Publish-TT02 og Resources-Publish-PROD

Medlemmer i disse teamene kan publisere ressurser til testmiljøet TT02 (Resources-Publish-TT02) eller produksjonsmiljøet (Resources-Publish-PROD).

### AccessLists-TT02 og AccessLists-PROD

Medlemmer i disse teamene kan opprette og endre tilgangslister i testmiljøet TT02 (AccessLists-TT02) eller produksjonsmiljøet (AccessLists-PROD).

## Tilgangsstyring for et enkelt repositorium

En administrator for organisasjonen kan også styre hvem som har tilgang til det enkelte repositoriet.

Gå til repositoriet i Gitea, klikk på **Innstillinger** og velg **Collaborators** i menyen til venstre. Du kan gi tilgang til både team og enkeltbrukere. Vi anbefaler at du helst setter opp team for tilgangsstyring, slik at du holder oversikten. Vil du gi et team tilgang, søker du det opp og klikker på **Legg til team**.

![Innstillinger for et repositorium i Gitea, med Collaborators valgt og en liste over team som har tilgang](./access-management-repository.png "Styre tilgang til et enkelt repositorium")
