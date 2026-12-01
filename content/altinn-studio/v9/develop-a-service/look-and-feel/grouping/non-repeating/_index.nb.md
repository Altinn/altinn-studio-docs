---
title: Lage en gruppe som ikke repeterer
linktitle: Ikke-repeterende
description: Slik setter du opp en gruppe som ikke repeterer
weight: 2
tags: [Reviewed]
---

Du kan samle felter i skjemaet i en _gruppe_. Da kan du for eksempel sette opp dynamikk for hele gruppen i stedet for hvert enkelt felt.

Du setter opp gruppen i layoutfilen til siden, sammen med de andre komponentene i skjemaet. Layoutfilene ligger i `App/ui/{taskId}/layouts/`. Du kan redigere filen direkte eller bruke komponenten **Gruppe** i Altinn Studio Designer.

En gruppe _må_ ha `"type": "Group"`. Repeterende grupper har en egen komponenttype, `RepeatingGroup`. Se [Repeterende grupper]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/grouping/repeating" >}}).

Slik ser en gruppe med tre felter ut:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[3,"7-11"]}
{
  "id": "<unik-id>",
  "type": "Group",
  "textResourceBindings": {
    "title": "tekstressurs.tittel"
  },
  "children": [
    "<felt-id>",
    "<felt-id>",
    "<felt-id>"
  ],
  "groupingIndicator": "panel"
}
```

## Egenskaper

Tabellen viser de egenskapene du bruker mest. Se [Group]({{< relref "/altinn-studio/v9/develop-a-service/components/Group" >}}) for alle egenskapene til komponenten.

| Egenskap                                      | Påkrevd | Beskrivelse                                                                                       |
|-----------------------------------------------|---------|---------------------------------------------------------------------------------------------------|
| id                                            | Ja      | Unik ID, som for andre komponenter. Må være unik på tvers av alle sidene i mappen.                 |
| type                                          | Ja      | Må være `Group`.                                                                                  |
| [textResourceBindings](#textresourcebindings) | Nei     | Tekstene til gruppen. Se [textResourceBindings](#textresourcebindings).                           |
| children                                      | Ja      | Listen over ID-ene til komponentene som er med i gruppen.                                         |
| groupingIndicator                             | Nei     | Viser komponentene i gruppen samlet. Kan være `"indented"` eller `"panel"`.                       |
| headingLevel                                  | Nei     | Overskriftsnivået for tittelen på gruppen. Kan være `2`, `3`, `4`, `5` eller `6`. Uten verdi får en gruppe nivå 2, og nivået øker med én for hver komponent gruppen ligger inni, opptil 6. |

## textResourceBindings

Du kan bruke disse nøklene i `textResourceBindings`:

- `title`: Tittelen på gruppen. Hvis du ikke setter en tittel, viser appen komponentene som om de ikke var i en gruppe. Har gruppen `groupingIndicator`, viser appen likevel komponentene samlet.
- `description`: En beskrivelse som appen viser under tittelen og over komponentene i gruppen. Krever at du har satt `title`.
- `help`: En hjelpetekst. Appen viser et spørsmålstegn ved siden av tittelen, og brukeren ser hjelpeteksten når de klikker på det. Krever at du har satt `title`.

## Vise komponentene samlet

Vil du at komponentene i gruppen skal se ut som en samlet gruppe, setter du `groupingIndicator` til `panel` eller `indented`.

### Panel (`panel`)

![Gruppe vist som panel: tittel, beskrivelse og tre felter på farget bakgrunn](./group-panel.png "Gruppe vist som panel")

### Innrykk (`indented`)

![Gruppe vist med innrykk: en loddrett strek til venstre for de tre feltene](./group-indent.png "Gruppe vist med innrykk")
