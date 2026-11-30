---
title: Endre standardtekster i appen
description: Slik endrer du feilmeldinger, tittelen på appen, app-eieren og tekstene på kvitteringssiden.
weight: 50
toc: true
tags: [Reviewed, translate]
---

Appen har standardtekster, for eksempel feilmeldinger, tittelen på appen og navnet på app-eieren. Du kan overstyre dem i tekstressursfilene.

## Endre feilmeldinger og andre standardtekster

Du finner nøklene og standardverdiene i filene for [engelsk](https://github.com/Altinn/altinn-studio/blob/main/src/common/ts/language/src/texts/en.ts),
[norsk bokmål](https://github.com/Altinn/altinn-studio/blob/main/src/common/ts/language/src/texts/nb.ts) og [nynorsk](https://github.com/Altinn/altinn-studio/blob/main/src/common/ts/language/src/texts/nn.ts).

Noen standardtekster har en plassholder for et tall. Et eksempel er `form_filler.file_uploader_validation_error_file_number`, som appen viser hvis brukeren har lastet opp for få vedlegg: «For å fortsette må du laste opp {0} vedlegg». Appen erstatter `{0}` med minimum antall vedlegg for komponenten.

![Tekster i appen](./defaultErrorMessageNB.png "Standardtekst i appen")

Hvis du endrer en slik tekst, fyller ikke appen inn tallet. Skriv derfor hele teksten, inkludert tallet. Teksten gjelder for alle filopplastingskomponentene i appen, så tallet må passe for alle komponentene som har et minimum antall vedlegg.

Legg til tekstnøkkelen og den nye verdien i `App/config/texts/resource.{språk}.json`. Bruk hele nøkkelen, inkludert prefikset (for eksempel `form_filler.`).

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json
    {
      "id": "form_filler.file_uploader_validation_error_file_number",
      "value": "For å fortsette må du laste opp 1 zip-fil som inneholder alle nødvendige filer."
    }
```

Dette gir en feilmelding som vist under:
![Tekster i appen](./newErrorMessageNB.png "Den nye feilmeldingen")

## Endre app-tittel

Når du oppretter en app, får du automatisk en tekstressurs med nøkkelen `appName`.
Dette er tittelen på appen. Altinn viser den flere steder, blant annet når brukeren fyller ut skjemaet og i innboksen i Altinn.

Tittelen på appen skal ligge to steder i app-repoet:
1. I tekstressursene, med nøkkelen `appName`.
2. I `applicationmetadata.json`, under egenskapen `title`. Denne filen ligger under `App/config/`.

Legg inn tittelen på bokmål, nynorsk og engelsk. Mangler `appName` i tekstressursene, viser appen tittelen fra `applicationmetadata.json`.

Endrer du `appName` lokalt, må du også legge den oppdaterte tittelen inn i `applicationmetadata.json`. I Altinn Studio Designer endrer du tittelen to steder: under **Innstillinger** → **Om appen** (`applicationmetadata.json`) og på siden **Språk** (`appName`). Designer synkroniserer ikke disse automatisk, så pass på at tittelen er lik begge steder.

### Eksempel på korrekt konfigurasjon for app-tittel

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
"title": {
    "nb": "Automatisk deploy applikasjonen",
    "nn": "Automatisk deploy applikasjonen",
    "en": "Auto deploy application"
  },
```

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "language": "nb",
  "resources": [
    {
      "id": "appName",
      "value": "Automatisk deploy applikasjonen"
    },
    ...
  ]
}
```

{{< code-title >}}
App/config/texts/resource.nn.json
{{< /code-title >}}

```json
{
  "language": "nn",
  "resources": [
    {
      "id": "appName",
      "value": "Automatisk deploy applikasjonen"
    },
    ...
  ]
}
```

{{< code-title >}}
App/config/texts/resource.en.json
{{< /code-title >}}

```json
{
  "language": "en",
  "resources": [
    {
      "id": "appName",
      "value": "Auto deploy application"
    },
    ...
  ]
}
```

## Endre app-eiertekst

Appen viser app-tittelen og app-eieren øverst i skjemaet.

![Tekster i appen](./app-name-app-owner.png "App-navn og app-eiertekster")

Som standard henter appen app-eieren fra tekstene i [altinn-orgs.json](https://github.com/Altinn/altinn-cdn/blob/master/orgs/altinn-orgs.json).
Vil du endre dette navnet, legger du til nøkkelen `appOwner` i tekstressursene. Teksten din overstyrer da navnet fra `altinn-orgs.json`.

Eksempel:

{{< code-title >}}
App/config/texts/resource.en.json
{{< /code-title >}}

```json
{
  "language": "en",
  "resources": [
    {
      "id": "appOwner",
      "value": "Test Ministry"
    },
    ...
  ]
}
```

## Endre tekster på kvitteringssiden for arkiv

Du kan overstyre tekstene på kvitteringssiden ved å legge til tekstene i `App/config/texts/resource.{språk}.json`.

{{% notice info %}}
Når du overstyrer tekster i kvitteringen, påvirker det alle kvitteringer for appen. Det betyr at skjemaer som allerede er sendt inn, også får de oppdaterte tekstene på kvitteringssiden. Dette påvirker ikke den genererte PDF-filen.
{{% /notice %}}

Du kan bruke markdown og variabler i kvitteringstekstene. Variablene kan bare hente verdier fra instansen (`instanceContext`). Se [Datakilder]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/variabler" >}}#datakilder).

Dette er tekstnøklene du kan bruke til å overstyre standardtekstene:

```json
receipt_platform.attachments
receipt_platform.date_sent
receipt_platform.helper_text
receipt_platform.is_sent
receipt_platform.receipt
receipt_platform.receiver
receipt_platform.reference_number
receipt_platform.sender
receipt_platform.sent_content

```

Vil du for eksempel overstyre hjelpeteksten, legger du dette til i `App/config/texts/resource.nb.json`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "language": "nb",
  "resources": [
    {
      "id": "receipt_platform.helper_text",
      "value": "Min egendefinerte hjelpetekst"
    }
  ]
}
```

Bildet under viser hvilke tekstnøkler som styrer hvilken del av brukergrensesnittet:

![Tekster og tekstnøkler](./archive-receipt-texts.png "Tekster og tekstnøkler")

{{% notice info %}}
Du ser ikke disse tekstendringene når du tester appen lokalt, bare i et testmiljø som **TT02**. Åpne et arkivert skjema i arkivet, og klikk på **Se innsendt skjema**. Endringene gjelder bare kvitteringen i arkivet, ikke kvitteringen brukeren ser rett etter innsending. Se [Kvittering]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/customize" >}}#kvittering) for hvordan du tilpasser tekstene og oppsettet i kvitteringen i appen.
{{% /notice %}}
