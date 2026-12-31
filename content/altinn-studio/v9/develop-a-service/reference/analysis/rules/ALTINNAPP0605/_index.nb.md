---
title: "ALTINNAPP0605: Endre allowedContributers til allowedContributors"
description: "En datatype i applicationmetadata.json har allowedContributers, en feilstavet egenskap som appen ikke lenger støtter"
weight: 65
---

Denne diagnostikken melder fra når en datatype i `applicationmetadata.json` har egenskapen
`allowedContributers`, uansett verdi, også når listen er tom. Egenskapen er en feilstavet utgave
av `allowedContributors`, og denne versjonen av app-backend støtter den ikke lenger. Meldingen
navngir datatypen.

Appen starter ikke hvis `allowedContributers` har verdier. Ellers ville appen sett bort fra
begrensningen på hvem som kan opprette og endre data av datatypen. En tom liste begrenser ingenting,
så du kan fjerne den.

Kategori `Deprecation`, alvorlighetsgrad **feil**. Regelen stopper altså bygget.

Gi egenskapen navnet `allowedContributors`: `"allowedContributers": ["app:owned"]` blir
`"allowedContributors": ["app:owned"]`. Har datatypen begge egenskapene, slår du sammen verdiene
i `allowedContributors` og fjerner `allowedContributers`. `studioctl app upgrade v9` gir
egenskapen nytt navn for deg. Har datatypen ulike lister i de to egenskapene, melder verktøyet
fra, og du slår dem sammen selv.

Se [verdiene i allowedContributors]({{< relref "/altinn-studio/v9/develop-a-service/data/attachments/reference/datatype" >}}#verdier-i-allowedcontributors)
og [veiledningen for oppgradering fra v8 til v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}).
