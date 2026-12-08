---
title: Definere applikasjonsprosess
linktitle: Prosess
description: Slik definerer du prosessen til en tjeneste.
weight: 200
tags: [needsReview]
aliases:
  - /altinn-studio/v9/develop-a-service/reference/process/
  - /altinn-studio/v9/develop-a-service/process/reference/
---

En tjeneste har en definert prosess som styrer flyten. Prosessen er definert som [BPMN 2.0](https://en.wikipedia.org/wiki/Business_Process_Model_and_Notation).

## Endre prosessen

Du kan endre prosessen i Altinn Studio Designer, eller ved å redigere BPMN-filen med en valgfri XML- eller BPMN-editor. Den ligger lagret i app-repoet som `App/config/process/process.bpmn`.

## Eksempel på prosessfil

Se [prosessfilen i app-malen for v9](https://github.com/Altinn/altinn-studio/blob/main/src/App/template/v9/src/App/config/process/process.bpmn). Den har en utfyllingsoppgave (`data`) og en systemoppgave som lager PDF (`pdf`).

{{<children />}}