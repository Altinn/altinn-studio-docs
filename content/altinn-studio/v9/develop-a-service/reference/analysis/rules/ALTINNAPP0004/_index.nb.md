---
title: "ALTINNAPP0004: generatoren for skjemadataklasser feilet for en datamodell"
description: "Generatoren for skjemadataklasser feilet for en datamodell, så appen leser og skriver modellen med refleksjon"
weight: 4
---

Denne diagnostikken melder fra når generatoren for skjemadataklasser (form data wrapper) stopper med
en exception for en datamodell som er oppgitt i `applicationmetadata.json`. Når du bygger appen,
lager app-bibliotekene en slik klasse for hver datamodell. Klassen leser og skriver feltene i
modellen uten refleksjon. For denne modellen lager generatoren ingen klasse, så appen leser og
skriver dataene med refleksjon i stedet. Det virker, men det går tregere. Generatoren lager
fortsatt klassene for de andre datamodellene.

Kategori `Metadata`, alvorlighetsgrad **advarsel**.

Advarselen vises på datamodellen i `applicationmetadata.json`. Meldingen oppgir modellen og hvilken
exception generatoren fikk, for eksempel `InvalidOperationException: ...`.

Dette er en bug i app-bibliotekene, ikke i appen din. Meld fra til brukerstøtte for Altinn Studio,
eller lag en sak i [altinn-studio](https://github.com/Altinn/altinn-studio/issues). Ta med meldingen
og klassen til datamodellen. Appen virker som før til buggen er rettet. Hvis du bygger med
`TreatWarningsAsErrors`, kan du skru av advarselen i prosjektfilen:

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ALTINNAPP0004</NoWarn>
</PropertyGroup>
```
