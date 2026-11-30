---
title: Legge til hjelpetekst
description: Slik legger du til en hjelpetekst som forklarer brukeren hva de skal fylle ut i et felt.
weight: 40
toc: true
tags: [Reviewed, translate]
---

En hjelpetekst forklarer kort hva brukeren skal fylle ut i et felt. Den skal ikke gjenta ledeteksten. Bruk den når du har nyttig informasjon som du ikke får frem i ledeteksten.

I Altinn Studio Designer legger du til en hjelpetekst på siden **Utforming**: Velg komponenten, og klikk på **Hjelpetekst** under **Tekst** i panelet til høyre. Vil du gjøre det i koden, følger du stegene under.

Du kobler hjelpeteksten til komponenten i layoutfilen til siden. Layoutfilene ligger i `App/ui/{oppgave-ID}/layouts/`, for eksempel `App/ui/Task_1/layouts/Side1.json`.

Under ser du et eksempel på en layoutfil uten hjelpetekster.

{{< code-title >}}
App/ui/Task_1/layouts/Side1.json
{{< /code-title >}}

```json
{
  "data": {
    "layout": [
      {
        "id": "616071dc-90b1-4ce5-8d18-492844828a41",
        "type": "Heading",
        "size": "L",
        "textResourceBindings": {
          "title": "appName"
        }
      },
      {
        "id": "08d707a9-2475-4d23-bf76-f209fb434ec2",
        "type": "TextArea",
        "textResourceBindings": {
          "title": "tilleggsopplysninger.label",
          "description": "tilleggsopplysninger.desc"
        },
        "dataModelBindings": {
          "simpleBinding": "omsetningsoppgaverTilleggsopplysninger.value"
        }
      },
      {
        "id": "bd6589b6-e2ab-49ba-b39a-dd3f8b63e5de",
        "type": "Button",
        "textResourceBindings": {
          "title": "Send inn"
        }
      }
    ]
  }
}
```

Slik legger du til en hjelpetekst på en av komponentene:

1. Legg til hjelpeteksten i tekstressursfilen. Se [Legge til og endre tekster]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/tekster/redigere" >}}).
2. Åpne layoutfilen til siden.
3. Legg til `"help"` under `textResourceBindings`, med nøkkelen til tekstressursen som verdi.

Slik ser hele filen ut etter at du har lagt til en hjelpetekst:

{{< code-title >}}
App/ui/Task_1/layouts/Side1.json
{{< /code-title >}}

```json {linenos=false,hl_lines=[18]}
{
  "data": {
    "layout": [
      {
        "id": "616071dc-90b1-4ce5-8d18-492844828a41",
        "type": "Heading",
        "size": "L",
        "textResourceBindings": {
          "title": "appName"
        }
      },
      {
        "id": "08d707a9-2475-4d23-bf76-f209fb434ec2",
        "type": "TextArea",
        "textResourceBindings": {
          "title": "tilleggsopplysninger.label",
          "description": "tilleggsopplysninger.desc",
          "help": "tilleggsopplysninger.help"
        },
        "dataModelBindings": {
          "simpleBinding": "omsetningsoppgaverTilleggsopplysninger.value"
        }
      },
      {
        "id": "bd6589b6-e2ab-49ba-b39a-dd3f8b63e5de",
        "type": "Button",
        "textResourceBindings": {
          "title": "Send inn"
        }
      }
    ]
  }
}
```
