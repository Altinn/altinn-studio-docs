---
title: Legge til Maskinporten-scopes
linktitle: Legg til scopes
description: Slik legger du til Maskinporten-scopes i en app i Altinn Studio.
weight: 10
toc: true
tags: [Reviewed]
---

Før du starter, må du ha

- logget inn i Altinn Studio med Ansattporten og valgt virksomheten som eier appen, se [Velge virksomhet når du logger inn](#velge-virksomhet-når-du-logger-inn)
- rettigheten **Selvbetjening av klienter i ID-porten/Maskinporten** i Altinn for virksomheten
- blitt medlem av organisasjonen som eier appen i Altinn Studio

Appen må også ha en tjenesteeierregel i `App/config/authorization/policy.xml` som gir `[org]` rettighetene `read` og `write`.

{{% notice info %}}
Hvis appen bare trenger standardscopene for tjenesteeier, `altinn:serviceowner`, `altinn:serviceowner/instances.read` og `altinn:serviceowner/instances.write`, kan apper som bruker Altinn App v8.3 eller nyere bruke knappen **Legg til standard-scopes** når den vises. Apper som bruker Altinn App v9 får disse scopene automatisk hvis de mangler.
{{% /notice %}}

## Legg til scopes

1. Åpne appen i Altinn Studio. Gå til **Innstillinger**, og åpne fanen **Maskinporten**. Klikk på **Legg til** for å legge til scopes.

   ![Maskinporten-fanen i appinnstillingene med knappene Legg til standard-scopes og Legg til](maskinporten-scopes-overview.nb.png "Maskinporten-fanen i appinnstillingene.")

2. I dialogen **Legg til nytt scope** kan du søke etter scopes som virksomheten har tilgang til.

   ![Dialogen Legg til nytt scope](maskinporten-scopes-dialog.nb.png "Dialogen Legg til nytt scope.")

3. Søk etter scopene appen trenger, og marker ett eller flere scopes i listen.

   ![To Maskinporten-scopes er valgt i dialogen](maskinporten-scopes-selected-in-dialog.nb.png "Velg scopes i dialogen.")

4. Klikk på **Fullfør** for å lagre scopene i appinnstillingene.

   ![Valgte Maskinporten-scopes vises i appinnstillingene](maskinporten-scopes-selected.nb.png "Valgte scopes vises i appinnstillingene.")

5. Bygg og publiser appen på nytt. Scope-endringer trer i kraft neste gang du bygger og publiserer appen.
{.floating-bullet-numbers}

## Velge virksomhet når du logger inn

Når du logger inn i Altinn Studio med Ansattporten, kan du velge hvilke virksomheter du representerer. Studio bruker valget til å avgjøre om du kan se og velge scopes for virksomheten som eier appen. Du trenger ikke å velge en virksomhet for å bruke resten av Altinn Studio.

Velg bare virksomheten som eier appen. Studio sier ikke til Maskinporten hvilken virksomhet du henter scopes for, så hvis du representerer flere virksomheter, er det ikke sikkert at listen gjelder virksomheten som eier appen.

Du kan ikke bytte virksomhet mens du er logget inn. Hvis du valgte feil virksomhet, eller ingen, logger du ut og inn igjen og velger virksomheten som eier appen.

## Rettigheten du trenger

Digdir har flere rettigheter for selvbetjening i Maskinporten, se [Digdirs veiledning for tilgang i test- og produksjonsmiljø](https://docs.digdir.no/docs/Maskinporten/maskinporten_sjolvbetjening_web.html#tilgang-i-test--og-produksjonsmilj%C3%B8). Altinn Studio bruker bare **Selvbetjening av klienter i ID-porten/Maskinporten**. **Selvbetjening for testing** gir ikke tilgang i Studio, heller ikke når appen skal til testmiljøet TT02.

Noen roller i virksomheten har rettigheten automatisk: [[FIX BEFORE MERGE: rollene som har rettigheten automatisk, for eksempel daglig leder og styrets leder, sjekket mot ressurspolicyen digdir-selvbetjening-klienter]]. Alle andre må få den delegert i Altinn av noen i virksomheten som har lov til å delegere den.

## Hvis du ikke har tilgang

Hvis Studio viser meldingen **Du har ikke tilgang på vegne av virksomheten**, har du ikke logget inn på vegne av virksomheten som eier appen, eller du mangler rettigheten for virksomheten. Studio viser fortsatt scopes som allerede er lagt til i appen, men du kan ikke legge til eller fjerne scopes før tilgangen er på plass.

![Maskinporten-fanen viser melding om manglende tilgang på vegne av virksomheten](maskinporten-scopes-no-access.nb.png "Melding om manglende tilgang på vegne av virksomheten.")

For å løse dette:

1. Sjekk at riktig virksomhet eier appen i Altinn Studio.
2. Logg ut av Altinn Studio, logg inn igjen og velg virksomheten som eier appen i Ansattporten.
3. Hvis Studio fortsatt viser meldingen, ber du en leder i virksomheten, eller noen med [[FIX BEFORE MERGE: riktig betegnelse i Altinn 3 for Hovedadministrator, rolle eller tilgangspakke]] **Hovedadministrator**, om å gi deg rettigheten **Selvbetjening av klienter i ID-porten/Maskinporten** i Altinn.
4. Alternativt kan en bruker som allerede har rettigheten, legge til scopene i appen.
5. Logg ut og inn igjen når du har fått rettigheten, og prøv på nytt.
6. Kontakt Altinn servicedesk hvis tilgangen skal være riktig, men Studio fortsatt viser meldingen.
{.floating-bullet-numbers}

Hvis Studio viser meldingen **Du er ikke medlem av organisasjonen**, må du bli medlem av organisasjonen som eier appen i Altinn Studio før du kan se og velge scopes. Se [Altinn Studio-tilganger]({{< relref "/altinn-studio/v9/manage-a-service/access-management/studio" >}}).

## Hvis listen mangler scopet du trenger

Studio viser scopes som er åpne for alle, og scopes som virksomheten har fått godkjent tilgang til i Maskinporten. Hvis scopet appen trenger, ikke står i listen, har virksomheten ikke fått tilgang til det. Slik løser du det:

1. Finn ut hvem som eier API-et appen skal bruke.
2. Be eieren av API-et om å gi virksomheten tilgang til scopet i Maskinporten.
3. Prøv igjen i Altinn Studio når eieren har godkjent tilgangen.
4. Kontakt Altinn servicedesk hvis virksomheten skal ha tilgang, men Studio fortsatt ikke viser scopet.
{.floating-bullet-numbers}

## Hvis Studio ikke finner noen scopes

Hvis Studio viser meldingen **Det finnes ingen scopes for din bruker**, fikk ikke Studio hentet scopes fra Maskinporten. Siden Studio alltid viser scopes som er åpne for alle, betyr meldingen som regel at noe gikk galt, ikke at virksomheten mangler tilgang. Prøv igjen senere, og kontakt Altinn servicedesk hvis meldingen ikke forsvinner.
