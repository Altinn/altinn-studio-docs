---
title: Input
description: '`Input` gir brukere muligheten til å skrive fritekst eller tall.'
componentName: "Lite tekstfelt"
toc: true
tags: [Reviewed, missingContent]
---

Med komponenten **Lite tekstfelt** (`Input`) kan brukerne skrive en kort tekst eller et tall på én linje. Appen lagrer verdien i feltet i datamodellen som komponenten er koblet til. Skal brukerne skrive lengre tekster, bruker du [TextArea]({{< relref "/altinn-studio/v9/develop-a-service/components/TextArea" >}}) i stedet.

{{< component-screenshot src="Input.png" alt="Skjermbilde av Input: et tekstfelt med ledetekst" >}}

## Slik kan du tilpasse feltet

- Med `maxLength` bestemmer du hvor mange tegn brukeren kan skrive. Feltet viser en teller med antall tegn som er igjen.
- Med `formatting` viser feltet tall på en fast måte, for eksempel med valuta, enhet eller tusenskilletegn. Valuta og enhet følger språket brukeren har valgt i appen.
- Med tekstnøklene `prefix` og `suffix` viser du en tekst foran eller etter feltet, for eksempel «kr» eller «kg».
- Med `autocomplete` hjelper du nettleseren med å foreslå verdier, for eksempel navn eller e-postadresse.
- Med `variant` velger du om feltet er et vanlig tekstfelt (`text`) eller et søkefelt (`search`).

## Legge til komponenten

I Altinn Studio Designer finner du **Lite tekstfelt** under **Skjema** på siden **Utforming**. Koble komponenten til et felt i datamodellen.

I koden ser komponenten slik ut:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "inntekt",
  "type": "Input",
  "dataModelBindings": {
    "simpleBinding": "Soknad.Inntekt"
  },
  "textResourceBindings": {
    "title": "inntekt.title"
  },
  "formatting": {
    "currency": "NOK"
  },
  "required": true
}
```

## Egenskaper

{{< component-props "Input" >}}
