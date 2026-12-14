---
title: Validering
description: Slik kontrollerer appen at dataene brukeren fyller inn, er gyldige
toc: true
tags: [Reviewed]
---

Med validering kontrollerer appen at dataene brukeren fyller inn, er gyldige. Brukeren ser en melding ved feltet som er feil, og får ikke sende inn før feilene er rettet.

Appen validerer både i nettleseren og på serveren. I nettleseren får brukerne raske tilbakemeldinger mens de fyller ut. På serveren kjører appen alle aktiverte valideringer før brukeren får gå videre i prosessen. Det gjelder også når et sluttbrukersystem sender data rett til API-et til appen, uten å gå gjennom nettleseren.

## Velge fremgangsmåte

Bruk den enkleste fremgangsmåten som løser oppgaven. Regler du kan sette opp uten kode, er enklere å vedlikeholde, og appen kan vise feilen i nettleseren med en gang.

| Hva vil du sjekke? | Fremgangsmåte | Trenger du C#? |
| --- | --- | --- |
| At brukeren har fylt ut et felt | [Påkrevde felt]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/required" >}}) | Nei |
| Lengde, format, tallgrenser og liknende for ett felt | [Begrensninger i datamodellen]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/data-model" >}}) | Nei |
| Regler du kan skrive med verdier fra datamodellen | [Validering med uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/expression-validation" >}}) | Nei |
| Filtype, filstørrelse og antall vedlegg | Innstillinger på datatypen i `applicationmetadata.json` | Nei |
| Innholdet i en fil før appen lagrer den | [Utvidet filvalidering]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/files" >}}) | Ja |
| Alt annet, for eksempel oppslag i andre systemer eller regler på tvers av datamodeller | [En egen validator i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}) | Ja |

## Dette bør du avklare med utviklerne

Valideringsreglene bestemmer hva brukeren får lov til å sende inn. Som tjenesteeier bør du vite hvilke regler appen har, og hvorfor. Spør gjerne utviklerne om dette:

- Hvilke regler stopper innsendingen, og hvilke er bare advarsler eller informasjon?
- Finnes feilmeldingene på alle språkene tjenesten støtter?
- Ser brukerne feilen ved feltet de må rette, eller bare i oppsummeringen når de prøver å sende inn?
- Forklarer feilmeldingene hva som er feil, og hvordan brukeren retter det?
- Henter appen opplysninger fra andre systemer for å validere? Hva skjer hvis systemet ikke svarer – kan brukeren da bli stående uten å få sendt inn?
- Har dere testet reglene med repeterende grupper og innsending gjennom API-et? Kan et felt som er skjult for brukeren, stoppe innsendingen?

## Når brukeren ser valideringsmeldingene

Brukeren ser valideringsmeldingene ved feltet meldingen gjelder, og i en feiloppsummering nederst på siden.

### Mens brukeren fyller ut

Appen viser de fleste meldingene ved feltet med en gang, både når brukeren åpner skjemaet og like etter at brukeren har endret noe. Det gjelder både feil, advarsler og informasjon.

Feil om [påkrevde felt]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/required" >}}) viser appen først når brukeren prøver å sende inn, eller å bytte side hvis appen er satt opp til å sjekke ved sidebytte. Da slipper brukeren å se feil for felt brukeren ikke har kommet til ennå. Du kan endre hvilke meldinger appen viser med en gang. Se [Velge hvilke meldinger appen viser med en gang](#velge-hvilke-meldinger-appen-viser-med-en-gang).

Vanligvis bruker du derfor `required` på komponenten til å sjekke om feltet er fylt ut, og skriver de andre reglene slik at de godtar tomme felt. Da ser brukeren en feil først når brukeren har fylt ut noe som er feil, eller når brukeren prøver å gå videre uten å ha fylt ut et påkrevd felt. En regel som slår til på et tomt felt, viser feilen før brukeren har rukket å fylle ut noe.

### Når brukeren prøver å gå videre

Når brukeren prøver å sende inn, viser appen alle feilene som stopper brukeren. Feilene står ved feltene og i en feiloppsummering nederst på siden.

Bare feil stopper brukeren. Advarsler, informasjon og bekreftelser kan brukeren lese og likevel gå videre.

Disse feilene vises først når brukeren prøver å sende inn:

- Feil fra regler som bare kjører ved innsending, fordi de er tunge å kjøre eller sjekker hele oppgaven.
- Feil som ikke gjelder et bestemt felt, for eksempel at en frist har gått ut.
- Feil fra [validatorer i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}) i felt som er skjult for brukeren, hvis validatoren ikke er satt opp til å hoppe over skjulte felt.

De to siste viser appen bare i feiloppsummeringen, fordi det ikke finnes noe synlig felt å vise dem ved.

Du kan også sette opp appen til å sjekke feilene når brukeren bytter side. Se [Angi validering ved sidebytte]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#angi-validering-ved-sidebytte).

Når brukeren retter feilene, fjerner appen dem fra oppsummeringen. Oppsummeringen forsvinner når det ikke er flere feil. Oppstår en feil på nytt senere, viser appen den ved feltet hvis `showValidations` på komponenten tar med den typen feil, men ikke i oppsummeringen før brukeren prøver å bytte side eller sende inn igjen.

### Når brukeren lagrer en rad i en repeterende gruppe

Du kan få appen til å sjekke en rad i en repeterende gruppe når brukeren lagrer raden. Hvis det er feil i raden, kan ikke brukeren lukke raden før feilene er rettet.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[6]}
{
  "id": "demo-gruppe",
  "type": "RepeatingGroup",
  "children": [...],
  "dataModelBindings": {...},
  "validateOnSaveRow": ["All"]
}
```

`validateOnSaveRow` inneholder hvilke typer valideringer appen skal sjekke. Se [Valideringstyper](#valideringstyper).

### Når brukeren laster opp vedlegg

Når brukeren laster opp en fil, sjekker appen filtype, filstørrelse og antall opplastede filer mot innstillingene på datatypen. Har du satt opp [utvidet filvalidering]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/files" >}}), kjører appen den også. Hvis filen ikke oppfyller kravene, lagrer ikke appen filen, og brukeren ser feilen med en gang.

Vil du stoppe en opplasting ut fra egne regler, kan du også [stoppe lagringen i en dataprosessor]({{< relref "/altinn-studio/v9/develop-a-service/data/dataprocessing" >}}#stoppe-en-lagring).

## Velge hvilke meldinger appen viser med en gang

Med `showValidations` på en komponent bestemmer du hvilke valideringsmeldinger appen viser med en gang.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json {hl_lines=[6]}
{
  "id": "fornavn",
  "type": "Input",
  "textResourceBindings": {...},
  "dataModelBindings": {...},
  "showValidations": ["AllExceptRequired"]
}
```

Er `showValidations` ikke satt, bruker appen `["AllExceptRequired"]`. Vil du ikke vise noen meldinger med en gang, setter du `showValidations` til en tom liste, `[]`.

### Valideringstyper

Du bruker de samme valideringstypene i `showValidations`, `validateOnSaveRow` og [`validationOnNavigation`]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider/navigasjon" >}}#angi-validering-ved-sidebytte):

| Type | Betyr |
| --- | --- |
| `Schema` | [Begrensninger i datamodellen]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/data-model" >}}) |
| `Invalid` | Verdier appen ikke kan lagre i datamodellen, for eksempel tekst i et tallfelt |
| `Component` | Regler i selve komponenten, for eksempel datoformat |
| `Expression` | [Validering med uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/expression-validation" >}}) |
| `CustomBackend` | [Egne validatorer i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}) som kjører mens brukeren fyller ut |
| `Required` | [Påkrevde felt]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/required" >}}) |
| `AllExceptRequired` | Alle typene unntatt `Required` |
| `All` | Alle typene |

Validatorer i C# som bare kjører ved innsending, er ikke med i noen av typene. Feil fra dem viser appen først når brukeren prøver å sende inn.

## Myke valideringer

Myke valideringer stopper ikke brukeren fra å sende inn eller gå videre til neste oppgave i prosessen. Du kan bruke dem til å be brukeren kontrollere en verdi som virker feil, men som ikke er ugyldig, eller til å gi nyttig informasjon for resten av utfyllingen.

Det finnes tre typer myke valideringer: advarsel, informasjon og bekreftelse. Du lager dem ved å sette alvorlighetsgraden på valideringen, enten i [validering med uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/expression-validation" >}}) eller i [en validator i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}#alvorlighetsgrad).

Slik ser de tre typene ut:

![Advarsel](./warning-message.jpeg "Eksempel på advarsel")

![Informasjon](./info-message.jpeg "Eksempel på informasjon")

![Bekreftelse](./success-message.jpeg "Eksempel på bekreftelse")

## Validering på serveren

Appen kjører de aktiverte valideringene på serveren før brukeren får gå videre i prosessen. Derfor kan ingen sende inn data som bryter reglene, heller ikke sluttbrukersystemer som bruker API-et til appen.

### Innebygde valideringer

Appen har disse valideringene innebygd:

| Validering | Hva den sjekker | Slår du den av eller på? |
| --- | --- | --- |
| [Påkrevde felt]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/required" >}}) | At synlige komponenter med `required` har en verdi | `RequiredValidation` (på som standard) |
| [Validering med uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/expression-validation" >}}) | Reglene i `models/[datatype-ID].validation.json` | `ExpressionValidation` (på som standard) |
| [Datamodell]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/data-model" >}}) | Attributter på C#-modellen, for eksempel `[Range]` og `[RegularExpression]` | Alltid på |
| XSD | At skjemadataene er gyldige mot `models/[datatype-ID].xsd` | `XsdValidation` (av som standard) |
| Vedlegg og andre dataelementer | Filtype (`allowedContentTypes`), filstørrelse (`maxSize`) og virusskanning (`enableFileScan`) | Innstillinger på datatypen |
| Antall dataelementer | `minCount` og `maxCount` for datatypene i oppgaven | Innstillinger på datatypen |
| Signering | At alle som skal signere, har signert | `runDefaultValidator` i signeringsoppgaven |
| Signerte data | At dataene ikke er endret etter at brukeren signerte | Alltid på i signeringsoppgaver |

Nettleseren sjekker også påkrevde felt, validering med uttrykk og datamodellen mens brukeren fyller ut. De andre innebygde valideringene kjører bare på serveren når brukeren går videre i prosessen. Brukeren ser derfor feil fra dem først når brukeren prøver å sende inn. Unntaket er filtype, filstørrelse og største antall filer (`maxCount`), som appen også sjekker når brukeren laster opp en fil. Minste antall filer (`minCount`) sjekker appen først når brukeren går videre.

Du slår valideringene av og på under `AppSettings` i `App/appsettings.json`:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
{
  "AppSettings": {
    "RequiredValidation": true,
    "ExpressionValidation": true,
    "XsdValidation": false
  }
}
```

### Skjulte felt

Når et felt er skjult, for eksempel fordi brukeren svarte «Nei» på spørsmålet før, ser ikke brukeren lenger feil i feltet. Finner serveren likevel en feil i et skjult felt, får ikke brukeren sende inn og kan heller ikke rette feilen. To innstillinger får serveren til å sjekke datamodellen og XSD-en uten data fra skjulte komponenter:

| Innstilling | Data fra skjulte komponenter |
| --- | --- |
| `RemoveHiddenData` (på som standard) | Appen fjerner dem når oppgaven er ferdig |
| `ValidateWithoutHiddenData` (av som standard) | Appen beholder dem, for apper som trenger data fra felt brukeren ikke lenger ser |

`ValidateWithoutHiddenData` finnes fra versjon 9.0.0-rc.1. Har du slått av `RemoveHiddenData` fordi appen trenger dataene, slår du på `ValidateWithoutHiddenData`:

{{< code-title >}}
App/appsettings.json
{{< /code-title >}}

```json
{
  "AppSettings": {
    "RemoveHiddenData": false,
    "ValidateWithoutHiddenData": true
  }
}
```

Serveren sjekker et skjult felt som om det var tomt, og en skjult rad i en repeterende gruppe som om den ikke fantes. Et felt som datamodellen eller XSD-en krever, for eksempel med `[Required]` eller `minOccurs="1"`, gir derfor en feil når det er skjult. Gjør slike felt valgfrie i datamodellen hvis de kan skjules.

En komponent med `removeWhenHidden: false` beholder dataene sine når den er skjult, så serveren sjekker dataene som de er. Brukeren ser ikke feltet, så sørg for at dataene er gyldige også når komponenten er skjult.

Påkrevde felt hopper alltid over skjulte komponenter. Validering med uttrykk sjekker alltid dataene uten data fra skjulte komponenter, men med data som beholdes med `removeWhenHidden: false`. [Egne validatorer]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}) bestemmer selv med `ShouldRunAfterRemovingHiddenData`.

### Egne validatorer

Trenger du regler som de innebygde valideringene og validering med uttrykk ikke dekker, kan du eller utvikleren din skrive egne validatorer i C#, for eksempel for å

- sjekke innholdet i vedlegg, for eksempel at en PDF har riktig antall sider
- slå opp i andre systemer, som å sjekke at et organisasjonsnummer finnes
- sjekke data på tvers av flere datamodeller i samme oppgave

[Slik lager du validatorer i C#]({{< relref "/altinn-studio/v9/develop-a-service/data/validation/csharp" >}}).
