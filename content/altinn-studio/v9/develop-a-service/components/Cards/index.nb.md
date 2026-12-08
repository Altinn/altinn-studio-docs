---
title: Cards
description: '`Cards` brukes til å vise ulike typer innhold (andre komponenter), i en kort-basert layout. Den kan brukes til å vise informasjon, bilder, lydklipp, videoer, og skjemakomponenter.'
componentName: "Cards"
---

{{< component-screenshot src="Cards.png" alt="Skjermbilde av Cards: kort med bilde, lyd og video i et rutenett" >}}

## Innholdet i kortene

Skjermbildet viser fire kort med ulikt innhold:

- **Varemerke** har et bilde øverst.
- **Lydmerke** har et lydklipp øverst.
- **Videomerke** har en video øverst.
- **Andre** har ikke noe medium, men har en avmerkingsboks under teksten.

Du velger mediet i et kort med `cards[].media`. Det må være en `Image`-, `Audio`- eller `Video`-komponent. Andre komponenter, som avmerkingsboksen, legger du inn med `cards[].children`. Med `mediaPosition` velger du om mediet står øverst (`top`, som er standard) eller nederst (`bottom`).

## Egenskaper

{{< component-props "Cards" >}}
