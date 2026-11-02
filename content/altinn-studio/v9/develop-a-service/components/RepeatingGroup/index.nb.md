---
title: RepeatingGroup
---

## Meldinger i rader

En rad med synlige valideringsmeldinger har et eget ikon ved siden av knappene. Ikonet viser den høyeste alvorlighetsgraden i raden: feil, advarsel, informasjon og deretter suksess. Et suksessikon krever en egen suksessmelding. En rad uten synlige meldinger har ikke noe ikon.

Velg ikonet for å lese alle synlige meldinger for raden. Listen tar også med meldinger fra undergrupper og felt som brukeren redigerer direkte i tabellen. Velg et feltnavn i listen for å åpne den aktuelle raden og flytte fokus til feltet. Meldingene står fortsatt ved feltene. Feil står også i feiloppsummeringen på siden.

Valideringen endrer ikke teksten eller blyantikonet på redigeringsknappen. Knappen beholder teksten fra `textResourceBindings.editButtonOpen` og `editButtonClose`, eller standardteksten når appen ikke har en egen tekst. Dette er standardoppførselen i v9 og krever ingen innstilling.

## Egenskaper

{{< component-props "RepeatingGroup" >}}
