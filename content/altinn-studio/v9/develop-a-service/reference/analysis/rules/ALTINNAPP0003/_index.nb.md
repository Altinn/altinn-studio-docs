---
title: "ALTINNAPP0003: den genererte skjemadataklassen støtter ikke datamodellen"
description: "En datamodell har en egenskap som generatoren ikke kan lese, så appen leser og skriver den med refleksjon"
weight: 3
---

Denne diagnostikken melder fra når en datamodell som er oppgitt i `applicationmetadata.json`, har en
egenskap som generatoren for skjemadataklasser (form data wrapper) ikke kan lese. Når du bygger
appen, lager app-bibliotekene en slik klasse for hver datamodell. Klassen leser og skriver feltene i
modellen uten refleksjon. For denne modellen lager generatoren ingen klasse, så appen leser og
skriver dataene med refleksjon i stedet. Det virker, men det går tregere. Generatoren lager
fortsatt klassene for de andre datamodellene.

Meldingen oppgir modellen og egenskapen. Diagnostikken melder fra om disse tilfellene:

- en tabell (array) med tabeller, for eksempel `string[][]`, en flerdimensjonal tabell, for eksempel
  `int[,]`, eller en liste med tabeller, bortsett fra `byte[]`, for eksempel `List<int[]>`
  (`Multi-dimensional arrays, and arrays in an array or a list, are not supported`). Andre tabeller,
  for eksempel `string[]`, og `byte[]` støtter generatoren.
- en egenskap med en `init`-aksessor, eller en egenskap med `[JsonInclude]` og en `get`- eller
  `set`-aksessor som den genererte koden ikke kommer til, for eksempel `private set`
  (`Properties with an init or non-public accessor are not supported`). Uten `[JsonInclude]` er
  ikke egenskapen skjemadata, og generatoren hopper over den.
- typer som er nøstet mer enn 64 nivåer, for eksempel når en type inneholder seg selv
  (`Types nested more than 64 levels deep are not supported`)

Kategori `Metadata`, alvorlighetsgrad **advarsel**.

Advarselen vises på egenskapen. Hvis egenskapen ikke er i koden til appen, vises den på datamodellen i
`applicationmetadata.json`.

Endre egenskapen slik at generatoren kan lese den: I stedet for en tabell med tabeller kan du bruke
en tabell eller en liste med objekter som hver har en tabell. Gi egenskapen en offentlig `get`- og
`set`-aksessor.

```csharp
// Gir ALTINNAPP0003: generatoren lager ingen skjemadataklasse for modellen
public string[][]? Groups { get; set; }

// Generatoren støtter denne
public TagGroup[]? Groups { get; set; }

public class TagGroup
{
    public string[]? Tags { get; set; }
}
```

Hvis du vil at appen skal lese modellen med refleksjon, kan du skru av advarselen for egenskapen:

```csharp
#pragma warning disable ALTINNAPP0003
public string[][]? Groups { get; set; }
#pragma warning restore ALTINNAPP0003
```
