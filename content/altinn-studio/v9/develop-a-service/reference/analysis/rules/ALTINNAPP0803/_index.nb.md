---
title: "ALTINNAPP0803: PDF-en bruker authContext"
description: "Et authContext-uttrykk står på en side eller i en komponent som PDF-en viser"
weight: 83
---

Bygget gir denne advarselen når et `authContext`-uttrykk står på en side eller i en komponent som en PDF viser,
eller i `hideAppNameInPdf` i `Settings.json` for PDF-oppgaven eller i `ui/Settings.json`.

`["authContext", "<handling>"]` svarer på om den som ser skjemaet, har lov til å utføre handlingen. Appen lager
PDF-er som tjenesteeier. I en PDF svarer uttrykket derfor for tjenesteeieren, ikke for brukeren som flyttet prosessen
videre. En komponent som bare brukeren skal se, kan mangle i PDF-en, og en komponent for tjenesteeieren kan komme med.

Forhåndsvisningen av en skjemaoppgave lages for brukeren som åpner den. Der svarer uttrykket for den brukeren, så
forhåndsvisningen kan avvike fra PDF-en appen lagrer. Forhåndsviser du PDF-oppgaven, svarer uttrykket for
tjenesteeieren, hvis du har lov til å lese PDF-ene på instansen.

Regelen ser på de samme sidene og komponentene som
[ALTINNAPP0802]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0802" >}}), også
underskjemaene på toppnivå som den automatiske PDF-en viser selv om de står i `excludeFromPdf`.

Kategori `Authorization`, alvorlighetsgrad **advarsel**.

Styr innholdet med data fra skjemaet eller prosessen i stedet, eller hold komponenten utenfor PDF-en med
`components.excludeFromPdf` i UI-mappen dens.

I den automatiske PDF-en virker ikke dette på en `Subform`-komponent på toppnivå: PDF-en viser oppføringene likevel.
Hold i stedet komponenten utenfor i UI-mappen til underskjemaet når uttrykket står der. Står det på selve
`Subform`-komponenten, for eksempel i `entryDisplayName` eller `hidden`, endrer du det der. Eller lag PDF-en fra en side
med `pdfLayoutName`, og hold utenfor alle kolonnene i tabellen som bruker det.

Se [Appen lager PDF-en som tjenesteeier]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#appen-lager-pdf-en-som-tjenesteeier).
