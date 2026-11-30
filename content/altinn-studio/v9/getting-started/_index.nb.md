---
title: Kom i gang
description: Det du trenger for å komme i gang i Altinn Studio.
weight: 5
marp: true
headingDivider: 4
style: |
  section {
    color: #393b51
  }
header: 'Kom i gang'
footer: 'Altinn Studio - kom i gang'
# Innholdet fra de tidligere undersidene for tjenesteeiere og systemleverandører ligger nå på denne siden.
aliases:
- /nb/altinn-studio/v9/getting-started/serviceowner/
- /nb/altinn-studio/v9/getting-started/vendor/
---

## For tjenesteeiere {#tjenesteeiere}

Alle som vil teste eller bruke Altinn Studio, må først lage seg en bruker. Det gjør du selv. Skal du lage tjenester for en organisasjon, må du også få tilgang av den som administrerer Altinn Studio for organisasjonen din.

### Lag en tjeneste

1. [Lag en bruker i Altinn Studio]({{< relref "/altinn-studio/v9/getting-started/create-user" >}}).
2. [Lag et enkelt skjema]({{< relref "/altinn-studio/v9/getting-started/development/basic-form" >}}).
3. [Sett opp tilgangskontroll]({{< relref "/altinn-studio/v9/getting-started/development/access-control" >}}).
4. [Publiser og test tjenesten]({{< relref "/altinn-studio/v9/getting-started/development/publish" >}}).

Vil du jobbe med tjenesten på egen maskin, kan du også

- [sette opp utviklingsmiljøet på egen maskin]({{< relref "/altinn-studio/v9/getting-started/studioctl" >}})
- [jobbe med tjenesten lokalt]({{< relref "/altinn-studio/v9/getting-started/development/localtest" >}})
- [lage egne tilpasninger i koden]({{< relref "/altinn-studio/v9/getting-started/development/custom-development" >}})

### Forvalte tjenester som er i drift

- [Følg med på tjenestene i kjøremiljøet]({{< relref "/altinn-studio/v9/manage-a-service/monitoring" >}}).
- [Oppgrader appen fra v8 til v9]({{< relref "/altinn-studio/v9/new-in-v9/upgrade" >}}).
- [Hent ut dataene brukerne har sendt inn]({{< relref "/altinn-studio/v9/receive-data" >}}).

### Administrere Altinn Studio for organisasjonen

- [Gi tilganger i Altinn Studio for organisasjonen din]({{< relref "/altinn-studio/v9/manage-a-service/access-management/studio" >}}).
- [Be om tilgang til logger og annen app-infrastruktur]({{< relref "/altinn-studio/v9/manage-a-service/access-management/apps" >}}).

## For systemleverandører {#systemleverandorer}

Skal systemet ditt sende data til eller hente data fra en tjeneste som er laget i Altinn Studio, kan du

- [sende inn data via API-ene til appen]({{< relref "/altinn-studio/v9/develop-a-service/integration/sbs/apis" >}})
- [hente ut data fra appen]({{< relref "/altinn-studio/v9/getting-started/receive-data" >}})

Vil du lage tjenester i Altinn Studio selv, følger du stegene i [For tjenesteeiere](#tjenesteeiere).

{{< studio-getting-started >}}
