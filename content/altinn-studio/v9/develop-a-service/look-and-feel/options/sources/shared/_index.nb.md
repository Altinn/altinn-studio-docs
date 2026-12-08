---
title: Felles standard kodelister
linktitle: Felles
description: Delte standard kodelister som kan brukes i flere applikasjoner
toc: false
weight: 200
tags: [Reviewed]
aliases:
  - /nb/altinn-studio/guides/development/options/common-codelists
---

## Hva er felles standard kodelister?
Felles standard kodelister er lister som land, fylker, kommuner, kjønn og sivilstatus, som du kan bruke i applikasjonen din uten at du selv trenger å vedlikeholde disse kodelistene.

Kodelistene er laget som en egen [nuget-pakke](https://www.nuget.org/packages/Altinn.Codelists) som du kan importere til applikasjonen din. Dette er gjort for å holde kjernen i en Altinn 3-applikasjon så liten som mulig, og for å kunne publisere nye utgaver og ta i bruk nye kodelister uten å være avhengig av å måtte oppgradere applikasjonen.

## Tilgjengelige kodelister

Følgende kodelister er tilgjengelige fra ulike kilder:

### Statistisk sentralbyrå (SSB)
| Kodeliste-ID | Beskrivelse |
|--------------|-------------|
| fylker | Fylker i Norge |
| grunnbeløpfolketrygden | Grunnbeløp folketrygden |
| kjønn | Kjønn |
| kommuner | Kommuner i Norge (alle) |
| land | Land i verden |
| næringsgruppering | Næringsgruppering |
| sivilstand | Sivilstand |
| yrker | Yrker |

### Kartverket (KV)
| Kodeliste-ID | Beskrivelse |
|--------------|-------------|
| fylker-kv | Fylker i Norge |
| kommuner-kv | Kommuner i Norge med mulighet for filtrering på fylke |

### Posten
| Kodeliste-ID | Beskrivelse |
|--------------|-------------|
| poststed | Norske postnummer |

## Slik legger du til felles standard kodelister i applikasjonen
### 1. Legg til referanse til [Altinn.Codelists NuGet-pakken](https://www.nuget.org/packages/Altinn.Codelists)
   
{{% notice warning %}}
Apper på v9 må bruke versjon 9 av Altinn.Codelists, som bygger på versjon 9 av Altinn-pakkene (`Altinn.App.Core`). Apper på v8 skal bruke versjon 8. Oppgraderingen til v9 oppdaterer ikke Altinn.Codelists, så du må oppdatere pakken selv.
{{% /notice %}}

Åpne en terminal i App-mappen i app-repoet ditt (der App.csproj ligger), og kjør følgende kommando:

```shell
dotnet add package Altinn.Codelists --version 9.0.0-preview.2
```

Du må oppgi versjonen, fordi kommandoen ellers henter den nyeste stabile versjonen, som foreløpig er versjon 8. Se [Altinn.Codelists på NuGet](https://www.nuget.org/packages/Altinn.Codelists) for den nyeste versjonen av 9.

Som et alternativ kan du redigere applikasjonens App.csproj-fil direkte ved å legge til referansen nedenfor i `<ItemGroup>` der du har pakkereferanser:

{{< code-title >}}
App/App.csproj
{{< /code-title >}}

```xml
<PackageReference Include="Altinn.Codelists" Version="9.0.0-preview.2" />
```

### 2. Registrer kodelistene i appens DI-container

Legg til følgende i Program.cs-filen din:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddAltinnCodelists();
```
Ved å kalle denne metoden vil du registrere alle kodelistene på tvers av alle kilder. Du kan også registrere kodelistene én og én hvis du vil ha kontroll på hvilke kodelister som er tatt i bruk eller konfigurere og tilpasse oppsettet av kodelisten.

#### 2.1 Legg til individuelle kilder

I stedet for å registrere alle tilgjengelige kodelister, kan du velge å registrere bare spesifikke kilder:

**Kodelister fra SSB (Statistisk sentralbyrå):**

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddSSBClassifications();
```
Dette registrerer alle SSB-baserte kodelister: fylker, kjønn, kommuner, land, næringsgruppering, sivilstand, yrker og grunnbeløpfolketrygden.

**Kodelister fra Kartverket:**

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddKartverketAdministrativeUnits();
```
Dette registrerer Kartverkets administrative enhetskodelister: fylker-kv og kommuner-kv.

**Kodelister fra Posten:**

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddPosten();
```
Dette registrerer Postens postnummerkodeliste: poststed.

**Enkeltkodelister fra SSB:**

Du kan også legge til enkeltkodelister fra SSB med tilpasset konfigurasjon:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddSSBClassificationCodelistProvider("næring", Classification.IndustryGrouping, new Dictionary<string, string> { { "level", "1" } });
```

**RestCountries-klient:**

For avansert landsinformasjon utover den grunnleggende SSB landskodelisten:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddRestCountriesClient();
```
Dette registrerer `ICountryClient`-grensesnittet som gir detaljert informasjon om alle verdens land med filtreringsmuligheter.

### 3. Koble applikasjonen din til kodeverket du ønsker å bruke

Bruk en av kodeliste-ID-ene fra de tilgjengelige kodelistene ovenfor.

Du kan gjøre dette enten via [Altinn Studio](https://altinn.studio) og konfigurere *Kodeliste-ID* for komponenten din i brukergrensesnittet, eller du kan konfigurere komponenten ved å redigere egenskapen `optionsId` på komponenten i layout-filen.

## Tilpasset konfigurasjon
`services.AddAltinnCodelists();` legger til alle tilgjengelige kodelister med standardverdier. Noen ganger vil du tilpasse oppsettet av en kodeliste. Eksemplene under varierer litt med kilden, fordi kildene har ulike muligheter.

### Legg til en kodeliste med egendefinert kodeliste-ID
Hvis du ikke ønsker å bruke standard kodeliste-ID, eller bare ønsker å registrere kodelister som er relevante for appen din, kan du registrere hver kodeliste individuelt.

Eksempelet bruker en kodeliste fra SSB og overstyrer kodeliste-ID-en:

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddSSBClassificationCodelistProvider("næring", Classification.IndustryGrouping);
```

### Legg til en kodeliste med standardparametere
Noen av kodelistene godtar parametere som styrer hva systemet returnerer.

Eksempelet bruker en kodeliste fra SSB og angir et filter for å bare hente verdier fra første nivå (denne spesifikke kodelisten er hierarkisk).

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddSSBClassificationCodelistProvider("næring", Classification.IndustryGrouping, new Dictionary<string, string>() { { "level", "1" } });
```
Standardparametrene er en samling av navn/verdi-par som gjør det mulig å sende inn hvilken som helst parameter som implementasjonen av kodelistetilbyderen kan plukke opp.

### Legg til en kodeliste som har støtte for beskrivelses- og/eller hjelpetekstverdier
Mens en vanlig kodeliste bare er nøkkel/verdi-par, kan du utvide dette ved å legge til beskrivelses- og hjelpetekster som gir et mer beskrivende brukergrensesnitt.

Følgende eksempel gjør at notatfeltet fra SSB-klassifiseringen fyller ut beskrivelsesteksten.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddSSBClassificationCodelistProvider("næring", Classification.IndustryGrouping,
    new ClassificationOptions() { MapNotesToDescription = true },
    new Dictionary<string, string>() { { "level", "1" } });
```
Eksempelet slår på en forhåndsdefinert måte å legge til en beskrivelsestekst på. Hvis du vil tilpasse beskrivelsesteksten enda mer, kan du sende inn en funksjon. Eksempelet under sender inn en funksjon som systemet evaluerer når kodelisten fylles ut, og vil returnere en kombinasjon av klassifiseringskoden og notatfeltene, separert med kolon.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
services.AddSSBClassificationCodelistProvider(
    "næring",
    Classification.IndustryGrouping,
    new ClassificationOptions()
    {
        MapDescriptionFunc = (classificationCode) => $"{classificationCode.Code}: {classificationCode.Notes}"
    },
    new Dictionary<string, string>() { { "level", "1" } });
```

### Legg til en kodeliste fra SSB som ikke er tilgjengelig i `Classification`-enumen
For øyeblikket er bare et lite utvalg av de tilgjengelige kodelistene fra SSB inkludert i `Classification`-enumen. Enumen er egentlig bare en mer lesbar versjon av den underliggende ID-en som SSB bruker. Men i vårt tilfelle fungerer den også som en måte å fortelle hvilke kodelister vi har testet eksplisitt mot. Hvis du finner en kodeliste du vil bruke, kan du angi ID-en direkte i stedet for enumen.

{{< code-title >}}
App/Program.cs
{{< /code-title >}}

```csharp
   services.AddSSBClassificationCodelistProvider("næring", 6);
```

[Oversikt over tilgjengelige kodelister fra SSB](https://www.ssb.no/klass/) eller [JSON-varianten](https://data.ssb.no/api/klass/v1/classifications).
