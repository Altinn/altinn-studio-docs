---
headless: true
hidden: true
tags: [needsReview]
---

Når du drar inn en signeringsoppgave for brukerstyrt signering i prosessdesigneren, setter Altinn Studio opp

- datatypene for signaturer og signeringsstatus, med `allowedContributors` satt til `["app:owned"]`
- `minCount` 1 på signaturdatatypen og `runDefaultValidator` på oppgaven, slik at oppgaven krever minst én signatur
- `maxCount` 0 på signaturdatatypen, altså ingen øvre grense for antallet signaturer

Bruker appen versjon [[FIX BEFORE MERGE: første versjon av Altinn.App etter 9.0.0-preview.16, med rettelsen fra altinn-studio#22200]] eller nyere, setter Studio også `actionRequiredToRead` og `actionRequiredToWrite` til `signature-access` på datatypene, så sant `policy.xml` gir tjenesteeieren den handlingen for oppgaven. Gir ingen regel det fra før, legger Studio til en regel som gjør det.

Får ikke Studio lagret en slik regel, eller har appen en eldre versjon, legger Studio til datatypene uten handlingene. Da setter du opp handlingene og regelen selv, som vist i fanen **Manuelt oppsett**. Se også [ALTINNAPP1032]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1032" >}}).

Studio sjekker ikke om andre enn tjenesteeieren har handlingen i regler som finnes fra før. Sjekk selv at bare tjenesteeieren har den.

Dette må du fortsatt gjøre selv:

- Velg hvilke data som skal signeres (`dataTypesToSign`).
- Oppgi i `signeeProviderId` hvilken `ISigneeProvider` oppgaven skal bruke.
- Gi appen rett til å delegere `read` og `sign` til dem som skal signere, i `policy.xml`. Se **Tilgangsstyring for appen** i fanen **Manuelt oppsett**.

Se fanen **Manuelt oppsett** for hva innstillingene betyr.
