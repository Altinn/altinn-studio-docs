---
headless: true
hidden: true
---

Når du drar inn en signeringsoppgave i prosessdesigneren, lager Altinn Studio datatypene oppgaven trenger, uten øvre grense for antallet signaturer (`maxCount` 0). Bruker appen versjon 8.6.0 eller nyere, setter Studio også `minCount` til 1 på signaturdatatypen. Eldre versjoner kontrollerer oppgaven før de signerer, og avviser da signeringen når oppgaven krever en signatur. Har appen en eldre versjon, oppgraderer du den til 8.6.0 eller nyere før du setter `minCount` over 0. Resten av oppsettet må du gjøre manuelt. Se fanen **Manuelt oppsett** for veiledning.
