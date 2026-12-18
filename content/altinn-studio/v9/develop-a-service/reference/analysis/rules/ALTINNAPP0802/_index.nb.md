---
title: "ALTINNAPP0802: PDF-en viser data som krever en handling for å leses"
description: "En PDF viser data fra en datatype med actionRequiredToRead, men PDF-datatypen krever ikke den samme handlingen"
weight: 82
---

Bygget gir denne advarselen når en PDF viser data fra en datatype med `actionRequiredToRead`, og PDF-datatypen
`ref-data-as-pdf` ikke krever den samme handlingen.

Appen lager PDF-er som tjenesteeier og lagrer dem som `ref-data-as-pdf`. Alle som kan lese den datatypen, ser hele
PDF-en. Krever en datatype en egen handling for å leses, for eksempel `sensitiveDataRead`, ser bare de som har den
handlingen dataene i skjemaet. Data fra datamodellene sidene i PDF-en binder til, kommer med likevel, enten
`App/config/authorization/policy.xml` gir organisasjonen den handlingen eller ikke. Oppføringer i underskjemaer som en
`Subform`-komponent eller et sammendrag viser, og vedlegg, kommer med bare når `policy.xml` gir organisasjonen
handlingen. Ellers mangler PDF-en dem, eller PDF-oppgaven feiler. Alle som kan lese instansens PDF-er, ser det PDF-en
viser.

Regelen ser på det PDF-en viser:

- sidene til oppgavene i `autoPdfTaskIds`, eller siden som `pdfLayoutName` peker på, og for en `subformPdf`-oppgave
  sidene i `subformUiFolder`, eller siden `pdfLayoutName` der peker på. `pages.excludeFromPdf` holder sider utenfor
  den automatiske PDF-en. `components.excludeFromPdf` i en UI-mappe holder komponentene der utenfor, med alt
  inni dem, uansett hvor PDF-en viser dem, også i sammendrag. En side med `hidden: true` holder komponentene sine
  utenfor på samme måte.
- i den automatiske PDF-en alle underskjemaene på toppnivå i UI-mappene til oppgavene, også når de står på en side eller
  er en komponent i `excludeFromPdf`, eller de eller siden deres er skjult
- det komponentene `Summary2`, `Summary` og `Subform` på de sidene viser, uten det en `Summary2` skjuler med
  `overrides`, også i oppføringene i underskjemaer den viser, og uten barna en `Summary` holder utenfor med
  `excludedChildren`. Et underskjema på siden `pdfLayoutName` peker på, i en `Summary`, eller med `display: table` i en
  `Summary2`, viser bare kolonnene i tabellen.
- databindinger, `dataModel`-uttrykk, tekster med `dataModel`-variabler, opplastingskomponenter og `AttachmentList`. En
  `AttachmentList` uten `dataTypeIds` viser vedlegg av alle datatypene for vedlegg unntatt PDF-er, og med `include-all`
  også PDF-ene.

En komponent eller side som et uttrykk skjuler, teller med, fordi uttrykket kan vise den.

Kategori `Authorization`, alvorlighetsgrad **advarsel**.

Hold dataene utenfor PDF-en, for eksempel med `components.excludeFromPdf` i UI-mappen som har komponenten, eller gi
`ref-data-as-pdf` den samme `actionRequiredToRead` i `config/applicationmetadata.json`. Da gjelder handlingen alle
PDF-ene på instansen, fra alle `pdf`- og `subformPdf`-oppgaver: alle som ikke har den, også brukeren som sendte inn,
kan ikke lenger lese dem. Viser PDF-en data fra flere datatyper som krever ulike handlinger, må du holde noe av det
utenfor PDF-en, fordi `ref-data-as-pdf` bare kan kreve én handling.

I den automatiske PDF-en virker ikke dette på en `Subform`-komponent på toppnivå: kan organisasjonen lese oppføringene,
viser PDF-en dem likevel, hver med `entryDisplayName` som overskrift og komponentene i oppføringen under. Fjern dataene
fra begge: hold komponentene utenfor i UI-mappen til underskjemaet, og ta dataene ut av `entryDisplayName`. Eller lag
PDF-en fra en side med `pdfLayoutName`, og hold utenfor alle kolonnene i tabellen som viser dataene.

Se [Appen lager PDF-en som tjenesteeier]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#appen-lager-pdf-en-som-tjenesteeier).
