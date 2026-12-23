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

- en egenskap som er en tabell (array) eller en liste med tabeller, bortsett fra `byte[]`
  (`Array types are not supported, use List<T> instead`)
- en egenskap med en `init`-aksessor, eller en egenskap med `[JsonInclude]` og en `get`- eller
  `set`-aksessor som den genererte koden ikke kommer til, for eksempel `private set`
  (`Properties with an init or non-public accessor are not supported`). Uten `[JsonInclude]` er
  ikke egenskapen skjemadata, og generatoren hopper over den.
- typer som er nøstet mer enn 64 nivåer, for eksempel når en type inneholder seg selv
  (`Types nested more than 64 levels deep are not supported`)

Kategori `Metadata`, alvorlighetsgrad **advarsel**.

Advarselen vises på egenskapen. Hvis egenskapen ikke er i koden til appen, vises den på datamodellen i
`applicationmetadata.json`.

Endre egenskapen slik at generatoren kan lese den: Bruk `List<T>` i stedet for en tabell, og gi
egenskapen en offentlig `get`- og `set`-aksessor. Generatoren støtter `byte[]`, fordi appen lagrer
verdien som én base64-streng.

```csharp
// Gir ALTINNAPP0003: generatoren lager ingen skjemadataklasse for modellen
public string[]? Tags { get; set; }

// Generatoren støtter denne
public List<string>? Tags { get; set; }
```

Hvis du vil at appen skal lese modellen med refleksjon, kan du skru av advarselen for egenskapen:

```csharp
#pragma warning disable ALTINNAPP0003
public string[]? Tags { get; set; }
#pragma warning restore ALTINNAPP0003
```
