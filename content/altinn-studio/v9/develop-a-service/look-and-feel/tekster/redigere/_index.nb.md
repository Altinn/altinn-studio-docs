---
title: Legge til og endre tekster
description: Slik legger du til og endrer tekster i Altinn Studio Designer eller direkte i repoet.
weight: 10
toc: true
tags: [Reviewed, translate]
---

Du har to alternativer når du skal endre tekster i en app: i Altinn Studio Designer eller direkte i repoet.

## I Altinn Studio Designer

### Teksteditor

I toppmenyen i Altinn Studio Designer velger du **Språk** for å redigere tekster. Der får du en oversikt over tekstene som allerede er tilgjengelige for appen.

På denne siden kan du redigere eksisterende tekster og legge til nye tekstressurser. Du legger til en ny tekst ved å klikke på **Ny tekst**. Altinn Studio lager en unik tekstnøkkel automatisk. Du kan endre den ved å klikke på blyantikonet ved siden av nøkkelen. Altinn Studio lagrer endringene underveis.

I panelet til høyre, under **Aktive språk**, velger du hvilke språk tabellen skal vise. Det gjør det enklere å oversette. Under **Legg til språk** kan du legge til nye språk du vil oversette appen til.

![Siden Språk i Altinn Studio Designer](./edit-texts-in-designer.png "Redigere tekster i Altinn Studio Designer")

### Direkte i komponentredigeringen

Når du konfigurerer en komponent på siden **Utforming**, kan du legge til, redigere og oversette tekster for komponenten direkte i panelet til høyre, under **Tekst**.

Legg til en tekst ved å klikke på teksten du vil legge til, for eksempel **Beskrivelse** eller **Hjelpetekst**.
![Legge til tekst på siden Utforming](./component-text-add.png "Legg til en tekst på siden Utforming")

Rediger en tekst ved å klikke på den, for eksempel **Ledetekst**. Skriv teksten i fanen **Skriv tekst**, og klikk på **Lagre**.
![Redigere tekst på siden Utforming](./component-text-change.png "Rediger en tekst på siden Utforming")

Bruk en tekst som finnes fra før ved å klikke på fanen **Søk**. Søk etter teksten eller ID-en, velg teksten og klikk på **Lagre**.
![Bruke eksisterende tekst for en komponent](./component-text-search.png "Bruk eksisterende tekst for komponent")

## I repoet

Skal du endre mange tekster samtidig, anbefaler vi at du redigerer dem direkte i repoet — enten i Gitea eller i en lokal kopi i den kodeeditoren du selv velger.

Du finner tekstene i `App/config/texts`.

![Tekstfilen i Gitea](./edit-texts-in-repos.png "Endre tekster i Gitea")
