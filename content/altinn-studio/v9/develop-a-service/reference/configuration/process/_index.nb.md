---
title: Definere prosessen i appen
linktitle: Prosess
description: Slik definerer du prosessen i appen.
weight: 200
tags: [Reviewed]
aliases:
  - /altinn-studio/v9/develop-a-service/reference/process/
  - /altinn-studio/v9/develop-a-service/process/reference/
---

Hver app har en prosess som styrer hvilke steg en instans går gjennom. Prosessen er beskrevet i [BPMN 2.0](https://en.wikipedia.org/wiki/Business_Process_Model_and_Notation).

## Endre prosessen

Du kan endre prosessen under **Prosess** i Altinn Studio Designer, eller redigere BPMN-filen i en XML- eller BPMN-editor du velger selv. Filen ligger i app-repoet som `App/config/process/process.bpmn`.

## Eksempel på prosessfil

Se [prosessfilen i app-malen for v9](https://github.com/Altinn/altinn-studio/blob/main/src/App/template/v9/src/App/config/process/process.bpmn). Den har en dataoppgave (`data`) og en systemoppgave som lager PDF (`pdf`).

{{<children />}}