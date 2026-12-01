---
headless: true
hidden: true
tags: [needsReview]
---

Når du drar inn en signeringsoppgave for brukerstyrt signering i prosessdesigneren, setter Altinn Studio opp

- datatypene for signaturer og signeringsstatus, med `allowedContributors` satt til `["app:owned"]` og `actionRequiredToRead` og `actionRequiredToWrite` satt til `signature-access`
- `minCount` 1 på signaturdatatypen og `runDefaultValidator` på oppgaven, slik at oppgaven krever minst én signatur
- en regel i `policy.xml` som gir tjenesteeieren `signature-access`

Dette må du fortsatt gjøre selv:

- Velg hvilke data som skal signeres (`dataTypesToSign`).
- Oppgi hvilken signee provider oppgaven skal bruke (`signeeProviderId`).
- Gi appen rett til å delegere `read` og `sign` til dem som skal signere, i `policy.xml`. Se **Tilgangsstyring for appen** i fanen **Manuelt oppsett**.
- Øk `maxCount` på signaturdatatypen hvis flere skal signere.
- Sett opp Maskinporten i appen. Appen leser og skriver signaturene som tjenesteeier.

Se fanen **Manuelt oppsett** for hva innstillingene betyr.
