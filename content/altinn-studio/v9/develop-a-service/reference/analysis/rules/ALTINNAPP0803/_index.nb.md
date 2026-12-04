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

Regelen ser på de samme sidene og komponentene som
[ALTINNAPP0802]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0802" >}}).

Kategori `Authorization`, alvorlighetsgrad **advarsel**.

Styr innholdet med data fra skjemaet eller prosessen i stedet, eller hold komponenten utenfor PDF-en med
`excludeFromPdf`.

Se [Appen lager PDF-en som tjenesteeier]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#appen-lager-pdf-en-som-tjenesteeier).
