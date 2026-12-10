---
title: Tekster
description: De ulike tekstegenskapene du kan bruke for svaralternativer
weight: 150
tags: [Reviewed]
---

## Ledetekst

Den vanligste tekstegenskapen for svaralternativer er `label` (ledetekst). Dette er teksten systemet viser for brukeren i brukergrensesnittet (i motsetning til `value`, som er [verdien som lagres i datamodellen](../data-binding/)). Både `label` og `value` er påkrevde egenskaper for et svaralternativ.

{{< code-title >}}
App/options/{optionsId}.json eller App/ui/{taskId}/layouts/{page}.json (options)
{{< /code-title >}}

```json
[
  { "value": "norway", "label": "Norge" },
  { "value": "denmark", "label": "text.key.for.denmark" }
]
```

Ledetekster, som alle tekster, kan være enten ren tekst eller en nøkkel som peker til en tekstressurs. Hvis `label` er en nøkkel som peker til en tekstressurs, kan teksten endres i henhold til brukerens valgte språk.

Du kan [også lagre den endelige teksten systemet viser for brukeren i datamodellen](../data-binding/#slik-lagrer-du-ledetekst-og-visningsverdi) hvis det er nødvendig.

## Beskrivelse og hjelpetekst

Hvis du trenger å gi mer informasjon om et alternativ, kan du bruke egenskapene `description` og `helpText`. `RadioButtons` og `Checkboxes` viser både `description` og `helpText`. `Dropdown` og `MultipleSelect` viser bare `description`.

Du angir beskrivelser og hjelpetekster på samme måte som en ledetekst (`label`), både i [statiske](../../sources/static/) og [dynamiske](../../sources/dynamic/) kodelister og i [kodelister fra datamodellen](../../sources/from-data-model/).

Klikk på overskriftene nedenfor for å utvide eksemplene.

{{% expandlarge id="static" header="Statisk JSON-fil eller komponentkonfigurasjon" %}}

{{< code-title >}}
App/options/{optionsId}.json eller App/ui/{taskId}/layouts/{page}.json (options)
{{< /code-title >}}

```json
[
  {
    "value": "norway",
    "label": "Norge",
    "description": "Dette er en beskrivelse",
    "helpText": "Dette er en hjelpetekst"
  },
  {
    "value": "denmark",
    "label": "Danmark"
  }
]
```
{{% /expandlarge %}}

{{% expandlarge id="dynamic" header="Dynamiske svaralternativer via C#-kode" %}}
```cs
var options = new AppOptions
{
  Options = new List<AppOption>
  {
    new AppOption
    {
      Label = "Ole",
      Value = "1",
      Description = "This is a description",
      HelpText  = "This is a help text"
    },
    new AppOption
    {
      Label = "Dole",
      Value = "2"
    }
  }
};
```
{{% /expandlarge %}}

{{% expandlarge id="from-data-model" header="Svaralternativer basert på repeterende strukturer i datamodellen" %}}
Egenskapene `label`, `description` og `helpText` kan også være [dynamiske uttrykk]({{< relref "../../../dynamics" >}}) i denne modusen.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "checkboxes-component-id",
  "type": "Checkboxes",
  ...
  "source": {
    "group": "some.group",
    "label": "checkboxes.label",
    "description": "checkboxes.description",
    "helpText": [
      "if", ["equals", ["dataModel", "some.group.someField"], "someValue"],
        "checkboxes.helpText1",
      "else",
        "checkboxes.helpText2"
    ],
    "value": "some.group[{0}].someField"
  }
}
```
{{% /expandlarge %}}
