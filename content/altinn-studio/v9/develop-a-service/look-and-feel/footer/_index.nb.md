---
title: Bunntekst
description: Slik setter du opp bunnteksten i appen
tags: [Reviewed]
---

I bunnteksten kan du legge inn kontaktinformasjon, lenker og annen tekst. I nye apper inneholder bunnteksten som standard en lenke til tilgjengelighetserklæringen til Altinn 3.

Du lager bunnteksten i `footer.json`-filen under `App/ui`. Denne filen ligner på andre layoutfiler, men er mye enklere. Altinn Studio Designer har ingen innstillinger for bunnteksten, så du redigerer filen direkte i app-repoet.

Standardbunnteksten ser slik ut:

{{< code-title >}}
App/ui/footer.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/footer.schema.v1.json",
  "footer": [
    {
      "type": "Link",
      "icon": "information",
      "title": "general.accessibility",
      "target": "general.accessibility_url"
    }
  ]
}
```

`general.accessibility` og `general.accessibility_url` er innebygde tekster i appen. Lenken går derfor til tilgjengelighetserklæringen på samme språk som brukeren har valgt.

Du kan legge til nye komponenter i `footer`-listen.

## Komponenter

{{% expandlarge id="email-component" header="E-post" %}}

### E-postegenskaper

Appen viser alltid et konvoluttikon foran e-postadressen.

| Egenskap | Verdi                                                                                                                        |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| type     | `Email`                                                                                                                      |
| title    | Tekstressursen du vil vise. Du kan ikke [formatere]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/formatere" >}}) denne teksten. |
| target   | E-postadressen lenken peker til. Du kan også bruke en tekstressurs.                                                          |

### E-posteksempel

{{< code-title >}}
App/ui/footer.json
{{< /code-title >}}

```json
{
    "type": "Email",
    "title": "hjelp@etaten.no",
    "target": "hjelp@etaten.no"
}
```

{{% /expandlarge %}}

{{% expandlarge id="phone-component" header="Telefon" %}}

### Telefonegenskaper

Appen viser alltid et telefonikon foran telefonnummeret.

| Egenskap | Verdi                                                                                                                        |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| type     | `Phone`                                                                                                                      |
| title    | Tekstressursen du vil vise. Du kan ikke [formatere]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/formatere" >}}) denne teksten. |
| target   | Telefonnummeret lenken peker til. Du kan også bruke en tekstressurs.                                                         |

### Telefoneksempel

{{< code-title >}}
App/ui/footer.json
{{< /code-title >}}

```json
{
    "type": "Phone",
    "title": "+47 987 65 432",
    "target": "+4798765432"
}
```

{{% /expandlarge %}}

{{% expandlarge id="link-component" header="Lenke" %}}

### Lenkeegenskaper

| Egenskap | Verdi                                                                                                                        |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| type     | `Link`                                                                                                                       |
| title    | Tekstressursen du vil vise. Du kan ikke [formatere]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/formatere" >}}) denne teksten. |
| target   | URL-en lenken peker til. Du kan også bruke en tekstressurs. Appen åpner lenken i en ny fane.                                  |
| icon     | Valgfritt. Ikonet ved siden av lenken. Enten `information`, `email` eller `phone`.                                           |

### Lenkeeksempel

{{< code-title >}}
App/ui/footer.json
{{< /code-title >}}

```json
{
    "type": "Link",
    "icon": "information",
    "title": "general.accessibility",
    "target": "https://info.altinn.no/om-altinn/tilgjengelighet/"
}
```

{{% /expandlarge %}}

{{% expandlarge id="text-component" header="Tekst" %}}

### Tekstegenskaper

| Egenskap | Verdi                                                                                                                |
| -------- | ----------------------------------------------------------------------------------------------------------------------- |
| type     | `Text`                                                                                                              |
| title    | Tekstressursen du vil vise. Du kan [formatere]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/formatere" >}}) denne teksten. |

### Teksteksempel

{{< code-title >}}
App/ui/footer.json
{{< /code-title >}}

```json
{
    "type": "Text",
    "title": "footer.description"
}
```

{{% /expandlarge %}}
