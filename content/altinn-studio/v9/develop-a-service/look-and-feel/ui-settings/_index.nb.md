---
title: Innstillinger for sider og oppgaver
description: Felles innstillinger, overstyringer per oppgave og automatisk lagring.
weight: 50
toc: true
---

Bruk `App/ui/Settings.json` til innstillinger som skal gjelde på tvers av oppgaver. Egenskapene ligger direkte i objektet:

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "showLanguageSelector": true,
  "showProgress": true,
  "autoSaveBehavior": "onChangeFormData"
}
```

## Overstyr innstillinger for en oppgave

I `App/ui/<TaskId>/Settings.json` ligger sideinnstillingene under `pages`. `defaultDataType` ligger på toppnivå og viser til ID-en til datatypen i appens metadata:

{{< code-title >}}
App/ui/{taskId}/Settings.json
{{< /code-title >}}

```json
{
  "defaultDataType": "model",
  "pages": {
    "order": ["Side1", "Side2"],
    "showLanguageSelector": false,
    "autoSaveBehavior": "onChangePage"
  }
}
```

`order` angir sidenavnene fra `layouts` uten `.json`. Bruk enten `order` eller `groups` for å ordne sidene, ikke begge.

Har mappen sider eller `pdfLayoutName`, må `defaultDataType` være nøyaktig lik ID-en til en datatype i `App/config/applicationmetadata.json`, med de samme store og små bokstavene. Ellers starter ikke appen. Se [Sider]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider" >}}#slik-kontrollerer-appen-layoutene-når-den-starter) for hva appen kontrollerer når den starter.

En verdi du setter for oppgaven, overstyrer den felles innstillingen. Dette gjelder også `false`. Lister erstatter den felles listen, de legges ikke til den.

## Visning og navigasjon

Du kan vise [språkvelgeren](/nb/altinn-studio/v9/develop-a-service/look-and-feel/tekster/oversettelse/) med `showLanguageSelector`, fremdriften med `showProgress` og knappen for å utvide skjemaet med `showExpandWidthButton`. `expandedWidth` åpner skjemaet i utvidet bredde. Disse innstillingene er som standard `false`.

`hideCloseButton` skjuler lukkeknappen og er som standard `false`. `navigationTitle` kan være en tekstressursnøkkel eller et uttrykk. `taskNavigation` styrer hvilke oppgaver som vises i oppgavenavigasjonen.

Se også [validering](/nb/altinn-studio/v9/develop-a-service/data/validation/) for validering ved navigasjon og [PDF-generering](/nb/altinn-studio/v9/develop-a-service/process/pdf/) for PDF-oppsettet.

## Skjule etiketten for valgfrie felt

`hideOptionalIndicator` skjuler etiketten **Valgfritt** på felt som ikke er påkrevde, og er som standard `false`. Hvis en komponent har `labelSettings.optionalIndicator`, gjelder den foran denne innstillingen. Se [innstillinger for felt]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/felt-innstillinger" >}}).

## Markere påkrevde felt med stjerne

`requiredIndicatorStyle` styrer hvordan appen markerer påkrevde felt. Standardverdien `tag` gir etiketten **Må fylles ut**. Med `asterisk` får påkrevde felt `*` etter ledeteksten, og appen viser et banner som forklarer stjernen øverst på sider med påkrevde felt. Se [innstillinger for felt]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/felt-innstillinger#markere-påkrevde-felt-med-stjerne" >}}).

## Automatisk lagring

Standardverdien for `autoSaveBehavior` er `onChangeFormData`. Appen lagrer når skjemadataene endres. For tekstfelt er oppdateringen normalt forsinket mens brukeren skriver. `saveWhileTyping` styrer hvor lenge appen venter før skjemadataene oppdateres, som standard 400 ms. Se [feltinnstillinger](/nb/altinn-studio/v9/develop-a-service/look-and-feel/felt-innstillinger/).

Sett `autoSaveBehavior` til `onChangePage` for å lagre ved sideskifte i stedet. Da kjører serverens dataprosessering først når dataene lagres. Beregnede verdier fra serveren oppdateres dermed ikke for hver endring brukeren gjør på siden. Ta hensyn til dette hvis skjemaet bruker slike verdier i dynamikk eller validering.

Hvis brukeren oppdaterer siden før navigering eller innsending, kan endringer siden forrige lagring gå tapt.
