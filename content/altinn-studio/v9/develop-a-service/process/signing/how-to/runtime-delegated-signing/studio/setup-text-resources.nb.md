---
headless: true
hidden: true
tags: [needsReview]
---

1. Åpne **Språk** i Altinn Studio Designer.
2. Klikk på **Ny tekst** for hver tekst du vil legge til, og gi teksten den nøkkelen du vil bruke.
   - Kvitteringen må bruke nøklene `signing.correspondence_receipt_title`, `signing.correspondence_receipt_summary` og `signing.correspondence_receipt_body`.
   - De andre tekstene kan du gi de nøklene du vil. Du kobler dem til `CommunicationConfig` i C#-koden, som beskrevet i punkt 6.

Hvis du lager en egen tekst for innboksmeldingen, må den inneholde plassholderen `$instanceUrl$`. Appen bytter ut plassholderen med en lenke til skjemaet. Uten plassholderen får meldingen ingen lenke. Se fanen **Manuelt oppsett** for eksempler.
