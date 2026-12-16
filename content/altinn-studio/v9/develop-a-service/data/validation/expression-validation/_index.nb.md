---
title: Validering med uttrykk
description: Slik lager du valideringsregler med dynamiske uttrykk
toc: true
weight: 30
tags: [Reviewed]
---

Med validering med uttrykk kan du lage regler som er mer fleksible enn begrensningene i datamodellen, men enklere å lage enn validatorer i C#. Du skriver reglene med [dynamiske uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}).

## Konfigurere validering med uttrykk

{{% notice info %}}
Du kan foreløpig ikke konfigurere validering med uttrykk gjennom Altinn Studio Designer.
{{% /notice %}}

Du legger reglene i en egen fil i mappen `App/models`, ved siden av datamodellen. Filen har samme navn som ID-en til datatypen, med endelsen `.validation.json`. ID-en finner du i `id` på datatypen i listen `dataTypes` i `App/config/applicationmetadata.json`. Den er ikke alltid lik navnet på C#-klassen til datamodellen. Heter datatypen `skjema`, har du blant annet filen `skjema.schema.json` fra før. Da skal den nye filen hete `skjema.validation.json`.

Du kan kopiere innholdet nedenfor som utgangspunkt:

{{< code-title >}}
App/models/{dataTypeId}.validation.json
{{< /code-title >}}
```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/validation/validation.schema.v1.json",
  "validations": {},
  "definitions": {}
}
```

### Definere en valideringsregel

Nedenfor ser du et eksempel på en validering mot feltet `kontaktinfo.epost` i datamodellen:

{{< code-title >}}
App/models/{dataTypeId}.validation.json
{{< /code-title >}}
```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/validation/validation.schema.v1.json",
  "validations": {
    "kontaktinfo.epost": [
      {
        "message": "E-post må slutte med '@altinn.no'",
        "severity": "error",
        "condition": [
          "and",
          ["greaterThan",
            ["stringLength", ["dataModel", "kontaktinfo.epost"]],
          0],
          ["not",
            ["endsWith", ["dataModel", "kontaktinfo.epost"], "@altinn.no"]
          ]
        ]
      }
    ]
  },
  "definitions": {}
}
```

I `validations` angir du hvilke felt i datamodellen reglene skal gjelde for.
Nøkkelen er stien til feltet, og verdien er en liste med regler for feltet.

Datamodellstien bruker akkurat samme format som `dataModelBindings` på en komponent. Hvis feltet er i en repeterende gruppe, gjelder reglene alle radene dersom det ikke er satt noen indeksering (**eksempel**: `kontaktinfo.adresser.postnummer` der `kontaktinfo.adresser` er en liste).

En regel består av følgende felter:

- **message** – Valideringsmeldingen som vises hvis regelen er brutt. Dette bør være en referanse til en tekstressurs.
- **severity** – Typen valideringsfeil: `error`, `warning`, `info` eller `success`. Hvis feltet utelates, brukes `error`. Se [myke valideringer]({{< relref "/altinn-studio/v9/develop-a-service/data/validation" >}}#myke-valideringer).
- **condition** – Et dynamisk uttrykk som returnerer `true` hvis feilen skal vises, og `false` ellers. Se [dynamiske uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}).
- **showImmediately** – `showValidations` på komponenten bestemmer hvilke typer meldinger appen viser med en gang. Tar ikke `showValidations` med `Expression`, venter appen med å vise meldinger fra validering med uttrykk. Sett `showImmediately` til `true` på en regel hvis du vil at akkurat den meldingen likevel skal vises med en gang. Standard er `false`.

### Gjenbruke regler

Hvis du skal bruke den samme regelen flere steder, kan du gjøre den gjenbrukbar så du slipper å kopiere regelen. Det gjør du ved å definere regelen under `definitions`-objektet.
Du må gi regelen et navn som blir nøkkelen i objektet, og verdien er regelen. Eksempel:

{{< code-title >}}
App/models/{dataTypeId}.validation.json
{{< /code-title >}}
```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/validation/validation.schema.v1.json",
  "validations": {
    "kontaktinfo.fornavn": ["tegn-ikke-tillatt"],
    "kontaktinfo.etternavn": [
      "tegn-ikke-tillatt",
      {
        "message": "en annen regel",
        "condition": [...]
      }
    ],
    "kontaktinfo.epost": [
      {
        "ref": "tegn-ikke-tillatt",
        "message": "E-post kan ikke inneholde æ,ø,å"
      },
      {
        "message": "en annen regel",
        "condition": [...]
      }
    ]
  },
  "definitions": {
    "tegn-ikke-tillatt": {
      "message": "Kan ikke inneholde æ,ø,å",
      "severity": "error",
      "condition": [
        "or",
        ["contains", ["lowerCase", ["dataModel", ["argv", 0]]], "æ"],
        ["contains", ["lowerCase", ["dataModel", ["argv", 0]]], "ø"],
        ["contains", ["lowerCase", ["dataModel", ["argv", 0]]], "å"]
      ]
    }
  }
}
```

Her er det definert en regel som heter `tegn-ikke-tillatt`. Legg merke til `dataModel`-uttrykket her. I stedet for å referere til én bestemt sti i datamodellen, brukes uttrykket `["argv", 0]`.
Dette er et spesielt uttrykk som returnerer et argument som kommer utenfra. Dette er foreløpig kun aktuelt i validering med uttrykk, og her sendes datamodellstien inn som det første og eneste argumentet når uttrykket kjører.
Dermed kan du gjenbruke samme uttrykk for ulike felter, fordi argumentet reflekterer hvilket felt valideringen kjører på.

Du kan bruke valideringsregler definert i `definitions` på et felt i `validations` ved å legge inn en streng med navnet på regelen, som ved `kontaktinfo.fornavn` og `kontaktinfo.etternavn` i eksempelet over.

Du kan også referere til en definert regel og deretter overstyre ett eller flere av feltene ved å legge inn et `ref`-felt med navnet på regelen, som ved `kontaktinfo.epost` i eksempelet over. Her brukes regelen `tegn-ikke-tillatt`, men `message`-feltet overstyres.


## Kjøre valideringene på serveren

Som standard kjører validering med uttrykk både i nettleseren og på serveren, slik at appen også validerer data som kommer inn gjennom API-et.

Noen funksjoner finnes bare i nettleseren, for eksempel `displayValue` og `formatNumber`. Bruker en regel en slik funksjon, feiler valideringen på serveren, og brukeren kommer ikke videre. Vi ser på hvordan vi kan forbedre dette.

Du kan slå av validering med uttrykk på serveren med `"ExpressionValidation": false` under `"AppSettings"` i `App/appsettings.json`. Da sjekker ikke serveren noen av reglene:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}
```json
{
  "AppSettings": {
    "ExpressionValidation": false
    ...
  },
  ...
}
```
