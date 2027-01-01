---
title: Egenskaper på datatypen for vedlegg
linktitle: Datatype
description: Oversikt over egenskapene på en datatype for vedlegg i applicationmetadata.json.
weight: 10
tags: [Reviewed]
---

Hver vedleggstype er en datatype i listen `dataTypes` i filen `App/config/applicationmetadata.json`. Egenskapene under gjelder datatyper for vedlegg. Egenskapene for virusskanning står på siden [Egenskaper og tekstnøkler for virusskanning]({{< relref "/altinn-studio/v9/develop-a-service/data/attachments/reference/virusskanning" >}}).

## Egenskaper

| Egenskap              | Hva den gjør                                                                                                                                                                                                                                                                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                  | Navnet på vedleggstypen.                                                                                                                                                                                                                                                                                                                                    |
| `taskIds`             | Hvilke prosessteg i `process.bpmn` (filen som beskriver stegene i prosessen) brukeren eller systemet kan laste opp vedlegget i. Hver verdi må være lik id-en til et av prosesstegene.                                                                                                                                                                       |
| `maxSize`             | Største tillatte filstørrelse i MB.                                                                                                                                                                                                                                                                                                                         |
| `maxCount`            | Høyeste antall vedlegg av denne typen per instans.                                                                                                                                                                                                                                                                                                          |
| `minCount`            | Laveste antall vedlegg av denne typen per instans. Er verdien 0, er det ikke obligatorisk å laste opp.                                                                                                                                                                                                                                                      |
| `allowedContentTypes` | Hvilke filtyper appen godtar, oppgitt som MIME-typer, for eksempel `application/pdf`, `text/xml` og `image/jpeg`. Setter du ingen verdi, godtar appen alle filtyper.                                                                                                                                                                                        |
| `allowedContributors` | Hvem som kan opprette og endre vedlegg av denne typen. Se [Verdier i allowedContributors](#verdier-i-allowedcontributors).                                                                                                                                                                                                                                  |
| `grouping`            | Valgfritt navn på en gruppe. Vedlegg med samme gruppe kommer i samme liste når du viser dem med komponenten [`AttachmentList`]({{< relref "/altinn-studio/v9/develop-a-service/components/AttachmentList" >}}) og setter `groupByDataTypeGrouping` til `true` på komponenten. Du kan bruke en tekstnøkkel hvis appen skal støtte flere språk. |

Du kan lese mer om MIME-typer i [oversikten fra MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types).

![Vedlegg i gruppen Attester vist i samme liste](./attachment-grouping.png "Vedlegg i gruppen Attester vist i samme liste")

## Verdier i allowedContributors

Med `allowedContributors` bestemmer du hvem som kan opprette og endre vedlegg av en datatype. Er listen tom eller ikke satt, kan alle med skrivetilgang til instansen gjøre det. Har listen verdier, er det bare de som står i listen, som kan det. Det gjelder også brukeren som fyller ut skjemaet.

Hvert valg skriver du på formen `{nøkkelord}:{verdi}`:

- `org:{kortnavn}` gir en tjenesteeier tilgang. Kortnavnet er forkortelsen til tjenesteeieren, for eksempel `nav`.
- `orgNo:{organisasjonsnummer}` gir en organisasjon tilgang ut fra organisasjonsnummeret.
- `app:owned` gir bare appen selv tilgang. Eksterne systemer kan da ikke opprette eller endre vedleggene via API. Du bruker dette for data som appen lager selv, for eksempel signaturer.

Du kan bare oppgi organisasjoner som er registrert som tjenesteeiere.

Før versjon 8.6 het egenskapen `allowedContributers` (med feil stavemåte). I v9 støtter ikke appen den gamle stavemåten. Har en datatype `allowedContributers`, stopper bygget med feilen [ALTINNAPP0605]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0605" >}}), og appen starter ikke hvis listen har verdier. Gi egenskapen navnet `allowedContributors`, og slå sammen verdiene hvis datatypen har begge. `studioctl app upgrade v9` gir egenskapen nytt navn for deg. Har datatypen ulike lister i de to egenskapene, melder verktøyet fra, og du slår dem sammen selv.
