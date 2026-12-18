---
title: Regne ut verdier med uttrykk
linktitle: Kalkulering med uttrykk
description: Slik regner du ut verdier i datamodellen automatisk med dynamiske uttrykk
toc: true
tags: [Reviewed]
---

Med kalkulering med uttrykk regner appen ut verdien til et felt i datamodellen ut fra andre felt, for eksempel en sum eller en differanse. Du skriver reglene i en JSON-fil ved siden av datamodellen, og du trenger ikke å skrive C#-kode.

## Slik regner appen ut verdiene

- Appen regner ut verdiene på serveren hver gang brukeren lagrer, også mens de fyller ut skjemaet. Nettleseren regner også ut verdiene hver gang brukeren endrer noe, så brukeren ser de nye verdiene med en gang.
- Appen regner ut alle skjemadataene i steget brukeren står i, ikke bare dataene brukeren endret.
- Appen regner også ut felt som er skjult, eller som ligger på en skjult side.
- Appen hopper over skjemadata som brukeren ikke har lesetilgang til.
- Når brukeren åpner skjemaet, regner nettleseren ut verdiene og lagrer dem, med mindre appen er stateless. Verdiene er derfor oppdatert før brukeren har endret noe. Er skjemaet skrivebeskyttet, eller kan ikke brukeren endre dataene, regner appen ikke ut verdiene.
- Når et steg starter og appen lager skjemadata automatisk (`autoCreate`), regner appen ut verdiene i de nye dataene.
- Legger brukeren til en ny oppføring i et underskjema, regner appen ut verdiene i oppføringen med en gang.
- Oppretter et annet system en instans og sender med skjemadata i samme forespørsel, regner appen ut verdiene i de nye dataene med en gang.
- Stateless-apper lagrer ingen data, så bare nettleseren regner ut verdier med uttrykk.

Har appen også egne dataprosessorer i C#, regner appen som regel ut uttrykkene etter at prosessorene har kjørt. Se [Slik kjører appen flere prosessorer]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}#slik-kjører-appen-flere-prosessorer).

## Sette opp kalkulering med uttrykk

{{<content-version-selector classes="border-box">}}

{{<content-version-container version-label="Manuelt oppsett">}}
{{% insert "content/altinn-studio/v9/develop-a-service/data/dataprocessing/calculation/backend-manual/content.nb.md" %}}
{{</content-version-container>}}

{{<content-version-container version-label="Altinn Studio Designer">}}
{{% insert "content/altinn-studio/v9/develop-a-service/data/dataprocessing/calculation/studio/content.nb.md" %}}
{{</content-version-container>}}

{{</content-version-selector>}}
