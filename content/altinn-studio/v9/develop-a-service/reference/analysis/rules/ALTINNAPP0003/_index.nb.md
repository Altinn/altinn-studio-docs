---
title: "ALTINNAPP0003: den genererte skjemadataklassen støtter ikke egenskapen"
description: "En datamodell har en egenskap som generatoren ikke kan håndtere, så stier inn i den gir en exception"
weight: 3
---

Denne diagnostikken melder fra når en datamodell som er oppgitt i `applicationmetadata.json`, har en
egenskap som generatoren for skjemadataklasser (form data wrapper) ikke kan håndtere. Når du bygger
appen, lager app-bibliotekene en slik klasse for hver datamodell. Klassen leser og skriver feltene i
modellen uten refleksjon. Modellen får fortsatt klassen sin, men ikke for denne egenskapen:

- Hvis appen leser, setter eller fjerner data på en sti inn i egenskapen, får du
  `NotSupportedException`, for eksempel når en layout, et uttrykk eller en validering bruker den.
- Kopier av dataene beholder verdien i egenskapen. Unntaket er en flerdimensjonal tabell, for
  eksempel `int[,]`: Kopien lages via JSON, som ikke kan lagre den, så kopieringen gir
  `NotSupportedException` når egenskapen har en verdi. Appen kopierer dataene ved de fleste
  forespørsler.

Kategori `Metadata`, alvorlighetsgrad **advarsel**.

Meldingen oppgir egenskapen og hvorfor generatoren ikke kan håndtere den:

- en samling i en samling, for eksempel `string[][]`, `List<int[]>` eller `List<List<string>>`,
  eller en flerdimensjonal tabell (array), for eksempel `int[,]` (`Multi-dimensional arrays, and
  arrays or lists in an array or a list, are not supported`). Generatoren støtter en liste med
  `byte[]` og andre tabeller, for eksempel `string[]`.
- en egenskap med en `init`-aksessor (`Properties with an init accessor are not supported`)
- en egenskap med `[JsonInclude]` og en `get`- eller `set`-aksessor som den genererte koden ikke
  kommer til, for eksempel `private set` (`Properties with a non-public accessor are not
  supported`). Uten `[JsonInclude]` er ikke egenskapen skjemadata, og generatoren hopper over den.
- en type som inneholder seg selv, eller typer som er nøstet mer enn 64 nivåer (`Types that contain
  themselves are not supported`, `Types nested more than 64 levels deep are not supported`)

Advarselen vises på egenskapen. Hvis egenskapen ikke er i koden til appen, vises den på datamodellen i
`applicationmetadata.json`.

Endre egenskapen slik at generatoren kan håndtere den: Gi den en offentlig `get`- og `set`-aksessor.
I stedet for en samling i en samling kan du bruke en tabell eller en liste med objekter som hver har
en tabell eller en liste.

```csharp
// Gir ALTINNAPP0003: stier inn i Groups gir NotSupportedException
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
som allerede er lagret. Hvis det ikke er verdt det, og ingenting i appen leser eller skriver egenskapen
via en sti, kan du beholde modellen som den er og skru av advarselen for egenskapen. Den genererte koden blir den
samme selv om du skrur av advarselen, så en flerdimensjonal tabell med en verdi gjør fortsatt at
kopieringen feiler, og må endres:

```csharp
#pragma warning disable ALTINNAPP0003
public string[][]? Groups { get; set; }
#pragma warning restore ALTINNAPP0003
```
