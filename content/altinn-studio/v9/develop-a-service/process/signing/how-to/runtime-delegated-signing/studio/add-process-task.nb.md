---
headless: true
hidden: true
tags: [needsReview]
---

1. Åpne **Prosess** i Altinn Studio Designer.
2. Dra **Lag brukerstyrt signeringsoppgave** inn i prosessen, og koble oppgaven til de andre stegene.
3. Velg oppgaven og fyll ut innstillingene:
   - **Datatyper som skal signeres**: Velg dataene brukerne skal signere.
   - **Bruk et eget grensesnitt for brukerstyrt signering**: Oppgi ID-en til implementasjonen av `ISigneeProvider`. Se punkt 4.
   - **Oppgi en ressurs for å sende ut meldinger**: Oppgi meldingsressursen. Du kan oppgi ulike ressurser for ulike miljøer. Mangler ressursen, stopper bygget med feilen ALTINNAPP1020.
   - **Kontroller at alle har signert**: Standardvalidatoren er slått på. Slå den av bare hvis appen har egne regler for når signeringen er fullført.

Når du legger til oppgaven, sørger Designer for å

- legge til handlingene `sign` og `reject`
- lage datatyper for signaturene, for statusen til de som skal signere, og for PDF-en av signeringssteget
- lage et layoutsett for oppgaven

Dette må du fortsatt gjøre selv, som beskrevet i fanen **Manuelt oppsett**:

- Sett `minCount` til `1` på datatypen for signaturene. Designer setter den til `0`, og da stopper bygget med feilen ALTINNAPP1031.
- Sett `actionRequiredToRead` og `actionRequiredToWrite` på datatypene for signaturene og statusen til de som skal signere, for eksempel til `signature-access`. Designer setter dem ikke, og da stopper bygget med feilen ALTINNAPP1032.
- Sett opp tilgangsstyringen for brukere, for appen og for tjenesteeieren.
