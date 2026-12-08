---
title: Link
description: '`Link` er en lenke til annet innhold. Komponenten kan vises som en klassisk lenke, eller som en knapp.'
componentName: "Lenke"
---

{{< component-screenshot src="Link.png" alt="Skjermbilde av Link: en lenke og to lenker som ser ut som knapper" >}}

## Stiler

Skjermbildet viser de tre stilene du kan velge med egenskapen `style`:

| Verdi for `style` | Stil i skjermbildet |
|---|---|
| `link` | Vanlig lenke |
| `primary` | Lenke som ser ut som en primærknapp |
| `secondary` | Lenke som ser ut som en sekundærknapp |

Egenskapene `size` og `textAlign` virker bare når stilen er `primary` eller `secondary`.

## Egenskaper

{{< component-props "Link" >}}
