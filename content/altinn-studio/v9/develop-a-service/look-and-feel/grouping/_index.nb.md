---
title: Gruppere felter
linktitle: Gruppering
description: Slik grupperer du felter i skjemaet
tags: [Reviewed]
---

Du kan samle felter som hører sammen, i en gruppe, og behandle hele gruppen som ett felt. Du kan for eksempel

- vise eller skjule hele gruppen med [dynamikk]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/dynamics" >}})
- vise hele gruppen i en [oppsummering]({{< relref "/altinn-studio/v9/develop-a-service/components/Summary2" >}}) i stedet for hvert enkelt felt

Grupper er særlig nyttige når du gjør dem [repeterende]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/grouping/repeating" >}}). Da kan brukeren fylle ut den samme gruppen med felter flere ganger, for eksempel for å legge til flere adresser.

Vil du bare plassere felter ved siden av hverandre, setter du bredden på hvert felt med egenskapen `grid`. Se [Felles komponentegenskaper]({{< relref "/altinn-studio/v9/develop-a-service/components/common-properties" >}}). Vil du stille opp felter i rader og kolonner, som i en tabell, kan du bruke [Grid-komponenten]({{< relref "/altinn-studio/v9/develop-a-service/components/Grid" >}}).

{{<children />}}
