---
title: Automatisk opprydding
description: Slik fjerner systemet ukjente svaralternativer automatisk fra datamodellen
weight: 100
tags: [Reviewed]
---

Svaralternativene til en komponent kan endre seg mens brukeren fyller ut skjemaet. Det gjelder [dynamiske svaralternativer](../../sources/dynamic/), [svaralternativer fra datamodellen](../../sources/from-data-model/) når datamodellen endrer seg, og [statiske svaralternativer](../../sources/static/) der du har [filtrert](../filtering/) bort noen av verdiene.

Når svaralternativene endrer seg, kan datamodellen inneholde verdier som ikke lenger er gyldige. Det kan skje hvis brukeren eller forhåndsutfyllingen har valgt et alternativ som ikke lenger finnes. Da fjerner systemet de ukjente verdiene automatisk, slik at datamodellen ikke inneholder ugyldige verdier.

## Slik fungerer det

Når brukeren åpner skjemaet, henter systemet svaralternativene for alle komponentene og sammenligner dem med verdiene i datamodellen. Det gjelder også komponenter på sider som brukeren ikke ser akkurat nå. Systemet fjerner verdier som ikke finnes blant svaralternativene. Komponenter du har skjult med egenskapen `hidden`, sjekker systemet ikke. Les mer om det under [Når det _ikke_ skjer](#når-det-ikke-skjer).

Dette betyr det for deg:

- Hvis flere komponenter er koblet til det samme feltet i datamodellen, bør de ha de samme svaralternativene. Ellers fjerner systemet alle verdier som ikke er gyldige for hver av komponentene.
- Hvis komponenten ikke er påkrevd (`required`), kan brukeren sende inn skjemaet selv om systemet har fjernet verdien. Vil du sikre at brukeren velger et gyldig alternativ, gjør du komponenten påkrevd.

## Når det _ikke_ skjer

- Systemet rydder bare opp når brukeren har skjemaet åpent i nettleseren.
- Systemet rydder ikke opp i komponenter du har skjult med egenskapen `hidden`. Derfor kan flere komponenter være koblet til det samme feltet, der noen er skjult og noen er synlige. Da sjekker systemet bare svaralternativene til de synlige komponentene. Det gjelder også komponenter på en skjult side eller inne i en annen skjult komponent. «Skjult» betyr her at du har brukt [dynamiske uttrykk]({{< relref "../../../dynamics" >}}) for å skjule komponenten, ikke at komponenten er utenfor skjermen akkurat nå.
- Systemet rydder ikke opp i merkene på vedlegg i komponenten `FileUpload`.
- Systemet fjerner ikke ukjente verdier for komponenter konfigurert med `renderAsSummary` satt til `true`.
