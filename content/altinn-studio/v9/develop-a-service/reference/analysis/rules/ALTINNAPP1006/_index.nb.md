---
title: "ALTINNAPP1006: standardflyten på gatewayen er ikke en av flytene den lister"
description: "default på en eksklusiv gateway peker på en sekvensflyt gatewayen ikke lister i outgoing"
weight: 106
---

Denne meldingen vises når `default` på en eksklusiv gateway i `config/process/process.bpmn` peker
på en sekvensflyt gatewayen ikke lister i `<bpmn:outgoing>`. Meldingen navngir gatewayen og verdien
i `default`.

Appen leter bare etter standardflyten blant sekvensflytene gatewayen lister, og ser bort fra
`default` når den ikke finner den der. Gatewayen feiler bare når de andre sekvensflytene ikke snevrer
valget inn til én. Regelen sjekker bare gatewayer en instans kan nå.

Kategori `Process`, alvorlighetsgrad **advarsel**.

Sett `default` til en av sekvensflytene i `<bpmn:outgoing>`, eller fjern `default`. Starter
standardflyten i gatewayen uten å stå i listen, melder bygget også
[ALTINNAPP1005]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1005" >}}).
Da legger du den til i `<bpmn:outgoing>`.

Sekvensflyten du gjør til standardflyt, kan ikke ha en betingelse, ellers melder bygget
[ALTINNAPP1023]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1023" >}}).
Alle sekvensflytene gatewayen lister, utenom standardflyten, trenger en betingelse, ellers starter
ikke appen. Unntakene er en gateway uten betingelser der koden din (`IProcessExclusiveGateway`)
velger sekvensflyten, og en gateway med bare én sekvensflyt og uten `default`. Får ikke appen
lastet koden din for gatewayer ved oppstart, hopper den over denne sjekken for gatewayer uten
betingelser.

Se [veiledningen for flytkontroll]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/flowcontrol" >}}).
