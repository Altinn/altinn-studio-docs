---
title: Validere med datamodellen
linktitle: Datamodell
description: Slik setter du begrensninger på feltene i datamodellen, og slik tilpasser du feilmeldingene
toc: true
tags: [Reviewed]
weight: 20
---

Datamodellen bestemmer hva som er gyldige verdier i hvert felt, for eksempel hvor lang en tekst kan være, eller hvilke tall som er lov. Mens brukeren fyller ut, sjekker nettleseren verdiene mot begrensningene og viser feilen ved feltet med en gang.

## Sette begrensninger i datamodellen

Nettleseren bruker JSON Schema-utgaven av datamodellen til å avgjøre hva som er gyldige verdier i et felt. Altinn Studio lager JSON Schema automatisk når du laster opp en XSD. Du kan også endre JSON Schema direkte.

{{% notice warning %}}
Laster du opp en ny XSD, lager Altinn Studio JSON Schema på nytt, og endringer du har gjort for hånd i JSON Schema, forsvinner. Gjør derfor endringene i XSD-en eller i datamodelleringsverktøyet i Altinn Studio når du kan.
{{% /notice %}}

Slik kan du sette en begrensning på et felt i JSON Schema:

{{< code-title >}}
App/models/{model}.schema.json
{{< /code-title >}}

```json
"someField": {
  "type": "string",
  "maxLength": 4
}
```

Brukeren får en feilmelding hvis verdien ikke oppfyller begrensningen, i dette eksempelet hvis teksten har mer enn fire tegn.

## Standard feilmeldinger

Appen har standard feilmeldinger for begrensningene i datamodellen. `{0}` er verdien fra regelen, for eksempel det største antallet tegn eller listen med tillatte verdier.

| Regel | Bokmål | Nynorsk | Engelsk |
| --- | --- | --- | --- |
| `minimum`, `exclusiveMinimum` | Minste gyldig tall er {0} | Minste gyldige tal er {0} | Minimum valid number is {0} |
| `maximum`, `exclusiveMaximum` | Største gyldig tall er {0} | Største gyldige tal er {0} | Maximum valid number is {0} |
| `formatMinimum` (for eksempel datoer) | Minste gyldig verdi er {0} | Minste gyldige verdi er {0} | Minimum valid value is {0} |
| `formatMaximum` (for eksempel datoer) | Største gyldig verdi er {0} | Største gyldige verdi er {0} | Maximum valid value is {0} |
| `minLength` | Bruk {0} eller flere tegn | Bruk {0} eller fleire teikn | Use {0} or more characters |
| `maxLength` | Bruk {0} eller færre tegn | Bruk {0} eller færre teikn | Use {0} or fewer characters |
| `pattern`, `format` | Feil format eller verdi | Feil format eller verdi | Wrong format or value |
| `enum` | Kun verdiene {0} er tillatt | Kun verdiane {0} er tillatne | Only the values {0} are permitted |
| `minItems` | Minst {0} rader er påkrevd | Minst {0} radar er påkravd | A minimum of {0} rows are required |
| `maxItems` | Maks {0} rader er tillatt | Maks {0} radar er tillatne | A maximum of {0} rows are permitted |

`required` i JSON Schema gir ingen feilmelding i nettleseren. Bruk `required` på komponenten i stedet. Se [Påkrevde felt]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/required" >}}).

## Egne feilmeldinger

Du kan lage din egen feilmelding for et felt med `errorMessage` i JSON Schema. JSON Schema-filen ligger i mappen `App/models` og heter `*.schema.json`.

Slik utvider du eksempelet over:

{{< code-title >}}
App/models/{model}.schema.json
{{< /code-title >}}

```json {hl_lines=[4]}
"someField": {
  "type": "string",
  "maxLength": 4,
  "errorMessage": "myCustomError"
}
```

Du kan skrive teksten direkte, eller bruke en tekstnøkkel fra [tekstressursene]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster" >}}) slik at meldingen finnes på alle språkene appen støtter.

`errorMessage` må stå i samme objekt som regelen den gjelder. Er regelen i en definisjon som feltet viser til med `$ref`, legger du `errorMessage` i definisjonen. Da får alle feltene som bruker definisjonen, samme feilmelding:

{{< code-title >}}
App/models/{model}.schema.json
{{< /code-title >}}

```json {hl_lines=[10]}
{
  "properties": {
    "telefon": { "$ref": "#/definitions/Telefonnummer" },
    "mobil": { "$ref": "#/definitions/Telefonnummer" }
  },
  "definitions": {
    "Telefonnummer": {
      "type": "string",
      "pattern": "^[0-9]{8}$",
      "errorMessage": "feil-telefonnummer"
    }
  }
}
```

{{% notice warning %}}
Laster du opp en ny XSD, forsvinner feilmeldingene du har lagt inn i JSON Schema, fordi Altinn Studio lager filen på nytt. Da må du legge dem inn igjen.
{{% /notice %}}

## Begrensningene på serveren

Appen sjekker også begrensningene på serveren, gjennom attributtene på C#-modellen, for eksempel `[Range]`, `[MaxLength]` og `[RegularExpression]`. Altinn Studio genererer både C#-modellen og JSON Schema fra XSD-en, så de har vanligvis de samme reglene. Endrer du JSON Schema for hånd, sjekker serveren ikke den endringen.

Vil du at serveren skal sjekke skjemadataene mot hele XSD-en, kan du slå på innstillingen `XsdValidation`. Se [Validering på serveren]({{< relref "/altinn-studio/v9/develop-a-service/data/validation" >}}#validering-på-serveren).
