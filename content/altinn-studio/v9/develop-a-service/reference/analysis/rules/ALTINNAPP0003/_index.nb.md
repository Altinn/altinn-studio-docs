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

- en samling i en samling, for eksempel `string[][]`, `List<int[]>` eller `List<List<string>>`,
  eller en flerdimensjonal tabell (array), for eksempel `int[,]` (`Multi-dimensional arrays, and
  arrays or lists in an array or a list, are not supported`). Generatoren støtter en liste med
  `byte[]` og andre tabeller, for eksempel `string[]`.
- en egenskap med en `init`-aksessor, eller en egenskap med `[JsonInclude]` og en `get`- eller
  `set`-aksessor som den genererte koden ikke kommer til, for eksempel `private set`
  (`Properties with an init or non-public accessor are not supported`). Uten `[JsonInclude]` er
  ikke egenskapen skjemadata, og generatoren hopper over den.
- typer som er nøstet mer enn 64 nivåer, for eksempel når en type inneholder seg selv
  (`Types nested more than 64 levels deep are not supported`)

Kategori `Metadata`, alvorlighetsgrad **advarsel**.

Advarselen vises på egenskapen. Hvis egenskapen ikke er i koden til appen, vises den på datamodellen i
`applicationmetadata.json`.

Endre egenskapen slik at generatoren kan lese den: I stedet for en samling i en samling kan du bruke
en tabell eller en liste med objekter som hver har en tabell eller en liste. Gi egenskapen en offentlig `get`- og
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

Da endrer du formatet på dataene: Hver indre tabell blir et objekt som inneholder den, både i JSON
og i XML. Oppdater XSD-en og JSON-skjemaet, layoutene og alt annet som leser dataene, og konverter data
som allerede er lagret. Hvis det ikke er verdt det, kan du beholde modellen som den er.

Hvis du vil at appen skal lese modellen med refleksjon, kan du skru av advarselen for egenskapen:

```csharp
#pragma warning disable ALTINNAPP0003
public string[][]? Groups { get; set; }
#pragma warning restore ALTINNAPP0003
```
