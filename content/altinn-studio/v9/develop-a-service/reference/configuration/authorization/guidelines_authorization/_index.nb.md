---
title: Veiledning for autorisasjonsregler
linktitle: Veiledning
description: Slik velger du tilgangspakker og roller når du lager autorisasjonsreglene for appen.
toc: true
tags: [Reviewed]
---

Du lager autorisasjonsreglene under **Innstillinger** → **Tilganger** i Studio, og Studio lagrer dem som en XACML 3.0-policy i `App/config/authorization/policy.xml`. Reglene bestemmer hvem som får gjøre hva i hvert trinn i [prosessen]({{< relref "/altinn-studio/v9/develop-a-service/process" >}}) i appen. Veiledningen [Tilgangskontroll]({{< relref "/altinn-studio/v9/getting-started/development/access-control" >}}) viser hvordan du lager reglene i Studio.

## Du har ansvaret for reglene

Du som tjenesteeier har ansvaret for autorisasjonsreglene og for å velge tilgangspakker og roller som gir tilgang til beskyttet informasjon. Studio lar deg velge fritt, men du må følge denne veiledningen for at tilgangen til appen skal bli riktig.

For å ta de riktige valgene trenger du en generell forståelse av hvordan [Altinn Autorisasjon](/nb/authorization/) fungerer.

## Velg tilgangspakker og roller med omhu

I reglene velger du hvilke tilgangspakker og roller som gir tilgang til et trinn i prosessen og informasjonen som vises der.

Før du velger en tilgangspakke eller en rolle, må du være sikker på at du har en god forståelse av hva den betyr, og hvilke tjenester og hvilken informasjon du kan forvente at den gir tilgang til.
Reglene må stemme med det administratoren hos aktøren forventer.
For eksempel forventer administratoren antagelig at tilgangspakken «Lønn» gir tilgang til tjenester om lønn, men ikke til tjenester om for eksempel merverdiavgift.
På samme måte bør du være forsiktig med å bruke for eksempel rollen «Kontaktperson» fra Enhetsregisteret til å gi tilgang til tjenester, med mindre du har vurdert grunnlaget for tilgangen grundig.

Altinn 2-rollene fases ut 31. desember 2026. Bruker en regel en slik rolle, varsler Studio om det. Velg en tilgangspakke i stedet.

Finner du ingen tilgangspakke som passer, kan du be om en ny. Siden om [tilgangspakker og roller](/nb/authorization/what-do-you-get/accesspackages/#hvis-ingen-tilgangspakke-passer) forklarer hvordan.

## Unngå å endre autorisasjonsregler etter produksjonssetting

Endrer du reglene etter at tjenesten er satt i produksjon, kan brukere som har fått en tilgangspakke eller rolle delegert, miste tilgangen til tjenesten.

Da må virksomhetene som bruker tjenesten, rydde opp i fullmakter de har gitt etter de gamle reglene. Det gir ekstra arbeid og misfornøyde brukere.

## Be om hjelp

Vurder alltid om beskrivelsen av tilgangspakken eller rollen passer med tjenesten og dataene appen gir tilgang til.

{{% notice warning %}}
Gir du feil personer tilgang til data, kan det skade tilliten til tjenesten. Er du usikker, kan du kontakte Altinn og få hjelp til å velge tilgangspakker og roller og sette opp reglene.
{{% /notice %}}

## Altinn kan pålegge deg å endre autorisasjonsregler

Du har ansvaret for reglene, men Altinn tar stikkprøver av autorisasjonsreglene for tjenester i produksjon. Finner vi det vi mener er feil bruk av Altinn Autorisasjon, kan vi ta tjenesten ut av produksjon eller pålegge deg å endre reglene.
