---
title: Forhåndsvalg
description: Slik gjør du et av alternativene forhåndsvalgt
weight: 250
tags: [Reviewed]
---

Noen ganger vil du at et av svaralternativene skal være valgt på forhånd. Det kan du gjøre på tre måter:

- Du kan [forhåndsutfylle feltet]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill" >}}) i datamodellen med verdien du vil ha. Verdien må være et gyldig svaralternativ for alle komponentene som er koblet til feltet. Ellers [fjerner systemet verdien automatisk](../automatic-cleanup/).
- Du kan bruke [dataprosessering]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}) til å sette verdien i feltet mens brukeren fyller ut skjemaet. Husk at brukeren noen ganger må kunne la være å velge et alternativ. Hvis koden din fyller inn verdien hver gang feltet er tomt, kan ikke brukeren fjerne det forhåndsvalgte alternativet.
- Du kan bruke egenskapen `preselectedOptionIndex`, som er beskrevet under. Da velger komponenten selv alternativet på en bestemt plass i listen.

### Egenskapen `preselectedOptionIndex`

{{% notice info %}}
Du kan bruke egenskapen i `Checkboxes`, `Dropdown`, `MultipleSelect` og `RadioButtons`. Du kan ikke bruke den i `Likert` eller `Option`, eller til å merke vedlegg i `FileUpload`. Bare ett alternativ kan være forhåndsvalgt om gangen, og du kan ikke velge alternativet ut fra verdien (`value`).
{{% /notice %}}

Verdien er et heltall som angir plassen (indeksen) til alternativet i listen. Det første alternativet har indeks 0, det andre har indeks 1 og så videre.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "my-component-id",
  "type": "Checkboxes",
  ...
  "options": [
    { "value": "red", "label": "Rød" },
    { "value": "blue", "label": "Blå" },
    { "value": "green", "label": "Grønn" }
  ],
  "preselectedOptionIndex": 1
}
```

I eksempelet over er «Blå» valgt når brukeren ser komponenten. Brukeren kan velge et annet alternativ. Siden brukeren kan velge flere alternativer i `Checkboxes`, kan brukeren også fjerne valget ved å klikke på «Blå» igjen.

Slik virker forhåndsvalget:

- Hvis datamodellen allerede har en verdi for feltet, setter ikke systemet forhåndsvalget.
- Hvis systemet har satt forhåndsvalget én gang og brukeren har fjernet det, setter systemet det ikke igjen så lenge appen er åpen i nettleseren. Hvis brukeren laster siden på nytt, kan systemet sette forhåndsvalget igjen.
- Systemet setter forhåndsvalget så snart siden har lastet og komponentene er klare, også når komponenten ikke er synlig på skjermen.
- Systemet setter ikke forhåndsvalget for komponenter du har skjult med [dynamikk]({{< relref "../../../dynamics" >}}). Hvis komponenten blir synlig igjen senere, kan systemet sette forhåndsvalget.
- Systemet bestemmer det forhåndsvalgte alternativet etter [filtrering](../filtering/), men før [sortering](../sorting/).

{{% notice warning %}}
Forhåndsvalg med denne egenskapen kan føre til situasjoner som brukeren opplever som feil:

- Hvis brukeren fjerner forhåndsvalget og senere åpner skjemaet på nytt, setter systemet forhåndsvalget igjen. Det skjer selv om komponenten står på en side som brukeren var innom lenge før og ikke kommer tilbake til.
- Egenskapen virker bare når skjemaet er åpent i nettleseren. Når noen sender inn skjemaet via API-et, har den ingen effekt.
- Hvis systemet ikke kan skrive til datamodellen, for eksempel når det lager PDF-en, kan forhåndsvalget føre til feilmeldinger og at innsendingen mislykkes. Det gjelder når datamodellen ikke allerede har en verdi i feltet.

Bruk derfor egenskapen med forsiktighet, og vurder om en av de andre måtene over passer bedre.
{{% /notice %}}
