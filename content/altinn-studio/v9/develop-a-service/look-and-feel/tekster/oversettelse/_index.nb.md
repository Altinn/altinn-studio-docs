---
title: Oversette tekster i appen
description: Slik lar du brukeren velge språk for tekstene i appen.
weight: 60
toc: true
tags: [Reviewed, translate]
---

Du oversetter tekstene i appen ved å legge til flere tekstressursfiler – én fil per språk. Se [Tekster]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}) for mer om disse filene.

Appen har innebygde tekster for språkvelgeren på bokmål, nynorsk og engelsk. Du trenger bare å legge inn disse tekstene selv hvis du vil endre dem, eller hvis appen har et annet språk.

Under ser du et eksempel på bokmål og engelsk:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "language": "nb",
  "resources": [
    {
      "id": "language.language_selection",
      "value": "Språk"
    },
    {
      "id": "language.full_name.nb",
      "value": "Norsk bokmål"
    },
    {
      "id": "language.full_name.en",
      "value": "Engelsk"
    }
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
      "id": "language.language_selection",
      "value": "Language"
    },
    {
      "id": "language.full_name.nb",
      "value": "Norwegian bokmål"
    },
    {
      "id": "language.full_name.en",
      "value": "English"
    }
  ]
}
```

## Aktivere språkvelgeren

For at brukeren skal kunne velge språk i appen, setter du `showLanguageSelector` til `true` i `App/ui/Settings.json`. Da viser appen en nedtrekksmeny der brukeren kan velge språk i alle oppgaver:

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "showLanguageSelector": true
}
```

Du kan overstyre innstillingen for en oppgave i `App/ui/{taskId}/Settings.json`. Da legger du `showLanguageSelector` under `pages`:

{{< code-title >}}
App/ui/{taskId}/Settings.json
{{< /code-title >}}

```json
{
  "pages": {
    "order": ["Side1", "Side2"],
    "showLanguageSelector": false
  }
}
```

Se [innstillinger for sider og oppgaver]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings" >}}) for hvordan felles innstillinger og overstyringer virker.

## Slik velger appen språk

Appen går gjennom listen i rekkefølge og velger det første språket den har tekstressurser for:

1. Språket i URL-parameteren `lang`.
2. Brukerens tidligere valg, lagret i en informasjonskapsel.
3. Språket i brukerens profil.
4. Bokmål (`nb`), nynorsk (`nn`), deretter engelsk (`en`).
5. Det første tilgjengelige språket i appen.

Du kan dele en lenke med `?lang=en` for å åpne appen på engelsk. Hvis URL-en allerede har parametere, bruker du `&lang=en`. Appen hopper over språk den ikke støtter.

URL-parameteren gjelder bare når brukeren åpner appen med lenken, og lagrer ikke et nytt språkvalg. Når brukeren velger et språk i språkvelgeren, lagrer appen valget i en informasjonskapsel og fjerner `lang` fra URL-en.

Rekkefølgen avgjør bare hvilket språk appen bruker. Appen henter ikke en manglende tekst fra et annet språk. Hvis en tekst mangler på språket brukeren har valgt, viser appen tekstnøkkelen i stedet, for eksempel `felt.kommentar`. Sørg for at tekstressursene inneholder tekstene appen bruker.
