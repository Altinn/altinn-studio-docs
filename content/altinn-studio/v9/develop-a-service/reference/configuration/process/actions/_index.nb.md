---
title: Handlinger
linktitle: Handlinger
description: Slik definerer du hva en bruker kan gjøre i en oppgave.
tags: [altinn-apper, prosess, bpmn, gateway, handling, handlinger, Reviewed]
toc: false
weight: 30
aliases:
  - /altinn-studio/v9/develop-a-service/reference/process/actions/
---

Handlinger bestemmer hva brukeren kan gjøre i en oppgave. Du legger dem til på oppgaven i `process.bpmn`, og gir brukerne rett til å utføre dem i `policy.xml`.

Det finnes to typer:

- **Prosesshandlinger** flytter prosessen videre når de lykkes. Noen er ferdig definert, for eksempel `confirm`, `sign` og `reject`. Du kan også lage dine egne.
- **Serverhandlinger** kjører kode på serveren uten å flytte prosessen. Bruk dem for eksempel til å hente data fra et API eller gjøre beregninger mens brukeren fyller ut skjemaet. Koden kan endre skjemadataene og sende brukeren til en annen side i skjemaet.

{{<children />}}
