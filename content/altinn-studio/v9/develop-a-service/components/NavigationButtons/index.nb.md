---
title: NavigationButtons
description: '`NavigationButtons` brukes til å navigere frem/tilbake mellom sider. Denne komponenten legges automatisk til når du legger til en ny side i Altinn Studio verktøyet.'
componentName: "Navigasjonsknapper"
---

{{< component-screenshot src="NavigationButtons.png" alt="Skjermbilde av NavigationButtons: knappene «Forrige» og «Neste»" >}}

## Knappene

Skjermbildet viser begge knappene, **Forrige** og **Neste**. Det er standardvisningen fordi egenskapen `showBackButton` er `true` hvis du ikke setter den. Setter du `showBackButton` til `false`, viser komponenten bare neste-knappen.

Du endrer teksten på knappene med `back` og `next` i `textResourceBindings`.

## Egenskaper

{{< component-props "NavigationButtons" >}}
