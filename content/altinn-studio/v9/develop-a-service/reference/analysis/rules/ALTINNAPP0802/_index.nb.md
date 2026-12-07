---
title: "ALTINNAPP0802: PDF-en viser data som krever en handling for å leses"
description: "En PDF viser data fra en datatype med actionRequiredToRead, men PDF-datatypen krever ikke den samme handlingen"
weight: 82
---

Bygget gir denne advarselen når en PDF viser data fra en datatype med `actionRequiredToRead`, og PDF-datatypen
`ref-data-as-pdf` ikke krever den samme handlingen.

Appen lager PDF-er som tjenesteeier og lagrer dem som `ref-data-as-pdf`. Alle som kan lese den datatypen, ser hele
PDF-en. Krever en datatype en egen handling for å leses, for eksempel `sensitiveDataRead`, ser bare de som har den
handlingen dataene i skjemaet. I PDF-en ser alle som kan lese instansens PDF-er, de samme dataene.

Regelen ser på det PDF-en viser:

- sidene til oppgavene i `autoPdfTaskIds`, eller siden som `pdfLayoutName` peker på. `excludeFromPdf` holder
  sider og komponenter på toppnivå utenfor, men ikke komponenter inne i en gruppe.
- alle underskjemaene på toppnivå i UI-mappene til oppgavene, også når de står på en side eller er en komponent i
  `excludeFromPdf`, eller er skjult
- det komponentene `Summary2`, `Summary` og `Subform` på de sidene viser, uten det en `Summary2` skjuler med
  `overrides`. Et underskjema på siden `pdfLayoutName` peker på, eller med `display: table` i en `Summary2`, viser
  bare kolonnene i tabellen.
- databindinger, `dataModel`-uttrykk, tekster med `dataModel`-variabler, opplastingskomponenter og `AttachmentList`.
  En `AttachmentList` uten `dataTypeIds` eller med `include-all` viser vedlegg av alle datatypene for vedlegg.

En komponent som et uttrykk skjuler, teller med, fordi uttrykket kan vise den.

Kategori `Authorization`, alvorlighetsgrad **advarsel**.

Gi `ref-data-as-pdf` den samme `actionRequiredToRead` i `config/applicationmetadata.json`, eller hold dataene
utenfor PDF-en, for eksempel med `excludeFromPdf`. Viser PDF-en data fra flere datatyper som krever ulike handlinger,
må du holde noe av det utenfor PDF-en, fordi `ref-data-as-pdf` bare kan kreve én handling.

Se [Appen lager PDF-en som tjenesteeier]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#appen-lager-pdf-en-som-tjenesteeier).
