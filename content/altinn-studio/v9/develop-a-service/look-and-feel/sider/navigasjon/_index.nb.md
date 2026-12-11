---
title: Navigasjon
description: Slik lar du brukeren gå mellom sider, viser en sidemeny eller en fremdriftsindikator og kontrollerer feil ved sidebytte.
toc: true
tags: [Reviewed, translate]
---

Navigasjon kan handle om flere ting: Du kan la brukeren bevege seg fra side til side med knapper, vise et navigasjonsfelt øverst på siden eller vise en sidemeny med sidene og oppgavene i appen. Du kan også vise en fremdriftsindikator og bestemme hvilke feil som stopper brukeren ved sidebytte.

## Gå fra side til side med knapper

Brukeren flytter seg mellom sidene i appen med navigasjonsknapper. Altinn Studio Designer legger til knappene automatisk, men du kan også legge dem til manuelt i koden.

### Legge til navigasjonsknapper manuelt i layoutfilen (NavigationButtons)

Du legger navigasjonsknappene i alle layoutfilene der du trenger dem. Vil du vise dem nederst på siden, plasserer du dem nederst i layoutfilen.

#### Eksempel på konfigurasjon

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "nav-page2",
  "type": "NavigationButtons",
  "textResourceBindings": {
    "next": "next",
    "back": "back"
  }
}
```

![Knappene Forrige og Neste](./nav-button-next-prev.png "Knappene Forrige og Neste")

### Parametere for NavigationButtons

| Parameter | Beskrivelse |
| --- | --- |
| id | Unik ID for komponenten. |
| type | Må være «NavigationButtons». |
| textResourceBindings | Lar deg overstyre standardtekstene på knappene med egne tekster: `next`, `back` og `backToPage`. |
| showBackButton | Valgfritt. Viser knappene Forrige og Neste i stedet for bare Neste-knappen. Standardverdien er `true`. Sett den til `false` hvis du bare vil vise Neste-knappen. |
| validateOnNext, validateOnPrevious, validateOnBackToSummary | Valgfritt. Se [Angi validering ved sidebytte](#angi-validering-ved-sidebytte). |

## Angi rekkefølgen på sidene

Du definerer rekkefølgen på sidene i `Settings.json`-filen til prosesstegmappen.

Med bare `order` viser ikke appen en sidemeny. Appen viser sidemenyen når du [grupperer sidene](#gruppere-sider) eller [viser oppgavene i navigasjonsmenyen](#vise-prosess-og-oppgaver-i-navigasjonsmenyen). På store skjermer står sidemenyen til venstre for skjemaet. På mindre skjermer, eller når skjemaet har utvidet bredde, åpner brukeren den med knappen **Skjemasider**.

**Filplassering:** `App/ui/Task_1/Settings.json` (bytt ut `Task_1` med prosesstegets egen ID)

{{< code-title >}}
App/ui/Task_1/Settings.json
{{< /code-title >}}

```json
{
  "pages": {
    "order": ["side1", "side2"]
  }
}
```

**Skjule sider dynamisk:** Du kan skjule enkelte sider med [dynamiske uttrykk]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}#show-hide-pages).

## Gruppere sider

Du kan dele sidene inn i grupper og vise dem i en sidemeny. Da erstatter du `pages.order` med `pages.groups`.

**Filplassering:** `App/ui/Task_1/Settings.json`

{{< code-title >}}
App/ui/Task_1/Settings.json
{{< /code-title >}}

```json
{
  "pages": {
    "groups": [
      {
        "name": "group.info",
        "type": "info",
        "order": ["info1", "info2"]
      },
      {
        "name": "group.form",
        "markWhenCompleted": true,
        "order": ["side1", "side2", "side3"]
      },
      {
        "order": ["oppsummering"]
      }
    ]
  }
}
```

### Parametere for sidegrupper

| Parameter | Beskrivelse |
| --- | --- |
| name | Tekstressurs som angir navnet på sidegruppen. Må være med hvis gruppen inneholder mer enn én side. |
| type | Valgfritt. Bruk «info» eller «default». |
| markWhenCompleted | Valgfritt. Markerer sider som ferdig utfylt når brukeren har rettet alle valideringsfeil og sett siden. |
| expandedByDefault | Valgfritt. Viser gruppen som åpen, også når brukeren ikke står på en side i gruppen. Uten denne er gruppen lukket til brukeren åpner den, med mindre den inneholder siden brukeren står på. |
| order | Angir hvilke sider som inngår i gruppen. |

![Sidemeny med grupperte sider](./grouped-navigation.png "Sidemeny med grupperte sider")

## Vise prosess og oppgaver i navigasjonsmenyen

### Vise prosessen med innstillinger i koden

Du kan vise hele prosessen i navigasjonsmenyen på to måter i koden:

- **For hele appen:** i `App/ui/Settings.json` med `taskNavigation` direkte i roten av filen (ikke i et eget objekt).
- **Per prosessteg:** i prosesstegets `Settings.json` med `pages.taskNavigation`.

#### Eksempel for hele appen

**Filplassering:** `App/ui/Settings.json`

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "taskNavigation": [
    {
      "name": "task.form",
      "taskId": "Task_1"
    },
    {
      "taskId": "Task_2"
    },
    {
      "type": "receipt"
    }
  ]
}
```

#### Eksempel per prosessteg

**Filplassering:** `App/ui/Task_1/Settings.json`

{{< code-title >}}
App/ui/Task_1/Settings.json
{{< /code-title >}}

```json
{
  "pages": {
    "taskNavigation": [
      {
        "name": "task.form",
        "taskId": "Task_1"
      },
      {
        "taskId": "Task_2"
      },
      {
        "type": "receipt"
      }
    ]
  }
}
```

### Parametere for stegene i prosessen

| Parameter | Beskrivelse |
| --- | --- |
| name | Valgfritt. Tekstressurs som angir navnet på oppgaven. |
| taskId | Hvilket prosessteg (task) det gjelder. Obligatorisk hvis ikke type er satt. |
| type | «receipt». Obligatorisk hvis ikke taskId er satt. |

![Navigasjonsmeny med prosessteg](./task-navigation.png "Navigasjonsmeny med prosessteg")

## Vise navigasjon fra Altinn Studio Designer

Altinn Studio Designer har en egen navigasjonsmeny du kan legge til fra **Utforming**-siden. Du velger selv om du vil vise alle oppgavene i navigasjonen, eller bare noen av dem.

### Legg til oppgaver i navigasjonen

1. Åpne appen du vil sette inn en navigasjonsmeny for.
2. Klikk på **Utforming** i toppmenyen. Du kommer til Oversikt-siden for Utforming, der du ser oppgavene som er tilgjengelige i appen.
3. Under **Andre innstillinger**, i fanen **Navigasjon**, ser du meldingen **Du viser ingen oppgaver i navigasjonen**. Under den finner du en tabell med oppgaver du kan velge å vise.
4. Velg **Vis alle oppgavene** hvis du vil ha med alle oppgavene i navigasjonsmenyen. Da ser du at de blir tilgjengelige i den øverste tabellen. Velg enkeltoppgaver med **Vis oppgaven** hvis du ikke vil ha med alle oppgavene.
5. Den øverste tabellen viser nå oppgavene du har valgt å vise, og rekkefølgen appen viser dem i. Klikk på de tre prikkene til høyre for en oppgave. Der kan du velge **Skjul oppgaven**, **Flytt opp**, **Flytt ned**, **Endre visningsnavn** og **Gå til utforming**.
6. Bruk knappen **Vis med navigasjonsmeny** for å forhåndsvise navigasjonsmenyen på venstre side i appen.

## Vise en fremdriftsindikator

En fremdriftsindikator er en liten sirkel som viser hvor langt brukeren har kommet i skjemaet. Den viser hvor mange sider skjemaet har, og hvilken side brukeren er på. Appen viser fremdriftsindikatoren øverst til høyre i skjemaet.

![Fremdriftsindikator som viser side 3 av 4 øverst til høyre i skjemaet](./progress.png "Fremdriftsindikator som viser side 3 av 4 øverst til høyre i skjemaet")

### Viktig å vite

Har du satt opp [dynamisk skjulte sider]({{< relref "/altinn-studio/v9/develop-a-service/expressions" >}}#show-hide-pages), kan antallet sider variere mye og virke forvirrende for brukeren.

**Vurder om fremdriftsindikatoren er nyttig for brukeren før du legger den til.**

### Legge til fremdriftsindikatoren

Du kan sette `showProgress` per prosessteg, eller globalt for hele appen i `App/ui/Settings.json` (se [Sider]({{< relref "/altinn-studio/v9/develop-a-service/look-and-feel/sider" >}})). Eksempel per prosessteg:

**Filplassering:** `App/ui/Task_1/Settings.json`

{{< code-title >}}
App/ui/Task_1/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "pages": {
    "order": ["student-info", "school-work", "well-being"],
    "showProgress": true
  }
}
```

## Vise et navigasjonsfelt (NavigationBar)

Appen viser navigasjonsfeltet øverst på siden. Det gjør det enklere for brukeren å se alle sidene i appen. Gi hver side et godt navn, slik at navigasjonsfeltet blir nyttig.

![Navigasjonsfelt med fire sider på en stor skjerm](./navigationbar-desktop.png "Navigasjonsfelt med fire sider på en stor skjerm")

### Slik fungerer navigasjonsfeltet

- **Store skjermer:** Appen viser alle sidene i listen. Er det ikke plass på én linje, fortsetter listen på neste linje.
- **Små skjermer:** Appen skjuler alle sidene i en nedtrekksmeny. Menyen viser den aktive siden. Brukeren klikker på menyen for å se alle sidene.

![Navigasjonsfelt på en liten skjerm, lukket og åpent](./navigationbar-mobile.png "Navigasjonsfelt på en liten skjerm, lukket og åpent")

### Legge til navigasjonsfeltet i koden

Du legger til navigasjonsfeltet ved å legge koden for det i alle layoutfilene der du vil bruke det:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "navbar-page1",
  "type": "NavigationBar"
}
```

### Vise nedtrekksmenyen på alle skjermer

I koden kan du sette opp at appen skal vise sidene i navigasjonsfeltet som en nedtrekksmeny, også på større skjermer:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "navbar-page1",
  "type": "NavigationBar",
  "compact": true
}
```

### Endre tekstene på knappene i navigasjonsfeltet

Knappene i navigasjonsfeltet henter navnet sitt fra filnavnet til siden, uten filutvidelsen. For eksempel blir `side1.json` og `side2.json` til knappene «side1» og «side2».

**Slik endrer du tekstene:**

Legg til tekster i `resource.XX.json`, der `id` er navnet på filen uten filutvidelsen:

{{< code-title >}}
App/config/texts/resource.nb.json
{{< /code-title >}}

```json
{
  "language": "nb",
  "resources": [
    {
      "id": "side1",
      "value": "Første side"
    },
    {
      "id": "side2",
      "value": "Siste side"
    }
  ]
}
```

## Angi validering ved sidebytte

Du kan angi hvilke valideringsfeil som skal stoppe sidebytte, for appen, oppgaven, siden eller en enkelt komponent.

### `validationOnNavigation`-objektet

Objektet `validationOnNavigation` har egenskapene `page` og `show`:

{{< code-title >}}
App/ui/Settings.json, App/ui/{taskId}/Settings.json eller App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "page": "current",
  "show": ["Required", "Schema"]
}
```

**page – hvilke sider appen sjekker:**

| Verdi | Beskrivelse |
| --- | --- |
| `"current"` | Appen sjekker bare gjeldende side. |
| `"currentAndPrevious"` | Appen sjekker gjeldende side og alle tidligere besøkte sider. |
| `"all"` | Appen sjekker alle sidene i prosessteget. |

**show – hvilke valideringstyper appen viser:**

| Verdi | Beskrivelse |
| --- | --- |
| `"Required"` | Påkrevde felter som ikke er fylt ut. |
| `"Schema"` | JSON Schema-feil på feltverdier. |
| `"Invalid"` | Verdier som appen ikke kan lagre, for eksempel tekst i et tallfelt. Bruker du denne i `App/ui/Settings.json` (globalt nivå), får du feil når appen starter. |
| `"Component"` | Komponentspesifikk validering (for eksempel ugyldig format). |
| `"Expression"` | Valideringsuttrykk du har laget selv. |
| `"CustomBackend"` | Backend-valideringer du har laget selv. |
| `"All"` | Alle frontendvalideringer. |
| `"AllExceptRequired"` | Alle frontendvalideringer unntatt påkrevde felter. |

### Konfigurasjonsnivåer

#### 1. Globalt nivå

Gjelder for alle prosessteg i appen. Legg innstillingen direkte i roten av `App/ui/Settings.json` (ikke i et eget objekt).

**Filplassering:** `App/ui/Settings.json`

{{< code-title >}}
App/ui/Settings.json
{{< /code-title >}}

```json
{
  "validationOnNavigation": {
    "page": "current",
    "show": ["Required"]
  }
}
```

#### 2. Per oppgave

Innstillingen gjelder for alle sidene i oppgaven og overstyrer det globale nivået. Legg `validationOnNavigation` under `pages` i oppgavens `Settings.json`.

{{< code-title >}}
App/ui/Task_1/Settings.json
{{< /code-title >}}

```json
{
  "pages": {
    "order": ["side1", "side2"],
    "validationOnNavigation": {
      "page": "current",
      "show": ["Required", "Schema"]
    }
  }
}
```

#### 3. Per side

Overstyrer innstillingen for oppgaven og appen for én enkelt side. Legg innstillingen direkte på `data`-objektet i layoutfilen.

**Filplassering:** `App/ui/Task_1/layouts/side1.json`

{{< code-title >}}
App/ui/Task_1/layouts/side1.json
{{< /code-title >}}

```json
{
  "data": {
    "layout": [...],
    "validationOnNavigation": {
      "page": "currentAndPrevious",
      "show": ["All"]
    }
  }
}
```

#### 4. Komponentnivå (NavigationButtons, NavigationBar og CustomButton)

`NavigationButtons` bruker `validateOnNext` og `validateOnPrevious`. `NavigationBar` bruker `validateOnForward` og `validateOnBackward`.

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "nav",
  "type": "NavigationButtons",
  "validateOnNext": {
    "page": "current",
    "show": ["Required", "Schema"]
  }
}
```

- Fremover bruker appen komponentens egen regel, eller arver `validationOnNavigation` hvis regelen mangler.
- Tilbake bruker appen bare komponentens egen regel. Uten den kan brukeren gå tilbake uten denne valideringen.

For `CustomButton` har handlingens `validation` forrang. Dette gjelder klient- og serverhandlinger i layoutfilens `actions`. Uten egen regel følger handlingen `validationOnNavigation`, unntatt klienthandlingen `previousPage`, som da ikke validerer.

Ved hopp fremover med `NavigationBar` eller `navigateToPage` sjekker appen også mellomliggende sider mot hver sides `validationOnNavigation`, med arv fra oppgaven og appen. Feil som samsvarer med reglene, deaktiverer målet i `NavigationBar` eller hele `CustomButton`, uavhengig av `validateOnForward` eller handlingens egen `validation`. Denne sperren gjelder bare hopp fremover.

Handlinger som backendkoden returnerer, kjører uten denne valideringssjekken.

### Prioritetsrekkefølge

Komponent (eller handling) → Side → Oppgave → Globalt

### Validering ved retur til oppsummering eller en annen side

Når brukeren velger **Endre** i en oppsummering, kan NavigationButtons vise **Tilbake til oppsummering** på redigeringssiden. En lenke med `linkToPage` eller `linkToComponent` og returknapp gir tilsvarende **Tilbake til side**. Begge returknappene bruker `validateOnBackToSummary`.

Du kan sette egenskapen på NavigationButtons, på `data`-objektet i redigeringssidens layoutfil, under `pages` i oppgavemappens `Settings.json` eller i roten av appens `App/ui/Settings.json`.

Appen sjekker innstillingene i denne rekkefølgen:

1. På NavigationButtons: `validateOnBackToSummary`, ellers `validateOnNext`.
2. På redigeringssiden: `validateOnBackToSummary`, ellers `validationOnNavigation`.
3. På oppgaven: `validateOnBackToSummary`, ellers `validationOnNavigation`.
4. På appen: `validateOnBackToSummary`, ellers `validationOnNavigation`.

Den første innstillingen appen finner, gjelder. Har NavigationButtons for eksempel `validateOnNext`, bruker returknappen denne fremfor `validateOnBackToSummary` på oppgaven. Innstillinger på siden brukeren returnerer til, påvirker ikke returknappen.

I eksempelet under sjekker **Neste** påkrevde felter, mens **Tilbake til oppsummering** tillater retur uten å vise nye valideringsfeil. En tom `show`-liste fjerner ikke feilmeldinger som allerede er synlige.

{{< code-title >}}
App/ui/Task_1/layouts/side1.json
{{< /code-title >}}

```json
{
  "id": "navigasjon",
  "type": "NavigationButtons",
  "validateOnNext": {
    "page": "current",
    "show": ["Required"]
  },
  "validateOnBackToSummary": {
    "page": "current",
    "show": []
  }
}
```

Returknappene bruker de samme reglene for `page` og `show` som **Neste**. Med `"page": "all"` kan appen vise feil på senere sider, men disse feilene hindrer ikke retur. Innstillinger på mellomliggende sider gir ingen ekstra validering ved retur.

Hvis en endring viser en tidligere skjult side mellom redigeringssiden og retursiden, fjerner appen returknappen og viser vanlige navigasjonsknapper. Det samme skjer hvis retursiden ikke lenger er tilgjengelig. Returknappen blir stående hvis brukeren skjuler en mellomliggende side eller endrer synligheten til sider som ikke ligger mellom redigeringssiden og retursiden.

### Blokkere direktenavigasjon i sidemenyen

Når sidemenyen er aktiv og brukeren prøver å hoppe direkte til en side lenger fremme i rekkefølgen, stopper appen navigasjonen hvis noen av de mellomliggende sidene har en `validationOnNavigation`-regel og inneholder valideringsfeil.

**Eksempel:** Brukeren er på side 1 og prøver å navigere direkte til side 3. Har side 2 en `validationOnNavigation`-regel og inneholder valideringsfeil, er ikke knappen for side 3 tilgjengelig før brukeren retter feilene.

### Hva skjer når det er valideringsfeil?

Når brukeren prøver å navigere og det finnes valideringsfeil:

- Appen viser feilene på siden.
- Appen blokkerer navigasjonen hvis det er feil på gjeldende side eller tidligere sider.
- Er feilene bare på fremtidige sider (ved `"all"`), blokkerer ikke appen navigasjonen, men viser feilene når brukeren navigerer til de aktuelle sidene.

### Bruke NavigationBar med validering

NavigationBar-komponenten har tilsvarende egenskaper, `validateOnForward` og `validateOnBackward`:

{{< code-title >}}
App/ui/{taskId}/layouts/{page}.json
{{< /code-title >}}

```json
{
  "id": "nav1",
  "type": "NavigationBar",
  "validateOnForward": {
    "page": "current",
    "show": ["All"]
  }
}
```

