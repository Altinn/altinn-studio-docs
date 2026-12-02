---
title: Signering med roller og tilgangspakker
linktitle: Rolle/tilgangspakke
description: Slik setter du opp signering basert på rolle eller tilgangspakke.
tags: [rollebasert, signering, missingDesignerDocs]
---

{{% insert "content/altinn-studio/v9/develop-a-service/data/restricted-data/shared/style.css.md" %}}

## Hva er rolle- og tilgangspakkebasert signering?
{{% insert "content/altinn-studio/v9/develop-a-service/process/signing/how-to/role-based-signing/intro.nb.md" %}}

## Avhengigheter

### Maskinporten
Appen leser og skriver signaturobjektene som tjenesteeier, med Maskinporten-klienten som alle v9-apper har. Den trenger du ikke sette opp selv for signeringen. Vil du bruke [meldingstjenesten](#meldingstjenesten-i-altinn), må du [legge til scopene den trenger]({{< relref "/altinn-studio/v9/develop-a-service/integration/maskinporten/add-scopes" >}}).

Hvis du trenger hjelp med å sette opp Maskinporten i appen din, finner du det du trenger i [denne veiledningen](/nb/altinn-studio/v9/develop-a-service/integration/maskinporten/).

### Meldingstjenesten i Altinn
Hvis appen din er [konfigurert til å sende signaturkvitteringer](#legg-til-signeringsoppgave), må meldingstjenesten i Altinn (Correspondence) være aktivert.

[Slik kommer du i gang med meldingstjenesten](/nb/correspondence/getting-started/).

## 1. Legg til en signeringsoppgave i appens prosess, med tilhørende konfigurasjon {#legg-til-signeringsoppgave}

{{% insert "content/altinn-studio/v9/develop-a-service/process/signing/how-to/role-based-signing/backend-manual/add-process-task.nb.md" %}}

## 2. Legg til sider for signeringssteget

{{% insert "content/altinn-studio/v9/develop-a-service/process/signing/how-to/role-based-signing/backend-manual/configure-layouts.nb.md" %}}
