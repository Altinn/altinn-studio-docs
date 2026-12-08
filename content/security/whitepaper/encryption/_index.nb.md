---
title: Kryptering
description: 
toc: false
weight: 8
---

Digdir følger [“NSM Cryptographic Recommendations”](https://nsm.no/regelverk-og-hjelp/rad-og-anbefalinger/nsm-cryptographic-recommendations/).
Data krypteres ved stillstand og ved overføring.

[NSM sine «ofte stilte spørsmål om sky og tjenesteutsetting»](https://nsm.no/regelverk-og-hjelp/rad-og-anbefalinger/ofte-stilte-sporsmal-om-sky-og-tjenesteutsetting/sporsmal-om-sky-og-tjenesteutsetting/) 
drøfter problemstillingen ved å benytte kryptering for å beskytte seg mot skyleverandøren.
Digdir støtter seg til konklusjonen til NSM og har etter vurdering av kompleksitet, løsning og risiko
bestemt å ikke benytte sikkerhetsenklaver (SGX) eller eksterne HSM-løsninger under prosessering.
Tjenesteeiere må gjøre tilsvarende vurdering.

For kryptering ved stillstand benyttes Azure Storage Encryption og Azure Disk Encryption.
Krypteringsalgoritmen for disse mekanismene er AES-256.
Krypteringsnøklene som benyttes er hovedsakelig forvaltet av Microsoft/Azure grunnet kompleksitet og risiko ved å administrere krypteringsnøkler selv.

Trafikken krypteres med TLS 1.3, med hybrid postkvante-nøkkelutveksling for klienter som støtter det.
TLS 1.2 er fortsatt tilgjengelig som reserveløsning for klienter som ikke støtter TLS 1.3, men kan bli fjernet i fremtiden.

[Qualys SSL Labs](https://www.ssllabs.com/) er et verktøy som sjekker og graderer SSL/TLS oppsettet på nettsteder.
Figur 4 og 5 viser resultatet av Altinn Studio og et Altinn Apps-kluster. 

Kjente og produksjonsklare biblioteker blir brukt for kryptering i applikasjonene.
Altinn utvikler ikke egne kryptografiske algoritmer.

![Scan av altinn.studio](scan-studio.png "Figur 4 - Qualys SSL Labs Scan av Altinn Studio")

![Scan av tjenesteeier-kluster](scan-apps.png "Figur 5 - Qualys SSL Labs scan av et tjenesteeier-kluster")
