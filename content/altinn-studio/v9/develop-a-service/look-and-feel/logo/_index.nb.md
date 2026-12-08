---
title: Logo
description: Slik legger du til og setter opp logoen i appen
toc: true
tags: [Reviewed]
---

Appen viser Altinn-logoen øverst på siden som standard. Når du legger til `logo` i `applicationmetadata.json`, viser appen logoen til tjenesteeieren i stedet, både på siden og i PDF-en.

Du kan ikke sette opp logoen i Altinn Studio Designer. Du gjør det i filene til appen.

## Bruke logoen til tjenesteeieren

For å bruke logoen som er registrert for organisasjonen din i [`altinn-orgs.json`](https://altinncdn.no/orgs/altinn-orgs.json), skriver du følgende i `applicationmetadata.json`:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "logo": {
    "source": "org",
    "displayAppOwnerNameInHeader": true
  }
}
```

Hvis du vil bruke en annen logo, setter du `source` til `"resource"` og legger inn adressen til logoen i tekstressursen `appLogo.url`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "appLogo.url",
  "value": "https://altinncdn.no/orgs/brg/brreg.png"
}
```

Hvis logoen din allerede viser navnet på tjenesteeieren, trenger du kanskje ikke at appen også skal vise det i toppfeltet. Du kan slå dette av ved å sette `displayAppOwnerNameInHeader` til `false`.

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "logo": {
    ...
    "displayAppOwnerNameInHeader": false
  }
}
```

Hvis du vil overstyre navnet på tjenesteeieren, legger du inn tekstressursen `appOwner`:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "appOwner",
  "value": "Brønnøysundregistrene"
}
```

Du kan også overstyre alt-teksten på logoen:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "appLogo.altText",
  "value": "Logo til Brønnøysundregistrene"
}
```

## Bruke en egen logo

Hvis du vil bruke en egen logo, må du først laste den opp.

1. Lag en mappe med navnet `wwwroot` under App-mappen: `App/wwwroot`.
2. Last opp logoen til denne mappen. Følg [designretningslinjene](#designretningslinjer-for-logoen-til-tjenesteeieren) under.

Du må oppdatere hver tekstressursfil (`resource.[språk].json`) for at appen skal vise endringene på alle språk.

{{<content-version-selector classes="border-box">}}
{{<content-version-container version-label="Syntaks">}}

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "appLogo.url",
  "value": "/{appID}/{logoName}.svg"
}
```

Her viser `appID` til `id`-egenskapen i `applicationmetadata.json`.

{{</content-version-container>}}
{{<content-version-container version-label="Eksempel">}}

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "id": "appLogo.url",
  "value": "/digdir/bli-tjenesteeier/logo_digdir.svg"
}
```

{{</content-version-container>}}
{{</content-version-selector>}}

Til slutt endrer du `source` i `applicationmetadata.json` til `resource`, slik at appen henter logoen du lastet opp.

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json {hl_lines=[3]}
"logo": {
    "displayAppOwnerNameInHeader": false,
    "source": "resource",
    "size": "medium"
  },
```

## Egenskaper

### source

Angir hvor appen skal hente logoen fra. Egenskapen har to gyldige verdier:

- `"org"`: Appen henter logoen fra `altinn-orgs.json`.
- `"resource"`: Appen henter logoen fra tekstressursfilene, med verdien til `id`-en `"appLogo.url"`.

Hvis du ikke angir `source`, bruker appen `"org"`. Hvis organisasjonen ikke har en logo i `altinn-orgs.json`, bruker appen `appLogo.url` i stedet.

### displayAppOwnerNameInHeader

Angir om appen skal vise navnet på tjenesteeieren ved siden av logoen. Appen henter navnet direkte fra `altinn-orgs.json`, med mindre du har definert `appOwner` i tekstressursfilene. Standardverdien er `false`.

### size

Standardstørrelsen på logoen passer ikke alltid like godt. Du kan angi størrelsen med `size`-egenskapen, som har tre gyldige verdier:

- `"small"`: 32 px høy.
- `"medium"`: 56 px høy.
- `"large"`: 72 px høy, 120 px på skjermer som er 576 px eller bredere.

Hvis du ikke angir noe, er størrelsen `"small"`.

## Designretningslinjer for logoen til tjenesteeieren

### Størrelse og skala

Logoen bør ha en passende størrelse og nok luft rundt seg, slik at den ikke skaper visuell uorden. Appen bestemmer høyden på logoen ut fra `size`, og bredden følger høyden. Velg en logo som er lett å lese i den høyden, og som ikke blir for bred.

### Justering

Appen plasserer alltid logoen øverst til venstre i skjemaet. Det gjør plasseringen konsekvent og lett å kjenne igjen.

### Kontrast og lesbarhet

Logoen bør ha nok kontrast mot bakgrunnen, slik at den er lett å lese. Hvis logoen inneholder tekst, bør teksten være lesbar og ikke for liten.

### Logovarianter

Hvis logoen finnes i flere varianter, for eksempel i farger, svart-hvitt eller monokrom, velger du varianten som passer best til skjemaets design og bakgrunnsfarge.

### Teste og forbedre logoen

Test plasseringen av logoen på ulike enheter og skjermstørrelser, slik at den ser ut og fungerer som tiltenkt. Test den også på mobilskjermer og nettbrett. Vurder å samle tilbakemeldinger fra brukere eller kolleger, og forbedre designet ved behov.

### Tilgjengelighet

Fargene og plasseringen til logoen bør oppfylle kravene til tilgjengelighet, slik at brukere med ulike synsbehov får med seg innholdet. Skjermlesere trenger alt-tekst på logoen. Alt-teksten bør være på samme språk som resten av siden, for eksempel «Utdanningsdirektoratets logo».
