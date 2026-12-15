---
headless: true
hidden: true
tags: [needsReview]
---

1. Åpne **Språk** i Altinn Studio Designer.
2. Klikk **Ny tekst** for hver tekst du vil legge til, og gi teksten den nøkkelen du vil bruke.
   - Kvitteringen må bruke nøklene `signing.correspondence_receipt_title`, `signing.correspondence_receipt_summary` og `signing.correspondence_receipt_body`.
   - De andre tekstene kan du gi de nøklene du vil. Du kobler dem til `CommunicationConfig` i C#-koden, som beskrevet i punkt 6.

Innboksmeldingen må inneholde plassholderen `$instanceUrl$`. Uten den finner ikke mottakeren frem til skjemaet med signeringsoppgaven. Se fanen **Manuelt oppsett** for eksempler.
