---
title: Slik forhåndsutfyller du data med konfigurasjonsbasert oppsett
linktitle: Konfigurasjonsbasert oppsett
description: Denne veiledningen hjelper deg med å sette opp forhåndsutfylling ved hjelp av standard konfigurasjonsbasert oppsett
tags: [Reviewed]
toc: false
---

Du kan sette opp forhåndsutfylling i Designer eller skrive konfigurasjonsfilen selv. Begge deler gir den samme filen i appen.

## Sett opp forhåndsutfylling i Designer

1. Åpne appen i Designer, og gå til **Datamodell**.
2. Klikk på feltet du vil fylle ut automatisk i trevisningen, og se i fanen **Egenskaper** i panelet til høyre.
   - Du kan bare forhåndsutfylle enkeltfelt. Objekter, lister og typer har ikke denne innstillingen.
3. Velg hvor dataene skal komme fra i **Kilde**, under **Forhåndsutfylling** lenger ned i panelet:
   - **Enhetsregisteret (ER)**
   - **Folkeregisteret (DSF)**
   - **Brukerprofil**
   - **Spørringsparameter**
4. I **Felt** velger du hvilket felt fra kilden du vil bruke.
   - Har du valgt **Spørringsparameter**, skriver du navnet på parameteren i **Navn på spørreparameter** i stedet.

Designer lagrer valgene dine i filen `App/models/{datamodell}.prefill.json`. Designer har ingen innstilling for `allowOverwrite`. Står den ikke i filen, overskriver forhåndsutfyllingen ikke felt som allerede har en verdi. Vil du endre det, legger du til `"allowOverwrite": true` i filen selv.

Har appen flere `prefill.json`-filer, bør du sette `allowOverwrite` i alle. Når appen oppretter flere skjemaer i samme steg, kan en fil uten innstillingen ellers få verdien fra en annen fil. Se [referansen for prefill.json]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/reference/config" >}}).

## Skrive konfigurasjonsfilen selv

Du kan også lage og redigere filen selv, for eksempel hvis du jobber i app-repoet på egen maskin.

### 1. Opprett en ny fil

   Gå til mappen `App/models` i appen din og opprett en ny fil med navn `{datatype-ID}.prefill.json`. Datatype-ID-en er `id` for datatypen i `applicationmetadata.json`. I apper du har laget i Studio, er den det samme som navnet på datamodellen.

   Hvis datamodellen din heter _appModel_, skal du ha disse filene:
   - `appModel.cs` 
   - `appModel.schema.json` 
   - `appModel.prefill.json`  &larr; *den nye filen*

### 2. Legg til grunnkonfigurasjon

   Kopier denne konfigurasjonskoden inn i den nye filen:

   {{< code-title >}}
   App/models/appModel.prefill.json
   {{< /code-title >}}

   ```json
   {
      "$schema": "https://altinncdn.no/schemas/json/prefill/prefill.schema.v1.json",
      "allowOverwrite": true,
      "ER": {},
      "DSF": {},
      "UserProfile": {}
   }
   ```

### 3. Velg hvilke data appen skal fylle ut

   De tre gruppene i koden speiler de tre kildene som er tilgjengelige:
   - `ER` - Enhetsregisteret
   - `DSF` - Folkeregisteret
   - `UserProfile` - Brukerens Altinn-profil

   Velger du **Spørringsparameter** i Designer, legger Designer også til gruppen `QueryParameters` i filen. Les mer i [veiledningen om spørringsparametere]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/query-params" >}}).

   Du velger selv hvilke kilder du vil bruke. Kilder du ikke bruker, lar du stå tomme.

   Inne i gruppen for den aktuelle kilden legger du til linjer som forteller
   - hvilket felt (fra kilden) du vil hente data fra
   - hvilket felt i skjemaet appen skal fylle ut

   Formatet er `"datafelt": "skjemafelt"`, der
   - `datafelt` er navnet på feltet _fra kilden_
   - `skjemafelt` er navnet på feltet i skjemaets datamodell

   Se [fullstendig liste over tilgjengelige datafelt for alle kildene]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/reference/sources" >}}).

## Eksempler

Alle eksemplene tar utgangspunkt i datamodellen nedenfor:

![Datamodell for skjema](./exampleModel.png "Datamodell for skjema")

### Eksempel: Hent organisasjonsnummer fra Enhetsregisteret (ER)

Dette fyller ut feltet `Organisasjon.OrgNr` med organisasjonsnummeret fra 
Enhetsregisteret:

{{< code-title >}}
App/models/appModel.prefill.json
{{< /code-title >}}

```json
"ER": {
  "OrgNumber": "Organisasjon.OrgNr"
}
```

### Eksempel: Hent personnummer fra Folkeregisteret (DSF)

Dette fyller ut feltet `Person.Personnr` med personnummeret fra Folkeregisteret.

 {{< code-title >}}
 App/models/appModel.prefill.json
 {{< /code-title >}}

 ```json
"DSF": {
  "SSN": "Person.Personnr"
}
```

### Eksempel: Hent e-post fra brukerens Altinn-profil

Når en bruker oppretter skjemaet, fyller appen ut `Bruker.Epost` med brukerens e-postadresse.

{{< code-title >}}
App/models/appModel.prefill.json
{{< /code-title >}}

```json
"UserProfile": {
  "Email": "Bruker.Epost"
}
```

### Hvilken profil bruker appen?

`UserProfile` henter opplysninger fra Altinn-profilen til brukeren som startet handlingen.
Tabellen viser hva appen fyller ut når noen oppretter skjemaet. Kari eier instansen i alle tre eksemplene.

| Hvem oppretter skjemaet? | Navn og adresse fra `DSF` | E-post og mobilnummer fra `UserProfile` |
| --- | --- | --- |
| Kari selv | Fra Kari | Fra Kari |
| Ola på vegne av Kari | Fra Kari | Fra Ola |
| Tjenesteeieren på vegne av Kari via Maskinporten | Fra Kari | Ingen |

Når tjenesteeieren oppretter skjemaet med et tjenesteeiertoken, får appen ingen verdier fra `UserProfile.Email` eller `UserProfile.PhoneNumber`.
Appen kjører ikke forhåndsutfyllingen på nytt når Kari åpner skjemaet.

Tjenesteeieren kan [sende med kontaktopplysningene når den oppretter instansen]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/instantiation" >}})
eller [la appen hente dem fra instanseierens profil]({{< relref "/altinn-studio/v9/develop-a-service/data/prefill/how-to/custom#instanseierens-profil" >}}).
