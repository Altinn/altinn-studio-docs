---
title: Sortering
description: Slik sorterer du valgene i listen
weight: 300
tags: [Reviewed]
---

Systemet viser vanligvis svaralternativene i den rekkefølgen du har satt dem opp i. Du kan også sortere dem alfabetisk etter ledeteksten (`label`). Det gjør det lettere for brukeren å finne alternativet de leter etter, når rekkefølgen ikke betyr noe.

Dette er verdt å vite:

- Rekkefølgen kan endre seg hvis brukeren bytter språk i skjemaet.
- Systemet finner det [forhåndsvalgte alternativet](../preselection/) før det sorterer. Sorteringen påvirker derfor ikke hvilket alternativ som er forhåndsvalgt.

## Sette opp sorteringen

Egenskapen `sortOrder` er valgfri. Du kan sette den til en av disse verdiene:

- `asc` (stigende): Systemet sorterer tekstene fra A til Å.
- `desc` (synkende): Systemet sorterer tekstene fra Å til A.

Eksempel:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[10]}
{
  "id": "sort-example",
  "type": "RadioButtons",
  "options": [
    { "value": "1", "label": "Ku" },
    { "value": "2", "label": "Hest" },
    { "value": "3", "label": "Katt" },
    { "value": "4", "label": "Hund" }
  ],
  "sortOrder": "asc",
  "preselectedOptionIndex": 0
}
```

I eksempelet over sorterer systemet svaralternativene fra A til Å. «Ku» er forhåndsvalgt, selv om det kommer sist i listen brukeren ser.
