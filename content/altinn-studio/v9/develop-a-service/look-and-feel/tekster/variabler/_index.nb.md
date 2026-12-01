---
title: Bruke variabler i tekster
description: Slik henter du verdier fra datamodellen, innstillingene eller instansen inn i tekstene.
weight: 30
toc: true
tags: [Reviewed, translate]
---

Du kan sette inn variabler i tekster ved å følge oppsettet under. Appen setter inn variablene i samme rekkefølge som plassholderne i teksten. Den første variabelen erstatter `{0}`, den andre `{1}` og så videre.

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json
{
  "id": "good.text.id",
  "value": "Hello, {0}! Here is a second variable {1}.",
  "variables": [
    {
      "key": "<datamodelField>",
      "dataSource": "dataModel.<dataModelName>"
    },
    {
      "key": "<settings key>",
      "dataSource": "applicationSettings"
    },
    {
      "key": "<instance value key>",
      "dataSource": "instanceContext"
    },
    {
      "key": "<custom text parameter key>",
      "dataSource": "customTextParameters"
    }
  ]
}
```

## Datakilder

Du kan hente verdier fra fire ulike datakilder:

1. **Datamodell**  
   Ved å angi `dataModel.<dataModelNavn>` som datakilde kan du hente verdier fra felt i skjemaet som brukeren fyller ut. Du kan hente data fra felt enten de er synlige eller ikke. Endrer brukeren data i et felt som en variabel refererer til, oppdaterer appen teksten når brukeren slutter å skrive i feltet. Bruk `dataModel.default` for å hente fra standarddatamodellen til oppgaven.
2. **Innstillinger**  
   Ved å angi `applicationSettings` som datakilde kan du hente verdier fra en egen seksjon i `appsettings.{miljø}.json`-filene, kalt `FrontEndSettings`. Du kan legge til nye verdier uten å endre koden, og ha ulike verdier i hvert miljø. Skriv nøkkelen nøyaktig slik den står i `FrontEndSettings`. Legg merke til at `FrontEndSettings` og `applicationSettings` bruker stor forbokstav forskjellig.

   {{< code-title >}}
   App/appsettings.json
   {{< /code-title >}}

   ```json
   "FrontEndSettings": {
     "HomeBaseUrl": "https://www.testdirektoratet.no"
   },
   ```
3. **Instans**  
   Ved å angi `instanceContext` som datakilde kan du hente enkelte verdier fra den aktive instansen — du har ikke tilgang til hele instansobjektet. Så langt kan du hente disse egenskapene:
   1. `instanceOwnerPartyId` inneholder aktørens party-ID.
   2. `instanceId` inneholder ID-en til den aktive instansen.
   3. `appId` inneholder ID-en til appen som instansen hører til.
   4. `instanceOwnerPartyType` inneholder typen aktør: `org`, `person`, `selfIdentified` eller `unknown`.
   5. `instanceOwnerName` inneholder navnet på aktøren.
4. **Egendefinerte tekstparametere**  
   Ved å angi `customTextParameters` som datakilde kan du hente egendefinerte verdier, der du selv setter dem. I dag kan du sette `CustomTextParameters` i `ValidationIssue` og `InstantiationValidationResult`. Eksempel:
   ```cs
    new ValidationIssue()
    {
        CustomTextKey = "good.text.id",
        CustomTextParameters = new() 
          {
            ["<custom text parameter key>"] = someValue 
          },
        Field = "someField",
        Severity = ValidationIssueSeverity.Error,
    };
   ```

## Standardverdi

Finner ikke appen en variabel i datakilden, viser den i stedet stien til feltet i datakilden. Ønsker du å vise noe annet enn denne stien, kan du gi hver variabel en standardverdi med `defaultValue`.

Vil du at appen ikke skal vise noe for variabelen når den ikke finner feltet, setter du `defaultValue` til en tom streng.

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json
{
  "id": "good.text.id",
  "value":  "{0}",
  "variables": [
    {
      "key": "someField",
      "dataSource": "dataModel.default",
      "defaultValue": ""
    }
  ]
}
```

## Fullstendig eksempel

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json
{
  "id": "common.submitinfo",
  "value": "You are submitting for: {0} with organisation number: {1}. The organisations party id is {2}. [Link to our page]({3}).",
  "variables": [
    {
      "key": "skattepliktig.organisasjonsnavn",
      "dataSource": "dataModel.default"
    },
    {
      "key": "skattepliktig.organisasjonsnummer",
      "dataSource": "dataModel.default"
    },
    {
      "key": "instanceOwnerPartyId",
      "dataSource": "instanceContext"
    },
    {
      "key": "HomeBaseUrl",
      "dataSource": "applicationSettings"
    }
  ]
}
```

## Repeterende grupper

For at variabler i tekst skal fungere med data i repeterende grupper, må du endre oppsettet ovenfor litt for de aktuelle feltene, slik at du angir hvilken repeterende gruppe dataene ligger i.

Det gjør du ved å legge til `[{0}]` _etter_ den repeterende gruppen når du angir felt i datamodellen i `key`-parameteren. For eksempel:

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json {hl_lines=[6,10]}
{
  "id": "common.submitinfo",
  "value": "Du leverer nå skjema for: {0} med organisasjonsnummer: {1}.",
  "variables": [
    {
      "key": "skattepliktig[{0}].organisasjonsnavn",
      "dataSource": "dataModel.default"
    },
    {
      "key": "skattepliktig[{0}].organisasjonsnummer",
      "dataSource": "dataModel.default"
    }
  ]
}
```

Du kan fritt kombinere variabler fra felt i en repeterende gruppe med variabler fra felt utenfor den repeterende gruppen. Vi anbefaler at du ikke kombinerer variabler fra felt i _forskjellige_ repeterende grupper, med mindre du er helt sikker på at rekkefølgen på oppføringene i gruppene alltid blir helt lik.
