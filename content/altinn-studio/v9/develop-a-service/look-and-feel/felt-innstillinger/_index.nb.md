---
title: Innstillinger for felt
description: Slik velger du hvordan appen markerer påkrevde og valgfrie felt, setter en tegngrense og tilpasser automatisk lagring
tags: [Reviewed]
---

Innstillingene på komponentene kan du sette i Altinn Studio Designer, under **Innhold** i innstillingene for komponenten, eller direkte i layoutfilen. Eksemplene under viser layoutfilen. Hvordan appen markerer påkrevde felt, velger du i `Settings.json`.

## Slik markerer appen påkrevde og valgfrie felt

Appen merker alle felt som enten påkrevde eller valgfrie, slik at det er tydelig for brukerne hva de må fylle ut og hva de kan hoppe over:

- Påkrevde felt får etiketten **Må fylles ut**.
- Felt som ikke er påkrevde, får etiketten **Valgfritt**.
- Skrivebeskyttede felt får verken etiketten **Må fylles ut** eller **Valgfritt**.

![Fødselsnummer med etiketten Må fylles ut](./required.png "Påkrevd felt")

![Fødselsnummer med etiketten Valgfritt](./optional-default.png "Valgfritt felt")

Vi anbefaler at du beholder denne markeringen. Når hvert felt sier om det må fylles ut eller er valgfritt, er det ingen tvil for brukerne om hva de må svare på.

## Skjule etiketten for valgfrie felt

Vil du skjule etiketten **Valgfritt** på et felt, setter du `optionalIndicator` til `false` i `labelSettings` på komponenten i layoutfilen:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "input-felt1",
  "type": "Input",
  "labelSettings": {
    "optionalIndicator": false
  }
}
```

![Fødselsnummer uten etikett](./optional-hidden.png "Valgfritt felt der etiketten er skjult")

Vil du skjule etiketten i hele appen eller i en hel oppgave, setter du `hideOptionalIndicator` til `true` i `Settings.json`. Eksempelet under gjelder for hele appen:

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "hideOptionalIndicator": true
}
```

Skal innstillingen bare gjelde én oppgave eller ett underskjema, legger du den under `pages` i `Settings.json` i mappen til oppgaven eller underskjemaet. [Slik overstyrer du innstillinger for en oppgave]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings#overstyr-innstillinger-for-en-oppgave" >}}). Innstillingen på komponenten gjelder foran `hideOptionalIndicator`.

## Markere påkrevde felt med stjerne

Du kan ikke skjule at et felt er påkrevd, men du kan bytte ut etiketten med en stjerne. Som standard får påkrevde felt etiketten **Må fylles ut**. Det tilsvarer `requiredIndicatorStyle` med verdien `tag`. Vil du heller markere dem med `*` etter ledeteksten, setter du `requiredIndicatorStyle` til `asterisk` i `Settings.json`. Da viser appen også et banner øverst på hver side som har påkrevde felt: «Felter som må fylles ut, er markert med *».

Du kan velge markeringen for hele appen eller for en oppgave, men ikke for enkeltfelt. Eksempelet under gjelder for hele appen:

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "requiredIndicatorStyle": "asterisk"
}
```

Skal innstillingen bare gjelde én oppgave eller ett underskjema, legger du den under `pages` i `Settings.json` i mappen til oppgaven eller underskjemaet. [Slik overstyrer du innstillinger for en oppgave]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings#overstyr-innstillinger-for-en-oppgave" >}}).

Vil du bruke en annen tekst i banneret, legger du inn tekstnøkkelen `form_filler.required_description` med en egen tekst i tekstfilene til appen.

## Aktivere tegngrense

Du kan sette en tegngrense for et tekstfelt ved å legge til `maxLength`-egenskapen på en komponent i layoutfilen. Da viser appen en teller med antall gjenværende tegn. Her er et eksempel på en `Input`-komponent med en tegngrense på 10 tegn:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "input-felt1",
  "type": "Input",
  "maxLength": 10
}
```

![Kallenavn med teksten Kari og telleren Du har 6 tegn igjen](./maxlength.png "Felt med tegngrense på 10 tegn")

_Merk_: `maxLength` i layoutfilen viser bare hvor mange tegn som gjenstår. Den kontrollerer ikke antallet tegn, så brukeren kan fortsatt sende inn skjemaet selv om teksten er lengre enn grensen.
Skal du kontrollere selve antallet tegn, må du også legge til `maxLength`-egenskapen i datamodellen til skjemaet. Se [validering]({{< relref "/altinn-studio/v9/develop-a-service/data/validation" >}}) for mer informasjon.

## Tilpasse automatisk lagring

`Input`, `TextArea` og `Address` lagrer automatisk mens brukeren skriver, som standard 400 millisekunder etter at brukeren sist skrev noe. Hvis appen er [satt opp til å lagre først ved sideskifte]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/ui-settings#automatisk-lagring" >}}), venter den til da.

Du endrer hvor lenge appen venter, med `saveWhileTyping`. I eksempelet under lagres skjemadataene to sekunder etter at brukeren slutter å skrive i feltet.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[4]}
{
  "id": "input-felt1",
  "type": "Input",
  "saveWhileTyping": 2000
}
```

`saveWhileTyping` kan ikke slå av automatisk lagring. En høy verdi er heller ikke en pålitelig måte å unngå lagring på, fordi andre felt og navigasjon kan føre til at appen lagrer dataene.
