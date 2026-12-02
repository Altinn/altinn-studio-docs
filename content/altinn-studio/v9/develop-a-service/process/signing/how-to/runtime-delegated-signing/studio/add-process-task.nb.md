---
headless: true
hidden: true
tags: [needsReview]
---

Når du drar inn en signeringsoppgave for brukerstyrt signering i prosessdesigneren, setter Altinn Studio opp

- datatypene for signaturer og signeringsstatus, med `allowedContributors` satt til `["app:owned"]`
- `minCount` 1 på signaturdatatypen og `runDefaultValidator` på oppgaven, slik at oppgaven krever minst én signatur
- `maxCount` 0 på signaturdatatypen, altså ingen øvre grense for antallet signaturer

Bruker appen versjon [[FIX BEFORE MERGE: første versjon av Altinn.App etter 9.0.0-preview.16, med rettelsen fra altinn-studio#22200]] eller nyere, lager Altinn Studio i tillegg en regel i `policy.xml` som gir tjenesteeieren `signature-access`. Når regelen er lagret, setter Studio også `actionRequiredToRead` og `actionRequiredToWrite` til `signature-access` på datatypene. Ellers må du gjøre begge deler selv, som vist i fanen **Manuelt oppsett**.

Dette må du fortsatt gjøre selv:

- Velg hvilke data som skal signeres (`dataTypesToSign`).
- Oppgi i `signeeProviderId` hvilken `ISigneeProvider` oppgaven skal bruke.
- Gi appen rett til å delegere `read` og `sign` til dem som skal signere, i `policy.xml`. Se **Tilgangsstyring for appen** i fanen **Manuelt oppsett**.

Se fanen **Manuelt oppsett** for hva innstillingene betyr.
